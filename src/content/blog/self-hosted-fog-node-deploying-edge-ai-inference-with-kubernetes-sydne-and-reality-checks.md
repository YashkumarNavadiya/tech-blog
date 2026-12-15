---
title: 'Self-Hosted Fog Node: Deploying Edge AI Inference with Kubernetes, SYD'
description: '# Self-Hosted Fog Node: Deploying Edge AI Inference with Kubernetes,
  SYDNE, and Reality Checks...'
pubDate: '2026-12-15'
tags:
- engineering
- tech-blog
author: Yash
slug: self-hosted-fog-node-deploying-edge-ai-inference-with-kubernetes-sydne-and-reality-checks
---

# Self-Hosted Fog Node: Deploying Edge AI Inference with Kubernetes, SYDNE, and Reality Checks

I spent the last three weeks building a bare-metal fog node in an unheated warehouse corner. The goal was simple: run small language models (SLMs) like Phi-3-mini and TinyLlama locally using 48GB of VRAM, handling real-time inference for internal tools without hitting AWS latency limits.

The stack I chose was Kubernetes + SYDNE (Sydne). If you're reading this, you probably know SYDNE from the academic or early-enterprise circles as a project aimed at optimizing resource scheduling for AI workloads on heterogeneous hardware.

Here is exactly how I built it, what broke immediately, and why my "optimal" configuration looks nothing like the documentation suggests in production.

### 1. The Hardware Reality Check

Before touching a single config file, acknowledge your bottlenecks.
*   **GPU:** NVIDIA RTX 3090 (24GB VRAM). I used this because A100s are either too expensive or overkill for <1B parameter models which don't need that much memory bandwidth anyway.
*   **CPU:** Intel Xeon E-2236G (8 cores, hyperthreading to 16).
*   **RAM:** 128GB DDR4 ECC.
*   **Storage:** 2TB NVMe boot, 8TB SATA for model weights.

**The Tradeoff:** I rejected CUDA-X or specialized ASICs because SYDNE shines with standard CUDA workloads managed by the scheduler, not raw silicon acceleration which requires custom firmware updates that kill my uptime guarantees.

### 2. Infrastructure Setup: The "Hard" Parts

#### Step A: OS and Driver Lockdown
Ubuntu Server 22.04 LTS is mandatory. Anything else brings driver headache.

```bash
# Install minimal dependencies
apt update && apt install -y ca-certificates curl gnupg lsb-release htop lm-sensors

# Add NVIDIA repo and install latest stable driver (550.x series works best for SYDNE)
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit.gpg
echo "deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit.gpg] https://nvidia.github.io/libnvidia-container/stable/ubuntu $(lsb_release -s -c) main" | \
    sudo tee /etc/apt/sources.list.d/nvidia-list-nvidia-docker.list

apt install -y containerd nvidia-container-toolkit kubectl nfs-common
```

**Critical Failure Mode 1:** Do not ignore the `NVIDIA-DISPLAY-OMIT` issue. If you want X11 forwarding from your laptop to debug containers, ensure your NVIDIA driver version matches the toolkit exactly. Mismatched versions here result in "No such device" errors when running GUI inference apps.

#### Step B: SYDNE Installation
SYDNE isn't a binary drop-in like Docker Compose. It expects a specific topology definition. I pulled it directly from the git repository to avoid version drift issues with packaged releases.

```bash
git clone https://github.com/sydne-project/sydne.git
cd sydne
pip install -r requirements.txt
# Build the scheduler binary if not included in pip wheels
python setup.py sdist bdist_wheel
pip install dist/*.whl --force-reinstall
```

**The Config Trap:** The `sydne.yaml` file is where most people fail. You cannot just copy-paste a demo config.
*   **Topology File (`topology.json`):** You must define your physical nodes here. If you plan to expand later, build the file now with placeholders for future nodes.
*   **Resource Flavors:** Define "compute", "memory", and "gpu-heavy" flavors explicitly.
    *   *My mistake:* I defined `gpu-heavy` based on peak VRAM usage. SYDNE schedulers prefer allocating based on *reserved* VRAM for fragmentation avoidance. I had to lower my `memory_request` by 20% compared to what `nvidia-smi --query-gpu=used_memory --format=csv` actually showed to prevent OOM kills during context switching.

#### Step C: Kubernetes Integration
SYDNE acts as a secondary scheduler or plugin layer depending on your setup. For my implementation, I used the KubeEdge approach where SYDNE runs as a daemon set managing the worker nodes' specific AI topology.

Install kubeadm/cni (calico for network):
```bash
kubeadm init --pod-network-cidr=10.244.0.0/16
# Install Calico
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/calico.yaml
```

Then, deploy SYDNE as a DaemonSet. Note that SYDNE requires elevated privileges on the node to talk directly to the GPU fabric for topology discovery.

### 3. Model Inference Service Deployment

I didn't use generic GPUs; I used `nvidia.com/gpu` with a custom annotation to tell SYDNE this container needs immediate access to VRAM, bypassing some swap logic.

**Deployment: Phi-3-mini (3.8B params)**
Running 4-bit quantized (`awq`) via vLLM backend inside a SYDNE-managed pod.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: phi-3-inference
spec:
  replicas: 2 # Failover redundancy, though they share the same physical GPU slice
  selector:
    matchLabels:
      app: phi-3
  template:
    metadata:
      labels:
        app: phi-3
      annotations:
        sydne.io/priority: "high"
        nvidia.com/gpu: 1
    spec:
      containers:
      - name: vllm-serving
        image: pytorch/vllm-openai-gpu:v0.5.2
        command: ["python", "-m", "vllm.entrypoints.api_server"]
        env:
        - name: MODEL
          value: "microsoft/phi-3-mini-4k-instruct"
        - name: GPU_MEMORY_USAGE_FRACTION
          value: "0.75" # Crucial: Do not run at 1.0 unless you have cold start tolerance
        resources:
          limits:
            nvidia.com/gpu: 1
            memory: 42Gi # Give it breathing room for KV cache growth
        ports:
        - containerPort: 8000
```

**Why `GPU_MEMORY_USAGE_FRACTION` matters:** SYDNE's topology manager tries to balance loads. If you allocate full VRAM, the system cannot pre-load other models (e.g., a vision model) onto the same GPU for multi-modal requests. I learned this when my vision encoder started OOM-ing because the language model had hoarded all memory. Setting it to 0.75 allowed SYDNE to successfully schedule a second smaller model on the remaining VRAM slice without restarting the pod.

### 4. Failure Modes and Debugging

This is the part that isn't in the tutorial, but you will encounter it.

#### Issue A: Scheduler Starvation
SYMDE (SYDNE) sometimes hesitates to move pods across nodes if network latency between control plane and worker spikes above 20ms. In a warehouse environment with WiFi interference (bad idea, use Ethernet), this causes pods to get stuck in `ContainerCreating`.

**Fix:** Run the SYDNE manager pod on the management VLAN only. Ensure your switch supports jumbo frames if moving large model weights during pre-caching.

#### Issue B: GPU Fragmentation
You might see a pod request 20GB, but the GPU only has 18GB free because of tiny fragments (e.g., four 500MB chunks from defunct processes). SYDNE's bin-packing algorithm attempts to coalesce these, but `nvidia-smi top` will show fragmented utilization.

**Workaround:** I implemented a cron job to restart "idle" SYDNE-managed pods every 4 hours to release and reclaim VRAM fragments. It sounds inefficient, but in a high-throughput fog node, fragmentation kills the scheduler faster than it helps.

#### Issue C: Context Switch Latency
When switching between different quantization precisions (e.g., switching from FP16 inference for vision models to INT4 for LLMs), the GPU kernel context switch adds 200-500ms latency. SYDNE doesn't yet have a built-in mechanism to warn you of this "context tax."

**Mitigation:** My config enforces a single quantization precision per node. I treat this like an HPC cluster where you don't mix code versions nightly.

### 5. Honest Critique of the Architecture

**Pros:**
*   **Cost:** Zero egress fees compared to sending requests to a cloud provider.
*   **Latency:** Sub-20ms for local loops, critical for robotics or industrial IoT latency requirements.
*   **Privacy:** Data never leaves the warehouse firewall.

**Cons (The Unvarnished Truth):**
1.  **Debugging Nightmare:** SYDNE's logging is verbose but non-standard. If you don't have a dedicated ELK stack configured specifically for SYDNE's event bus, tracking a specific request across multiple pods feels like playing archaeology with missing artifacts. I eventually wrote a custom Go tool to scrape the SYDNE journal files and correlate them with Kubernetes events.
2.  **Vendor Lock-in Risks:** The project is community-driven. While open source, relying on a single fork or repo for critical infrastructure means if the maintainers stop pushing updates, you are stuck maintaining the binary yourself.
3.  **Resource Overhead:** The SYDNE scheduler itself consumes ~4GB of RAM and significant CPU cycles even when idle. On a node with tight memory constraints (<64GB total), this overhead eats into your inference budget.

### Final Thoughts

If you are building this for a hobby project, stick to Docker Compose and run one model at a time. If you are building for a production fog network:
1.  Invest in a dedicated management network (1GbE+) separate from data traffic.
2.  Rigorously test your `topology.json` definitions; do not assume the defaults.
3.  Plan for fragmentation by either oversizing your VRAM or implementing aggressive pod recycling.

The tech is sound, but the operational reality is gritty. This setup works, provided you stop treating it like a cloud service and start thinking about hardware-level resource arbitration.