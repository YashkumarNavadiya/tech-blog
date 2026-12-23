---
title: orchestrating-kubernetes-operator-development-with-go-sdk-and-dagger
description: '## Orchestrating Kubernetes Operator Development with Go SDK and Dagger...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: orchestrating-kubernetes-operator-development-with-go-sdk-and-dagger
---

## Orchestrating Kubernetes Operator Development with Go SDK and Dagger

Recently, I spun up a new cluster to test an operator logic for handling stateful storage rebalancing. The build pipeline was a mess of manual steps: running `make`, spinning up local kind clusters via docker, mounting source code, rebuilding the image, applying manifests, and then debugging why the CRD wasn't reconciling.

I switched the workflow to use **Dagger** for the orchestration layer and the official **Kubernetes client-go SDK** for the logic inside the operator. It shaved off about 40% of my daily context switching, but it introduced some specific friction points I need to document.

### The Architecture Shift

The core concept is decoupling the *runtime* of the operator from the *development loop*.

1.  **Runtime**: A production-grade `kubectl` or K3s/Kind cluster running the actual controller logic compiled into a binary.
2.  **Dev Loop**: A Dagger application that acts as a proxy. It maintains a local stateful store (in-memory SQLite or file-based for now) representing the desired CRD state and maps it to a local ephemeral Kubernetes cluster managed by Kind/Docker.

Instead of writing raw Go code that talks directly to the API server for every test, Dagger injects the environment variables, mounts volumes, and spins up the Kind nodes on demand. When the build fails, Dagger tears down the cluster and cleans up artifacts automatically.

### Step 1: Setting Up the Dagger Application

Start with a standard Go module. Initialize a new Dagger app using their CLI or `go install dagger.io/dagger@latest` and initialize it.

```bash
mkdir k8s-operator-dev
cd k8s-operator-dev
go mod init github.com/example/my-operator
dagger gen --name my-operator --target-dir ./cmd/dagger/
```

We need a module definition that exposes the Kubernetes cluster resource. In `cmd/dagger/main.go`, we define a function to build the Kind cluster and then spin up the operator binary inside it.

**Key Tradeoff:** We are treating the local container (Kind/Docker) as a disposable resource. If your CRD schema is complex, rebuilding the image every time you call `Invoke()` can get slow. My current mitigation is caching the Docker build layer if the source hash hasn't changed, though Dagger handles this natively for Go modules if configured right.

### Step 2: Integrating the Go Client-Go SDK

Inside your operator code (`cmd/operator/main.go`), you stick to the standard Kubernetes client-go pattern. No special Dagger magic here; the difference is in how we invoke it.

The typical boilerplate looks like this:

```go
package main

import (
	"context"
	"log"
	"os"
	"time"
	
	appsv1 "k8s.io/api/apps/v1"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/runtime"
	scheme "k8s.io/client-go/kubernetes"
	"k8s.io/client-go/tools/record"
	ctrl "sigs.k8s.io/controller-runtime"
)

// ... standard initFunc, setupWithManager code ...

func main() {
	port := os.Getenv("POD_PORT")
	if port == "" {
		port = "8080"
	}
	
	config, err := ctrl.GetConfig()
	if err != nil {
		log.Fatalf("unable to load in-cluster config: %v", err)
	}
	
	clientset, err := scheme.NewClientBuilder().Build()
	if err != nil {
		log.Fatalf("failed to create clientset: %v", err)
	}
	
	ctx := context.Background()
	
	// Example reconciliation logic using the SDK
	deployment := &appsv1.Deployment{}
	err = clientset.AppsV1().Deployments("").Get(ctx, "my-app", metav1.GetOptions{})
	if err != nil {
		log.Printf("Deployment not found: %v", err)
	} else {
		log.Printf("Found deployment with replicas: %d", deployment.Spec.Replicas)
	}
	
	// ... rest of the manager setup
}
```

In the Dagger code, we compile this binary and inject it into a Kind node. We mount the source directory as a volume so that changes to Go code are reflected immediately in the running container (using `bind` mounts in the build step).

### Step 3: The Orchestration Loop

Here is where Dagger shines. Instead of writing a `Makefile` with `docker build`, we write a DAG.

**Dagger Functionality Example:**
We want to:
1. Clone source code.
2. Run `go test`.
3. Build the operator binary.
4. Spin up a Kind cluster.
5. Load local kind image (or push to registry).
6. Install CRDs.
7. Apply operator deployment.
8. Wait for readiness.
9. Seed some test data via the API client (using the SDK logic we wrote above, but inlined or mocked for the test).

The Dagger script (`dagger/main.go` logic simplified):

```go
// Pseudo-code representation of the DAG
func BuildAndRun() {
    source := git.Clone("git@github.com:example/my-operator.git")
    
    // Compile locally before sending to kind to ensure speed
    binary := go.Install().Exec(source.Path / "make", "-build") 
    
    kindCluster := kind.LoadFromKindImage(binary).Create()
    
    // Apply CRDs and manifests
    kubectl.Apply(kindCluster, "config/crd/bases/*.yaml")
    kubectl.Apply(kindCluster, "config/deploy/operator.yaml")
    
    // Wait for operator to be running
    ready := kubectl.WaitForPodRunning("my-operator-deployment-xxx", kindCluster)
    
    // Now execute reconciliation logic against the live cluster via Dagger exec
    kubectl.Exec(binary, []string{"/app"}, kindCluster)
}
```

### Failure Modes and Gotchas

This isn't a perfect setup. Here are the specific pain points I hit in the last week:

1.  **Secret Management Leakage**:
    By default, Dagger containers often share secrets if not isolated carefully. If your operator requires TLS or kubeconfig secrets, ensure you aren't mounting sensitive files into the `kind` container inadvertently. In my case, I had to explicitly strip sensitive env vars before running `kubectl apply -f`.

2.  **Kind Image Version Drift**:
    Dagger tries to pull images on first run. If your operator requires a specific version of CNI or CoreDNS that differs from the Kind default, you must manually tag and push your custom image before the DAG runs. I wrote a helper function in Dagger that checks `kind create cluster --image` against a local `./Dockerfile.kind` to handle this automatically, but it's extra code to maintain.

3.  **Stateful Debugging**:
    If your operator logic relies on hot paths that take >10 seconds to reconcile (e.g., migrating data between PVCs), Dagger times out waiting for the "Ready" check if you aren't configuring the timeout correctly. I set a hardcoded 6-minute timeout in my DAG, which is dangerous in CI but fine for local dev.

4.  **SDK Dependency Bloat**:
    Because we are using the full Go client-go SDK inside the operator binary, the final image size grows. For dev environments, this doesn't matter. But if you try to optimize the Dagger step to strip unnecessary binaries, you risk breaking the runtime environment where the operator expects specific standard libraries from `vendor`.

### Honest Critique of Design Choices

*   **Why Go SDK + Dagger?**
    The combination works well because Go is statically typed and deterministic. Dagger handles the ephemeral environment lifecycle perfectly for Go projects. If we were using Python or Ruby, the tooling overhead might have been worse than the benefit. However, if your operator logic is complex enough to require dynamic plugin loading (e.g., sidecar injection at runtime), managing that inside a Dagger-orchestrated Kind cluster gets messy very quickly.

*   **The "Single Source of Truth" Problem**:
    My current setup creates a "dev-only" kind cluster and a "prod-ready" build pipeline. Sometimes the manifests apply to the dev cluster differ slightly from prod due to env var overrides injected by Dagger. I am currently using a strict `go:generate` step to produce immutable YAML files based on Go structs, ensuring that what runs in Dagger is identical to what goes into production (minus the kubeconfig). This adds a step but prevents drift.

*   **Performance**:
    Spinning up Kind via Docker takes 45-60 seconds even with caching if the node is under load. For interactive testing, I accept this lag because the alternative (manual `make`, manual `kind` creation) involves copying files manually. Dagger's graph execution parallelizes image builds well, but it cannot parallelize the OS-level container start.

### Reproducible Steps for Local Setup

If you want to replicate my current setup:

1.  **Prerequisites**: Docker Desktop (Moby), Go 1.22+, `dagger` CLI installed via curl or package manager.
2.  **Init**:
    ```bash
    go install github.com/dagger/dagger/cmd/dagger@latest
    mkdir -p ~/projects/k8s-operator-dev
    cd ~/projects/k8s-operator-dev
    dagger init --target-dir ./cmd/dagger
    ```
3.  **Modify `dagger/main.go`**: Ensure you have a module that defines a function `buildAndDeploy()` which calls `git.Clone`, runs `go build`, initializes Kind, and applies manifests.
4.  **Run**:
    ```bash
    # This builds the binary, spins up Kind, and waits for liveness probes
    dagger call my-operator-build-and-deploy --source-path .
    ```

### Final Thoughts

Using Dagger to orchestrate Kubernetes operator development removes the "context switching tax" of starting/stopping containers manually. It treats your local dev cluster as a first-class citizen in your build graph rather than an afterthought. However, you must be vigilant about managing dependencies and timeouts. It's not a silver bullet for architecture complexity, but it is a significant lift for daily developer velocity.