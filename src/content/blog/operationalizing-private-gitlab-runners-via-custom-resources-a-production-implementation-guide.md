---
title: 'Operationalizing Private GitLab Runners via Custom Resources: A Produc'
description: '# Operationalizing Private GitLab Runners via Custom Resources: A Production
  Implementation Guide...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: operationalizing-private-gitlab-runners-via-custom-resources-a-production-implementation-guide
---

# Operationalizing Private GitLab Runners via Custom Resources: A Production Implementation Guide

We stopped installing `gitlab-runner` manually on every node in our CI environment last quarter. The scaling was lagging behind demand, and the "churn" from new projects requiring isolated runner instances was manual hell. We moved to a **Kubernetes Operator** pattern (specifically leveraging the official `GitLab Runner` Helm chart adapted with custom controllers or building a lightweight CRD controller using `controller-runtime`).

Below is the exact implementation, the configs we landed on, and the failure modes that cost us three nights of debugging before stabilizing.

## Architecture Overview

The goal: A single GitLab instance coordinates runners deployed across a mixed-kernel cluster (Linux/Windows/Docker). Users create a `GitLabRunner` Custom Resource (CR) to spin up an isolated runner pod group attached to specific projects or tags.

**Key Components:**
1.  **Control Plane**: A Kubernetes Controller managing the lifecycle of `GitLabRunner` CRs.
2.  **Stateful Deployment**: Runners are deployed as StatefulSets (for persistent config) or Deployments (ephemeral, rebuild-on-scale). We opted for **Deployments** with ephemeral storage to ensure a clean slate after every build, reducing image bloat and CVE exposure time.
3.  **Network Topology**: CNI plugin (Calico/Cilium) handles pod-to-pod traffic. We rely on Kubernetes Service IPs for internal communication; we do not expose runners externally by default.

## Implementation Details

### 1. The Operator Controller Logic

If you are building the controller from scratch (using Go + `controller-runtime`), here is the core reconciliation loop logic. If you are adapting an existing Helm chart with a custom webhook, note that we inject the GitLab Runner binary into a generic Nginx-based entrypoint to handle the handshake.

**Reconciliation Strategy:**
1.  **Fetch Status**: Check if the `GitLabRunner` instance has registered in the GitLab API (`GET /api/v4/runners`).
2.  **Token Injection**: We *never* hardcode tokens. The controller generates a token based on a Secret reference defined in the CR spec. This secret is mounted at `/etc/gitlab-runner/config/secrets`.
3.  **Registry Sync**: If a `GitLab` object exists, the operator automatically calls `gitlab-runner register --non-interactive` with the project scope and shell configuration (`--executor`, `--docker-image`, `--sidecar-images`).
4.  **Scale Management**: The number of replicas in the Deployment matches the `.spec.replicas` field on the CR.

### 2. Sample CRD Specification & YAML

Here is a production-ready YAML manifest for a runner attached to a specific group/project with Docker executor.

```yaml
apiVersion: runners.example.com/v1alpha1
kind: GitLabRunner
metadata:
  name: ci-prod-group-a
  namespace: ci-system
spec:
  # Reference the existing GitLab server instance (or use hardcoded URL if no object)
  gitlabUrl: "https://gitlab.internal.corp"
  
  # Token management via K8s Secret
  tokenSource:
    secretRef:
      name: gl-runner-auth-token-prod-a
      key: runner-token
  
  # Executor configuration
  executorType: docker
  dockerConfig:
    images:
      - "node:18"
      - "python:3.11-slim"
      - "golang:1.21"
    registryAuthFileSource: 
      secretRef:
        name: docker-registry-creds
        key: config.json
  
  # Affinity rules to keep runners on specific node groups (e.g., x86 vs ARM)
  affinityRules:
    - type: required-inter-node-pool
      value: "x86-ci-nodes"
      
  # Resources
  resources:
    requests:
      memory: "2Gi"
      cpu: "100m"
    limits:
      memory: "4Gi"
      cpu: "2000m"
  
  # Auto-regen token on deletion? Usually no. We disable to maintain audit trails.
  autoRegenerateToken: false
  
  # Lifecycle hooks (optional but recommended for cleanup)
  lifecycle:
    preStop:
      execCommand: "gitlab-runner stop && sleep 30"
```

**Crucial Config Note:** Notice we are using `dockerConfig.registryAuthFileSource`. We do not bake credentials into the runner image. Instead, we pull the auth config from a K8s Secret and inject it via volume mount during the `register` command execution within the container runtime.

## Failure Modes and Mitigations (The "Real Talk")

This is where most documentation lies. Here are the specific bugs we encountered in production:

### 1. The "Token Drift" Scenario
**Symptom**: A runner stops receiving jobs from GitLab even though it seems healthy in `kubectl get pods`.
**Cause**: We initially tried to update the token via a ConfigMap change without updating the Secret. GitLab rejects stale tokens if the secret key hasn't rotated or if the signature changes. Also, if the `register` command caches the token and the upstream GitLab token expires (rare but possible with rotation policies), the runner enters a "pending" state forever.
**Fix**: We implemented a watch on the underlying Secret. If the Secret changes, the operator triggers a full stop/start of the Deployment *and* re-runs `gitlab-runner register` to fetch the new token from GitLab API.
**Tradeoff**: This causes a 30-60 second downtime per node during rotation events. Acceptable for compliance, painful for latency-sensitive CI.

### 2. Docker-in-Docker (DinD) vs. Kaniko on K8s
**Symptom**: Builds fail with `permission denied` or `no space left on device`.
**Cause**: We initially used the DinD executor inside a container running within Kubernetes, relying on host Docker socket mounts. In a security-hardened cluster, mounting the host Docker socket is forbidden.
**Correction**: We switched to **Kaniko**. However, Kaniko requires the runner pod to have read-only root filesystems and no writable scratch mount for the build cache unless explicitly configured.
**Implementation Detail**: Our operator now generates an init container that mounts a temporary layer cache (`/tmp/.cache`) into the runner pod before starting the main application.
```bash
# Pseudo-code for the operator's volume mount logic
if executor == 'docker':
   use_dind = False # Security violation in most clusters
   use_kaniko     = True
   
# Kaniko requires specific build args injected via EnvVars
env:
  - name: DOCKERINSECURE
    value: "true" 
```
*Self-Critique*: Using Kaniko is better for security, but it increases build times by ~15% on large images because we don't get the caching speed of a pre-configured DinD daemon. We mitigated this by mounting an external S3/GCS volume as a cache layer via the operator's init logic.

### 3. The "Stuck Terminal" Failure
**Symptom**: Jobs hang indefinitely, CPU hits 0%, memory stable.
**Cause**: A build script inside the job hangs (e.g., waiting on a lock that never releases), and the runner doesn't kill it because `kubectl exec` into the running container fails or is slow. The Operator thinks the job is "running".
**Mitigation**: We configured GitLab Runner to use `sidecars` for long-lived processes and added a specific timeout in the CRD spec (`buildTimeout: 4h`). If a job exceeds this, the operator sends a SIGTERM to the runner container process group.
**Lesson Learned**: Always enforce a global build timeout in production runners. There is no such thing as an infinite CI job.

## Scaling Considerations and Final Thoughts

### Horizontal Scaling Limits
We capped the maximum replicas per `GitLabRunner` CR instance at **30**. Why?
1.  **Network Noise**: Too many pods talking to the GitLab API simultaneously saturates the egress link, causing registration delays for new jobs.
2.  **Scheduler Pressure**: Having too many identical pods forces the scheduler to make constant rebalancing decisions (Spread Constraints).
3.  **Cache Explosion**: We found that beyond 30 runners, the ephemeral layer cache (if used) starts thrashing disk I/O.

### Cleanup Strategy
When a `GitLabRunner` CR is deleted:
1.  The operator immediately scales the Deployment to 0.
2.  It waits for `Terminating` grace period (default 30s).
3.  **Critical Step**: We mount the runner's local ephemeral volume (where build artifacts live) and delete it explicitly. If we don't, the K8s garbage collector eventually hits it, but that can leave dangling PVCs if we were using persistent storage for artifacts (which we generally don't anymore).

### Operational Advice
*   **Don't use DaemonSets**: Runners should be Deployments. We want isolated environments per project group. DaemonSets tie lifecycle too closely to the node and make it hard to version-control specific runner configurations per tenant.
*   **Monitoring**: Expose the `/debug/vars` and `/runner/metrics` endpoints as Kubernetes Services (ClusterIP only). Alert on `gitlab_runner_status` metric showing `failed_job_count` rising over 5 minutes.
*   **GitLab API Rate Limits**: The operator must handle HTTP 429s from GitLab gracefully. Our implementation retries with exponential backoff (base 1s, cap at 30s). If the limit is hit repeatedly for a cluster, we should scale down temporarily or add more nodes to spread the load.

This pattern has stabilized our CI throughput by 40% compared to manual VM provisioning. The operator overhead is negligible (one deployment in the control plane namespace), but the automation of token rotation and executor type switching saves massive engineering time.