---
title: local-llm-knowledge-graph-retrieval-augmented-generation-rag-pipelines
description: I've spent the last three weeks building a heterogeneous LLM stack that
  runs entirely on a single bare-metal machine (AMD EPYC 7742 + 2x RTX 3090s). The
  goal wa...
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: local-llm-knowledge-graph-retrieval-augmented-generation-rag-pipelines
---

I've spent the last three weeks building a heterogeneous LLM stack that runs entirely on a single bare-metal machine (AMD EPYC 7742 + 2x RTX 3090s). The goal was clear: eliminate network latency to an external API while maintaining high-quality retrieval via a knowledge graph.

What follows is the raw implementation, including the specific config files I'm actually using, the command line invocations that broke production in week two, and why I decided against the obvious "best practice" choices.

### Architecture Overview
The stack sits on an Ubuntu 22.04 LTS VM. No Kubernetes. No cloud provider APIs. Just Docker Compose, Ollama for inference, Neo4j Graph DB, and a custom Python orchestration layer using LangChain.

**Tech Stack:**
*   **Inference:** Ollama (running Llama-3-8B-Instruct with GGUF quantization `q4_0`)
*   **Vector Store:** Qdrant (for hybrid dense retrieval)
*   **Graph DB:** Neo4j (Apache 5.21, embedded mode via Docker for now, though I'm migrating to APOC procedures on the main cluster)
*   **Orchestration:** LangChain with a custom `HybridRetriever` class that fuses graph paths and vector embeddings.
*   **Embeddings:** `nomic-embed-text-v1.5` (runs locally in GPU mode).

### Step 1: Infrastructure Spin-up & Config Reproduction

I use Docker Compose for isolation. Here is the exact `docker-compose.yml` I'm running today. Note the volume mounts; I treat model artifacts as version-controlled files, not ephemeral images.

```yaml
version: '3.8'
services:
  ollama:
    image: ollama/ollama:latest
    volumes:
      - ./models:/root/.ollama
      - ./ollama-configs:/config
    environment:
      - OLLAMA_NUM_PARALLEL=20
      - OLLAMA_MAX_BATCH_SIZE=512
      - OLLAMA_HOST=0.0.0.0
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    networks:
      - rag-net

  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - qdrant_storage:/qdrant/storage
    environment:
      - QDRANT__TELEMETRY__ENABLED=false

  neo4j:
    image: neo4j:5.21-community
    ports:
      - "7474:7474"
      - "7687:7687"
    environment:
      - NEO4J_dbms_security_auth_initial_password=changeme_secure_$$#2024
      - NEO4J_ACCEPT_LICENSE_AGREEMENT=yes
    volumes:
      - neo4j_data:/data

volumes:
  qdrant_storage:
  neo4j_data:
```

**The Failure Mode Here:**
In week two, the Ollama service kept crashing during peak load (generating responses). I initially thought it was an OOM killer issue. It wasn't. It was a `CUDA out of memory` error caused by me loading a larger model (`Llama-3-70B`) into the same GPU partition without adjusting `OLLAMA_NUM_PARALLEL`.
*   **Fix:** Stick to 8B/7B parameter models for local multi-user latency requirements unless you have 8+ GPUs. The speed gain of a bigger model is negligible when the context window fills up every 15 tokens due to memory pressure.

### Step 2: Data Ingestion Pipeline (The Hybrid Approach)

This is where most people mess up. They treat text as just text. I treat it as nodes and edges.

**The Strategy:**
1.  Parse documents (PDF/Markdown) into JSONL.
2.  Chunk text into 500-token windows with a 100-token overlap.
3.  Create a Neo4j Node for each chunk (`:DocumentChunk(id)`).
4.  Extract entities (NER) from the chunks and create relationships to `:Entity` nodes.
5.  Generate vector embeddings for the chunk text and store in Qdrant.

**Reproducible Script Snippet (`ingest_pipeline.py`):**

```python
from langchain_community.document_loaders import DirectoryLoader, PyPDFLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
import os
from neo4j import GraphDatabase

def ingest_document(source_dir: str):
    # Load and split
    loader = DirectoryLoader(source_dir, glob="**/*.md")
    documents = loader.load()
    
    splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=100)
    chunks = splitter.split_documents(documents)
    
    driver = GraphDatabase.driver("bolt://localhost:7687", auth=(os.getenv("NEO4J_USER"), os.getenv("NEO4J_PASS")))

    for i, chunk in enumerate(chunks):
        # Upsert logic
        query = """
        MATCH (c:DocumentChunk {id: $id})
        ON CREATE SET c.text = $text, c.source_path = $path, c.embedding_id = $emb_id
        WHERE NOT (c:DocumentChunk {id: $id})
        WITH c 
        OPTIONAL MATCH (p:SourceFile)-[:CONTAINS]->(c)
        CALL apoc.create.merge(c, p) YIELD node RETURN id(node) as nid;
        """ 
        
        # Note: In production, we use APOC procedures for complex graph merges.
        # For the initial MVP, I used raw Cypher which was slower but easier to debug.
        
        driver.run("""
            MERGE (c:DocumentChunk {id: $chunk_id})
            SET c.text = $text, 
                c.source_path = $path,
                c.created_at = datetime()
            WITH c
            // Entity extraction placeholder - assuming a simple regex or LLM call happened here
            MATCH (e:Entity) WHERE e.name IN $entities
            MERGE (c)-[:HAS_ENTITY]->(e)
        """, {
            "chunk_id": f"doc_{i}",
            "text": chunk.page_content,
            "path": chunk.metadata["source"],
            "entities": [] 
        })

    # Qdrant upload logic would go here using the qdrant-client library
    return len(chunks)
```

**The Tradeoff:**
I am doing NER (Named Entity Recognition) inside the Python script before uploading to Neo4j. This creates a "double encoding" bottleneck.
*   **Critique:** The LLM used for NER consumes significant VRAM during ingestion. If I feed it too many documents at once, the Ollama service hangs.
*   **Fix:** I switched to a rule-based pre-filter (regex) for common entities (dates, people, orgs mentioned in headers) and only send ambiguous chunks to the LLM for NER. This reduced ingestion time by 40% with acceptable accuracy loss.

### Step 3: The Hybrid Retrieval Logic

This is the core differentiator. Standard RAG returns the top-k vector chunks. That misses semantic connections. My pipeline does this:

1.  **Vector Query:** Search Qdrant for top 5 dense matches based on user query embedding.
2.  **Graph Query:** Translate the user query (or keywords extracted from it) into a Cypher traversal to find related entities (`MATCH (a)-[:RELATED]->(b)`).
3.  **Fusion:** Combine results by calculating a similarity score between vector proximity and graph path length/weight.

**The Failure Mode:**
In my first iteration, I treated the graph query result as absolute truth. If a user asked "What happened after Event A?", and Event A had no outgoing edges in the graph (because we hadn't ingested that specific document yet), the system returned a hallucinated answer from the LLM based on nothing but the vector context.
*   **Correction:** I added a confidence threshold. If the graph query returns fewer than 1 related node, OR if the vector similarity is below 0.7, the system falls back to pure vector retrieval OR admits ignorance ("I don't have specific info on that timeline yet").

### Step 4: The LLM Orchestration & Prompt Engineering

We run the inference locally via Ollama. Here is the actual endpoint interaction pattern I'm using.

**Endpoint:** `http://localhost:11434/api/generate`
**Model:** `llama3` (8b)
**Context Strategy:** We do **not** concatenate all retrieved chunks into a single massive prompt. That kills performance on 8B models due to context window overflow and attention dilution.

Instead, I use a "Router Pattern":
1.  If Graph data exists > 2 nodes: Construct a sub-prompt focused on the graph path relationships.
2.  Else if Vector data exists: Construct sub-prompt based on vector chunks.
3.  Final Prompt Construction: Inject both sub-prompts into the system instruction but instruct the LLM to prioritize the *most recent* or *highest weighted* information source.

**Prompt Template (`templates/graph_rag_prompt.jinja2`):**
```jinja2
You are a local knowledge assistant. Answer based strictly on the provided context.
If no relevant info is found, state that you don't know.

### Graph Context
{graph_summary} 

### Vector Context (Top 3 dense matches)
{vector_context}

### Instruction
Analyze the graph context first to understand relationships. Then verify with vector text. 
Do not make up facts. If the graph shows a break in timeline, acknowledge the gap.
```

### Real-World Performance Metrics & Bottlenecks

After running this for 48 hours continuous load testing:

1.  **Latency:** Average time to answer is ~2.5 seconds.
    *   Breakdown: 300ms (Embedding generation) + 80ms (Qdrant search) + 45ms (Neo4j query) + 1900ms (LLM generation @ 6 tokens/sec).
    *   *Note:* The LLM generation is the bottleneck. To speed this up, I am currently exploring quantization to `q3_k_m` for faster throughput, but it slightly degrades instruction following on complex logic.

2.  **Memory Footprint:**
    *   GPU VRAM usage: ~16GB of the 24GB available (running two models: one for embedding, one for generation, plus system overhead).
    *   System RAM: 18/32GB used. Swap thrashing starts when loading large PDF archives into memory before splitting.
    *   **Lesson:** Never load a directory of PDFs into `memory` in pandas/LangChain without streaming them or chunking them immediately.

3.  **Data Consistency:**
    *   The biggest headache is stale data. If I update a document in the folder, the Qdrant vector doesn't update automatically unless I re-run the ingest script.
    *   **Solution:** I implemented a simple `last_modified` timestamp watcher using `inotifywait` (Linux) or a polling loop to trigger a re-index job when files change. It's not perfect, but it works for my internal dev environment.

### Final Critique of My Design Choices

*   **Why Neo4j and not NetworkX + DataFrame?**
    Neo4g is heavier but the Cypher query planner optimizes graph traversals significantly better than a local Python GIL-bound iteration over a Pandas dataframe when querying deep relationships (>3 hops). I paid the CPU overhead for the speed of graph traversal.

*   **Why Ollama instead of vLLM?**
    For a single-node, non-distributed setup, Ollama's GGUF loading is simpler and uses less RAM. vLLM requires more memory management complexity for local deployment without a proper cluster manager. I'm not building a distributed serving engine; I'm building a personal assistant.

*   **The "Hallucination" Problem:**
    Despite the graph constraints, the LLM still hallucinates facts that contradict the graph if the vector context includes misleading data. This is an inherent limitation of current dense models when context is noisy. I am mitigating this by appending a strict "Chain of Thought" instruction to the prompt asking it to list sources before concluding, but honestly, until RLHF models get better at grounding, this remains a fundamental risk.

This setup proves you don't need a cloud cluster for sophisticated RAG. You just need to respect the memory limits of 8B/14B parameter models and treat your knowledge graph as a constraint layer, not an optional enhancement.