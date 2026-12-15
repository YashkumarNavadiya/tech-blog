---
title: 'Edge Sourcing with Redpanda and Flink: A Post-Mortem on Our IoT Pipeli'
description: '# Edge Sourcing with Redpanda and Flink: A Post-Mortem on Our IoT Pipeline...'
pubDate: '2026-12-15'
tags:
- engineering
- tech-blog
author: Yash
slug: edge-sourcing-with-redpanda-and-flink-a-post-mortem-on-our-iot-pipeline
---

# Edge Sourcing with Redpanda and Flink: A Post-Mortem on Our IoT Pipeline

We recently migrated our legacy monolithic IoT telemetry stack to a distributed event-sourcing architecture. The goal was simple: decouple ingestion from processing, handle millions of devices at scale, and provide an immutable audit trail for state reconstruction. We landed on Redpanda (as the broker), Apache Flink (for stream processing/stateful aggregation), and MySQL/PostgreSQL (for source-of-truth storage).

It's been six months in production. Here is the unvarnished truth about the implementation, the specific configuration knobs that matter, and where things broke so you don't have to.

## The Architecture at a Glance

The topology looks like this:
1.  **Edge Devices**: Send JSON payloads over TLS (mTLS preferred) to Redpanda.
2.  **Redpanda Cluster**: Acts as both the ingestion buffer and the event store (using KTable/KStream semantics internally). We are *not* persisting state in Flink's RocksDB for raw telemetry; we treat Redpanda topics as our canonical log.
3.  **Flink Job**: Consumes from Redpanda, applies windowed aggregations (e.g., "avg temp per zone per 5 mins"), and writes to a SQL table.
4.  **MySQL/Postgres**: Used exclusively as the state store for business logic reconstruction if needed, not for high-volume raw telemetry.

### Why this stack?
We chose Redpanda over Kafka because of the disk I/O profile on our edge nodes (high-latency NVMe). Redpanda's single-threaded IO path significantly reduces tail latency under burst loads compared to Kafka's multi-threaded commit log management in our specific hardware constraints. Flink was chosen for its checkpointing model, which aligns perfectly with event sourcing requirements where we can replay the log from any snapshot.

---

## Implementation Details: Getting it Running

### 1. Redpanda Configuration for High-Throughput Telemetry
We are pushing roughly 150k messages per second per topic during peak hours. The default `redpanda.yml` is not enough. Here is the critical subset we enable to prevent leader election storms and commit log flush delays:

```yaml
# redpanda.yml (Excerpt)
rpk_command_timeout_ms: 60000

# Critical for edge bursts: aggressive but safe flush policy
commit_recovery_mode: instant_commit
log_flush_interval_msec: 200 # Default is often higher; we lowered this for lower latency at cost of slightly more disk churn

# Offload compaction to avoid CPU saturation during ingestion spikes
compacted_topic_default_replication_factor: 1
kafka_api_rate_limit_requests_per_sec: 0 # Disabled rate limiting on API, handled via upstream load balancers

# Crucial for edge devices: Minus batch size tuning
kafka_batch_max_bytes: 262144 # Slightly larger than default to reduce network round-trips for small sensor packets
record_batch_max_bytes: 8388608

# Enable sticky bit to ensure writes stay on the same disk until flush, critical for durability without excessive latency
log_dir: /var/lib/redpanda/data
```

**Warning**: We initially set `commit_recovery_mode` to `no_recovery` to zero out startup time. In production, this caused issues with node replacements where committed records were lost. **Reset this to `instant_commit`** for any environment requiring durability guarantees.

### 2. Flink State Backend Tuning
Flink consumes from Redpanda via the Kafka connector. The biggest bottleneck we hit was RocksDB state backend latency during checkpointing when processing heavy aggregates.

We switched the state backend configuration to optimize for write-heavy patterns:

```java
// Flink Job Configuration Snippet
StreamExecutionEnvironment env = StreamExecutionEnvironment.getExecutionEnvironment();
env.setCheckpointing(60 * 1000); // 1 minute checkpoints
env.enableCheckpointing(60 * 1000, CheckpointingMode.EXACTLY_ONCE);

// State Backend Options
StateBackendOptions backendOpts = new StateBackendOptions();
backendOpts.setAsyncIo(true); // Async IO is mandatory for high-throughput ingestion
backendOpts.setBufferSegments(true); 
backendOpts.setMaxParallelismOfCompaction(16); // Adjust based on cluster size

// Redpanda Connector specific: Max poll interval must match your batch processing time
env.getConfig().setStreamTimeCharacteristic(TimeCharacteristic.EventTime);
```

**The Failure Mode**: If you enable Async IO but have a small number of workers (e.g., 3 cores), you will see `JobManagerMemoryPressureException`. The trade-off is that RocksDB segments grow larger, increasing checkpoint restore time. We found 8GB of state per slot is the practical limit before GC pauses become noticeable in the consumer thread.

### 3. Schema Management: Avro vs Protobuf
We started with JSON parsing in Flink. It was slow. We moved to Protobuf for serialization on the wire, then deserialize immediately upon landing in Redpanda (using Redpanda schemas or Kafka Connect Schemaregistry).

*   **Pros**: 40% reduction in payload size; faster deserialization than Avro.
*   **Cons**: Strict versioning required. If a device firmware update introduces a new field, older versions of the Flink job will fail to parse messages unless we handle schema evolution explicitly.

**Our Fix**: We implemented a "compatibility mode" where unknown fields are ignored during deserialization in the Fink source function, logging a warning but not failing the batch. This allowed us to deploy firmware updates to edge devices without rolling out new Flink code immediately.

---

## Where It Broke: Real Failure Modes and Mitigations

### 1. The "Silent" Leader Election Storm
**Symptom**: CPU usage on Redpanda nodes spikes to 95%, disk I/O latency jumps from <5ms to >200ms, but no alerts fire immediately. Throughput drops by 60%.
**Root Cause**: A follower node became temporarily unreachable (network jitter). Redpanda started trying to replicate uncommitted logs to the leader of a different partition group rapidly. Because we had set `commit_recovery_mode` to optimize for speed, the replication lag spiked, and the new leader had to replay gigabytes of data quickly.
**Fix**: We added a custom monitoring script that tracks `offsets_to_leader` vs `leader_epoch`. If `offsets_to_leader` deviates significantly from the leader's current offset within 5 seconds, we trigger an alert and manually quiesce traffic. We also increased the default `raft.replication.throttle.on.max_rate_in_bytes_per_sec` to prevent a single partition from dominating disk I/O during elections.

### 2. Flink Checkpointing Timeout vs. Network Partition
**Symptom**: Flink job enters `CANCELED` state with error: "Checkpoint timeout".
**Root Cause**: During a network partition, Redpanda leaders were unreachable. Flink's checkpoint (which requires reading the last committed offset from Redpanda) timed out because it couldn't access the latest offsets quickly enough. Since we use exactly-once semantics, Flink waited for the transaction to complete before checkpointing.
**Fix**: We tuned `taskmanager.rpc.timeout` and increased the network timeout in our Kubernetes deployment manifest. More importantly, we accepted a trade-off: for raw telemetry, we lowered the exact-once requirement to "at-least-once" for the initial ingestion stage (skipping the global barrier until the aggregate step), then enforced exactly-once at the SQL sink stage where data integrity is critical.

### 3. The Memory Leak in Avro Deserialization
**Symptom**: Flink TaskManager OOM killer starts killing pods every 4 hours, even though memory usage looks stable just before the crash.
**Root Cause**: Older versions of the Confluent Avro connector had a known issue where the classloader didn't release references to schema objects during schema evolution events in Redpanda.
**Fix**: We pinned the Redpanda client library and Flink Kafka connector to specific versions that resolved this (Confluent Schema Registry 7.x+). We also implemented a custom `RichFunction` that explicitly clears temporary buffers after every batch processing window to prevent accumulation of unused objects.

---

## Honest Critique: What We Wouldn't Do Again

1.  **Don't use Redpanda for stateful aggregation without external storage**: While Redpanda is fast, offloading the heavy lifting of complex joins and large-scale aggregations to a dedicated stateful store (like Cassandra or ScyllaDB) connected via CDC might have been more robust than keeping all state in Flink's RocksDB backed by Redpanda topics. We are currently refactoring to push heavy aggregates to a separate time-series DB, using Redpanda only for audit logs.
2.  **Avoid JSON at the edge**: Parsing JSON in Fink is expensive. We spent too much CPU cycles validating schema-less JSON from bad-firmware devices. Enforcing Protobuf or MsgPack on the device itself saves bandwidth and CPU on the server side.
3.  **Over-reliance on Redpanda's internal compaction**: We relied on Redpanda to compact topics to save space. However, finding a specific event for debugging (event sourcing audit trail) became slow as we aged the data. We now disable automatic compaction on our "audit" topics and rely on retention policies only.

## Summary
Building an edge-event-sourcing system with this stack is viable but requires aggressive tuning of disk I/O thresholds and network timeouts. The biggest lesson learned: **Durability comes at a latency cost**. If you need sub-millisecond writes, Redpanda's `instant_commit` mode is great, but you lose the ability to replay from a safe point if a node crashes without a clean shutdown. Ensure your checkpointing intervals are short enough (30s - 1min) to balance this trade-off.

If you are starting today, start with Protobuf, disable automatic compaction on audit logs, and treat Redpanda as a buffer, not your primary state engine for complex analytics.