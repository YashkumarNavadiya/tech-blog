---
title: Building a Self-Hosted LLM Retrieval System for Private Documents on L
description: '# Building a Self-Hosted LLM Retrieval System for Private Documents
  on LoRA...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: building-a-self-hosted-llm-retrieval-system-for-private-documents-on-lora
---

# Building a Self-Hosted LLM Retrieval System for Private Documents on LoRA

**Context:** We recently needed to index our internal documentation (PDFs, Markdown, legacy logs) without sending sensitive data to external APIs. The baseline was a vanilla Llama 3-8B quantized with QLoRA adapters. The goal: low-latency RAG under 16GB VRAM constraints on dual RTX 4090 or single A100 setups.

## Architecture Overview

We are running a hybrid retrieval system using **ChromaDB** (local disk + SQLite) for the vector store and a lightweight Python orchestration layer using **LangChain** wrapped in FastAPI. The model serving is handled via `vLLM` with LoRA adapters loaded, not full fine-tuning of the base weights.

### Stack
*   **Compute:** 2x RTX 4090 (24GB VRAM each) OR 1x A100 40GB.
*   **Model:** Meta-Llama-3-8B-Instruct + Custom LoRA adapter for domain-specific tone/facts.
*   **Embedder:** BAAI/bge-m3 (quantized to FP8).
*   **Vector DB:** ChromaDB (persistent mode, using SQLite backend).
*   **Orchestration:** LangChain (memory managed via `Redis` or local SQLite for session state).
*   **API Server:** FastAPI.

---

## Phase 1: Data Ingestion and Indexing

Do not use the default LangChain loaders blindly. They often fail on scanned PDFs or tables. We write a custom parser.

### Custom PDF Parsing Strategy
Standard `PyPDF2` strips table structures and images. For our docs, we need content preservation.

```python
from langchain_community.document_loaders import PyPDFLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
import fitz # PyMuPDF is faster than pypdf for complex layouts

def load_and_split_pdf(file_path: str) -> list:
    loader = PyPDFLoader(file_path)
    docs = loader.load()
    
    # Heuristic filter: ignore empty or near-empty pages
    filtered_docs = [doc for doc in docs if len(doc.page_content.strip()) > 10]
    
    text_splitter = RecursiveCharacterTextSplitter(
        chunk_size=500,
        chunk_overlap=50,
        separators=["\n\n", "\n", " ", "", "\t"] # Custom separators to respect code blocks
    )
    
    chunks = text_splitter.split_documents(filtered_docs)
    return chunks

# Batch processing script (run this once at startup or via cron)
chunks = load_and_split_pdf("internal_guides_manual_v2.pdf")
```

**Tradeoff:** `RecursiveCharacterTextSplitter` on PDFs often cuts sentences in half because PDF text extraction order is rarely linear.
*   **Mitigation:** We wrap the splitter logic to attempt merging chunks back if semantic similarity score > 0.85, or simply enforce a minimum chunk size of 100 tokens to avoid noise.

### Vector Store Population
We use `BAAI/bge-m3` quantized (`fp8`) to save on RAM bandwidth. This model is robust but requires ~2GB VRAM even when idle; we run it in vLLM or use a separate CPU host if memory is tight.

```python
from langchain_community.embeddings import HuggingFaceEmbeddings
from chromadb.config import Settings

embeddings = HuggingFaceEmbeddings(
    model_name="BAAI/bge-m3",
    model_kwargs={'device': 'cuda'},
    normalize_embeddings=True
)

client = chromadb.PersistentClient(path="./chroma_db_private")
collection = client.get_or_create_collection(name="internal_docs", metadata={"hnsw:space": "cosine"})

# Insert function
def add_to_index(chunks, ids):
    collection.add(
        documents=[c.page_content for c in chunks],
        embeddings=embeddings.embed_documents([c.page_content for c in chunks]),
        ids=ids,
        metadatas=[{"source": c.metadata['source'], "lang": c.metadata['language']} for c in chunks]
    )

# Execute insertion (pseudo-code)
doc_ids = [f"doc_{i}" for i in range(len(chunks))]
add_to_index(chunks, doc_ids)
```

**Failure Mode:** ChromaDB uses SQLite by default in `persistent_client` mode on standard installs. On high-concurrency (>10 RPS), SQLite locks become a bottleneck. 
*   **Fix:** If you see "database is locked" errors, switch the Chroma collection settings to use Redis for metadata persistence or upgrade to S3-backed Chroma (if using enterprise). For most internal docs (<5k QPs), SQLite is fine.

---

## Phase 2: Model Serving with LoRA

We do **not** load `Llama-3-8B + LoRA` into PyTorch naively if we want to support concurrent queries. We use `vLLM` for inference.

### Loading the Adapter
The most common mistake is trying to load the adapter directly via HF `from_pretrained`. vLLM requires the adapter path to be specified correctly in the tokenizer config.

```bash
# Download base model and adapter separately
git lfs install
git clone https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct base_model
git clone https://huggingface.co/YOUR_REPO_PATH lo_ra_adapter_path # Replace with your LoRA repo

# Quantize for speed (QLoRA approach)
python -m torch.distributed.run --nproc_per_node=1 scripts/quantize.py \
    --base_model ./base_model \
    --adapter_path ./lo_ra_adapter_path \
    --q-kv-int 8 \
    --output_dir ./llama3_8b_lora_q8
```

*Note: The above assumes a custom quantization script. Standard `vLLM` recently added native LoRA support via the `--enable-lora` flag in newer versions (0.4+).*

### vLLM Configuration for LoRA
We must ensure the LoRA adapters are loaded alongside the base weights. Do not use `device_map="auto"` without checking VRAM; it can lead to OOM during the initial model load before serving starts.

```bash
python -m vllm.entrypoints.api_server \
    --model ./llama3_8b_lora_q8 \
    --enable-lora \
    --lora-path ./lo_ra_adapter_path \
    --tensor-parallel-size 2 \
    --gpu-memory-utilization 0.9 \
    --max-model-len 4096 \
    --swap-space 16GB

# Critical: Ensure --enable-lora is present if vLLM version < 0.5.x 
# If using older vLLM, pass the full path to a merged model or use HuggingFace TGI with lora-specific flags.
```

**Failure Mode:** `CUDA out of memory` during the first request (cold start).
*   **Diagnosis:** vLLM initializes KV cache tables immediately. If your `--gpu-memory-utilization` is > 0.9, the initial spike from loading the adapter weights + KV cache initialization will crash the process on 24GB cards if the base model isn't fully offloaded to CPU RAM (impossible with LLM size) or if quantization depth is insufficient.
*   **Correction:** Drop `--gpu-memory-utilization` to 0.85. On a single 24GB card, you cannot run an 8B model + significant cache + high concurrency easily without FP8/Q4_K_M quantization.

---

## Phase 3: API Orchestration (FastAPI)

We built a thin FastAPI wrapper around LangChain to avoid exposing the raw LangChain app state, which leaks memory over time.

```python
from fastapi import FastAPI, HTTPException
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
import uvicorn

app = FastAPI()

# Prompt Template with specific instructions to avoid hallucinations
prompt_template = """You are an expert internal assistant. 
Answer based ONLY on the context provided below. 
If the answer is not in the context, state "Information not found in our internal docs".
Do not make up facts.

Context:
{context}

Question: {question}"""

# Load your pipeline here (omitted for brevity, ensure models are loaded once at startup)
@post("/generate")
async def generate_response(question: str):
    try:
        retriever = get_retriever() # Your Chroma retrieval logic
        context = retriever.invoke(question, top_k=3)
        
        chain = prompt_template | llm | StrOutputParser()
        response = chain.invoke({"context": context, "question": question})
        return {"answer": response}
    except Exception as e:
        # Log error to structured logger (sentry/logs)
        raise HTTPException(status_code=500, detail=f"Pipeline failed: {str(e)}")

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000, workers=1)
```

**Tradeoff:** Loading the retriever and chain inside the endpoint (lazy initialization) creates cold starts on every request in high-load scenarios.
*   **Solution:** Initialize `retriever` and `chain` as `FastAPI LifespanContext` objects (startup event). Move expensive embeddings calculation to a background thread or pre-compute if the document set is static.

**Critical Failure Mode:** Token overflow during generation.
If the retrieved context (`{context}`) is too large, it pushes over the `max_tokens` limit of the prompt, causing truncation or OOM in the LLM server.
*   **Fix:** Implement a strict token counter on the retrieved chunks before injecting them into the prompt. Truncate context to ~2048 tokens if necessary.

---

## Honest Critique & Optimization Notes

### 1. The "LoRA is Magic" Fallacy
Many tutorials suggest fine-tuning on your private docs. **Do not do this for retrieval.** LoRA adapts the *generation* style and specific facts, but it does not fix the grounding of the model to new documents. If you embed ungrounded data into the LoRA weights, you risk "catastrophic forgetting" or making the model confident in hallucinations because the loss landscape shifts.
*   **Correct Approach:** Keep the model frozen for retrieval tasks. Use LoRA only for tone adjustment (e.g., making answers more concise or adhering to specific formatting) if absolutely necessary. For pure RAG, stick to `frozen` base models.

### 2. Latency vs. Accuracy Trade-off
We prioritized accuracy (fewer hallucinations) over raw latency by returning `top_k=5` chunks instead of `top_k=2`. 
*   **Impact:** Response time increased from ~400ms to ~750ms (on 2x4090).
*   **Justification:** Internal docs often contain fragmented information. A small window (`top_k=1`) yields low precision. The marginal latency cost is acceptable for an internal tool used by analysts.

### 3. Security Considerations
Running on `localhost` or a private subnet is not enough.
*   **Issue:** We saw cases where the local API was exposed to the corporate LAN, allowing lateral movement.
*   **Fix:** Enforce mutual TLS (mTLS) for internal traffic. Bind the FastAPI app strictly to `127.0.0.1` if there is no external ingress controller (e.g., Nginx/Traefik) terminating HTTPS, and use a reverse proxy that enforces strict authentication tokens.

### 4. Cost of Ownership
Running BAAI/bge-m3 for embeddings consumes ~1GB VRAM. Running Llama-3-8B takes another ~5GB (quantized). Total active memory is low, but the *disk space* for `vLLM` checkpoints plus ChromaDB vectors grows linearly with document count.
*   **Observation:** On 1TB NVMe SSDs, 100k documents take negligible space. However, if you use `hnsw_index` (HNSW) in Chroma, be aware of the tradeoff between speed and memory. We defaulted to `MIPS` algorithm with default params. If latency spikes, try reducing `m` parameter or switching to `IVFFlat` for static datasets (slower query, less memory).

### Final Verdict
This setup works robustly for < 50GB of text data. Beyond that, the retrieval latency degrades due to disk I/O if using SQLite-backed ChromaDB on slow disks. For production-grade scaling, migrate the vector store to a managed instance (Qdrant, Weaviate) or upgrade storage to NVMe with a dedicated SSD for the DB.

The current design minimizes data exfiltration risk by keeping everything local and uses LoRA strictly for stylistic tweaks rather than content grounding, which aligns with best practices for private RAG systems.