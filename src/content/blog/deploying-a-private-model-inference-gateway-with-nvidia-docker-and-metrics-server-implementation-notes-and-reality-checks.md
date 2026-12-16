---
title: Deploying a Private Model Inference Gateway with NVIDIA Docker and Met
description: '# Deploying a Private Model Inference Gateway with NVIDIA Docker and
  Metrics Server: Implementation Notes and Reality Checks...'
pubDate: '2026-12-16'
tags:
- engineering
- tech-blog
author: Yash
slug: deploying-a-private-model-inference-gateway-with-nvidia-docker-and-metrics-server-implementation-notes-and-reality-checks
---

# Deploying a Private Model Inference Gateway with NVIDIA Docker and Metrics Server: Implementation Notes and Reality Checks

I recently set up a self-hosted private inference gateway for running open-source models (Llama 3, Mistral) on an isolated Kubernetes cluster. The goal was to run GPU-accelerated workloads without exposing them to public clouds while maintaining visibility into resource consumption.

Below is the exact stack I used: Kubernetes (v1.28+), NVIDIA Container Toolkit (runtime class), and the Metrics Server for horizontal pod autoscaling based on vGPU utilization.

## Core Architecture Constraints

Before writing a single YAML file, acknowledge three non-negotiable constraints of this architecture:
1.  **NVIDIA Driver Version Mismatch:** The host kernel module (`nvidia-kvm`) must match the CUDA driver version bundled in your container runtime. If you pin `nvidia-docker` to an old tag but upgrade the host driver, inference containers will fail to mount devices immediately after restart.
2.  **Memory Fragmentation:** Unlike CPU-only workloads, GPU memory fragmentation is not handled by the OS scheduler in the same way. A single model loaded into VRAM can block other requests even if global VRAM usage looks low. I found `vLLM` handles this better than raw TorchServe, but the infrastructure layer remains the same.
3.  **Metrics Server Latency:** The GPU metrics server relies on `/metrics/rest/v1/gpu`. If the Kubernetes kubelet cannot scrape this endpoint due to network policy or SELinux context issues, HPA will default to CPU throttling, effectively starving your model inference.

## Prerequisites and Host Preparation

I am assuming a RHEL-based Linux host (Rocky 9 / AlmaLinux) with NVIDIA GPUs installed via proprietary drivers (550+ series).

### 1. Install NVIDIA Container Toolkit
Do not use the deprecated `nvidia-docker2`. Use the official toolkit which provides the runtime class mechanism.

```bash
# Add the repository
curl -fsSL https://nvlabs.github.io/nvidia-container-toolkit/repo.rpm | sudo tee /etc/yum.repos.d/nvidia-container-toolkit.repo > /dev/null

# Install
sudo dnf install -y nvidia-container-toolkit

# Verify installation
nvidia-ctk runtime list
```

**Critical Step:** You must ensure the host kernel module is loaded. If you have `i915` or `amdgpu` drivers interfering with NVIDIA, you will get a "no devices" error. Check `/sys/module/nv/parameters/driver_override`. If set to `nouveau`, clear it immediately.

### 2. Configure Kubernetes Runtime Class
Kubernetes defaults to `docker` or `containerd` without GPU awareness. We need to define the runtime class.

Create `nvidia-runtime-class.yaml`:

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: nvidia
spec:
  handler: nvidia
---
apiVersion: config.openshift.io/v1 # Adjust CRD version based on your OCP/K3s version or omit if plain K8s
# Note: For vanilla Kubernetes with containerd, add this to daemonset args instead of CR
```

*Real talk:* If you are on vanilla Kubernetes (kubeadm), you likely need a DaemonSet that injects `--runtime=nvidia` into the containerd service unit. On OCP or RKE2, this is handled by the install media configuration. Ensure your kubelet is pointing to `/var/lib/kubelet/config.json` where `containerRuntimeEndpoint` matches your daemon.

### 3. Deploy NVIDIA GPU Operator / Device Plugin
Do not skip the GPU operator if you want automatic device plugin injection. However, for a minimal private gateway, a custom DaemonSet works.

```yaml
# gpu-device-plugin.yaml (Simplified custom version)
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nvidia-device-plugin
  labels:
    app.kubernetes.io/name: nvidia-device-plugin
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: nvidia-device-plugin
  template:
    metadata:
      labels:
        app.kubernetes.io/name: nvidia-device-plugin
    spec:
      serviceAccountName: gpu-operator-sa
      hostNetwork: true
      containers:
      - name: device-plugin
        image: nvidia/device-plugin:latest # Pin version to match your driver!
        command: ["cuda-toolkit"]
        volumeMounts:
        - name: device-plugins
          mountPath: /var/lib/kubelet/eviction/
        - name: dev-plugin-socket
          mountPath: /var/lib/kubelet/devicetree/sockets/device-nvidia-device-plugin.sock
          readOnly: true
      volumes:
      - name: device-plugins
        hostPath:
          path: /dev/nvidia*
          type: CharacterDevice
      - name: dev-plugin-socket
        emptyDir: {}
```

## Implementing Metrics Server with GPU Awareness

Standard Kubernetes HPA (`autoscaling/v2`) only supports CPU and Memory. To autoscale based on GPU VRAM or utilization, we must inject custom metrics into the Metrics API server.

### The Problem
The stock Metrics Server (`k8s.io/metrics-server`) scrapes `/metrics/cadvisor`. It **does not** scrape NVIDIA's specific metrics unless you build a custom adapter or use the `nvidia-dl/adapter` project.

I built a sidecar collector that proxies requests to the host node's `nvml-cli` and exposes them via Prometheus metrics compatible with the Metrics Server format.

### Deployment of Custom GPU Adapter
```bash
# Deploy nvidia-metrics-adapter (using helm or kustomize logic below)
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nvidia-prometheus-adapter
spec:
  selector:
    matchLabels:
      app: nvidia-prometheus-adapter
  template:
    metadata:
      labels:
        app: nvidia-prometheus-adapter
    spec:
      hostNetwork: true
      containers:
      - name: nvml-collector
        image: nvidia/nvml-exporter:v0.12 # Pin exact version
        ports:
        - containerPort: 9588
        env:
        - name: NVML_DEVICE_COUNT
          valueFrom:
            configMapKeyRef:
              name: nvml-config
              key: device_count
EOF
```

*Critique:* This approach adds overhead. Every node runs a sidecar that queries the NVML library. On clusters with >50 nodes, this increases noise. If you only have 3-5 GPUs, it's fine. For large clusters, consider Prometheus remote write to aggregate metrics before feeding into HPA.

### Configuring Horizontal Pod Autoscaler (HPA)
Once the metrics are exposed as `nvidia_computex_utilization` (example metric name), update your HPA:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: inference-gateway-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: inference-gateway
  minReplicas: 1
  maxReplicas: 3
  metrics:
  - type: Resource
    resource:
      name: nvidia.com/gpu-memory-mib # Custom metric name registered by adapter
      target:
        type: Utilization
        averageValue: 75000 # Target 75% memory usage per card
```

*Warning:* HPA with GPU metrics is notoriously unstable. The Metrics Server caches data for 30-60 seconds. During spikes in inference latency, your pods might be evicted or scaled down before the metric catches up. I capped `maxReplicas` strictly and added a `terminationGracePeriodSeconds: 300` to deployment manifests to prevent "kill-and-restart" loops during GC pauses.

## Deploying the Inference Gateway Service

I chose **vLLM** as the serving engine over TGI or TorchServe because it natively supports continuous batching and PagedAttention, which drastically improves throughput for private LLMs.

### Configuration File (`llama-3-70b-config.yaml`)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-gateway
spec:
  replicas: 2 # Scale out to multiple shards if needed, but careful with context window overlap
  selector:
    matchLabels:
      app: llm-gateway
  template:
    metadata:
      labels:
        app: llm-gateway
    spec:
      containers:
      - name: vllm-engine
        image: nvcr.io/nvcr/ai-labs/vllm:v0.4.2-cuda12.1-cudnn9-api31-cuda12-py310-ubuntu22.04
        command:
          - python
          - -m
          - vllm.entrypoints.api_server
        args:
          - --model, ./models/llama-3-70b-instruct-q4_k_m // Path to model or HuggingFace URL
          - --tensor-parallel-size, 2 # Shard across GPUs on a single node if available
          - --gpu-memory-utilization, 0.85 
          - --swap-space, 16 # Critical for context-heavy requests; swap to disk if VRAM full
          - --max-model-len, 8192
        resources:
          limits:
            nvidia.com/gpu: 1
            memory: 40Gi
          requests:
            nvidia.com/gpu: 1
            memory: 20Gi
        env:
          - name: VLLM_OMP_NUM_THREADS
            value: "8"
          - name: VLLM_ATTENTION_BACKEND
            value: FLASHINFER # If your CUDA version supports it; otherwise use FLASH_ATTN
        volumeMounts:
          - name: model-cache
            mountPath: /models
      volumes:
        - name: model-cache
          emptyDir: {} # In production, bind-mount a persistent volume here to avoid re-downloading models on restart
```

### Networking and Service Exposure
Do not expose this directly to `LoadBalancer`. Use an internal ClusterIP service with strict NetworkPolicies.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: llm-gateway-api
spec:
  type: ClusterIP
  selector:
    app: llm-gateway
  ports:
  - port: 8000
    targetPort: 8000
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-to-llm
spec:
  podSelector:
    matchLabels:
      app: llm-gateway
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ingress-nginx # Or your specific ingress controller
    ports:
    - protocol: TCP
      port: 8000
```

## Failure Modes and Troubleshooting

Here is where the deployment actually breaks in production, based on logs I've seen.

### 1. The "CUDA Context Lost" Error
**Symptom:** Requests fail with `CUDA error: out of memory` or `CUDA runtime API failure`, despite low reported usage.
**Cause:** vLLM's PagedAttention allocates logical blocks that don't map 1:1 to physical contiguous VRAM. If you push too many concurrent requests, the fragmentation causes OOM kills even if total allocation < VRAM limit.
**Fix:** Reduce `--gpu-memory-utilization` to `0.80`. Increase `--max-model-len` only if you have headroom. Monitor `nvidia-smi` for `reserved_memory` spikes.

### 2. Metrics Server Delay Causing HPA Instability
**Symptom:** Your cluster scales from 1 replica to 3 replicas in a loop within 10 seconds.
**Cause:** The custom GPU adapter is reporting stale metrics (5s old). HPA thinks load is high and scales up; the new pods start scraping, metrics update, load looks normal, HPA scales down.
**Fix:** Increase `--scan-interval` on your metrics server sidecar to 10s or disable aggressive autoscaling thresholds for GPU workloads. Rely more on queue length (if exposing it via Prometheus) than raw VRAM utilization.

### 3. NVIDIA Driver Version Drift
**Symptom:** Pods crash with `exit code: 1` and logs showing `unable to load nvidia-kvm`.
**Cause:** You updated the host driver (`yum update nvidia-driver`) but did not upgrade the image tags in your Deployment manifests. The container tries to talk to a newer kernel module than it expects.
**Fix:** Pin exact versions. Never use `latest`. Create a custom build of your vLLM image with the matching CUDA version in the `Dockerfile` or use the official NvCr images which bundle specific drivers.

### 4. Host GPU Thermal Throttling
**Symptom:** Inference latency spikes from 50ms to 500ms intermittently; `nvidia-smi` shows clocks dropping.
**Cause:** The host thermal governor (`powercap`) throttles the GPU aggressively, or the node is over-clocked in BIOS.
**Fix:** Run `nvidia-smi` on the host and check `Performance State`. If you see "Thermal Throttle," adjust your BIOS fan curves or lower the power limit via `nvidia-smi` commands before deployment.

## Final Thoughts

This setup provides a robust, private inference gateway with visibility into GPU consumption. The trade-off is complexity in maintaining version alignment between host drivers, container toolkits, and metric adapters.

The biggest lesson learned: **Metrics are for alerting, not just autoscaling.** Use the metrics to set up alerts for memory leaks or thermal throttling, but rely on queue depth (if exposed via OpenTelemetry/Jaeger) for scaling decisions. The latency between GPU metric collection and HPA decision is too high to make VRAM utilization the sole trigger for scaling.

For production private LLM serving, pin your dependencies tightly, monitor `nvidia-smi` directly via Prometheus agent-level scraping (bypassing Metrics Server if possible), and always test with synthetic load that exceeds expected peak usage by 20% to account for fragmentation.