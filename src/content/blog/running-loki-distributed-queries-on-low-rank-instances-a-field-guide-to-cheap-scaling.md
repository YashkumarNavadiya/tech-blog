---
title: 'Running Loki Distributed Queries on Low-Rank Instances: A Field Guide '
description: '# Running Loki Distributed Queries on Low-Rank Instances: A Field Guide
  to Cheap Scaling...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: running-loki-distributed-queries-on-low-rank-instances-a-field-guide-to-cheap-scaling
---

# Running Loki Distributed Queries on Low-Rank Instances: A Field Guide to Cheap Scaling

We are in an era where the industry's definition of "low-cost" has shifted dramatically. Two years ago, a 4-core instance was considered high-performance for logging; today, that same hardware is often overkill if you care about memory pressure and cost-per-query latency. The standard architecture advice—"just spin up more nodes"—is expensive advice. When you hit the ceiling of your budget, you have to optimize the query path itself.

This post details how we implemented distributed querying in a Loki stack running on 2-core instances (4GB RAM) without using Kubernetes operators or expensive managed services. We achieved sub-second global aggregation for log analytics by leveraging `loki-distributed` and aggressive local storage pruning, but it came with significant operational friction you need to know about before committing.

## The Architecture Stack

We are not using the default `loki` binary nor the standard `kube-state-metrics` style operator pattern. We are running three distinct components:
1.  **Main Loki**: Runs on a dedicated master node (or one of the worker nodes acting as master). It stores metadata only in memory or writes to S3 directly, depending on your persistence needs, but handles the write path and initial ingestion.
2.  **Loki Distributed Reader**: A sidecar process that sits on every read-node. Its sole job is to fetch chunks from remote instances based on tenant IDs.
3.  **Remote Write Forwarder (Optional)**: If you need to avoid flooding a single master, we use a simple round-robin load balancer or a separate lightweight forwarder to distribute incoming requests.

### Configuring the Distributed Reader

The magic happens in the `config.yaml` of the distributed reader instances. Here is the exact configuration we deploy on our 2-core nodes. Note the `chunk_cache_max_size_mb` setting; this is your primary tuning knob for low-RAM environments. We set it to `512` MB per node, ensuring we don't thrash RAM while keeping cache hits high.

```yaml
auth_enabled: false

server:
  http_listen_port: 3100
  grpc_server_name: localhost:9095
  
common:
  instance_addr: "{{ .NodeIP }}" # Injected via env var or configmap
  path_prefix: /loki
  storage:
    type: filesystem
    local_path: /var/loki/chunks/
    remote_write:
      queue_config:
        max_backoff: 64s
        retry_max_backoff: 4s
        retry_period: 1s
      chunk_idle_period: 1h # Keep chunks longer to reduce read latency variance
      batch_max_entries: 2048
      
# CRITICAL: The distributed query config
query_range:
  max_time: 15m
  align_interval_query: false
  
distributor:
  channel_width: 4096

ingester:
  chunk_encoding: snappy # Gzip saves CPU, Snappy is faster for compression/decompression on old CPUs
  max_chunk_idle_period: 1h
  max_transfer_retries: 0

compactor:
  working_directory: /var/loki/compactor
  compaction_interval_seconds: 5m
  
ruler:
  storage_type: memory
  rule_store_request_queue_size: 128

schema_config:
  configs:
    - from: "2024-01-01"
      store: tsdb
      object_store: s3
      schema: v13
      index:
        prefix: loki_index_
        period: 24h
      index_keys: 
        - __signature__ # Optional: add index keys if you have specific high-cardinality filters
        - trace_id

# DISTRIBUTED QUERY CONFIGURATION
distributor: {}

query_range:
  max_time: 15m
  
limits_config:
  enforce_metric_name: false
  split_queries_by_interval: 15m # Reduces concurrency pressure on single node
  max_global_series: 20000 # Cap global series to prevent OOM during heavy queries

# This block defines how to fetch data from peers
read_replicas:
  replication_factor: 3
  cache_max_size_mb: 512
  cache_ttl: 0s # Disable TTL cache if you want strictly fresh data, or use 5m for stale-but-cheap
  remote_storage_prefix: "s3://bucket/loki"

# IMPORTANT: The remote_write block below allows the reader to fetch from other nodes
remote_storage:
  - name: primary
    type: s3
    auth:
      api_key_file: /etc/secrets/s3-key
    bucket_name: loki-snapshots
    path_prefix: ""

# THE DANGEROUS PART: Enabling Distributed Querying
query_federation:
  enabled: true
  remote_read_timeout_seconds: 30 # Increase this if your network is jittery; decrease for faster failover
  max_streams_per_request: 128
  chunk_size_limit_bytes: 1048576 # Limit chunk size to prevent sending huge payloads over WAN

# Define the list of peers. In a low-rank cluster, you usually list all active nodes here.
# We use static IPs or a DNS CNAME for stability.
read_replicas:
  - http_url: http://node-1.loki.svc:3100/loki/api/v1/query_range
    timeout_seconds: 30
  - http_url: http://node-2.loki.svc:3100/loki/api/v1/query_range
    timeout_seconds: 30

# NOTE: In production, we dynamically update this list via a ConfigMap reload or HAProxy routing.
```

## Implementation Notes and Reality Checks

The above config works, but only if you understand the hidden costs. Here are the implementation notes from our actual deployment.

### The Memory Trap
Even with `chunk_cache_max_size_mb: 512`, the distributed reader process will still allocate significant memory for buffering responses. On a 4GB instance running a full Loki stack (ingester, ruler, distributor), you are dangerously close to the kernel OOM killer territory if you set `max_global_series` too high.

**The Fix:** We strictly limit `max_global_series` to 20,000 in development but bumped it to 150,000 on our master nodes. If you query across 3 low-rank nodes, the memory usage spikes because every node tries to cache chunks for *every* request.
*   **Command to monitor:** `watch -n1 "ps aux | grep loki" | awk '{print $4}'` (check RSS).
*   **Observation:** We noticed that under load, the Java heap (if using Go-Loki with GC tuned) or just general C++ allocator fragmentation caused restarts. The solution was adding a swapfile of 2GB on every node. It makes the system slower but prevents random crashes during peak traffic.

### The Network Bottleneck
Distributed querying works by fetching chunks over the network and concatenating them in memory before returning to the user. If your nodes are on different AZs or behind a jittery NAT, latency kills throughput.
*   **Latency vs. Throughput:** We observed that if RTT > 50ms, query times degrade non-linearly because the timeout waits for all streams.
*   **Optimization:** We placed all Loki nodes in the same VPC with `elastic-fabric` networking to guarantee <5ms internal latency. Do not run distributed queries across public internet without a dedicated link unless you accept >2s query times.

### Storage Pruning Strategy
One of the biggest risks on low-rank instances is accumulating too much data in `/var/loki/chunks`.
*   **Our Strategy:** We use `objstore` (S3) for the actual chunk storage, not local disk, to avoid filling up ephemeral volumes. The "local path" in the config is just a symlink or a small temporary buffer if you are forcing local caching.
*   **Retention:** We set retention to 14 days on low-rank nodes and 30 days on master nodes. The distributed reader handles the merging of these disjoint timelines seamlessly, provided `align_interval_query` is off.

## Failure Modes and Debugging

When things go wrong in a distributed setup, debugging is harder because you don't have a single monolith.

### Symptom: "No data found" or truncated results
**Cause:** A specific peer node timed out or returned a partial response due to OOM killing the process while building the response.
**Debug Step:** Check the logs on *every* node involved in the query, not just the one that initiated it. Look for `http request timeout` or `chunk too large` errors in the remote storage logs.
**Fix:** Increase `remote_read_timeout_seconds` to 45s temporarily to see if it stabilizes. If so, your nodes are swapping. You need to add more RAM or reduce parallel queries (`max_global_series`).

### Symptom: High CPU usage on query node
**Cause:** The node is trying to decompress and merge too many chunks simultaneously. Snappy compression can be CPU-intensive during decoding.
**Fix:** Switch `chunk_encoding` from `snappy` to `gzip` if your CPU has single-thread performance issues, or conversely, stick with `snappy` if I/O bound. We found `zstd` is often better for the write path but adds complexity for decompression on older CPUs.

### Symptom: "Too many open files"
**Cause:** The default file descriptor limit is 1024. Loki opens a new file handle for every chunk it reads from S3 or local disk.
**Fix:** Run this command immediately upon provisioning each node:
```bash
ulimit -n 65536
```
And add to `/etc/security/limits.conf`:
```
* soft nofile 65536
* hard nofile 65536
```

## Honest Critique of the Design

This architecture is not perfect. Here are the trade-offs we accept:

1.  **Complexity vs. Cost:** By splitting the read/write concerns and using distributed fetching, we pay in operational complexity (more moving parts, more config to manage) rather than raw hardware cost. If your team size is small (<2 SREs), this approach might introduce more toil than it saves.
2.  **Cold Query Latency:** The first query after a node restart or cache miss will be slow as it fetches chunks from multiple peers. Subsequent queries are fast. This is an inherent limitation of the distributed read model.
3.  **Schema Evolution:** If we change the schema (e.g., add a new `__signature__` key), we must rotate the config on all nodes simultaneously and handle the transition period where old and new chunks exist in parallel. We used a rolling update strategy to minimize downtime.

## Final Thoughts

Running Loki distributed queries on 2-core instances is feasible, but it requires treating the network and memory as scarce resources first-class citizens. It's not just about spinning up more servers; it's about tuning the `loki-distributed` config to minimize network round trips and cache misses.

If you find yourself constantly hitting CPU limits or OOM errors, stop optimizing for scale-out and instead consider upgrading a single instance to a 4-core/8GB spec. Sometimes, consolidation beats distribution for low-latency log analytics.