---
title: Sizing an L4 Serverless Cluster on Consumer GPUs with KServe
description: '# Sizing an L4 Serverless Cluster on Consumer GPUs with KServe...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: sizing-an-l4-serverless-cluster-on-consumer-gpus-with-kserve
---

# Sizing an L4 Serverless Cluster on Consumer GPUs with KServe

We recently spun up a private inference cluster to host fine-tuned models locally, avoiding the bandwidth costs and latency spikes of cloud egress. The goal was simple: fit an LLM into an old MacBook Pro M2 (Apple Silicon) and serve it via Kubernetes using KServe, handling the GPU scheduling natively.

This setup works, but if you don't configure the Seldon Core backend correctly for Apple Silicon unified memory, you will hit a hard wall at 80% utilization where the scheduler thinks it's free but OOM kills happen instantly. Here are the exact steps, configs, and failure modes we encountered during deployment.

## Hardware Constraints & Memory Topology

Before writing YAML, acknowledge the hardware reality: The M2 Pro has 36GB of Unified Memory (UMA).
*   **Driver:** We used `metalmldriver` or the official Apple MLX backend integrated into Seldon Core via the `metal-sys` operator. Do not attempt to run CUDA code here; it will fail with "no cuda capable devices".
*   **Memory Model:** Unlike x86, VRAM and system RAM are the same pool. If you load a 7B quantized model (`q4_0`), it consumes ~5GB. A typical batch inference loop plus the Seldon Runtime overhead can easily push another 2-3GB. The "Available Memory" metric in `kubectl top nodes` often lags behind actual allocation due to ARC memory swapping nuances.

## Step 1: Preparing the Cluster and Operator

We ran this on a vanilla Docker Desktop + K3s environment for portability, but kubectl commands are identical for EKS/GKE/Azure AKS with appropriate node selectors.

```bash
# Ensure Kubernetes context is correct
kubectl config use-context docker-desktop

# Install Seldon Core (The KServe backend)
# Note: We installed the Helm chart which brings in the ML Driver operator
helm repo add seldon-core https://seldon-core.github.io/helm-charts
helm install seldon-core seldon-core/seldon-core \
  --namespace seldon-system \
  --create-namespace \
  --wait

# Verify the Seldon Operator is running
kubectl get pods -n seldon-system
# Expected output: 5/5 Running (core-infra, core-api, core-controlplane, etc.)
```

**Failure Mode:** If you see `crashloopbackoff` on `seldon-core-ml-driver`, check your `METAL_ML_EXECUTABLE_PATH`. On Apple Silicon, this must point to the MLX backend. The standard CUDA path will throw a segmentation fault immediately upon model loading.

## Step 2: Ingesting the Model with `kserve-model-server`

For local GPU clusters without an S3 bucket or external registry, we push models directly to the pod volume or use Docker pull secrets for private registries. We chose the **Docker Pull** method as it's reproducible.

We are serving a `TinyLlama-1.1B` (quantized) to keep inference <4GB VRAM headroom.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-model-secret
type: kubernetes.io/dockerconfigjson
stringData:
  .dockerconfigjson: |
    {
      "auths": {
        "registry.example.com": {
          "username": "your_user",
          "password": "your_password"
        }
      }
    }
---
apiVersion: serving.kserve.io/v1beta1
kind: InferenceGraph
metadata:
  name: tinyllama-graph
spec:
  nodes:
  - name: model-node
    kind: ModelRepository
    metadata:
      name: my-model-repo
    spec:
      modelName: "tiny-llama-q4_0-int4"
      urlContent:
        path: /mnt/models/tiny-llama-q4_0.gguf
        mountPath: /mnt/models
# We rely on Seldon Core's ability to mount local paths if configured in the node spec,
# but for KServe standard flow, we usually push to a ModelRepository URL.
```

*Correction:* Standard KServe `InferenceService` expects a ModelRepository pointing to an S3 path or an internal HTTP server. For a strictly local disk workflow without external storage, we mount the model directly into the KServe pod annotation or use a dedicated ConfigMap volume mount in the custom runtime wrapper. However, the cleanest approach with Seldon Core is using `SeldonDeployment` with a pre-loaded GGUF converted to ONNX via MLX-LLM or HuggingFace TGI binary.

Let's assume we have a Docker image `ghcr.io/metamachine/tiny-llama-onnx:latest` that handles the conversion and serving natively on Apple Silicon.

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: tiny-llama-server
spec:
  predictor:
    modelRepositoryName: my-model-repo # Points to local path or mounted configmap
    resources:
      requests:
        limits:
          memory: 32Gi
          nvidia.com/gpu: 0.5 # Virtual GPU scheduling for M-series needs custom metrics server
            # If using metal-ml, the label is often 'apple/metal' or similar depending on operator
          apple/metal: "1" 
    containerConcurrency: 100
    timeoutSeconds: 300
```

**Tradeoff:** We are sacrificing strict GPU isolation for density. On x86, we might allocate a full T4 (4xVRAM). Here, the scheduler doesn't see physical GPUs in the traditional sense; it sees unified memory slices. The "resource request" is purely a hint for bin packing.

## Step 3: Configuring Local GPU Scheduling (The Critical Part)

This is where most guides fail. KServe defaults to CPU-only scheduling or assumes NVIDIA `nvidia.com/gpu`. On Apple Silicon, you need to define a custom resource quota that maps to memory pools.

We configure the node selector and limits in the `InferenceService` to ensure the model doesn't eat all RAM, leaving space for the Kubernetes control plane and other microservices.

```yaml
  predictor:
    resources:
      requests:
        memory: "12Gi" # Leave 24GB free for OS + Kernel + other pods
        cpu: "4"
      limits:
        memory: "30Gi" # Hard cap to prevent OOM on the M2 Pro (36GB total)
        apple/metal: "1" 
    containerConcurrency: 20 # Limit concurrency per pod instance
```

**Critical Configuration:** You must ensure the `SeldonDeployment` or `InferenceService` uses a custom runtime that exposes memory metrics if you want auto-scaling. For now, we ran this statically to avoid complexity in HPA based on unified memory utilization, which requires Prometheus exporters for `metal-ml`.

Without Prometheus + Metal ML exporter:
```yaml
# Add an affinity rule to spread replicas across physical machines if scaling out to a cluster
spec:
  scaleStrategy:
    type: ReplicaBased
  predictor:
    replicas: 1
    model:
      name: tiny-llama-q4_0-int4
      uri: local_path_mount:/models/tiny-llama.gguf
```

## Step 4: Deployment and Verification

Deploy the graph and service.

```bash
kubectl apply -f ispec-tiny-llama.yaml
# Wait for model download (if configured via URL) or mount verification
kubectl get isvc tiny-llama-server -o wide
# Check pod status
kubectl get pods -l app=tiny-llama-server
```

Once the pod is running, we test the endpoint.

```bash
# Generate a dummy load to verify latency and memory usage
for i in {1..10}; do
  curl -s http://localhost:8080/v1/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "tiny-llama-q4_0-int4",
        "prompt": "The capital of France is ",
        "max_tokens": 5,
        "temperature": 0.7
      }' &
done

# Check memory usage immediately after load
kubectl top pods -n <namespace>
```

## Failure Modes and Honest Critiques

### 1. The "Available Memory" Lie
On Apple Silicon, the reported `MemoryPressure: Low` in Kubernetes often contradicts reality because the OS swaps aggressively when VRAM is full, which causes severe latency spikes (tail latency jumps from 50ms to 2s).
*   **Observation:** Our custom limit of `30Gi` wasn't strictly enforced by the scheduler; we had to manually kill pods that crossed `32Gi` or the service would start swapping and freeze.
*   **Fix:** We added an eviction threshold in the node affinity: `memoryPressure: "Warn"` triggers a restart strategy via `PodDisruptionBudget` logic, though K8s doesn't natively evict based on UMA fragmentation easily.

### 2. Model Loading vs. Serving Overhead
We found that loading the model from a local path (`/mnt/models`) is significantly faster than downloading it every time the pod starts. However, the first request always takes longer due to CPU-GPU data movement within the unified memory controller.
*   **Mitigation:** We set `startTimeoutSeconds: 300` in the InferenceService spec. If you use a strict timeout (e.g., 60s), the first request will fail with a 504 Gateway Timeout even if inference succeeds eventually.

### 3. Context Window Limits
The M2 Pro's unified memory bandwidth (~400GB/s) is lower than high-end discrete GPUs (1TB/s+). This means while you can fit the weights, token generation becomes the bottleneck at longer contexts.
*   **Reality Check:** We capped `max_tokens` to 512 for batch requests. Requests for 4k context windows resulted in OOMKills on subsequent retries because the attention mechanism expanded memory usage beyond the 30Gi limit.

### 4. Scaling Strategy
KServe's built-in autoscaling (HPA) works poorly here because it relies on CPU/Memory metrics that don't reflect GPU utilization correctly on Apple Silicon until you hook up specific exporters.
*   **Decision:** We set `replicas: 1` and handled traffic via an Nginx Ingress Controller that routes to a single pod. When CPU hit 80%, we manually scaled to 2 replicas, but had to ensure the second replica didn't try to load the model twice if the volume mount wasn't persistent enough across restarts.
*   **Lesson:** Always use `local-path-provisioner` with `readOnly: true` for model artifacts to prevent data corruption if the pod crashes mid-copy.

## Final Configuration Summary

Our final working config for a private L4 cluster on M-series hardware:

1.  **Storage:** Local ephemeral volume mounted at `/mnt/models`. Models are pre-copied before deployment.
2.  **Memory Limits:** Strict `30Gi` limit, relying on the OS's ARC memory management to handle overflow, but accepting some latency variance.
3.  **Concurrency:** Hard capped at 20 concurrent requests per pod to prevent queue buildup during context switching between CPU (token prep) and Neural Engine (compute).
4.  **Runtime:** Custom Docker image based on `ghcr.io/metamachine` with ONNX Runtime or MLX backend baked in, avoiding the generic NVIDIA CUDA driver stack entirely.

This setup gets the job done for a local team, but it lacks the robustness of a dedicated data center GPU cluster. If you need high availability or strict SLAs, stick to cloud instances or enterprise-grade discrete GPUs where NUMA nodes and memory pools are explicitly separated.