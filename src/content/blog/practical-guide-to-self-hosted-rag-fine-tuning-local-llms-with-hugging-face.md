---
title: 'Practical Guide to Self-Hosted RAG: Fine-Tuning Local LLMs with Huggin'
description: '# Practical Guide to Self-Hosted RAG: Fine-Tuning Local LLMs with Hugging
  Face...'
pubDate: '2026-12-13'
tags:
- engineering
- tech-blog
author: Yash
slug: practical-guide-to-self-hosted-rag-fine-tuning-local-llms-with-hugging-face
---

# Practical Guide to Self-Hosted RAG: Fine-Tuning Local LLMs with Hugging Face

We recently migrated our internal knowledge base query system from a commercial SaaS offering to an on-premises stack. The goal was cost reduction and data sovereignty, but the complexity of maintaining a high-performance RAG pipeline is often underestimated. Below are the specific engineering decisions we made, the exact configurations used for fine-tuning local models via Hugging Face, and the failure modes we encountered during production rollout.

## Architecture Decision: Why Fine-Tune at All?

Before diving into the `transformers` stack, a critical architectural question: Do you actually need to fine-tune?

If your use case is standard document retrieval (PDFs, Confluence exports) with simple QA, **do not fine-tune**. Use a generic base model (e.g., `HuggingFaceH4/zephyr-7b-beta` or `mistralai/Mixtral-8x7B-Instruct-v0.1`) and implement robust RAG orchestration with re-ranking (using `bge-m3`). Fine-tuning adds significant latency to the training pipeline, consumes GPU VRAM during inference for longer contexts, and can degrade performance on out-of-distribution (OOD) queries not seen in your training set.

However, we fine-tuned because our domain contained heavy jargon and specific reasoning chains that generic models hallucinated on frequently. We opted for **LoRA (Low-Rank Adaptation)** over full fine-tuning to save VRAM during the training phase and allow us to switch adapters easily if needed later.

## Infrastructure Stack

*   **Compute**: 2x NVIDIA A100 80GB (or equivalent, e.g., H100/4xRTX 4090 for dev). We used vLLM for serving due to its PagedAttention implementation.
*   **Orchestration**: LangChain wrapped around FAISS for retrieval, hosted on a separate node from the LLM.
*   **Model Registry**: Hugging Face Hub (private repo) storing adapters and weights.
*   **Training Framework**: `peft` library with SFTTrainer from the `trl` package.

## Step 1: Data Preparation and Preprocessing

Raw text is rarely suitable for fine-tuning instruction models. We converted our internal documentation into a JSONL format following the standard Alpaca/HuggingFace training format.

```json
{"instruction": "Based on the provided context, answer the question.", "input": "### Context ###\n{context}\n### Question ###\n{question}", "output": "{answer}"}
```

**Critical Implementation Detail:** We encountered a significant issue with token limits. Generic truncation strategies often cut off vital context. We implemented a custom tokenizer wrapper in Python that checks the combined length of `instruction`, `input`, and `output` against the model's max position embeddings (usually 4k or 8k) *before* passing data to the trainer.

We sampled 50,000 examples from our corpus. **Tradeoff note:** Quality > Quantity. We manually reviewed 5% of the dataset. If the model memorizes the training set but fails on unseen questions, your eval metrics are inflated and useless. We added a "negative" instruction in every batch: "Do not answer if the context does not contain the information." This taught the model to say "I don't know" rather than hallucinating answers from its pre-training weights.

## Step 2: Environment Setup and Dependencies

We containerized our training environment using Docker with specific dependencies pinned to avoid breaking changes in `torch` or `transformers`.

```bash
# requirements.txt content
accelerate==0.30.1
peft==0.11.1
trl==0.9.4
datasets==2.19.1
sentence-transformers==3.0.1
torch==2.4.0  # Ensure cuda availability
vllm==0.6.1   # For serving later
```

**Command to spin up the training job:**

```bash
docker run --gpus all -it \
  --name rag-finetune \
  -v /mnt/data/cache:/cache \
  -e HF_TOKEN=your_hf_token \
  -e MODEL_PATH=mistralai/Mixtral-8x7B-v0.1 \
  -e LORA_RANK=64 \
  your-training-image:latest
```

## Step 3: Configuring LoRA Training with PEFT

The configuration file (`trainer_config.yaml`) was crucial for balancing quality and resource usage.

```python
from peft import LoraConfig, TaskType
from trl import SFTTrainer
from transformers import AutoTokenizer, AutoModelForCausalLM

model_name = "mistralai/Mixtral-8x7B-v0.1"
tokenizer = AutoTokenizer.from_pretrained(model_name)

# Key configuration: Train only the adapter layers, keep base frozen
config = LoraConfig(
    task_type=TaskType.CAUSAL_LM,
    inference_mode=True,
    r=64,          # LoRA rank. 64 is a sweet spot for Mixtral; 16 often too small for complex reasoning, 128+ runs out of memory on consumer GPUs.
    lora_alpha=32,
    lora_dropout=0.05,
    target_modules=["wq", "wk", "wo", "gate_proj", "up_proj", "down_proj"] 
    # Note: For Mixtral, we explicitly target the MoE gates and projection layers. 
    # Training only attention weights (q,k,v) is insufficient for mixing-expert networks.
)

# Initialize trainer with specific arguments to prevent OOM errors during early epochs
trainer = SFTTrainer(
    model=model_name,
    tokenizer=tokenizer,
    train_dataset="path/to/train_data.jsonl",
    args={"output_dir": "./finetuned_model_mistral_lora", "per_device_train_batch_size": 1}, 
    # Batch size of 1 with gradient accumulation is safer for A100 if VRAM < 80GB, 
    # but we used 4 on A100 to maximize throughput.
    dataset_text_field="text",
    max_seq_length=2048,
)
```

**Failure Mode Alert:** During initial runs, we hit `CUDA Out of Memory` errors consistently. The culprit was the default `per_device_train_batch_size`. We had to enable gradient accumulation (`gradient_accumulation_steps`) to effectively simulate larger batches without increasing peak memory usage. On shared clusters with A100s, this allows multiple concurrent training jobs.

## Step 4: Evaluation and Validation

Before deploying, we ran an evaluation script against a held-out test set (5,000 examples). We measured both Perplexity (loss) and a custom RAG-specific metric: "Faithfulness Score," which checks if the answer tokens can be mapped back to the source context.

We discovered that low loss doesn't correlate with good retrieval quality. The model could predict the text perfectly but fail to retrieve the correct document chunk. Our final checkpoint selection relied on the external eval score, not the internal training loss curve.

## Step 5: Serving via vLLM for Low Latency

Standard `transformers` pipelines are too slow for production RAG. We compiled a quantized version of our fine-tuned adapter usingbitsandbytes and served it with vLLM.

**Command to build the Docker image for serving:**
*(Note: This assumes you have the base model + adapters uploaded to your HF Hub repo)*

```python
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch

base_model = AutoModelForCausalLM.from_pretrained("mistralai/Mixtral-8x7B-v0.1", device_map="auto")
adapter_path = "./finetuned_model_mistral_lora/adapter_model.safetensors"

# Merge adapters into the base model for inference efficiency
# We chose to merge rather than use LoRA at runtime because vLLM handles merged models 
# significantly better regarding KV cache management.
model = PeftModel.from_pretrained(base_model, adapter_path)
merged_model = model.merge_and_unload()

# Save as a standard safetensors format for fast loading
merged_model.save_pretrained("merged_mistral_rag_local")
```

We deployed this containerized service using `vllm serve` with the following flags to optimize memory:

```bash
vllm serve merged_mistral_rag_local \
  --dtype auto \
  --tensor-parallel-size 2 \  # Spans across both A100s if needed, or single GPU for smaller batches
  --max-model-len 4096 \     # Matched our max_seq_length during training
  --swap-space 4GB           # Critical for context windows > 2k to prevent OOM in the KV cache
```

## Honest Critique and Lessons Learned

### The "Golden Source" Problem
We spent two weeks preparing data, only to find that our internal API documentation was outdated. The fine-tuned model learned incorrect procedures because the training data contained stale information. **Lesson:** Implement a CI/CD pipeline for data ingestion that validates schema freshness before adding to the training set. Do not trust raw exports from Confluence or SharePoint without a human-in-the-loop validation step for critical updates.

### Cost vs. Performance Tradeoff
Fine-tuning the 8B parameter model yielded marginal gains over a base Mistral model when combined with a good Reranker (e.g., `bge-m3` from sentence-transformers). The reranker is cheaper to run and often achieves similar faithfulness scores. If you are on a budget, invest in **better retrieval** (vector DB + hybrid search + re-ranking) rather than **better fine-tuning**. Fine-tuning is expensive in compute hours and maintenance overhead; optimizing the retrieval chain provides immediate ROI without retraining weeks of data.

### Latency Concerns
Loading the merged model takes time on cold starts. We implemented a simple Python wrapper that checks if the GPU memory usage indicates the model is loaded. If not, it triggers an async load from disk. This added 2-3 seconds to the first request after deployment but smoothed out spikes in latency monitoring dashboards (Prometheus/Grafana).

### Final Verdict
Self-hosting a RAG pipeline with fine-tuned local LLMs is viable for organizations with strict data governance requirements, provided you treat the training data as an asset class that requires constant maintenance. For most use cases, a robust retriever on a frozen instruction-tuned model (like Zephyr or Yarn) outperforms a hastily fine-tuned generic model. Our current stack involves a Mixtral-8x7B base with LoRA adapters stored in the HF Hub, served via vLLM on two A100s, achieving ~2.5 tokens/sec with low hallucination rates on internal technical queries.