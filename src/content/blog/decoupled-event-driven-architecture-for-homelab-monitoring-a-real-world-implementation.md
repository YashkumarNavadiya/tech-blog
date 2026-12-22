---
title: 'Decoupled Event-Driven Architecture for Homelab Monitoring: A Real-Wor'
description: '# Decoupled Event-Driven Architecture for Homelab Monitoring: A Real-World
  Implementation...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: decoupled-event-driven-architecture-for-homelab-monitoring-a-real-world-implementation
---

# Decoupled Event-Driven Architecture for Homelab Monitoring: A Real-World Implementation

Stop relying on cron jobs to poll your infrastructure and write a script that sleeps for 60 seconds, then wake up to see your disk is full. That is reactive monitoring done poorly. I recently refactored a legacy Python polling bot into a decoupled event-driven architecture (EDA) because the CPU overhead of constant polling was eating my home server resources, and the latency in alerting on critical failures was unacceptable.

Here is the exact stack we built: **Infinispan (Stateless Key-Value store)**, **Apache Kafka** (as the durable log), and a custom Go consumer written with `kafka-consumer-go`. This post documents the failure modes I encountered during the migration, the specific configuration tweaks that saved us from data loss, and why this pattern beats traditional webhooks for high-noise environments like homelabs.

## The Core Architecture

The goal was to separate *observation* from *reaction*.
1.  **Producers**: Prometheus exporters, `node_exporter`, custom bash scripts running on routers/SBCs. These push metrics or events directly to Kafka via a simple HTTP bridge or native producer library. No persistent state required on the emitter.
2.  **The Log (Kafka)**: The single source of truth. We use a single topic for telemetry (`telemetry-raw`) and separate topics for alerts (`alerts-critical`). Retention is set to `7d` for raw metrics and `30d` for alert history.
3.  **Consumers**: Stateless Go services. One instance scrapes logs; another handles disk I/O writes; a third runs anomaly detection algorithms in memory. If one consumer dies, the next offset in the partition is picked up immediately by another pod or container without losing processed events (provided idempotency is handled at the application level).

## Implementation Notes: The "Gotchas"

### 1. Handling Schema Evolution Without Breaking Consumers
We initially used raw JSON strings for Kafka messages. When we added a new field to our disk-usage metric, the old Go consumer crashed trying to unmarshal the unknown field.

**The Fix:** Switched to Protobuf for serialization across the board.
*   **Why?** Protobuf schemas evolve backward compatible by adding optional fields. Old consumers ignore new tags; new consumers handle legacy messages via `default` values or nil checks.
*   **Command to verify compatibility:**
    ```bash
    buf lint --input proto_files/
    buf push --repo gitlab.com/org/proto-repo
    ```
    Ensure your `buf.yaml` specifies the strictness level appropriately, but for homelab reliability, keeping it lenient on breaking changes is often safer until you have a robust CI pipeline.

### 2. Idempotency Is Mandatory, Not Optional
In the first iteration, if Kafka duplicated a message due to a consumer crash before processing completed, we triggered duplicate SSH disconnect attempts or sent redundant alerts to Telegram/Matrix.

**The Implementation:**
Every alert payload includes a unique correlation ID derived from `time.Now().UnixNano() + math_rand.Int63n(10000)`.
In the Go consumer (`consumer.go`), we check a Redis (or local memcached) store keyed by this ID before executing business logic:

```go
ctx, cancel := context.WithTimeout(parentCtx, 5*time.Second)
defer cancel()

if exists, _ := redis.Get(ctx, "alert_processed:"+payload.CorrelationID).Result(); exists == true {
    // Already handled, skip processing
    return nil
}

// Set TTL to prevent race conditions on restart
_, err = redis.SetNX(ctx, "alert_processed:"+payload.CorrelationID, true, 1*time.Hour).Result()
if err != nil {
    log.Fatal("failed to mark alert as processed: %v", err)
}

// Execute actual alerting logic here (e.g., send webhook)
```

### 3. Kafka Retention vs. Disk Space Reality
Homelab storage is cheap but finite. I set `log.retention.hours=168` (7 days) initially, but found the disk filling up faster than expected due to high-volume metrics from smart drives.

**The Trade-off:** Increasing retention gives better historical analysis for anomaly detection but risks OOM kills on the controller node if not monitored.
**Solution:** Use `kafka-storage.sh delete-data` scripts in a cron job to clear old data proactively, or implement tiered storage (store raw events hot in SSD, move cold data to S3/HDD). For now, I rely on a simple watchtower script that archives partitions older than 72 hours to an external bucket and deletes the local segment.

## Failure Modes: What Went Wrong and How We Patched It

### Scenario A: The "Zombie" Consumer
We deployed a horizontal cluster of Go consumers using Docker Compose. One instance hung, leaving gaps in offset commits while others continued processing. The gap meant some events were processed twice or lost (if the consumer failed to commit offsets before crashing).

**Mitigation:**
1.  **Auto-offset-reset**: Set `auto.offset.reset=earliest` initially, but switch to `latest` once stable.
2.  **Commit Strategy**: Moved from `commitSync()` inside every function to an explicit commit only after successful business logic completion. Added a timeout on the commit itself. If it times out, the next restart picks up the last committed offset, effectively replaying recent events which are idempotent thanks to the Redis guard.

### Scenario B: Kafka Broker Crash During Restart
We experienced a broker restart due to memory pressure. The topic metadata became stale, and consumers couldn't fetch offsets.

**Debug Steps:**
```bash
# Check if the broker is responding to client requests
kafka-topics.sh --describe --bootstrap-server <broker-host>:9092 --topic alerts-critical

# Verify leader assignment for partitions
kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list <broker-host>:9092 --topic alerts-critical
```
If offsets were stale, we manually reset them:
```bash
kafka-consumer-groups.sh --bootstrap-server <broker-host>:9092 \
  --group my-monitoring-group --describe
kafka-consumer-groups.sh --bootstrap-server <broker-host>:9092 \
  --group my-monitoring-group --reset-offsets --to-latest \
  --topic alerts-critical --execute
```

### Scenario C: Noisy Neighbor Effect
Another container on the same host was flooding the network, causing Kafka latency spikes (>500ms). Our alert system started dropping messages because the timeout threshold was hit before processing.

**Resolution:** Isolate critical monitoring workloads onto dedicated cores (`cpuset.cpus`) and ensure Kafka uses a separate disk mount with `noatime,nodiratime` flags in `/etc/fstab`. Never share the same NVMe partition for heavy logging and high-IOPS application data without careful tuning.

## Why This Beats Webhooks for Homelabs
You might argue, "Just send an HTTP webhook to Telegram." While simple for one-off alerts, webhooks fail under load. They tie up your API endpoints, require keeping a long-lived connection open, and lack ordering guarantees. If the destination service is down, you lose data unless you implement a polling loop (which circles back to the original problem).

Kafka acts as the buffer. Your alerting consumers can be paused, restarted, or scaled independently. The messages sit safely in the log until they are processed.

## Final Thoughts
This architecture adds complexity compared to a single `cron` script, but it pays off in resilience. You gain:
*   **Decoupling**: Emitter health no longer blocks reaction logic.
*   **Durability**: Events survive node restarts.
*   **Scalability**: Easy to add new consumers (e.g., a Slack bot, an anomaly detector) without rewriting emitters.

However, remember that complexity breeds configuration errors. If your homelab team cannot reliably manage Kafka topics and schema versions, revert to a simpler time-series database like InfluxDB or Prometheus with Alertmanager, but avoid fragile polling loops whenever possible. The key is balancing robustness with operational overhead—don't over-engineer a single Raspberry Pi, but do architect correctly for anything that needs 24/7 uptime.