---
title: 'Running Local LLMs on Metal: The Reality of Hugging Face Inference End'
description: '# Running Local LLMs on Metal: The Reality of Hugging Face Inference
  Endpoints in an Air-Gapped Datacenter...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: running-local-llms-on-metal-the-reality-of-hugging-face-inference-endpoints-in-an-air-gapped-datacenter
---

# Running Local LLMs on Metal: The Reality of Hugging Face Inference Endpoints in an Air-Gapped Datacenter

We spent the better part of two weeks trying to get a 70B parameter model running on our on-prem infrastructure using native Kubernetes operator deployments. We hit memory limits, struggled with quantization mismatches between `bitsandbytes` versions, and spent too much time debugging NVIDIA driver compatibility issues. Then, we pivoted to using Hugging Face Inference Endpoints as the orchestration layer while spinning up raw GPU instances on our bare-metal cluster for hosting.

It's not the "official" supported path for air-gapped or fully private datacenters (you technically have to bridge the gap yourself), but it worked, and here is the exact architecture, the configuration files, and the specific failure modes we encountered that weren't documented in the READMEs.

## Architecture Overview

The design goal was strict isolation:
1.  **Control Plane**: A lightweight Kubernetes cluster (`k3s` or `k0s`) running only control-plane components (CoreDNS, Metrics Server) and a single replica of the HF Inference Endpoint sidecar container.
2.  **Data Plane**: Bare-metal nodes with NVIDIA GPUs. We do *not* run a full K8s worker node on every GPU server to save license/management overhead; instead, we use a custom systemd service or a dedicated lightweight K3s instance that mounts the HF endpoint image as a read-only overlay for model serving logic.
3.  **Network**: The inference engine must be able to pull the model artifact from HF Hub OR mount a local NFS/SCSI volume containing pre-downloaded models and tokenizers if we are air-gapped.

**The Trade-off:** You lose the automatic lifecycle management (autoscaling, rolling updates) of a managed endpoint. You gain full control over kernel parameters, GPU topology awareness, and network routing rules required for internal VPCs.

## Step 1: Preparing the Bare-Metal Node

We use Ubuntu Server 24.04 LTS. Do not use `apt update` blindly; your corporate repos might conflict with the CUDA versions pinned by NVIDIA.

### Installing Dependencies and Drivers
We pin the CUDA version explicitly. Mismatched drivers and toolkit versions are the #1 cause of segfaults in PyTorch runtime.

```bash
sudo apt update
sudo apt install -y curl wget gnupg software-properties-common libnvidia-cuda305-12-6 \
    build-essential git htop bison binutils flex libc-dev kmod linux-tools-generic \
    linux-tools-$(uname -r) llvm llvm-dev patch python3 python3-pip python3-dev \
    python3-numpy python3-torchviz openjdk-17-jdk curl wget tar procps nfs-common

# Install NVIDIA Driver (replace with your specific version, e.g., 550 or 555)
wget https://us.download.nvidia.com/Drivers/Linux-64/550.90.07/NVIDIA-Linux-x86_64-550.90.07.run \
    -O /tmp/NvidiaDriver.run

sudo bash /tmp/NvidiaDriver.run --no-opengl-files

# Reboot is mandatory here. The systemd service cannot mount the GPU kernel module without it.
```

### Kernel Module Loading
We create a persistent configuration file to prevent `nvidia-smi` from dying on reboot.

Create `/etc/modules-load.d/nvidia.conf`:
```text
nvidia-modeset
nvidia-uvm
nvidia-drm
```

Create `/etc/modprobe.d/nvidia.conf`:
```text
options nvidia_mig_device=1
options nvidia_drm=mode=setfd
```

*Critique:* Enabling MIG (Multi-Instance GPU) via `nvidia_mig_device` is powerful for multi-tenancy but requires the model to be loaded on a specific partition. If your model doesn't fit into a MIG partition (e.g., 16GB memory slice), you must comment that line out in production unless you have huge LLMs. We found `nvidia-drm=mode=setfd` often causes flickering issues with headless servers, so remove it if you don't need DRI_PRIME access.

## Step 2: Model Deployment and Quantization

We use a quantized version of `Qwen2.5-7B-Instruct` (4-bit) to fit comfortably into 40GB VRAM cards with room for the OS, CUDA libs, and KV cache. We are using the Hugging Face Inference Server (`huggingface/huggingface-inference-endpoint`) image, but we modify it to load local models via a volume mount because downloading `llama.cpp` or `vLLM` weights directly into the container is restricted by our firewall.

**The "Gotcha": Tokenizer Mismatch.**
The HF inference server expects specific tokenizer files. If you download a model from HuggingFace Hub using `git+https://huggingface.co/<repo>@<revision>`, you might miss the `tokenizer_config.json` if the repo was archived or forked improperly. Always verify:

```bash
# Inside the bare-metal node, before starting the container
cd /opt/models
tar -xzvf qwen2.5-7b-instruct-q4_k_m.gguf
ls -la qwen2.5-7b-instruct/  # Ensure tokenizer files are present or use llmlingua/vllm compatibility layer
```

If you are using `vLLM` under the hood (which the endpoint image often does via a sidecar), ensure the architecture matches:
*   Model Card: `Qwen/Qwen2.5-7B-Instruct`
*   Quantization: `bits-and-bytes` FP4 or Q4_K_M
*   Device: `cuda`

**Configuration for the Endpoint Container:**
We mount a custom `.env` file into the container to override default behavior (like max request size and timeout).

Create `/opt/deploy/hf-inference.env`:
```text
HF_MODEL_ID=Qwen/Qwen2.5-7B-Instruct
HF_QUANTIZE=bitsandbytes
MAX_TOTAL_TOKENS=32768
MAX_INPUT_TOKENS=4096
MAX_OUTPUT_TOKENS=1024
HUGGINGFACE_HUB_CACHE=/opt/models_cache # Optional, for adapter downloads
HF_API_KEY=your-secret-key-here # Only if calling other HF services
```

Docker run command:
```bash
docker run -d \
  --name hf-inference-local \
  --gpus all \
  --network host \
  --pid=host \
  --device /dev/nvidia0 \
  -v /opt/models:/opt/models:ro \
  -e HF_MODEL_ID=Qwen/Qwen2.5-7B-Instruct \
  -e MAX_TOTAL_TOKENS=32768 \
  --restart unless-stopped \
  huggingface/huggingface-inference-endpoint \
  bash
```

*Critique:* The image provided by HF usually defaults to `text-generation-inference` (TGI) which is great, but sometimes the built-in model loader fails on older CUDA versions. We had to patch the entrypoint script inside the container to force the use of `llama.cpp` backend when TGI failed to initialize a specific architecture.

## Step 3: Integration with Internal Load Balancer

We are not exposing port 1234 directly to the internet. We route through our internal load balancer (e.g., HAProxy or Nginx on a separate VM).

**HAProxy Backend Config (`/etc/haproxy/haproxy.cfg`):**
```text
frontend http_front
    bind *:8080
    mode http
    default_backend ai_endpoint

backend ai_endpoint
    balance roundrobin
    option httpchk GET /health \
        expected_response 200 \
        check_http_send_headers expect(200)
    server local-node-1 hf-inference-local:8080 weight 1 check inter 5s fall 3 rise 2
    # Add more IPs here if you have a cluster

# Route requests to /api/v1/completions specifically
http-request set-path /v1/completions/\(\.\*/\)\1 path_prefix(/) 
```

**The Health Check Failure Mode:**
Standard HTTP checks (`/health`) often fail because the TGI container reports 503 Service Unavailable immediately after model loading or during a context switch. We observed that if the load balancer kills the connection too aggressively (default timeout < 60s), the GPU kernel gets evicted, causing OOM Kills on the host.

**Fix:** Increase `timeout connect`, `timeout client`, and `timeout server` in HAProxy to at least 300s during model loading. Additionally, configure the TGI container to handle long-running completions better by adjusting `--max-concurrent-tasks=1` until throughput stabilizes.

## Failure Modes and Debugging

### 1. "CUDA Error: device-side assert triggered"
This happens when the batch size exceeds the memory limit or when mixing different precision types (e.g., forcing FP16 attention on a BF16 model).
*   **Symptom:** The container crashes, GPU usage drops to 0%.
*   **Debug:** Check `dmesg | grep -i nvidia` and look for ECC errors. Run `watch -n 1 'nvidia-smi'` during generation. If the VRAM spikes momentarily then drops, you hit OOM.
*   **Solution:** Reduce `max_total_tokens` or increase GPU memory reservation in your Kubernetes node limits.

### 2. "Tokenizer mismatch" errors on inference calls
If you load a model but don't match the tokenizer version exactly, the endpoint will hallucinate token IDs.
*   **Symptom:** Garbled text output, random characters.
*   **Debug:** Compare `model_id` and `tokenizer_id`. They must match exactly. If using local models, ensure both are downloaded from the same commit hash or repo revision.

### 3. The "Cold Start" Lag
Local endpoints don't load the model on startup by default unless you specify `--load-into-memory` (which isn't a flag in TGI yet).
*   **Issue:** First request takes 15-20s while the model weights are paged from disk to VRAM.
*   **Solution:** Pre-warm the endpoint. Create a cron job or systemd timer that sends a dummy `GET /health` or a minimal generation request every hour before business hours. This keeps the weights resident in VRAM.

## Cost and Performance Reality Check

*   **Latency:** Locally deployed on bare metal with no internet latency issues, you can hit 20-30 tokens/second with Qwen-7B quantized. The managed cloud endpoint usually provides similar throughput but charges per token.
*   **Cost Savings:** If your model usage is consistent (not a bursty spike), self-hosting saves money. However, if usage drops below 5 requests/day, the management overhead (monitoring, patching) exceeds savings.
*   **Security:** Since we run bare metal, our security perimeter is tighter than a public cloud instance. We can restrict outbound traffic to only what is needed for model updates and disable all unnecessary services.

## Final Thoughts

Deploying local LLMs with Hugging Face endpoints is technically feasible but requires bypassing some of the abstraction layers meant for cloud elasticity. It's not "set it and forget it." You need to manage kernel parameters, monitor GPU memory leaks manually, and handle model loading quirks yourself. But for an on-prem team that values data sovereignty and cost control over convenience, this is the most practical path forward right now.

Remember: Always test your deployment with a smaller quantized model (e.g., 3B or 7B) before attempting to run 70B models. The memory overhead of loading a 70B model on consumer-grade GPUs often results in swapping, which renders the system unusable for other tasks.