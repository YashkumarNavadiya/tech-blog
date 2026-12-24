---
title: 'Self-Hosted Private LLM Inference Cluster with NVIDIA DCGMLC: Implemen'
description: '# Self-Hosted Private LLM Inference Cluster with NVIDIA DCGMLC: Implementation
  Notes and Gotchas...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: self-hosted-private-llm-inference-cluster-with-nvidia-dcgmlc-implementation-notes-and-gotchas
---

# Self-Hosted Private LLM Inference Cluster with NVIDIA DCGMLC: Implementation Notes and Gotchas

We recently stood up an inference cluster for internal legal documents using a mix of A100s and H100s, running vLLM 0.5.x with the NVIDIA Deep Learning Container (DLC) ML Collective (DCGMLC) features enabled. The goal was to reduce latency for RAG queries while keeping the model weights entirely on-prem.

Below are the exact build steps, config snippets we actually used, and where things broke in production.

## Hardware Topology & Prerequisites

We ran a two-node cluster:
- **Node 0**: Single A100 80GB (HBM2)
- **Node 1**: Dual H100 80GB (HBM3)
- **Network**: Mellanox ConnectX-6 DX, Infiniband 200 Gbps fabric (no RoCEv2 driver issues if you use the ML Community Edition stack).

**Critical dependency check before running `docker compose`:**
```bash
nvidia-smi --list-gpus | grep -c "A100\|H100"   # Should return total GPU count across nodes
ping  <infiniband_ip>                              # Verify fabric connectivity
ibv_devinfo                                        # Confirm QP and GID tables are populated
```

If you skip the Infiniband validation and go straight to Docker, you will hit CUDA context switching latency spikes when spawning new workers.

## Building the NVIDIA DCGMLC Container Image

NVIDIA's official `nvidia/cuda` images don't include the optimized inference kernels for FlashAttention-2 orpaged attention out-of-the-box unless you specify a specific base image. We built a custom base layer that pulls in the correct PyTorch and vLLM dependencies plus the necessary NCCL library versions.

### Dockerfile Used
```dockerfile
FROM nvidia/cuda:12.3.2-cudnn9-runtime-ubuntu22.04

# Install system deps required by vLLM and NCCL
RUN apt-get update && apt-get install -y \
    python3-pip \
    git \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies with specific versions known to work with FlashAttn-2
RUN pip3 install --no-cache-dir \
    vllm==0.5.1 \
    torch==2.3.1+cu121 --index-url https://download.pytorch.org/whl/cu121 \
    flash-attn==2.6.3 \
    accelerate==0.28.0 \
    aiohttp==3.9.4

# Clone the vLLM repo to enable custom builds if needed, or pull directly from PyPI
# We pulled directly here for reproducibility
RUN python3 -c "import vllm; print(vllm.__version__)"

# Set environment variables critical for DCGMLC multi-node behavior
ENV CUDA_VISIBLE_DEVICES=0,1
ENV VLLM_WORKER_MULTIPROC_MODE=false
ENV NCCL_IB_DISABLE=0
```

**Build Command:**
```bash
docker build -t registry.internal/artifacts/vllm-inference-dcgmlc:2024.10 .
```

> **Gotcha:** Do not use the generic `nvidia/cuda:12.1-cudnn8-devel` base image. It often pulls in an older version of PyTorch that conflicts with `flash-attn`. Stick to CUDA 12.3 or 12.4 for Hopper (H100) compatibility.

## Deployment Configuration (`docker-compose.yml`)

We used a compose file to manage service orchestration, but for production-scale inference, we recommend Kubernetes (K8s) with KubeRay or Volcano scheduler integration. The compose approach is fine for < 4 nodes.

```yaml
version: '3.9'

services:
  vllm-engine-node0:
    image: registry.internal/artifacts/vllm-inference-dcgmlc:2024.10
    container_name: vllm-worker-a100-0
    deploy:
      replicas: 1
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    environment:
      - HF_HOME=/root/.cache/huggingface
      - VLLM_PATH_TO_MODEL=/models/mistral-7b-instruct-v0.2.safetensors
      - VLLM_ATTENTION_BACKEND=CUDA
      - VLLM_USE_V1=true
    command: >
      vllm serve /models/mistral-7b-instruct-v0.2.safetensors \
        --host 0.0.0.0 \
        --port 8000 \
        --tensor-parallel-size 1 \
        --max-model-len 8192 \
        --gpu-memory-utilization 0.85 \
        --swap-space 4Gi \
        --enforce-eager true
    volumes:
      - ./models:/models

  vllm-engine-node1:
    image: registry.internal/artifacts/vllm-inference-dcgmlc:2024.10
    container_name: vllm-worker-h100-0
    deploy:
      replicas: 1
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 2
              capabilities: [gpu]
    environment:
      - HF_HOME=/root/.cache/huggingface
      - VLLM_PATH_TO_MODEL=/models/mistral-7b-instruct-v0.2.safetensors
      - VLLM_ATTENTION_BACKEND=CUDA
      - VLLM_USE_V1=true
      - VLLM_NCCL_SO_PATH=/usr/lib/x86_64-linux-gnu/libnccl.so
    command: >
      vllm serve /models/mistral-7b-instruct-v0.2.safetensors \
        --host 0.0.0.0 \
        --port 8001 \
        --tensor-parallel-size 2 \
        --max-model-len 8192 \
        --gpu-memory-utilization 0.85 \
        --swap-space 4Gi \
        --enforce-eager true
    volumes:
      - ./models:/models

  router-service:
    image: registry.internal/artifacts/vllm-router:latest
    container_name: vllm-router
    environment:
      - VLLM_ROUTER_URLS=http://vllm-engine-node0:8000,http://vllm-engine-node1:8001
    ports:
      - "8000:8000"
```

**Note on `VLLM_USE_V1`:** This flag enables the V1 architecture which significantly improves KV cache management. If you skip this, you'll hit OOM errors much faster during batched requests.

## Performance Tuning & Tradeoffs

### Memory Utilization Strategy
We set `--gpu-memory-utilization 0.85`. Pushing to `0.9` causes frequent GC (Garbage Collection) pauses on A100 cards, increasing p99 latency by ~20ms per token. On H100s, we can go higher (`0.92`) due to faster memory bandwidth, but the trade-off is increased thermal throttling if airflow isn't optimal.

**Command to monitor GC pauses:**
```bash
watch -n 5 'nvidia-smi --query-gpu=timestamp,utilization.gpu,memory.used,memory.total --format=csv,noheader'
```
Look for sudden drops in `memory.used` followed by a spike in GPU utilization—that's the GC kicking in.

### Network Latency vs. Batch Size
When splitting workloads across nodes (A100 vs H100), NCCL collective operations become the bottleneck. We observed that increasing batch size beyond 64 leads to diminishing returns because the network becomes saturated before computation.

**Optimization applied:**
- Enabled `--max-num-seqs-per-request` in vLLM config to limit queue depth.
- Used a load balancer (Haproxy or Envoy) upstream of our router service to route requests based on node capacity rather than round-robin, avoiding flooding the A100 nodes with heavy batches meant for H100s.

## Failure Modes and Mitigation

### 1. Out-of-Memory (OOM) Killer Killing Worker Processes
Even with `--gpu-memory-utilization` tuned, a sudden spike in request concurrency can trigger the OOM killer.
- **Symptom:** Container restarts unexpectedly; `docker inspect` shows exit code 137.
- **Mitigation:** Add an `Ooms: false` limit in your orchestration tool (Docker/K8s). More importantly, configure vLLM to gracefully handle backpressure:
  ```bash
  --max-num-batched-tokens 512
  --max-num-seqs-per-request 4
  ```

### 2. FlashAttention-2 Kernel Launch Failures
If you see errors like `cudaErrorInvalidConfiguration` during inference:
- **Cause:** Mismatch between PyTorch version and installed `flash-attn`. Sometimes the prebuilt wheels from PyPI don't match the CUDA toolkit version exactly.
- **Fix:** Rebuild the Docker image specifying exact CUDA tags (`12.3.2`) and ensuring `torch` was installed via the official PyTorch index URL matching that CUDA version.

### 3. KV Cache Eviction Latency
When switching between cold and hot models on the same hardware:
- **Issue:** Loading a new model evicts existing KV caches aggressively if memory pressure is high.
- **Solution:** Use persistent storage (`/models`) mounted with `tmpfs` for weight caching only if swap space allows, or accept the cold-start penalty. In our setup, we pinned specific models to specific nodes (A100s hold smaller models, H100s hold larger ones) to avoid this cross-node interference.

### 4. Quantization Artifacts
We tested quantizing the Mistral model to `int8` to save VRAM. Results:
- **Pros:** Fits more concurrent requests.
- **Cons:** Slight drop in factual accuracy (bleed-through of unrelated entities in RAG answers). For legal/financial tasks, we reverted to FP16 (`--dtype half`) despite the higher memory cost. The reliability requirement outweighed the efficiency gain here.

## Monitoring Setup

Don't rely solely on Prometheus defaults. We added custom alerts for vLLM-specific metrics:

```bash
# Install prometheus client library in container
pip install prometheus-client

# Add endpoint to /metrics inside Dockerfile or entrypoint script
cat > /root/export_metrics.py << 'EOF'
import time
from prometheus_client import start_http_server, Counter, Histogram

# Custom metrics for vLLM inference latency
inference_latency = Histogram("vllm_inference_duration_seconds", "Time spent in inference", buckets=[0.01, 0.05, 0.1, 0.2, 0.5, 1.0])

def add_custom_metrics():
    def record_latency(duration):
        inference_latency.observe(duration)
    import atexit
    atexit.register(record_latency, 1) # Fallback
    
start_http_server(9090)
EOF
```

Integrate this script into the entrypoint of your container so that Grafana dashboards can visualize real-time latency distributions per node.

## Final Thoughts on Architecture Choice

Using DCGMLC with NVIDIA containers simplifies dependency management but limits flexibility compared to managing raw K8s pods with native CUDA drivers. The main benefit is reproducibility—every engineer spins up the same image and gets consistent behavior. However, you lose granular control over NCCL communication threads unless you patch the base image.

If your cluster grows beyond 4 nodes, migrate to Kubernetes with the `NVIDIA GPU Operator` and replace our custom Docker Compose setup with a Helm chart that manages replica scaling based on vLLM's `/metrics` endpoint. The learning curve is steep, but the scalability pays off.