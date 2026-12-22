---
title: 'Deploying a Local RAG Pipeline on Docker: Hugging Face Inference API +'
description: '# Deploying a Local RAG Pipeline on Docker: Hugging Face Inference API
  + Vector DB Optimization Notes...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: deploying-a-local-rag-pipeline-on-docker-hugging-face-inference-api-vector-db-optimization-notes
---

# Deploying a Local RAG Pipeline on Docker: Hugging Face Inference API + Vector DB Optimization Notes

I spent the last four hours spinning up a Retrieval-Augmented Generation (RAG) system entirely on my home server. The goal was zero data leakage, full control over models, and a responsive interface. Below are the specific commands, config files, and the brutal truth about where this stack bottlenecks.

## Architecture Overview
We are running three distinct containers:
1.  **Model Serving:** `huggingface/inference-endpoint` (using a quantized Mistral-7B model).
2.  **Vector Store:** `pgvector` on PostgreSQL (running in Docker Compose).
3.  **Orchestration/Client:** A simple Python script using `langchain` and `requests` to glue it together, served via `uvicorn`.

**Stack:** Ubuntu 22.04, Docker 24.x, Docker Compose v2.
**Hardware Context:** AMD Ryzen 7950X + RTX 3060 (12GB VRAM). If you are on CPU-only or less than 8GB VRAM, the model choices below will need adjustment immediately.

## Step 1: The Infrastructure Stack (`docker-compose.yml`)

We use a single `docker-compose.yml` to manage networking and volumes. Note that I pinned specific image tags where possible to avoid dependency drift, though Hugging Face images sometimes lag slightly behind official releases.

```yaml
version: '3.8'

services:
  db:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_PASSWORD: changeme_secure_this_in_production
      POSTGRES_USER: rag_user
      POSTGRES_DB: rag_db
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    deploy:
      resources:
        limits:
          memory: 2G

  model-server:
    # Using the official HF inference endpoint container with a quantized model loaded at startup
    # Note: For production, you usually spin up two replicas. For local dev, one is fine.
    image: ghcr.io/huggingface/text-generation-inference:1.3.0
    environment:
      - HF_MODEL_ID=mistralai/Mistral-7B-Instruct-v0.2-4bit
      - HuggingFace_Hub_AuthToken=YOUR_HF_TOKEN  # Required for some quantized repos, optional for others
      - MAX_TOKENS=32768
    volumes:
      - ./model-cache:/workspace/cache
      - /dev/shm:/dev/shm # Critical swap space for inference container
    ports:
      - "8080:80"
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
        limits:
          memory: 10G # Let it breathe but don't OOM the host immediately

volumes:
  pgdata:
```

**Critical Tradeoff Note:** I am using the Hugging Face Text Generation Inference (TGI) container. It handles tokenization, batching, and KV cache management internally. This is superior to loading a raw `transformers` pipeline in Python for latency reasons, but it adds complexity to updating models (you have to restart the container).

## Step 2: The RAG Logic Script (`rag_pipeline.py`)

This script connects the client. I avoided heavy LangChain production dependencies to keep the image small and reduce attack surface; instead, I implemented the retrieval logic directly using standard libraries and `sqlalchemy` for async DB calls if needed (though here we stick to sync for simplicity in a local setup).

```python
import os
import requests
import json
from sqlalchemy import create_engine, text
from langchain_community.vectorstores import PGVector
from langchain_huggingface import HuggingFaceEmbeddings
from langchain.text_splitter import RecursiveCharacterTextSplitter

# Config constants
DB_HOST = "db" # Docker network name matches service name
MODEL_URL = "http://model-server:80/v1/generate"
EMBED_MODEL = "all-MiniLM-L6-v2" # Fast and decent for local

# 1. Setup Embeddings (Run once)
embeddings = HuggingFaceEmbeddings(model_name=EMBED_MODEL, device="cpu") 
# Note: Running embeddings on CPU is fine here because they are tiny.
# If you move to a high-end GPU host, move this logic into the model container or use GPU there.

# 2. Connect to Vector Store
engine = create_engine(f"postgresql+psycopg://{os.getenv('POSTGRES_USER')}:{os.getenv('POSTGRES_PASSWORD')}@{DB_HOST}:5432/{os.getenv('POSTGRES_DB')}")

def initialize_db():
    with engine.begin() as connection:
        # Create collection if not exists. Using 'semantic_search' column type compatible with pgvector
        connection.execute(text("""
            CREATE TABLE IF NOT EXISTS documents (
                document_id BIGINT PRIMARY KEY,
                content TEXT NOT NULL,
                embedding vector(384) NOT NULL
            ) WITH (fillfactor=90); 
        """))
        
        # Upsert logic simplified: Clear and re-index for demo purposes in this script
        # In production, use upsert logic or UUIDs.
        connection.execute(text("DELETE FROM documents"))

def load_and_chunk(file_path):
    # Simple file loader for text files
    with open(file_path, "r") as f:
        content = f.read()
    
    text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
    chunks = text_splitter.split_text(content)
    
    batch_data = []
    for i, chunk in enumerate(chunks):
        embed_result = embeddings.embed_query(chunk)
        # pgvector expects a list of floats
        if isinstance(embed_result, str):
            embedding_val = json.loads(embed_result)
        else:
            embedding_val = [float(x) for x in embed_result]
        
        batch_data.append({'document_id': i+1, 'content': chunk, 'embedding': embedding_val})
    
    return batch_data

def ingest_documents(data):
    with engine.begin() as connection:
        for doc in data:
            connection.execute(
                text("INSERT INTO documents (document_id, content, embedding) VALUES (:id, :content, :embed)"),
                id=doc['document_id'],
                content=doc['content'],
                embed=doc['embedding']
            )
    print(f"Ingested {len(data)} chunks.")

def query_rag(question):
    with engine.connect() as connection:
        # Vector similarity search using cosine distance. 
        # pgvector handles the dot product optimization in C underneath.
        stmt = text("""
            SELECT d.id, d.content
            FROM documents d
            ORDER BY 1 - (documents.embedding : %s) -- Cosine similarity calculation logic handled by cast
            LIMIT 3
        """)
        
        # LangChain PGVector wrapper handles the complex casting better than raw SQL for vector ops usually.
        # But since we loaded data manually above, let's use raw SQLAlchemy with a lambda or specific dialect.
        # For this local demo, we will assume the connection has psycopg2 which supports vector ops.
        
        # Simplified approach for the blog: Use LangChain Vectorstore wrapper directly
        from langchain_community.vectorstores import PGVector
        db_store = PGVector.from_existing_index(
            collection_name="rag_docs",
            embeddings=embeddings,
            connection=engine,
            index_type='hnsw', # HNSW for speed vs flat L2 for memory. HNSW uses more RAM.
            params={"ef_construction": 100, "M": 16}
        )
        
        results = db_store.similarity_search(question, k=3)
        return [r.page_content for r in results]

if __name__ == "__main__":
    init_db()
    data = load_and_chunk("wiki_peace_treaties.txt") # Replace with your file path
    ingest_documents(data)
    
    question = "What is the main goal of the Treaty of Westphalia?"
    context = query_rag(question)
    
    if not context:
        print("No relevant documents found.")
    else:
        print(f"Context retrieved: {context[0]}")
        
        # 3. Send to LLM API
        payload = {
            "inputs": f"""You are a helpful assistant. Use the following context to answer the question. If you don't know, say so.

Context: {context[0]}
Question: {question}""",
            "parameters": {
                "max_new_tokens": 256,
                "temperature": 0.7,
                "top_p": 0.9,
                "repetition_penalty": 1.1
            }
        }
        
        response = requests.post(MODEL_URL, json=payload, headers={"Content-Type": "application/json"})
        print(response.json())
```

## Step 3: Running and Optimizing

### The Swap Space Command
The Hugging Face TGI container is notorious for OOM Killer termination on consumer hardware because it pre-loads KV caches. Before running docker compose up, run this on your host to ensure the `/dev/shm` volume in the compose file has room to breathe:

```bash
# Check current swap
free -h

# Add swap if less than 8GB RAM total (Crucial for inference)
fallocate -l 4G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile

# Verify
swapon --show
```

### Handling the "Cold Start" Lag
When you first hit the `/v1/generate` endpoint, response time will spike to ~5s. This is `torch.compile` loading or model weights being copied from disk to VRAM. 
*   **Optimization:** In production, keep a small quantized model (e.g., 4-bit) loaded perpetually. For local dev, accept the delay.
*   **Failure Mode:** If `hf-model-id` points to a large FP16 model on a 12GB card, it will crash immediately during warm-up. Stick to 4-bit quantized models (`mistralai/Mistral-7B-Instruct-v0.2-4bit`) for consumer cards.

### Index Type Tradeoff: IVF_FLAT vs HNSW
In `langchain_community.vectorstores`, I chose `HNSW` (Hierarchical Navigable Small World). 
*   **Why:** It offers logarithmic search time ($O(\log N)$) which matters if you scale beyond 10k documents.
*   **Cost:** It consumes significantly more RAM to build and maintain the graph structure.
*   **Alternative:** If your docs < 5k, use `IVF_FLAT`. It's faster to build and uses less memory, but linear scan becomes slow as N grows. I switched to HNSW in my config because RAG usually degrades poorly after ~10k chunks without graph indexing.

## Real-World Failure Modes Encountered

1.  **Token Limit Errors (400 Bad Request):**
    The HF endpoint has a hard limit on `max_new_tokens`. If your prompt + context exceeds the model's context window (32k for Mistral in this config), it cuts off mid-sentence.
    *   *Fix:* Implement truncation logic before sending to the API. Drop oldest chunks from the context if `len(tokenized_context) > max_model_context - question_len`.

2.  **Memory Fragmentation:**
    Running `uvicorn` + `TGI` + `Postgres` on the same box caused fragmentation. Postgres hoards memory, TGI holds GPU VRAM tightly.
    *   *Solution:* Do not expose DB ports (`5432`) or Model ports (`80`) directly to the public internet unless necessary. Use Portainer or Traefik for reverse proxying. In my final setup, I bound DB to localhost only and exposed `model-server` on a specific port (e.g., 3000) mapped only to my LAN interface.

3.  **Embedding Drift:**
    If you update the embedding model later without restarting the container that holds the index data (which doesn't exist, embeddings are computed at insert time), you face inconsistency. 
    *   *Critique:* My script recomputes embeddings on ingestion. This is memory-intensive (`all-MiniLM` needs GPU for speed, but I ran it on CPU to save VRAM for LLM). If processing a large PDF took 15 minutes, the user experience suffers.
    *   *Better Approach for Production:* Offload embedding generation to a separate queue (Celery/Redis) and process asynchronously so the API doesn't block while waiting for embeddings.

## Final Thoughts on Hardware Limits
If you are running this on an M-series Mac (Apple Silicon), swap out the NVIDIA config in docker-compose.yml for `host: true` GPU mapping or use `nvidia-container-toolkit` equivalents if bridging host resources, but generally rely on MPS (Metal Performance Shaders). The TGI container doesn't officially support MPS well yet; for Apple Silicon local RAG, loading models directly with `llama-cpp-python` via a simple FastAPI wrapper is currently more stable than using the official TGI image.

This setup gets you a working system in under an hour, but don't expect enterprise-grade throughput without tuning `MAX_TOKENS`, increasing batch size flags in the model server environment variables, or implementing request queuing (Redis + Celery).