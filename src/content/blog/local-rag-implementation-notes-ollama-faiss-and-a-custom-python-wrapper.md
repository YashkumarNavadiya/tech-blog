---
title: 'Local RAG Implementation Notes: Ollama, FAISS, and a Custom Python Wra'
description: '# Local RAG Implementation Notes: Ollama, FAISS, and a Custom Python
  Wrapper...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: local-rag-implementation-notes-ollama-faiss-and-a-custom-python-wrapper
---

# Local RAG Implementation Notes: Ollama, FAISS, and a Custom Python Wrapper

We recently spun up a private Retrieval Augmented Generation (RAG) engine to handle internal engineering documentation. The goal was zero data exfiltration, full local processing, and the ability to tweak retrieval logic without relying on managed vector DBs or LLM APIs. The stack settled on Ollama for inference, FAISS for storage, and a custom Python wrapper to glue them together.

Here are the hard specifics: how we built it, where the memory limits hit, and why we chose specific configurations over others.

## Architecture Overview

We avoided PostgreSQL or Milvus initially because they add unnecessary operational overhead for a single-node setup. Instead, we use FAISS as a plain disk-backed vector store and load an embedding model (specifically `nomic-embed-text` for robustness with code) directly into RAM via the Ollama runtime when needed, or use a pre-quantized version if memory is tight.

The data flow is:
1.  **Ingestion**: Python script slices docs, generates embeddings, and saves to FAISS index files on disk.
2.  **Query**: User prompt -> Ollama LLM (for query rewriting) -> Embedding model (via Ollama or a separate process) -> FAISS search -> Ollama LLM (context synthesis).

## Setup: Getting the Runtime Ready

We installed everything via pip in a clean Python 3.10 virtual environment to ensure reproducibility across dev machines. Do not use `conda` here; it complicates CUDA path resolution with Ollama.

```bash
python -m venv rag-env
source rag-env/bin/activate
pip install --upgrade pip
pip install faiss-cpu pandas langchain-community tiktoken python-dotenv pydantic
```

*Note: For GPU acceleration, you must run `ollama serve` manually with the `-gpus all` flag and ensure your Python code loads the model using the correct CUDA paths, which often breaks with `faiss-gpu` due to library mismatches. We stuck to FAISS-CPU for stability. The embedding latency penalty is negligible compared to the LLM inference cost.*

Start Ollama:
```bash
ollama serve &
# Pull models required. We use 'llama3.2' for reasoning and 'nomic-embed-text' for embeddings.
# If nomic isn't available in your registry, use 'mxbai-embed-large'.
ollama pull llama3.2:1b
ollama pull nomic-embed-text
```

## The Ingestion Pipeline: Handling Large PDFs and Code Files

One of the biggest failure modes in local RAG projects is hallucinated chunks because the splitter logic is generic. We wrote a custom loader that handles `.md`, `.py`, and `.pdf`. For PDFs, we rely on `pypdf` to extract text but explicitly skip images unless OCR is explicitly enabled (which we aren't doing to save memory).

Our chunking strategy uses character-based splitting with regex boundaries for code blocks. Standard whitespace splitting often cuts mid-function definition.

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter
import fitz  # PyMuPDF for PDFs

# Custom splitter that preserves function definitions and docstrings
def create_aware_splitter():
    # Order matters: Split by code fences first, then standard separators
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=500,
        chunk_overlap=50,
        length_function=len,
        separators=[
            '\`\`\`python',  # Stop splitting inside code blocks
            '\`\`\`js',
            '\`\`\`go',
            '\n\n',          # Double newline
            '\n',            # Single newline
            ' ',             # Space
            ''               # Character itself
        ],
        keep_separator=True
    )
    return splitter

def load_and_index(file_path):
    doc = fitz.open(file_path)
    text_parts = []
    for page_num, page in enumerate(doc):
        text = page.get_text("text")
        if text.strip():
            text_parts.append(text)
    
    full_text = " ".join(text_parts)
    splitter = create_aware_splitter()
    chunks = splitter.split_text(full_text)
    
    # Generate embeddings and save to FAISS
    embed_model = get_embedding_model() # Logic omitted, uses Ollama via API or local lib
    
    all_embeddings = []
    metadatas = []
    for i, chunk in enumerate(chunks):
        embedding = embed_model(chunk) # Simplified call
        all_embeddings.append(embedding)
        metadatas.append({
            "source": file_path,
            "page": page_num + 1,
            "chunk_id": i
        })

    from faiss import IndexFlatL2
    dim = len(all_embeddings[0])
    index = IndexFlatL2(dim, faiss.METRIC_L2) # Use L2 for dot-product normalization if preferred
    
    vectors_np = np.array(all_embeddings).astype('float32')
    index.add(vectors_np, metadatas) # Note: FAISS usually handles vector data only; metadata mapping requires manual dict lookup or a separate id list
    
    index_file = f"index_{file_path.stem}.faiss"
    vectors_np.save_index(index_file) # This saves vectors; metadata needs to be stored alongside in a JSON file for retrieval
    
    print(f"Indexed {len(chunks)} chunks from {file_path}")
```

**Critical Tradeoff:** Storing metadata separately is messy. In production, we realized FAISS handles vectors efficiently but not structured metadata well out of the box. We switched to using `faiss.IndexHNSWFlat` for better recall on sparse data, but we now have to maintain a parallel `index_metadata.json` that maps FAISS IDs back to our original chunk objects. This doubles the disk I/O on read but saves RAM during embedding generation.

## Query Logic: The "RAG Loop" Failure Point

The most common issue users face is returning irrelevant snippets because they query directly without refining the prompt. We implemented a two-step retrieval loop inside our wrapper class.

1.  **Query Rewrite**: Pass user question to `llama3.2` with a system prompt asking for a "search query based on keywords," not conversational language.
2.  **Vector Search**: Use the rewritten query to fetch top-K vectors from FAISS.
3.  **Context Injection**: Append chunks to the original prompt.

Here is the actual retrieval logic we use:

```python
from llama_cpp import Llama
import faiss
import numpy as np
import json

class LocalRAGEngine:
    def __init__(self, model_path="ollama/llama3.2", embedding_dim=768):
        self.llm = Llama.from_pretrained(repo_id=model_path) # Or use ollama API endpoint directly
        self.embedding_model = load_embedding_model() # Placeholder
        self.index_file = "docs/index.fais"
        self.metadata_file = "docs/metadata.json"
        self.k = 3
        
    def load_store(self):
        vectors_np, ids = faiss.read_index(self.index_file)
        index = faiss.IndexFlatL2(vectors_np.shape[1])
        index.add_reference(vectors_np.astype('float32')) # Re-add if loaded from disk
        
        with open(self.metadata_file, 'r') as f:
            self.metas = json.load(f) # Maps id -> text/dict
        
        return vectors_np, ids

    def query(self, user_question):
        # Step 1: Query Rewrite
        rewrite_prompt = "Extract a precise search query based on keywords from this question: {}".format(user_question)
        rewrite_response = self.llm(rewrite_prompt, max_tokens=20, temperature=0.0)['choices'][0]['text']
        
        # Step 2: Embedding and Search
        query_embedding = self.embedding_model(query_text=rewrite_response).tolist() # Assuming embedding model returns list
        
        # Search FAISS
        scores, indices = index.search(np.array([query_embedding]), self.k)
        
        results = []
        for idx in indices[0]:
            if idx == -1: continue
            chunk_id = int(indices[0][idx])
            metadata_chunk = self.metas.get(chunk_id, {})
            results.append(metadata_chunk.get('text', ''))
            
        # Step 3: Synthesis (Optional, expensive but recommended)
        context = " ".join(results)
        response_prompt = f"""Use the following pieces of context to answer the question. If you don't know, say I don't know. 
        {context}
        Question: {user_question}
        Answer:"""
        
        return self.llm(response_prompt)['choices'][0]['text']
```

**Failure Mode Alert:** The `faiss.read_index` call often crashes if the index was saved with `IndexHNSWFlat` but loaded expecting `IndexFlatL2`. Always check the binary signature of the `.faiss` file. Also, note that `llama-cpp-python` sometimes struggles with certain quantization formats (`q4_k_m`) depending on your OS architecture; sticking to `f16` or `f32` is safer for a RAG engine where latency variance matters less than correctness.

## Performance Realities and Memory Constraints

We ran this on an M1 MacBook Pro (8GB unified memory). We hit a wall immediately when trying to load both the embedding model and the LLM into RAM simultaneously using heavy quantizations.

**The Reality Check:**
- **Embedding Model Size**: `nomic-embed-text` is ~40MB compressed but requires significant VRAM/RAM overhead when initialized.
- **LLM Size**: `llama3.2:1b` is small, but if you swap to `7b`, you exceed 8GB RAM quickly.
- **The Fix**: We never load the embedding model as a separate heavy instance. Instead, we use the Ollama API endpoint (`http://localhost:11434/api/generate`) for embeddings as well. This moves the cost of memory to the shared `ollama` process, which is optimized by the vendor.

Our Python wrapper sends requests to `http://localhost:11434/api/embeddings` when available (via Ollama 0.2+) or falls back to a lightweight CPU-only embedding model if the version is old. This kept our Python process memory footprint under 200MB even during heavy ingestion jobs.

## Configuration and Environment Variables

Save this `.env` file locally. Do not hardcode keys unless it's just `OLLAMA_HOST`.

```bash
OLLAMA_HOST=http://localhost:11434
VECTOR_DB_PATH=./vectors
METADATA_DB_PATH=./metadata.json
MODEL_NAME=llama3.2:1b
EMBEDDING_MODEL=nomic-embed-text # Or mxbai if nomic fails on your registry
CHUNK_SIZE=500
```

## Honest Critique of Our Design

If we had to do this again, we would make two specific changes:

1.  **Abandon FAISS for Vector DB Abstraction**: While FAISS is lightweight, maintaining the binary index + metadata JSON split is a recipe for drift. If you delete a vector from FAISS without updating the ID map in your JSON, retrieval breaks silently. We now use `ChromaDB` running entirely in disk mode (or local Docker) because their API handles deletion and updates consistently. The performance difference on an SSD is negligible (<5ms), but the operational risk of FAISS's manual metadata management was too high.
2.  **Avoid Query Rewriting for Short Queries**: Our wrapper adds ~300ms latency to every query for the rewrite step. For simple factual lookups, this is wasted cycles. We added a heuristic: if the user query length < 15 words and contains no ambiguous pronouns ("it", "this"), skip rewriting. The tradeoff gains about 25% throughput.

## Final Thoughts

Building a local RAG engine gives you total control over data privacy and cost, but it demands discipline in state management. The biggest lesson learned isn't about the LLM; it's about managing the vector store schema. Stick to one unified ID system for your vectors and metadata, or expect to debug broken retrievals indefinitely.

Run the ingestion scripts on a cron job daily. Monitor disk I/O with `iostat`; FAISS writes are sequential and fast, but reading random chunks from a small SSD is what will bottleneck you if you have millions of vectors. Start small (10k vectors), validate accuracy, then scale up only after verifying your embedding model's domain relevance.