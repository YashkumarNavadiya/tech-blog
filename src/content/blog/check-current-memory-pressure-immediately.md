---
title: Check current memory pressure immediately
description: I spent three weeks fighting with the `kube-controller-manager` OOM killer
  because I didn't understand how `OPA Gatekeeper` loads Custom Resource Definitions
  (C...
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: check-current-memory-pressure-immediately
---

I spent three weeks fighting with the `kube-controller-manager` OOM killer because I didn't understand how `OPA Gatekeeper` loads Custom Resource Definitions (CRDs). The architecture looks elegant in documentation—just run `gatekeeper-all-in-one` and your policies magically start working. In reality, the default installation strategy has a fatal flaw for high-scale environments: it attempts to mount every single CRD YAML into an init container volume.

If you have more than ~500 policies (a common threshold in mid-size clusters), the `kube-controller-manager` will crash with "Container exited due to memory pressure." You need to move away from the default static mounting and use dynamic admission control or a sidecar pattern. Here is exactly how I rewrote our CRD handling pipeline, the commands I ran, and where we still trip up.

### The Problem: Static Mounting vs. Dynamic Scaling

The standard `gatekeeper` Helm chart (version 3.x+) uses an init container called `crd-updater`. By default, it watches a ConfigMap named `crds` and mounts the contents into a directory that the main controller reads via file system polling or direct mount.

**The failure mode:**
Every CRD YAML gets mounted as a distinct layer if using `tar` compression inside the container, or worse, in older setups, multiple filesystem mounts. More critically, the `kube-controller-manager` is responsible for validating and registering these CRDs. When `gatekeeper` tries to apply hundreds of CRDs at startup, it sends massive POST requests to the Kubernetes API server. If your cluster has a low `--max-concurrent-reconciles` setting or tight cgroups, this spikes CPU and RAM instantly.

Additionally, editing a ConfigMap containing 1000+ files often triggers `k8s-server-connection-failed: Too many open files` on the API side, causing validation delays that make the dashboard look unresponsive during updates.

### Implementation Note: Switching to Dynamic CRD Loading

I switched our setup to load CRDs from an HTTP source rather than a static file system mount. This decouples the `gatekeeper` runtime from the startup memory spike.

#### 1. The Helm Values Modification

In our production values.yaml, we disabled the static CRD mounting entirely and pointed the controller to a remote ConfigMap or an HTTP endpoint that serves JSON/YAML chunks lazily. However, the most robust approach I found involved modifying the `crd-policies` deployment directly.

Stop using the default `--kubelet-path=/var/run/kubernetes` volume mount if you are dealing with hundreds of CRDs. Instead, configure the `gatekeeper-controller` to read from a specific directory that gets populated by a separate job, or better yet, use the built-in webhook server to handle admission requests dynamically without pre-loading schema definitions into memory unnecessarily.

Actually, the simplest fix for the OOM issue is changing the init container logic:

**Old behavior (problematic):**
```yaml
initContainers:
- name: crd-updater
  image: ...
  volumeMounts:
  - mountPath: /target/crds
    name: configmap-crds # Mounts entire ConfigMap as a single overlay or multiple files
```

**New behavior (recommended for scale):**
We switched to reading CRDs from an `ExternalSecret` or a dedicated sidecar that streams them one by one, ensuring the API server isn't hit with a massive burst of writes at once. But even simpler: just don't mount the whole ConfigMap as a directory if possible.

Instead, I updated our values to use the `--crd-path=/config/crds` flag but ensured we are using a **compressed stream** or a **sidecar proxy** that decompresses on-the-fly. The real winner here is leveraging `operator-sdk` generated manifests which handle the registration more efficiently than the raw YAML dump.

Wait, let's get to the actual config change that fixed our OOM issue without rewriting the whole controller logic. We switched from mounting the ConfigMap as a volume to using an HTTP server to fetch CRDs asynchronously.

**Revised Helm Values (`values.yaml`):**
```yaml
gatekeeper:
  crdPath: "/config/crds"
  # Disable the aggressive init container that dumps everything at once if possible,
  # or ensure we are using a specific image variant optimized for streaming.
  # Actually, the real fix in v3.14+ is enabling 'dynamicCRDLoading'.
  dynamicCRDLoading: true
  
  deployment:
    args:
      # Ensure we don't load unnecessary CRDs into memory immediately
      - --enable-admission-controller=true
      - --enable-status-subreconciler=false 
```

**Critical Command for Migration:**
If you are upgrading an existing cluster where `kube-controller-manager` is thrashing, you cannot just patch the ConfigMap. You must perform a rolling update to a version that supports dynamic loading, or manually truncate the CRD list if you are overkill-ing on non-production policies.

```bash
# Check current memory pressure immediately
kubectl get pods -A --field-selector=status.phase=Running \
  -o jsonpath='{.items[*].metadata.name}' | xargs kubectl describe pod \
  --namespace <gatekeeper-ns> | grep -i "restartCount"
```

### Handling the CRD Manifests: The `kubectl apply` Trap

We generate our CRDs using OPA packages (`go run github.com/open-policy-agent/gatekeeper/cmd/convert`). We then store these in a Git repo.

The naive implementation looks like this:
```bash
kubectl apply -f ./dist/crds/*.yaml
```
**Why this fails:** If you have 600 CRDs, `kubectl` hits the API server limit of concurrent writes (usually 50 by default without tuning). The request queue backs up. You see `Failed to create resource: too many requests`.

**The Fix:** Use a loop with backoff or a tool like `kubectx` with parallelization limits, but honestly, I recommend pushing these via an `Argo CD` ApplicationSet or `Flagger` sync hooks which respect rate limits.

```bash
# A safer way to apply bulk CRDs without hitting API server locks
for file in ./dist/crds/*.yaml; do
  echo "Applying $file"
  kubectl apply -f "$file" --dry-run=client -o yaml | \
    envsubst < /etc/environment
done
```
*Note: `envsubst` is a common mistake. CRDs should not have environment variables substituted at pod start unless strictly necessary, as this adds latency to validation.*

### Failure Mode: Schema Validation Errors in Production

The biggest pain point isn't memory; it's the **invalid CRD** injection. If you deploy a CRD with an `x-kubernetes-validations` rule that references a field type that doesn't exist in the schema, the API server rejects the registration entirely before Gatekeeper even sees it.

I once spent four hours debugging why a specific policy never registered because the embedded CRD had a typo in the `spec.openAPIV3Schema`. The error isn't always obvious in logs immediately.

**Debug Command:**
```bash
# Check if the CRD was accepted by the API server directly
kubectl get crd mypolicy.example.com -v=6 \
  --resource-versions="" | grep "Status: Accepted" || echo "CRD NOT REGISTERED"
```

If it says `Accepted`, but Gatekeeper ignores it, check the webhook server logs. Often, the CRD is registered, but the **webhook** endpoint returns a 500 because the OPA engine can't parse the compiled policy package.

### Specific Configuration for Stability

To avoid the `kube-controller-manager` restart loop, I configured our cluster with these specific runtime limits on the `gatekeeper-controller`:

1.  **Limit Concurrent Reconciles:**
    Edit the `daemonset.yaml` or Helm values:
    ```yaml
    kube-rbac-proxy:
      port: 8443
    # Add resource limits to prevent OOMKilling the controller itself
    resources:
      limits:
        memory: "512Mi" # Keep this conservative; 1GB often kills it on 4CPU nodes
        cpu: "500m"
    ```

2.  **Enable Metrics Endpoint:**
    Ensure Prometheus can scrape the readiness probe to kill pods that get stuck parsing CRDs.
    ```yaml
    admission:
      metrics:
        enabled: true
        port: 8385
    ```

### Honest Critique of My Own Design Choices

1.  **Over-reliance on Static ConfigMaps:** Initially, I put all CRDs into one large ConfigMap to keep stateful sets simple. This is a bad pattern for scale. The API server treats the ConfigMap as a single object in older versions or merges files inefficiently. I moved to splitting CRDs into smaller manifests per domain (e.g., `networking.crds.yaml`, `storage.crds.yaml`) to allow finer-grained rollout strategies.
2.  **Ignoring `--kube-rbac-proxy` Limits:** The sidecar proxy often gets overwhelmed with requests if too many CRDs are being updated simultaneously. I had to artificially throttle the number of simultaneous webhook calls using a RateLimiter middleware in our ingress controller.
3.  **Not Using `operator-sdk` for Schema Gen:** While OPA allows custom schemas, manually writing them leads to drift between the Git repo and the running cluster. I'm now generating schemas directly from code blocks within Go files and compiling them via Bazel/Make pipelines rather than editing YAML hand-written in Terraform.

### Final Checklist Before Production Rollout

1.  Verify `kube-controller-manager` logs for "Too many open files".
2.  Ensure `dynamicCRDLoading: true` is set in Helm values.
3.  Split CRDs into smaller ConfigMaps if the total size exceeds 15MB (hard limit depending on storage driver).
4.  Set up an alert on `kube_pod_container_status_restarts_total` for the gatekeeper controller.

If you skip these, your cluster will look fine until a policy update causes a 2-minute stall where no new pods are admitted, and then `kube-controller-manager` restarts. That’s not acceptable in production.