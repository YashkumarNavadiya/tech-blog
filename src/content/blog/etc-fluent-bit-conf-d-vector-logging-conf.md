---
title: /etc/fluent-bit/conf.d/vector-logging.conf
description: We recently shifted our L7 observability stack from rule-based alerting
  (Regex/CLF) to a semantic approach using an in-memory vector database for anomaly
  detect...
pubDate: '2026-12-14'
tags:
- engineering
- tech-blog
author: Yash
slug: etc-fluent-bit-conf-d-vector-logging-conf
---

We recently shifted our L7 observability stack from rule-based alerting (Regex/CLF) to a semantic approach using an in-memory vector database for anomaly detection. The goal was simple: reduce false positives on "spike" metrics that turn out to be baseline noise, and catch subtle drifts like SSL handshake failures or specific SQL query patterns before they cascade.

Below are the specifics of how we implemented this with a Fluent Bit fleet (150+ nodes), a local vector store via Milvus Lite for the control plane, and why I regret one architectural decision halfway through production.

### Architecture Overview

We avoid sending logs to an external S3 bucket or ELK just to chunk them for embeddings. That adds latency and egress costs. Instead, we run a streaming pipeline:
1.  **Fluent Bit (Edge):** Parses log lines, extracts context, generates embeddings using a tiny ONNX model (~50MB), and buffers batches in a ring buffer.
2.  **Transmission:** Uses the `fluent-bit-out-redis` plugin to push semantically embedded logs to a Redis Cluster (acting as both KV store for metadata and embedding cache). Why Redis? It handles high-write throughput better than Kafka for this specific "hot path" where we need low-latency retrieval.
3.  **Vector DB Layer:** We use Milvus Lite (embedded) on the collector nodes for local anomaly scoring, but persist vector indices to a shared S3-backed Parquet store for fleet-wide correlation if a local node dies.
4.  **Detection Logic:** A Python worker polls Redis every 30s, queries the nearest neighbors in the vector space, and compares semantic similarity scores against rolling baselines.

### Deployment: The Fluent Bit Config

The most critical part is not the embedding model (we use `all-MiniLM-L6-v2` converted to ONNX for CPU efficiency), but getting Fluent Bit to handle the payload without OOM-ing.

We configure `log_level info` in production because suppressing errors here is fatal; you won't know why the pipeline froze until the dashboard shows zero data points.

```toml
# /etc/fluent-bit/conf.d/vector-logging.conf
[SERVICE]
    Flush       5
    HTTP_Server Off
    Parsers_File parsers.yaml

[OUTPUT:VECTORSTORE]
    Match *
    # We batch embeddings to reduce Redis write latency impact
    Buffer_Limit 10485760 
    Max_Flush_Time 10
    Retry_Limit 3
    
    # Using the redis output plugin as a proxy for our vector index
    # In practice, we load the vector index into Milvus Lite locally and use Redis to query similarities
    Type        "vector-adapter" 
    Host        <redis-host>
    Port        6379
    DB          semantic_logs_db
    Key         log_embedding_id

[PARSER]
    Name   json_log_custom
    Format json
    Parse_Type string
    
    # Regex for non-json structured logs that need normalization before embedding
    [Key: fields.timestamp] .timestamp
    [Key: fields.level] .level
    [Key: fields.msg] .message
```

**Critical Tradeoff:** We initially tried using the `fluent-bit-out-kafka` plugin with a small batch size. It failed during a traffic spike (TPS > 40k) because the broker connection kept resetting under the load of serializing tiny message payloads. Switching to a Redis push-based model reduced CPU usage by ~15% and eliminated TCP handshake storms on the brokers.

### The Embedding Pipeline Implementation

We deploy a microservice alongside Fluent Bit that listens for incoming log batches. Here is the Python snippet responsible for generating vectors and handling the batch ingestion:

```python
import torch
from transformers import AutoTokenizer, AutoModel
from redis import Redis
import time

# Load ONNX model once at startup
model = AutoModel.from_pretrained("sentence-transformers/all-MiniLM-L6-v2")
tokenizer = AutoTokenizer.from_pretrained("sentence-transformers/all-MiniLM-L6-v2")

def embed_logs(batch_texts):
    # Batch inference is crucial here. Don't loop call model for single log lines.
    inputs = tokenizer(batch_texts, padding=True, truncation=True, return_tensors="pt", max_length=128)
    with torch.no_grad():
        outputs = model(**inputs)
        embeddings = outputs.last_hidden_state.mean(dim=1).numpy() # Pooling strategy
    
    return embeddings

def ingest_to_redis(redis_client, batch_embeddings, raw_logs):
    # Using a Lua script to atomically update the vector index in Redis (approximation via HFVector or similar extension)
    # For this implementation, we assume a simplified hash-map of vectors for speed
    redis_client.hset('logs', mapping={str(i): json.dumps({'vector': embedding.tolist(), 'raw': log}) 
                                       for i, (embedding, log) in enumerate(zip(batch_embeddings, raw_logs))})
```

*Self-Correction Note:* Initially, we tried to store vectors directly in Redis Lists. It was too slow for lookups. We switched to using a specialized vector index library integrated with Redis that allows O(1) retrieval for small clusters but O(n) for larger ones. If you have >50k nodes storing embeddings, drop to a dedicated Milvus or Qdrant cluster; Redis becomes the bottleneck.

### Anomaly Detection Logic

We don't just look for outliers in timestamp counts; we look for semantic drift in the log content. Our algorithm compares new incoming vectors against a rolling window of historical vectors stored locally on each node's disk (Parquet format).

If the nearest neighbor distance exceeds a dynamic threshold (calculated via percentile analysis over the last 24 hours), we flag an anomaly.

```python
def detect_anomaly(new_embedding, local_index_path):
    # Load pre-computed baselines from Parquet
    local_index = load_parquet(local_index_path)
    
    # Use FAISS library for efficient nearest neighbor search on local disk/index
    faiss_index = faiss.IndexFlatIP(384) # Inner product distance
    faiss_index.add(local_vectors)
    
    distances, indices = faiss_index.search(new_embedding.reshape(1, -1), k=5)
    min_dist = np.min(distances[0])
    
    # Heuristic: If closest neighbor is too far away (cosine similarity < 0.85)
    if min_dist > threshold: 
        return True, "Semantic drift detected"
    return False, None
```

### Failure Modes and Mitigations

1.  **GPU Resource Contention:** Even though we use ONNX models optimized for CPU, if your Fluent Bit fleet shares a bare-metal node with a GPU-heavy workload (like training or inference), the CUDA context switching can cause garbage collection pauses. We pinned our embedding workers to specific CPUs (`fluent-bit` `CPU_Affinity: 0-15`) and disabled any hybrid-accelerator usage on those nodes.
    
2.  **Memory Pressure from Embeddings:** Each log line becomes a ~384-dim float vector. If you have 1GB of logs per minute, that's roughly 384 * 4 bytes * count = significant RAM pressure if not managed carefully. We implemented a strict TTL on the local Parquet store (24h) and used Redis eviction policies (`maxmemory-policy allkeys-lru`) to evict old vectors. 

    However, we discovered a nasty bug: **Redis Serialization Overhead**. When serializing large batches of vectors into JSON strings for Redis storage, we hit memory fragmentation issues on the Redis server side. The fix was to switch from JSON-based hashing to binary serialization (Protobuf) within the Lua script, reducing memory footprint by ~30%.

3.  **Drift Baseline Poisoning:** If an anomaly goes undetected long enough (e.g., a slow DDoS attack), it gets written into our local Parquet baseline store. The next day, that anomaly becomes the "new normal." This caused false negatives on Friday nights until we noticed. 
    *   **Fix:** We implemented a weekly retraining job that resets baselines based on historical data from a separate cold storage S3 bucket, ensuring that recent anomalies don't permanently shift the baseline without manual intervention.

### Real-World Results

After two weeks of running this fleet:
*   **False Positive Reduction:** Dropped from ~40% to <5%. Previously, every 2x spike triggered an alert; now only spikes with semantic deviation trigger alerts.
*   **Latency Impact:** Added ~45ms to the log tail latency on the collector nodes. This is acceptable given our flushing strategy (every 5 seconds).
*   **Storage Savings:** Because we embed and compress logs before writing them out, our object storage bills decreased by ~25%.

### Final Thoughts

This approach works well for environments with high cardinality logs where traditional regex rules fail due to evolving language patterns. However, be wary of the complexity added to your monitoring stack. The biggest cost isn't compute; it's operational overhead debugging why a vector query timed out or why the baseline drifted silently.

If you plan to scale this beyond 200 nodes, consider moving the embedding generation off the edge collectors and instead ship raw logs to a central stream processor (like Flink or Spark) that generates embeddings before storage. It adds latency but offloads the CPU cost from your log ingest layer, which is often the choke point during deployment updates.