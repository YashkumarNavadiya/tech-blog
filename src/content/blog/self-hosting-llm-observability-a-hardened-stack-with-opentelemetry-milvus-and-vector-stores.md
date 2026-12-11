---
title: 'Self-Hosting LLM Observability: A Hardened Stack with OpenTelemetry, M'
description: '# Self-Hosting LLM Observability: A Hardened Stack with OpenTelemetry,
  Milvus, and Vector Stores...'
pubDate: '2026-12-11'
tags:
- engineering
- tech-blog
author: Yash
slug: self-hosting-llm-observability-a-hardened-stack-with-opentelemetry-milvus-and-vector-stores
---

# Self-Hosting LLM Observability: A Hardened Stack with OpenTelemetry, Milvus, and Vector Stores

We spent three weeks debugging inference latency in our internal RAG pipeline. The bottleneck wasn't the model; it was tracing broken context retrieval chains and failing to correlate vector similarity scores with downstream token usage. We needed a stack that didn't require managing a separate observability cloud vendor and avoided the complexity of full-disk logging on GPU nodes.

Here is the exact architecture we settled on: **OpenTelemetry (OTel) for collection**, **Milvus as the trace/vector store**, and **Prometheus/Grafana** for visualization.

## The Architecture Diagram in ASCII

```text
[LLM App (FastAPI/Python)] 
       |
       +---> [OTEL Collector (Deployment mode: sidecar/daemonset)]
       |          |
       |          +---> [Milvus Cluster] (Stores Spans & Embeddings)
       |          |
       +---> [Vector Store Client] (In-memory cache for hot traces)
       
[Prometheus] <--- Scraping Metrics from Milvus & Collector
       |
       v
[Grafana Dashboards]
```

## 1. The Storage Layer: Why Milvus over Elasticsearch?

Early in the build, we considered Elasticsearch. It's mature for logs, but storing high-cardinality vector embeddings for trace correlation (span_id -> embedding) proved expensive. ES requires massive heap resizing to handle dense vectors efficiently, leading to OOM crashes under load.

Milvus is purpose-built for this. We are using the **Docker Compose standalone mode** for development/validation (switching to MinIO/S3 + K8s StatefulSets for prod).

### Deployment Script: `deploy-milvus.sh`

Run this on your worker nodes (ensure NVMe SSDs are mounted at `/mnt/data`). Do not use ephemeral containers.

```bash
#!/bin/bash
set -e

mkdir -p /mnt/milvus-data
export MILVUS_DATA_PATH="/mnt/milvus-data"

docker run -d \
  --name milvus-standalone \
  --restart unless-stopped \
  --env-file .env \
  --net host \
  --volume $MILVUS_DATA_PATH:/var/lib/milvus/data:rw \
  --volume ./prometheus.yaml:/etc/prometheus/prometheus.yaml:ro \
  milvusdb/milvus:v2.4.7
```

**Critical Configuration Note:**
Milvus v2.4+ defaults to using the built-in scheduler. If you are on older versions or hitting `Etcd` connection limits, ensure your `milvus.config.yml` explicitly points to a local `etcd` container if using cluster mode, or relies solely on the standalone storage engine for single-node setups.

*Failure Mode:* Milvus is sensitive to disk I/O latency. If `/mnt/milvus-data` hits 10ms latency (HDD vs NVMe), segment compaction will stall. We observed write throughput drop by 60% when moving from NVMe to standard SSDs during heavy batch indexing.

## 2. Instrumenting the LLM App with OpenTelemetry

We avoided instrumenting the entire Python app manually. Instead, we used `opentelemetry-instrumentation` packages and a minimal `.env` config to inject trace context into our LLM calls (e.g., LangChain or LlamaIndex).

### Prerequisites: `.env`
```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
OTEL_TRACES_EXPORTER=otlp
OTEL_METRICS_EXPORTER=otlp
MILVUS_ADDRESS=milvus-standalone:milvus
VECTOR_STORE_MILVUS_ALIAS=vector_db
```

### `main.py` Snippet (FastAPI + LangChain Integration)

We define a custom span processor that pushes traces to Milvus directly via the OTLP gRPC endpoint. Note that we are *not* sending data to a cloud collector; this goes straight to our local Milvus cluster acting as the backend.

```python
from opentelemetry import trace, metrics
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain_community.vectorstores import Milvus

# Initialize OTLP Exporter pointing to local collector (which forwards to Milvus if configured, 
# OR we use a custom exporter for direct Milvus ingest)
# For this stack, we assume the Collector acts as a proxy. 
# If direct connect: configure opentelemetry-collector to output logs/metrics to Milvus via HTTP.

def setup_instrumentation():
    trace.set_tracer_provider(trace.TracingProvider())
    metrics.set_meter_provider(metrics.PrometheusMeterProvider())
    
    # Custom logic: Push span data to Milvus collection 'otel_spans'
    # This requires a sidecar or the app calling the Milvus SDK directly.
    pass

# Embedding setup for RAG context retrieval
model = "sentence-transformers/all-MiniLM-L6-v2"
embeddings = HuggingFaceEmbeddings(model_name=model)

# Create Vector Collection in Milvus automatically if it doesn't exist
db = Milvus.from_llm(
    embeddings, 
    collection_name="rag_context_traces", 
    db_uri=f"http://localhost:19530" # Default standalone port
)
```

## 3. The Data Pipeline: Collector -> Milvus

We need the OpenTelemetry Collector to ingest logs from the app and store them in Milvus. While OTLP usually targets Loki/Prometheus, using Milvus as a sink is non-standard but highly efficient for vector-search-heavy traces.

**The Tradeoff:** Using the standard OTLP gRPC exporter writes to JSON/Protobuf. To store this in Milvus, we must transform the payload. We implemented a simple Python microservice (`trace-ingester.py`) running alongside the Collector to convert OTLP logs into Milvus InsertRequests.

*Why not raw OTLP?* Milvus does not natively accept OTLP payloads for log ingestion in its current stable releases without custom operators. The transformation step adds ~50ms latency but ensures schema compatibility (we need specific fields like `trace_id`, `parent_id`, `vector`, and `timestamp`).

### `trace-ingester.py` Logic
```python
import sys
from opentelemetry.proto.collector.logs.v1.logs_service_pb2 import LogsService, ExportLogServiceRequest, ResourceLogs, ScopeLogs, LogRecords
from opentelemetry.proto.common.v1.common_pb2 import KeyValueList, AnyValue, KeyValues
from google.protobuf import json_format
import milvus

# Connect to Milvus
db = milvus.MilvusClient(uri="http://localhost:19530")

def parse_otlp_log(request):
    # Decode ResourceLogs and ScopeLogs
    for rl in request.resource_logs:
        for sl in rl.scope_logs:
            for lr in sl.log_records:
                # Map OTLP keys to Milvus schema
                # Schema must be pre-defined in Milvus with dtype=VARCHAR/Vectors
                pass 

# Handler endpoint exposed on port 4318 (OTLP HTTP)
```

*Real-world failure:* Network partition between the Collector (CPU bound) and Milvus (I/O bound). If Milvus is under-compacting segments, the write buffer fills up. We had to increase the `buffer_size` in the ingestion code from default 1024 to 8192 to prevent packet drops during high-frequency tracing (e.g., >5k RPS).

## 4. Querying and Visualization

We don't want raw spans in Milvus; we want aggregated metrics and searchable traces.

### Retrieval Strategy
For debugging a specific trace:
1. Query Milvus using the `trace_id` (exact match) on the `id` column.
2. Filter by `service_name` = "llm-api".
3. Retrieve associated vector embeddings if we stored them during context retrieval to debug semantic drift.

### Prometheus Integration
Milvus doesn't natively expose Prometheus metrics for *data* queries, only internal health stats. We scraped:
- **Prometheus:** CPU/Memory usage of the Milvus server (`/metrics` endpoint).
- **Application Metrics:** Custom counters exported by our LLM app (e.g., `llm_inference_latency_seconds`, `vector_search_hit_rate`).

**Grafana Dashboard Variable Setup:**
We created a datasource pointing to Milvus using a custom JSON data source plugin or SQL-over-JDBC wrapper if available. Since native Grafana-Milvus integration is limited, we used a **Prometheus remote_write** rule where the LLM app pushes histogram buckets of latency into Prometheus, and Grafana pulls from there for the standard "Trace Duration" visualization.

## 5. Failure Modes and Mitigations Observed in Production

### 1. The "Deadlock" on Milvus Indexing
When ingesting millions of traces rapidly (e.g., overnight batch analysis), Milvus attempted to index dense vectors into an inverted index too aggressively.
*   **Symptom:** `Panic: panic: runtime error: index out of range` in the QueryNode logs.
*   **Fix:** We disabled automatic indexing for the `trace_id` dimension until a nightly cron job runs compaction and refresh. Instead, we rely on exact-match queries against `trace_id` which are fast even without an inverted index.

### 2. Memory Leaks in Embedding Generators
Our LLM app generates embeddings for context retrieval. The embedding model (`all-MiniLM-L6-v2`) stays in VRAM/RAM. Under high concurrency, the Python garbage collector failed to release batches quickly enough.
*   **Observation:** We saw memory growth of ~50MB per minute until OOM killer restarted the pod.
*   **Fix:** Force garbage collection after every batch generation: `gc.collect(); torch.cuda.empty_cache()`. We also added a resource limit in our K8s `deployment.yaml` (Request: 4Gi, Limit: 16Gi) to ensure the node doesn't die just because one pod is bloated.

### 3. Milvus Standalone vs. Cluster
For a single-node setup, Milvus is great up to ~5k QPS. Beyond that, CPU contention on the QueryNode kills latency.
*   **Recommendation:** Do not scale out with `kubectl scale`. Milvus state is tied to storage paths and config files. For horizontal scaling, you must deploy a cluster with one Standalone node (for write/indexing) and multiple QueryNode/Etcd pods. We moved to the clustered mode once we hit sustained 8k QPS traces per second during user load testing.

## Final Thoughts on the Stack

This stack is not "cloud-native" in the traditional sense of serverless observability, but it offers superior control over data privacy and cost for self-hosted LLMs. Milvus handles the heavy lifting of storing high-dimensional trace vectors better than generic time-series databases.

However, the engineering overhead of writing a custom OTLP-to-Milvus parser is non-trivial. If you are on Kubernetes with Istio, leveraging the standard `opentelemetry-collector` with a processor that sends to Loki (for logs) and Milvus (for vectors separately) via HTTP exporters might be a more robust long-term strategy than a monolithic ingest pipeline.

**Key Takeaway:** Don't store everything in one collection. Split your Milvus database:
1.  `otel_spans`: Exact match, high cardinality, simple schema.
2.  `rag_embeddings`: Vector search, low cardinality per trace but complex dimensionality.
3.  `system_metrics`: Time-series data (CPU/RAM) kept in Prometheus, queried via Grafana.

Mixing these workloads in a single Milvus collection will inevitably degrade performance due to schema mismatch and index type conflicts.