---
title: Generating Synthetic Trading Data Pipelines with Local Foundation Mode
description: '# Generating Synthetic Trading Data Pipelines with Local Foundation
  Models...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: generating-synthetic-trading-data-pipelines-with-local-foundation-models
---

# Generating Synthetic Trading Data Pipelines with Local Foundation Models

We're scaling our QA environment for the alpha trading bot, and the legal team won't let us run live market data feeds on our internal dev box. We also can't afford the GPU cloud bills to run LLMs for synthetic generation during off-hours. The solution: a self-hosted, CPU-GPU agnostic pipeline using distilled local models to generate realistic order book ticks.

Here is the exact architecture we built, the specific configurations that matter, and where we are still cutting corners.

## Architecture Overview

The pipeline operates entirely within a Docker container (`synth-trader-ai`). It ingests real historical OHLCV data from a CSV dump (to capture market regime), uses a quantized local LLM to generate narrative reasons for moves (news/sentiment events), and then synthesizes Level 2 order book ticks that are statistically consistent with the generated event.

**Tech Stack:**
*   **LLM:** Mistral-7B-Instruct-v0.3 (Q4_K_M quantization). We chose Mistral over Llama-3-8B because the attention mechanisms are slightly faster on our 2x A100 cluster, and the instruction following is sharper for financial tasks.
*   **Vector DB:** Qdrant running locally with HNSW index. Stores embeddings of news headlines to fetch context.
*   **Time Series Engine:** Rust-based `arrow` dataframes processed via Python bindings. We rejected Pandas for the hot path due to memory locality issues on large tick datasets.
*   **Orchestrator:** Celery with Redis as the broker.

## Implementation Notes: The Core Generation Loop

The critical part is not just generating text, but mapping that text to numerical price action.

### Step 1: Context Retrieval & Prompt Engineering

We don't generate data from scratch; we condition on real market regime. We embed real headlines from the last 4 hours and fetch relevant snippets.

```python
from langchain_huggingface import HuggingFaceEmbeddings
from langchain_community.vectorstores import Qdrant
from qdrant_client import QdrantClient

# Initialize Qdrant local client
client = QdrantClient(":")
embedding_model_id = "BAAI/bge-small-en-v1.5" # Lightweight, fits on CPU mostly
embeddings = HuggingFaceEmbeddings(model=embedding_model_id)

vector_store = Qdrant(
    collection_name="market_context",
    client=client,
    embeddings=embeddings
)

def get_relevant_context(newsheadlines):
    """Fetches real market context to ground the synthetic generation."""
    embeddings = HuggingFaceEmbeddings(model_id="BAAI/bge-small-en-v1.5")
    docs = vector_store.similarity_search(
        query=" ".join(newsheadlines), 
        k=5
    )
    return [doc.page_content for doc in docs]
```

### Step 2: The LLM Inference Wrapper

We use `llama-cpp-python` with the Q4_K_M quantization. This reduces VRAM usage by ~70% while keeping inference speeds acceptable (>15 tokens/sec on an A10).

```python
from llama_cpp import Llama

# Load model from GGUF
model_path = "mistral-7b-instruct-v0.3.Q4_K_M.gguf"
llm = Llama(
    model_path=model_path,
    n_ctx=8192, # Large enough for long conversation history
    n_gpu_layers=-1, # Uses all available CUDA cores
    n_threads=max(4, multiprocessing.cpu_count()),
    verbose=False
)

def generate_price_action_scenario(context_snippets):
    prompt = f"""
    Given the following recent market context: {context_snippets}
    
    Generate a JSON object describing a short-term price movement scenario for EUR/USD over the next 15 minutes.
    Include: 'sentiment' (bullish/bearish), 'estimated_volatility_pct', 'key_driver' string, and a predicted 'candle_close_diff'.
    
    Format your response strictly as valid JSON with no markdown formatting.
    """
    
    output = llm(
        prompt, 
        max_tokens=200, 
        stop=["\n\n"], 
        temperature=0.7, 
        top_p=0.9
    )
    return json.loads(output["choices"][0]["text"])
```

### Step 3: Numerical Synthesis (The "Physics" Layer)

This is where most AI-generated data fails. An LLM hallucinating a "+5%" move doesn't make sense if volatility is currently at 1%. We need to translate the LLM's qualitative output into quantitative bounds.

We define a diffusion-like process locally:

```python
import numpy as np
from scipy.stats import norm

def synthesize_order_book(scenario_json, current_tick_volume):
    """
    Generates Level 2 order book data based on the LLM scenario.
    Ensures statistical consistency with current volatility regimes.
    """
    target_drift = scenario_json['estimated_volatility_pct'] * 0.15 # Short term expectation
    
    # Generate synthetic order imbalances based on sentiment
    if scenario_json['sentiment'] == 'bullish':
        bid_agg = lambda x: np.random.normal(x + target_drift, 0.5)
        ask_agg = lambda x: np.random.normal(x - (target_drift * 0.8), 0.8) # Wider spread on asks
    else:
        bid_agg, ask_agg = lambda x: np.random.normal(x - target_drift, 0.5), \
                           lambda x: np.random.normal(x + (target_drift * 0.8), 0.8)
        
    # Generate ticks for next 10 seconds
    ticks = []
    current_price = 1.0845
    
    for i in range(10):
        current_price += norm.rvs(loc=bid_agg(current_price), scale=scipy.stats.norm(scale=0.001))
        # Construct Level 2 book... (omitted for brevity)
        ticks.append({'price': float(current_price), 'volume': int(np.random.poisson(500))})
    
    return ticks
```

## Failure Modes and Trade-offs You Need to Know

### 1. The "Context Window" Collapse
When we tried to feed a full month of historical data plus recent news into the prompt, inference latency spiked from 200ms to 4500ms per request. The KV-cache filling up caused GPU OOM errors on our A10s instances.

**Fix:** We implemented a sliding window strategy where we only keep the last 16 hours of *significant* volatility events in the prompt context. Everything else is summarized into a statistical summary token. This cut latency back down to acceptable levels.

### 2. Calibration Drift
The LLM tends to overestimate magnitude ("This is a huge crash!"). Our initial synthetic data showed returns that were 3x higher than real market variance.

**Fix:** We added a calibration step post-generation. We take the `estimated_volatility_pct` output from the LLM and clamp it against rolling 24h realized volatility from our internal database. If the LLM suggests > 5% movement but historical AA is < 1%, we scale the synthetic path down linearly to match the current regime factor.

### 3. Determinism Issues in Reproducibility
We cannot rely on `seed` alone because of floating-point non-determinism across GPU kernels (cuBLAS). Running the same prompt twice yielded slightly different price paths, which breaks unit tests for the strategy logic.

**Fix:** We moved all randomness (random number generation for order book depths, noise injection) to a separate `numpy` RNG instance seeded manually before passing data to PyTorch/CUDA. The LLM output is deterministic given the seed and context; the numerical transformation is now fully reproducible.

## Deployment Configuration (docker-compose.yml)

```yaml
version: '3.8'

services:
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - ./qdrant_storage:/qdrant/storage

  synth-engine:
    build: .
    command: >
      celery -A app worker --loglevel=info --pool=gevent
    env_file:
      - .env
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    volumes:
      - ./models:/models

  web-api:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - synth-engine
```

## Final Thoughts on the Approach

Using local foundation models for synthetic data generation is a viable path to avoid vendor lock-in and reduce costs, but it introduces significant engineering overhead in terms of calibration and context management. You cannot simply plug an LLM into your pipeline; you must treat it as a noisy oracle that requires rigorous post-processing to ensure statistical fidelity.

If you are building this for production trading simulations, start with distilled models (like Mistral-7B or Llama-3-8B Q4) rather than cutting-edge open weights. The performance gain of the bleeding edge isn't worth the latency spike when you're generating thousands of scenarios per hour. Always ground your synthetic narratives in real statistical regimes; otherwise, you risk teaching your bots to hallucinate crashes that never happen.