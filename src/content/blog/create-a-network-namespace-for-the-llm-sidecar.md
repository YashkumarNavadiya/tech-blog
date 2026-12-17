---
title: Create a network namespace for the LLM sidecar
description: We've been pushing Splunk heavyweight indexers (HWIs) to summarize 30-day
  logs using local LLMs to cut storage costs and reduce downstream S3 egress. It sounds...
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: create-a-network-namespace-for-the-llm-sidecar
---

We've been pushing Splunk heavyweight indexers (HWIs) to summarize 30-day logs using local LLMs to cut storage costs and reduce downstream S3 egress. It sounds clean in theory: process locally, drop the summary, let retention policies run on the raw data for compliance only if needed. In practice, we found that "local" on an HSI node with 256GB RAM and a local SSD is often slower than batching to a remote GPU cluster, but it does save us from network congestion during peak ingestion windows.

Here are the exact implementation notes, configs, and failure modes we encountered while building this pipeline using OpenAI's Ollama endpoint (or a self-hosted Llama-3-via-grpc) directly on the `heavyweight_indexer` process.

### The Architecture Overview
The goal is to run an LLM container or binary sidecar on the same node as the Splunk HSI. When specific tags (e.g., `sourcetype="app_logs" eventtype="error_burst"`) are detected, Splunk triggers a local script that fetches events, sends them to the LLM, and writes the JSON summary back into a dedicated index or `_raw_summary` field.

**The Stack:**
*   **OS:** RHEL 9 / SUSE Linux Enterprise Server (SLES) 15 SP5
*   **Splunk Version:** 9.0.4 (or Enterprise Security)
*   **LLM Runtime:** Ollama (preferred for ease of management) or `vllm` via gRPC
*   **Orchestration:** Native Python script invoked by a custom Splunk Add-on or scheduled search job
*   **Hardware:** HWI with NVMe local cache, 512GB+ RAM

### Implementation Steps

#### 1. Isolate the LLM Runtime
Running an LLM inside the same OS instance as Splunk is risky due to memory pressure. We established a strict isolation layer using cgroups v2 or Docker with `memory_reservation`.

If using Ollama, we deploy it in a dedicated namespace:

```bash
# Create a network namespace for the LLM sidecar
ip link add type veth name v_llm_master v_llm_slave
ip link set v_llm_slave up
ip link set dev v_llm_slave master eth0  # Attach to existing interface

# Start Ollama with strict memory limits
docker run -d --name splunk-llm-sidecar \
    --net=host \
    --cpus="2" \
    --memory="16g" \
    --memory-swap="-1" \
    -v /opt/splunk/:/app/data:ro \
    -e OLLAMA_KEEP_LOADED=false \
    ollama/ollama:latest
```

*Critical Note:* We never mount the entire `/opt/splunk` into the container. The Splunk HSI uses raw file handles; mounting read-only allows reading specific event logs without interfering with Splunk's internal state or causing `open()` failures on shared files.

#### 2. The Trigger Mechanism
We did not rely on a simple scheduled search (`| schedule`) because ingestion spikes cause latency spikes in the scheduler itself. Instead, we used a custom input connector or an external watcher that queries the `_internal` metrics endpoint.

However, for pure reliability within Splunk, we built a Python script that acts as a "sink":

1.  **Monitor Queue:** A lightweight script monitors the `indexer_status` or a dedicated metric index for high cardinality events matching our tags.
2.  **Buffering:** Instead of processing event-by-event, we buffer up to 500 events (approx. 5MB) into a local SQLite database (`/tmp/llm_queue.db`) on the SSD. This is crucial; sending 10k events in one batch often hits the LLM's context window limits or token budget thresholds before truncation logic kicks in.

**The Summarization Logic:**
We extract the field `message`, `host`, and `timestamp`. We construct a prompt that forces JSON output to ensure parsability.

```python
# pseudo-code for the extraction script
prompt = f"""Analyze these log entries:
{input_text}
Output ONLY valid JSON with keys: 'summary', 'anomalies_detected' (bool), 'severity_score' (int).
Keep summary under 500 tokens."""
response = llama_client.generate(prompt)
```

#### 3. Writing Back to Splunk
The most common mistake is writing the result back to the same index without a new transaction ID, causing data corruption or duplicate events in Search Head Cluster (SHC) replicas.

We utilized Splunk's `_internal` index logic but directed output to a temporary index dedicated to summaries. We used `eventtype="llm_summary_ingest"` to distinguish this from raw logs.

```python
import splunklib.client as client
spl = client.connect(app='server')
idx = spl.indexes['app_logs_summary'] # Dedicated lightweight index for summaries

# Construct the event
summary_event = {
    '_raw': response.json()['content'], 
    'original_count': batch_size,
    'host_tag': 'llm_processor_01',
    'sourcetype': 'llm_generated_summary'
}

idx.save(raw=repr(summary_event))
```

*Warning:* Ensure `idx` has a `_raw` retention policy that is independent of the source index. We set this to 30 days, while raw logs might be 90 days or archived to S3. If you overwrite the summary too quickly, you lose the context needed for long-term trend analysis.

### Tradeoffs and Honest Critiques

**1. Latency vs. Throughput**
*   **Our Expectation:** Local processing would reduce network hops and lower latency.
*   **Reality:** A 4GB VRAM GPU (common in older HSI hardware) can process ~20 tokens/sec. With batching, we get maybe 5 events/second of "meaningful" summarization. If your ingestion rate exceeds this, the local LLM becomes a bottleneck, queuing up events faster than they can be summarized.
*   **Mitigation:** We implemented a dynamic threshold. If queue depth > 10k for 5 minutes, we failover to a remote API endpoint (like Azure OpenAI or AWS Bedrock) even if it crosses the network boundary, accepting the cost for speed.

**2. Context Window Management**
LLMs have strict context limits (e.g., 8K or 32K tokens). Splunk logs contain noise. We found that including metadata like `index_name`, `_time`, and `source` in every batch consumes unnecessary tokens.
*   **Solution:** Strip all non-essential fields before sending to the LLM. Only send raw `message` content. Re-attach metadata after receiving the summary JSON. This doubled our effective context usage.

**3. Failure Modes: The OOM Killer**
The biggest killer is Splunk's aggressive memory management interacting with Docker's cgroups. Sometimes, when the HSI GC kicks in aggressively (common on RHEL), it can terminate sidecar containers unexpectedly, dropping in-flight requests.
*   **Observed Symptom:** Search Head shows events with `_raw` null or partial summaries.
*   **Fix:** Increase `memory.high` cgroup limits specifically for the container and enable Splunk's `splunkd` memory monitoring to alert before OOM kill occurs. We now run the sidecar with `oom_score_adj=500` (highly negative) to ensure it gets killed last during system stress.

**4. Data Consistency in SHC**
If you are in a Search Head Cluster, writing summaries directly from an indexer can lead to replication delays where one SH sees the summary and another doesn't if the write happens mid-indexer-cluster-sync.
*   **Design Choice:** We always write to a dedicated index with `replication_factor=1` and `segment_replicas=1` (or higher depending on cluster size) and use `_generate_transaction_id()` explicitly in our code to ensure atomicity across clusters if we were doing cross-node summarization. In local-only setups, we rely on Splunk's internal batching.

### Final Thoughts
Integrating local LLMs into Splunk HWIs is viable for specific error-correlation tasks but requires careful attention to memory isolation and context window management. The "local" aspect primarily buys you bandwidth relief during peak hours rather than raw speed. Always implement a fallback to remote APIs; the cost of downtime from an LLM crash outweighs the savings of not paying for cloud tokens.

The key metric to watch isn't token count—it's `indexer_event_processing_latency`. If that climbs above 20ms consistently, your local LLM is starving or OOM-killed. Monitor `/proc/meminfo` and `cgroup.stat` on the sidecar node alongside Splunk's `_internal` metrics for early detection of these resource starvation issues.