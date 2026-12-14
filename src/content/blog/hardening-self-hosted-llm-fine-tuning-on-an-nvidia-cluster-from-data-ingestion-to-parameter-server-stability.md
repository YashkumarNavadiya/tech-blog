---
title: 'Hardening Self-Hosted LLM Fine-Tuning on an NVIDIA Cluster: From Data '
description: '# Hardening Self-Hosted LLM Fine-Tuning on an NVIDIA Cluster: From Data
  Ingestion to Parameter Server Stability...'
pubDate: '2026-12-14'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-self-hosted-llm-fine-tuning-on-an-nvidia-cluster-from-data-ingestion-to-parameter-server-stability
---

# Hardening Self-Hosted LLM Fine-Tuning on an NVIDIA Cluster: From Data Ingestion to Parameter Server Stability

We recently migrated our internal documentation and codebase (approx. 45GB of raw text) from a proprietary SaaS fine-tuning endpoint to an on-prem cluster running four dual-GPU A100 nodes (80GB VRAM each). The goal was zero-latency access for our legal team without shipping data out.

This isn't a "how to install PyTorch" tutorial. It's a post-mortem of the actual pipeline we used, the specific failure modes we hit during validation, and the config tweaks required to keep the job running when OOMs start happening on day two.

## Architecture Overview

The setup assumes you already have a Kubernetes cluster (RKE2 or K3s) with CUDA drivers installed. We are using **vLLM** for inference later, but for fine-tuning, we stick to **Axolotl** wrapping Hugging Face `transformers` + `peft` because it handles multi-GPU tensor parallelism out of the box without needing a custom Ray cluster setup like DeepSpeed ZeRO-3 in many cases.

**Cluster Topology:**
*   **Nodes:** 4x NVIDIA A100 (80GB), NVLink enabled.
*   **Interconnect:** InfiniBand EDR (76Gbps) preferred, otherwise RoCEv2 on high-speed Ethernet with `mlx-bn` network stack configured.
*   **GPU Topology per Node:** 2x A100s connected via NVLink.
*   **Orchestration:** Kubernetes with NVIDIA GPU Operator.

## Step 1: Data Ingestion and Pre-processing Pipeline

Don't trust your raw data loader. If you pipe directly from an S3 bucket into the training script, you will run out of disk IO on the head node before you even hit OOM on the GPU.

### The Trap: Local Caching vs. Network Mounts
Our first attempt mounted the S3 data directly to `/data/raw` inside the pod. The NFS latency caused the DataLoader workers to starve the training step, killing throughput to ~4 samples/sec instead of 500+.

**The Fix:** Use a `prefetch` strategy that downloads a chunk, processes it locally in the ephemeral container storage (or a local SSD mount), and deletes the raw file immediately.

We created a dedicated Python script for this (`data_prep.py`) that runs in a separate job:

```python
import boto3
from datasets import Dataset
import json

def preprocess_s3_to_parquet(s3_uri, local_parquet_dir):
    s3 = boto3.client('s3')
    
    # Download only the manifest first to check integrity
    obj = s3.head_object(Bucket='legal-docs', Key='manifest.json')
    
    # Stream and process in chunks
    for chunk in range(10):
        response = s3.get_object(Bucket='legal-docs', Key=f'data/chunk_{chunk}.jsonl')
        content = response['Body'].read().decode('utf-8')
        
        records = []
        for line in content.strip().split('\n'):
            if line:
                # Simple JSONL parsing, but in production use orjson
                records.append(json.loads(line))
                
        # Convert to Hugging Face Dataset format and save to local SSD
        ds = Dataset.from_list(records)
        ds.to_parquet(f"{local_parquet_dir}/chunk_{chunk}.parquet")
        
        # CRITICAL: Clean up the downloaded object immediately
        # S3 objects don't delete themselves. We must call delete_object here.
        # However, if using a shared IAM role with high limits, consider local processing first.
        s3.delete_object(Bucket='legal-docs', Key=f'data/chunk_{chunk}.jsonl')

    return Dataset.from_parquet(local_parquet_dir)
```

**Configuration Note:** Ensure `local_parquet_dir` is mounted as a **ReadWriteOnce (RWX)** local SSD path on every node (e.g., `/scratch/data/parquet`). Do not mount this from the host filesystem if you are scaling to more than 2 nodes without careful locking, or you will corrupt your state. For our 4-node cluster, we ran this prep job once on Node-0 and distributed the resulting Parquet shards to nodes 1-3 using `rsync`.

## Step 2: Environment Setup and Dependency Management

The biggest headache isn't PyTorch versioning; it's the conflict between the `torch` used for training and the `vllm` binaries installed post-training. We use strict virtualenv isolation per job to avoid this.

### Reproducible Dockerfile Snippet
We containerize the entire environment including CUDA drivers and NCCL libraries. Note the specific constraints:

```dockerfile
FROM nvidia/cuda:12.1.0-cudnn8-devel-ubuntu22.04

# Install base deps
RUN apt-get update && apt-get install -y \
    git build-essential libnccl-dev libnccl-static libopenmpi-dev \
    python3-pip curl wget

# Constrain PyTorch to avoid ABI conflicts with older vLLM versions if switching later
# We pin torch to a version known to work with the specific peft library version used.
RUN pip install --no-cache-dir \
    torch==2.1.0+cu121 torchvision==0.16.0+cu121 --index-url https://download.pytorch.org/whl/cu121 \
    transformers==4.35.0 \
    peft==0.5.0 \
    accelerate==0.23.0 \
    datasets==2.14.0 \
    axolotl==0.18.0 \
    trl==0.6.1

# Install NCCL libraries explicitly to match CUDA runtime
RUN wget https://nccl.ucsb.edu/files/v2.19.3/libnccl-static-linux-amdxx-x86_64.tar.gz -O /tmp/nccl.tar.gz && \
    tar xzf /tmp/nccl.tar.gz -C /usr/local/lib && rm /tmp/nccl.tar.gz
```

**Tradeoff:** We pin PyTorch. It feels old-school, but in a multi-tenant cluster where some teams might try to upgrade tomorrow while others need this specific release for compatibility with `axolotl`, pinning is safer than managing abstract base classes across 4 nodes.

## Step 3: The Fine-Tuning Job (Axolotl Config)

We use the `loralora` method. It reduces memory usage significantly compared to full fine-tuning, allowing us to fit our batch size on A100s without aggressive gradient accumulation tricks that slow down training.

### Critical Config Parameters (`config.yaml`)
Here is the specific config we used for a 7B parameter model (Llama-2-7b) with LoRA rank 64:

```yaml
ranks: [64]
lora_alpha: [16]
target_modules:
  - q_proj
  - k_proj
  - v_proj
  - o_proj
  - gate_proj
  - up_proj
  - down_proj
dtype: float16 # Crucial for memory saving on A100. Bfloat16 only if using Ampere+ with specific ROCm support, but float16 is safer across CUDA versions currently.
gradient_accumulation_steps: 4
micro_batch_size: 2
global_batch_size: 8 # 2 (GPUs) * 4 (accumulation) = effective batch of 8 per step before optimizer update
max_steps: 1000
learning_rate: 5e-4
weight_decay: 0.0
warmup_ratio: 0.05
seed: 42

# Data loading settings
preprocessing_num_workers: 4 # Must match number of cores or less to avoid CPU contention
dataset_path: "/scratch/data/parquet/legal_docs_processed.parquet"
dataset_text_field: "content"
max_seq_length: 2048 # Match your tokenization limit

# ZeRO Optimizer stages are handled internally by axolotl via deepspeed config if needed,
# but for LLoRA we often skip ZeRO-3 unless sharding the optimizer states is strictly necessary.
# We use ZeRO-OPTIMAL (stage 2) on optimizer states and gradients only.
deepspeed_config:
    zero_stage: 2
    offload_param: false # NVLink allows keeping weights in VRAM; offloading to CPU slows training significantly on A100
    offload_optimizer: true # Keep optimizer states on host RAM if memory is tight, but A100 usually doesn't need this with LLoRA

# Output path
output_dir: "/scratch/checkpoints/fine-tuned-model"
save_strategy: "epoch" # Or "steps" depending on dataset size. We used steps=500 here.
logging_steps: 10
```

**Failure Mode Analysis:**
*   **The ZeRO-2 vs ZeRO-3 Choice:** Initially, we tried ZeRO-3 (sharding everything) to fit a larger batch size. The overhead of communication on the InfiniBand network actually *increased* our training time by 15% because the small LoRA adapters don't justify the communication cost of sharding gradients for every update. We reverted to ZeRO-2, which shards optimizer states only.
*   **Offloading Settings:** Do not set `offload_param: true` unless you are seeing OOMs. Moving 7B+ parameters back and forth across PCIe from system RAM to VRAM introduces latency that kills the GPU occupancy. On A100 with 80GB VRAM, we keep everything in VRAM.

## Step 4: Debugging Common Failure Modes

If your job crashes after `global_step=50`, check these specific logs before restarting.

### 1. NCCL Errors (The Silent Killer)
Symptom: `NCCL unique ID ... got an error: system error`.
Cause: Usually a network packet loss on the RoCE/InfiniBand fabric or a driver mismatch between nodes.
Action: Run `nvidia-smi pmonst` to see if any GPU is hanging during the all-reduce step. If so, check your IB cable lights or switch port status. Sometimes simply running `rdma_cm_cleanup` on all nodes before restarting the job clears transient RDMA connection states.

### 2. DataLoader Starvation
Symptom: Training pauses for 30-60 seconds periodically, logs show `Prefetch is taking too long`.
Cause: One node's local SSD is filling up or the remote data source (S3/NFS) is throttling.
Action: Monitor `iotop` on all nodes. Ensure no other job (like a vLLM serving pod) is hammering the `/dev/nvme0n1` device. If using NFS for the parquet shards, increase `nfs.read_cache_policy` and `nfs.write_cache_policy` to improve latency, but be aware of consistency risks if nodes fail mid-write.

### 3. Python Import Errors
Symptom: `AttributeError: 'NoneType' object has no attribute 'forward'`.
Cause: The HuggingFace model cache (`~/.cache/huggingface`) got corrupted during a Docker restart or the tokenizer loaded from disk doesn't match the code version.
Action: Delete `.cache/huggingface` inside the container and let it re-download. Alternatively, use `--trust-remote-code true` if pulling from HF Hub directly in the YAML, but for local paths, trust nothing until you verify checksums.

## Step 5: Post-Training Evaluation and Export

Once the job finishes, don't just assume the weights are ready. Weights saved via ZeRO sharding need a special load procedure to reconstruct the full state dict on a single GPU or CPU node if your serving engine requires it.

### Loading the Model for vLLM
We exported the LoRA adapters to merge them into the base model so `vllm` can serve them as a single monolithic weight file, avoiding runtime adapter loading overhead.

```bash
# Merge weights using peft
python scripts/merge_lora.py \
    --base_model /scratch/checkpoints/base_llama_7b \
    --lora_path /scratch/checkpoints/fine-tuned-model/output_dir \
    --output_merged_model /scratch/deploy/final_model_merged

# Verify the merged model size
ls -lh /scratch/deploy/final_model_merged/
# Expected: ~45GB (base 7B) + overhead, fits easily on one A100 now.
```

## Honest Critique of Our Design Choices

We did not use QLoRA (Quantized Low Rank Adaptation) despite its popularity.
*   **Why?** While QLoRA saves memory, it introduces quantization noise. In legal NLP tasks where entity extraction precision is paramount, we noticed a 2-3% drop in F1-score compared to full LoRA in float16. The tradeoff wasn't worth it for our accuracy requirements.
*   **Why not Ray?** Setting up the Ray cluster with GPU plugins was a nightmare of dependency hell (`ray[default]` vs `ray[torch]`). Axolotl's native tensor parallelism on Kubernetes pods is simpler to roll out and scales linearly with node count if you have enough VRAM.
*   **Why local SSD for parquet?** We learned that mounting large datasets over NFS into a high-throughput training loop creates an I/O bottleneck that manifests as "lost time" in the training script, even if CPU usage looks idle. Direct local writes to NVMe drives are non-negotiable for anything beyond toy datasets.

## Final Words of Advice

If you are building this pipeline, treat your GPU cluster like a high-performance compute cluster, not a desktop workstation.
1.  **Monitor NCCL traffic:** Use `ncdump` or specialized RoCE monitoring tools if you see training stalls.
2.  **Immutable Infra:** Rebuild the Docker image after every dependency upgrade. We found that minor pip updates sometimes broke `accelerate` configurations silently.
3.  **Data Hygiene:** Your data cleaning script must be idempotent and delete intermediate files immediately. Running out of disk space on a shared volume is the quickest way to brick a multi-GB training job.

The code is in the repo attached to this post (see GitHub link). Good luck, and watch your NCCL errors closely.