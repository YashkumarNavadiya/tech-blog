---
title: 'Running Heterogeneous GPU Clusters on Prem: The Reality Beyond the Pit'
description: '# Running Heterogeneous GPU Clusters on Prem: The Reality Beyond the
  Pitch Deck...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: running-heterogeneous-gpu-clusters-on-prem-the-reality-beyond-the-pitch-deck
---

# Running Heterogeneous GPU Clusters on Prem: The Reality Beyond the Pitch Deck

We've moved past the era of buying monolithic racks with identical NVIDIA A100s for everything. The economics are wrong, and supply chains won't bend to your schedule. We now live in a world where we mix Ampere (A10/A30), Ada Lovelace (L40S), older Pascal cards (for inference-only workloads), and sometimes even CPU offloaders for small models.

This post documents our current cluster topology at the lab, the specific configurations used to make it work, the bugs that bite you every Tuesday morning, and why I'm terrified of `CUDA_VISIBLE_DEVICES` magic numbers in production YAML files.

## The Hardware Topology: A Messy but Functional Mesh

Our node layout is intentionally non-uniform to balance cost and capability.
*   **Compute Nodes (Training):** 3x nodes with dual NVIDIA A100-40GB PCIe Gen4 (8 cards per node). These handle the heavy lifting for LLM fine-tuning.
*   **Inference Nodes:** 2x nodes with NVIDIA L40S Ada (4 cards). High memory bandwidth, lower VRAM compared to H100s, but cheap enough to run multiple concurrent vLLM instances.
*   **Legacy/Edge Nodes:** 1x node with dual A6000 (Pascal/Volta hybrid era) used for serving small models or as a fallback when the A100s are under heavy memory pressure.

The networking fabric is Mellanox ConnectX-6 DX running RDMA over Converged Ethernet (RoCEv2). Why? Because InfiniBand isn't always an option on-prem due to firmware licensing headaches, and RoCE v2 on a 40GbE backbone provides ~95% of the bandwidth for NCCL traffic.

### Network Configuration Reality Check

You cannot simply run `dpdk` out of the box. You need specific kernel parameters and IRQ affinity settings.

**Step 1: Load Kernel Modules with RoCEv2 Support**
Ensure the `mthca` and `mlx5_core` modules are loaded. On RHEL 9 / AlmaLinux 9:
```bash
modprobe mlx5_core
modprobe mthca
# Check firmware version - older firmware kills RDMA on L40S sometimes
ethtool -i enp1s0f0 | grep firmware_version 
```

**Step 2: Configure IRQ Affinity (Critical for Scale)**
On a multi-GPU node with PCIe Gen4, interrupt coalescing can cause single GPU nodes to become bottlenecks. You must pin IRQs to specific CPUs close to the PCIe root complex.

Edit `/etc/modprobe.d/mlx5.conf`:
```bash
options mlx5_core ignore_log_files=1
# Pin interrupts for the first port (usually the InfiniBand/RoCE interface)
options mlx5_core device_pfn_limit=4096
```

Then, after reboot, pin IRQs manually before starting training:
```bash
# Identify CPU cores near the PCIe bus (check lspci -nn | grep NVIDIA then /sys/class/pci_bus)
for i in $(seq 0 7); do
    echo $i > /proc/irq/$IRQ/mlx5_port_0_irq_affinity_number
done
```
*Critique:* This step is often skipped, leading to "one GPU doing all the work" symptoms where other GPUs sit idle while waiting for collective barriers. If you ignore this, your scaling efficiency drops from 90% to roughly 60% on 8-GPU nodes.

## The Software Stack: Avoiding the CUDA Version Trap

The biggest friction point in heterogeneous clusters is the CUDA toolkit version mismatch. You cannot run a single `pytorch` binary across A100 (CUDA 12.x) and A6000 (native CUDA 11/12) if you rely on system libraries, though PyTorch handles most of this via wheels now.

**Our Policy:** We do not use Docker images pulled from `pytorch/pytorch` directly; we build our own nightly builds with pinned dependencies because the official wheel often breaks with mixed architectures in NCCL contexts.

### Environment Setup: Conda vs. Virtual Env
We settled on Mamba (conda-forge) for reproducibility. Standard `venv` has too many dependency hell issues with `einops`, `accelerate`, and specific CUDA kernels.

```bash
# Create a reproducible environment targeting PyTorch 2.3+ with CUDA 12.1
mamba create -n dl-cluster python=3.10 pytorch-cuda="12.1" torch torchvision torchaudio accelerate ninja filelock packaging -c pytorch-nightly
conda activate dl-cluster

# Install bitsandbytes for 8-bit quantization on the L40s and A6000s simultaneously
pip install bitsandbytes==0.43.1 --no-build-isolation
```
*Note:* `bitsandbytes` often requires compiling from source on non-Nvidia cards (it's optimized for AMD/Nvidia). On our A6000 nodes, we had to disable the 8-bit quantization backend in favor of FP16 or use `bitsandbytes-nemo`. This is a hard trade-off: quantization vs. architecture support.

### Handling Mixed Precision with Flash Attention 2
Flash Attention 2 is mandatory for training long-context LLMs (Llama-3-70B, Mistral-8x7B) to stay within VRAM limits. However, installing `flash-attn` from source on heterogeneous hardware reveals compiler issues.

**The Build Command:**
```bash
pip install ninja && \
git clone --depth 1 --recursive https://github.com/Dao-AILab/flash-attention.git && \
cd flash-attention && \
python setup.py install  # Or use meson for CMake-based builds on newer Ubuntu
```
If you get compilation errors regarding `cuBLAS` or `cuDNN`, it's usually a mismatch between the installed CUDA driver and the runtime version. Check:
```bash
nvidia-smi --query-gpu=driver_version,cuda_version --format=csv
nvcc --version
```
*Failure Mode:* If your host OS has an old `libcuda.so` but you're using a newer PyTorch wheel, you will get immediate segfaults on the first forward pass. Always match the driver version to the container or system install strictly.

## Distributed Training: Making NCCL Work Across Heterogeneity

The core challenge is configuring DeepSpeed or FSDP to handle nodes with different GPU counts and model capacities without OOMing smaller GPUs or starving larger ones.

We use **DeepSpeed ZeRO-3** with `stage=3` for memory efficiency, but we must disable gradient overlap across the heterogeneous boundary if the small cards (A6000) cannot keep up.

### DeepSpeed Config Snippet
This config handles the mix of 40GB A100s and 24GB L40S/Less powerful GPUs:

```yaml
zero_optimization:
  stage: 3
  contiguous_gradients: true
  overlap_comm: true
  reduce_bucket_size: 500000000
  communication_buffer: false
  max_old_views: 2
  
  offload_param:
    device: cpu
    pin_memory: true
    pin_memory_prefix: true
    
    # Critical for heterogeneous nodes: ensure the CPU side doesn't bottleneck the faster GPUs
    # We set this aggressively because our legacy nodes have slower PCIe lanes
    buffer_size: 28

gradient_clipping: 1.0
activation_checkpointing:
  partition_activations: true
  contour_act_checkpoints: false
  cpu_offload: false
  
fp16:
  enabled: true
  bf16: false # Keep BF16 off for A6000/Pascal cards unless explicitly supported in firmware
  
train_batch_size_per_gpu: 1
```

**The Trade-off:** We disable `bf16` (Bfloat16) globally. While A100 and L40S support it natively, the Pascal-based A6000 does not (or has very limited FP16/BF16 performance depending on driver). Forcing BF16 across the cluster causes the legacy nodes to become I/O bound or crash. We stay with FP16, accepting the slight slowdown but ensuring stability.

### Custom Launch Script for Device Affinity
We don't use `torchrun` blindly. We write a wrapper script that maps GPUs to logical ranks based on their performance tier.

```bash
#!/bin/bash
# launch_cluster.sh

NUM_GPUS_PER_NODE=4 # Assuming we only use top 4 cards per node for now to avoid OOM on L40s
NODE_RANKS=(0 1)
GPU_ID_MAP=("0,1,2,3" "4,5,6,7")

# This maps global rank to specific GPUs avoiding the weak ones if necessary
# Actually, better strategy: Let PyTorch auto-select but set environment vars for NCCL groups.

export NCCL_IB_DISABLE=0
export NCCL_SOCKET_IFNAME=eth0 # Use RoCE interface
export TORCH_DISTRIBUTED_DEBUG=DETAIL
export PYTORCH_CUDA_ALLOC_CONF=max_split_size_mb:128

# Launch with specific device indices if mixing models of different sizes
torchrun \
    --nnodes=${NODE_COUNT} \
    --nproc_per_node=${NUM_GPUS_PER_NODE} \
    --master_addr=$MASTER_HOST \
    --master_port=29500 \
    --role_rank 0 \
    ./train_script.py \
    --device_map="auto" # Let DeepSpeed handle placement
```

*Critique:* Auto-placement is risky. Sometimes DeepSpeed tries to shunt a large model partition to a slow A6000 just because it has enough VRAM, only to hang the job waiting for communication with the A100s.
**Mitigation:** We manually constrain `CUDA_VISIBLE_DEVICES` via `--local-rank` environment variables to force specific ranks onto specific GPU IDs if we know which cards are "fast" and which are "slow."

## Failure Modes You Haven't Heard About

### 1. The NCCL Timeout on Mixed Bandwidth
When training across a mix of RoCEv2 (40GbE) and older InfiniBand links, NCCL timeouts happen silently. One node might send a collective op at 35Gbps while another sends at 200Gbps. The slower one times out the fast one.

**Symptom:** Job hangs indefinitely, not crashing with a clear error, just `ProcessGroupWaitAll` hanging.
**Solution:** Increase `NCCL_TIMEOUT_MS` and implement exponential backoff in your monitoring script. We set `NCCL_NET_GDR_LEVEL=2` but ensure RDMA health checks (`rdma_cm_query`) are running every 5 minutes on all nodes.

### 2. CPU Bottleneck on Heterogeneous Nodes
On our L40S nodes, the PCIe bus saturates because the host CPUs (often AMD EPYC or Intel Xeon Scalable) can't feed data fast enough to the GPUs when multiple processes are reading from the same NVMe pool.
**Symptom:** GPU utilization is 95%, but throughput plateaus. CPU frequency governor hits "performance" but still throttles.
**Fix:** Bind each DataLoader thread to a dedicated CPU core and separate threads for preprocessing (e.g., using `num_workers=4` per GPU). Use `asyncio` or multiprocessing with pinned locks:
```python
def set_gpu_affinity():
    import os, subprocess
    os.sched_setaffinity(0, range(0, 16)) # Pin to half the cores
    
# Run this before loading datasets in a DataLoader worker init hook
```

### 3. Driver Version Mismatch Across Nodes
In our rack, some A100s are on driver version 550.49.02, while L40S require 550.xx.x but sometimes behave differently with older drivers regarding P2P communication between different GPU types (if ever used together).
**Strict Rule:** All nodes in the cluster must run the *exact same* NVIDIA driver version and CUDA toolkit version. Mixing drivers is forbidden; it leads to `libcuda.so` loading errors that manifest as random segfaults during checkpoint saving.

## Final Thoughts

Building a heterogeneous on-prem cluster isn't about maximizing peak FLOPS; it's about maximizing uptime and utility at lowest cost. The "perfect" setup doesn't exist because supply chains break. You will have days where the A100s are under memory pressure, so you spin up tasks on L40S nodes, only to realize they can't handle the batch size without spilling to CPU swap.

The key is rigorous monitoring:
*   Watch `nvidia-smi pmon` for P2P bandwidth saturation between mixed GPU types.
*   Monitor RDMA congestion with `rdma_monitor`.
*   Keep `oom_score_adj` low on Python processes.

If you skip the IRQ pinning and the strict driver versioning, your cluster will eventually degrade into a single-node beast anyway. Accept the mess, write good wrapper scripts, and document every kernel parameter that keeps you alive.