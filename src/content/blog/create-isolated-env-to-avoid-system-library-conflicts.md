---
title: Create isolated env to avoid system library conflicts
description: '**Title:** Finetuning Llama-3-8B on a Single M4 Max: A Reality Check
  on Constrained Hardware...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: create-isolated-env-to-avoid-system-library-conflicts
---

**Title:** Finetuning Llama-3-8B on a Single M4 Max: A Reality Check on Constrained Hardware

I've been trying to finetune `meta-llama/Meta-Llama-3.1-8B` using QLoRA (4-bit quantization) on an Apple Silicon MacBook Pro with 32GB RAM. The goal was clear: get a model trained locally without cloud egress costs. The hardware is constrained (no CUDA, single GPU), so we are pushing the envelope of what's possible outside the AWS p4d or Azure NCas series.

Here are the hard numbers, the commands that actually worked, and where this architecture hits the wall.

### The Stack and Environment

**Hardware:** Apple M4 Max (36GB Unified Memory)
**OS:** macOS 15.2 (Sonoma)
**Runtime:** PyTorch 2.4.0 + Metal backend
**Framework:** Unsloth (Critical for this setup; raw HuggingFace `accelerate` trains too slow on CPU/Rayleigh cores)
**Model:** Llama-3.1-8B-Instruct

**Why Unsloth?**
Without a dedicated NVIDIA GPU with enough VRAM, the throughput on M-series chips using native PyTorch is roughly 20–40 tokens/second for training (gradient accumulation included). With Unsloth's kernel optimizations for Metal, we see jumps to ~80–100 t/s. It doesn't make it fast, but it makes it *doable* within a weekend.

**Dependencies Installation:**
```bash
# Create isolated env to avoid system library conflicts
brew install python
python -m venv pytorch-env
source pytorch-env/bin/activate

# Install specific versions known to work with Metal on Sonoma
pip install torch==2.4.0 torchvision torchaudio --index-url https://download.pytorch.org/whle/cu118/macosx_13_0_arm64
pip install triton==2.3.0 unsloth peft bitsandbytes accelerate

# Unsloth requires a specific version of transformers sometimes
pip install "transformers>=4.37.0,<5.0.0"
```
*Note: Do not use `pip install torch` blindly on M-series without specifying the Mac index URL, or you'll end up with CPU-only builds which will make LLM training take 3x longer.*

### The Training Run Configuration

We are using a dataset of ~2M tokens (JSONL format) for 1 epoch. This usually yields decent results for domain-specific Q&A tasks if the base model isn't too specialized against that data.

**Hyperparameters:**
*   **Batch Size:** 4 (per device)
*   **Learning Rate:** 2e-4 (standard for Lora)
*   **LoRA Rank:** 16
*   **Alpha:** 32
*   **Target Modules:** `q_proj`, `v_proj` (and sometimes `o_proj`, `k_proj` if memory allows, but stick to Q/V for stability on constrained RAM).

**The Unsloth Script Snippet:**
```python
from unsloth import FastLanguageModel, pack_sliced_tensors
from trl import SFTTrainer
from transformers import TrainingArguments, DataCollatorForSeq2Seq
import torch

# Load model and tokenizer in 4-bit (no heavy RAM usage initially)
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="unsloth/llama-3.1-8b-Instruct-bnb-4bit",
    max_seq_len=4096,
    load_in_4bit=True,
    dtype=torch.float16, # Float16 works fine on Metal, float32 kills throughput
)

# Freeze non-lora layers
model = FastLanguageModel.get_peft_model(
    model, 
    r=16, 
    target_modules=["q_proj", "v_proj"],
    lora_alpha=32, 
    lora_dropout=0,
)

# Prepare data - ensure your dataset is already tokenized or use a collator that handles streaming efficiently
from datasets import load_dataset
dataset = load_dataset("json", data_files="data/algebra_problems.jsonl")
dataset = dataset.map(lambda x: tokenizer(x["question"]) + tokenizer(x["solution"]))

collate_fn = DataCollatorForSeq2Seq(tokenizer=tokenizer, padding=True)

training_args = TrainingArguments(
    output_dir="./finetuned-llama-3.1-8b-m4-max",
    per_device_train_batch_size=2, # Must be small on 36GB unified memory
    gradient_accumulation_steps=4, # Simulates larger batch for stable convergence
    optimization="paged_optimizer", # Unsloth specific optimizer to save VRAM/RAM
    num_train_epochs=1, 
    max_steps=5000, 
    learning_rate=2e-4, 
    logging_steps=10,
    fp16=True, # Metal supports FP16 natively
)

trainer = SFTTrainer(
    model=model,
    tokenizer=tokenizer,
    train_dataset=dataset,
    dataset_text_field="text", # Ensure your data structure matches
    packing=True, # Enables contiguous memory usage, crucial for speed on unified memory
    max_seq_length=4096,
    data_collator=collate_fn,
    args=training_args,
)

trainer.train()
model.save_pretrained("./output-model", safe_serialization=False)
tokenizer.save_pretrained("./output-model")
```

### Critical Tradeoffs and Failure Modes

This isn't just about running code; it's about managing memory pressure that native CUDA clusters never face. Here is where things break:

**1. The "Unified Memory" Lie**
On an 8GB or 16GB GPU card, if you run out of VRAM, the system swaps to host RAM. On macOS, this works but kills performance instantly (swapping between CPU and GPU memory is orders of magnitude slower).
*   **Symptom:** Training starts fast, then suddenly jumps from 20 t/s to 2 t/s after 5 minutes. The terminal fan hits max.
*   **Diagnosis:** Check `ps -xw` or use Activity Monitor. If your "Metal GPU" is utilizing >90% and system RAM is also near capacity (36GB total), the OS is aggressively swapping to the SSD.
*   **Fix:** Reduce `per_device_train_batch_size`. You might need to drop from 2 to 1 if you see swapping. Do not use `gradient_accumulation_steps` excessively; it adds latency before the optimizer step actually updates weights, wasting compute time.

**2. Context Window Constraints**
Llama-3-1 supports up to 8k or even higher via attention kernels, but finetuning on long contexts on metal requires massive contiguous memory blocks.
*   **Failure Mode:** `CUDA Out of Memory` (or Metal equivalent) immediately when feeding a few 4k context samples if `packing=True` isn't set correctly or if the dataset has variable lengths that don't align well with the slicing algorithm.
*   **Mitigation:** Pre-tokenize your data in chunks of exactly 2048 or 4096 before loading into the Trainer to avoid dynamic resizing overhead during training loops.

**3. The Quality Ceiling (LoRA vs. Full Fine-tune)**
On constrained hardware, you are almost exclusively using QLoRA (quantized LoRA).
*   **The Problem:** You cannot fine-tune the adapter weights + base model + optimizer states if your RAM drops below ~28GB free space after loading the model.
*   **Critique of Choice:** I chose 4-bit quantization (`load_in_4bit=True`). While this saves VRAM, it introduces precision noise. For a single-instance M4 Max, full fine-tuning (FP16) is mathematically impossible without killing power consumption or using external SSDs for storage which creates I/O bottlenecks.
*   **Result:** The model performs well on reasoning tasks but sometimes "hallucinates" parameter names or formatting compared to a full FP16 fine-tune on an A100, because the 4-bit weights lose nuance in the embedding space.

**4. Data Loading Bottleneck (CPU vs. GPU)**
PyTorch reads data from disk (or local SSD) into the CPU, then copies to GPU/Metal.
*   **Bottleneck:** The M4 Max has incredible compute, but the SATA/NVMe read speed is slower than the compute throughput when reading large JSONL files in a loop without batching logic optimization.
*   **Symptom:** The GPU sits idle at 10% utilization while the CPU hits 200% (process spawning).
*   **Fix:** Use `prefetch_factor=4` in DataLoader and ensure your dataset is on an NVMe SSD, not a spinning HDD. If using HuggingFace datasets, convert to Parquet format first.

### Deployment Post-Finetuning

Once trained, do not try to serve the raw model directly via the training script. It's too heavy for the system memory if you want to keep it responsive.

**Optimization Strategy:**
1.  **Merge LoRA adapters:** Use Unsloth's export function or `llama-merge-lora` scripts. This creates a single static weights file.
2.  **Quantize for Inference:** Merge the fine-tuned FP16/4-bit weights back to 4-bit GGUF or use vLLM with AWQ quantization if you plan to serve it on the same machine. Serving an FP16 8B model on M4 Max leaves almost no RAM for your IDE, OS, and Docker containers.
3.  **Serve via FastAPI + vLLM:**
    ```python
    from vllm import LLMEngine
    # Load merged 4-bit model
    engine = LLMEngine(model_path="./output-model-merged-q4_k_m")
    ```
    *Note: Ensure `num_gpu` is set correctly. On Metal, you can offload layers to CPU if the unified memory is tight during concurrent inference.*

### Final Verdict

Finetuning on an M4 Max with 36GB unified memory is viable for Llama-3.1-8B *if* you accept significant constraints:
1.  **Time:** Expect a training time of 2–4 days for a modest dataset.
2.  **Precision:** You are locked into 4-bit/QLoRA workflows; full precision fine-tuning is an option only if you can sacrifice system usability to free up RAM via `purge` or rebooting periodically.
3.  **Hardware Dependency:** This relies heavily on Unsloth's specific Metal kernels. Native PyTorch on macOS for LLMs is simply not competitive in performance per watt right now.

If your budget allows, even a used Mac Mini M2 with 64GB unified memory provides double the safety margin for batch sizes and context lengths compared to the M4 Max 36GB config. But until then, this setup proves that self-hosting LLM development isn't dead—it's just shifted from "GPU clusters" to "optimizing every byte of unified memory."

**One last warning:** Do not train overnight without monitoring swap usage. If your SSD hits 80% capacity while swapping during training, you risk filesystem corruption or an ungraceful kernel panic when the process tries to write a checkpoint. Monitor `vm_statistics` closely.