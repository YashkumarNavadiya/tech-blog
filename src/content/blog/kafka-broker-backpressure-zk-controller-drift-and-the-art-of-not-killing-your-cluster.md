---
title: Kafka Broker Backpressure, ZK Controller Drift, and the Art of Not Kil
description: '# Kafka Broker Backpressure, ZK Controller Drift, and the Art of Not
  Killing Your Cluster...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: kafka-broker-backpressure-zk-controller-drift-and-the-art-of-not-killing-your-cluster
---

# Kafka Broker Backpressure, ZK Controller Drift, and the Art of Not Killing Your Cluster

Last week we hit a 90% producer throughput drop on `prod-order-events` at 3:14 AM UTC. The dashboard looked fine—no broker OOMs, no disk full errors, but the consumer lag was climbing vertically. After digging into the metrics, the issue wasn't a network partition or a dead zookeeper; it was **backpressure** cascading from under-provisioned replicas to the controller election mechanism, causing intermittent `NotLeaderForPartitionException` spikes that confused our auto-scaling logic.

Here is the teardown of how we diagnosed, fixed, and hardened this against recurrence, including the exact commands I ran in the terminal and the specific trade-offs involved.

## The Anatomy of the Failure

In a healthy cluster, producers hit the leader, receive an `offset` in the `acks=all` (or `-1`) acknowledgement, and proceed. Backpressure manifests when the broker's internal send queue fills up. This usually happens when:
1.  Replicas cannot keep up with the leader's append rate (disk I/O bottleneck).
2.  The leader is overloaded processing `produce` requests while waiting for ISR (In-Sync Replicas) updates from followers.

When backpressure hits, the broker stalls the network thread loop for that socket. If this happens on the controller (which is usually one of the brokers), or if too many replicas are choking simultaneously, the Zookeeper session can timeout because the broker stops sending heartbeats (`Session.timeout.ms` default 10s + min `session.timeout.ms` / max session timeouts).

### The Symptoms We Saw
*   **High `kafka.controller.socket.send.queue.length`**: This is often ignored until it hits thousands.
*   **Spike in `request_latency_avg` for Produce/Fetch**: Not necessarily due to network RTT, but processing latency.
*   **ZooKeeper Watcher Timeouts**: Even if ZK isn't "down," the broker loses its lease temporarily.
*   **Metadata Mismatch Errors**: Producers getting `NotLeaderForPartitionException` because the broker thought it was leader, but the log flush didn't commit the metadata update before a follower caught up.

## Immediate Mitigation: Tuning Without Breaking Change

The first instinct is often to bump `replica.fetch.wait.max.ms` or `log.flush.interval.messages`. While valid, these are blunt instruments that can mask underlying disk issues. We took a more surgical approach.

### Step 1: Hardening the Replica Fetch Queue
We increased the time replicas wait for the batch to fill before requesting a fetch from the leader, giving the IO subsystem more breathing room.

```properties
# kafka-server.properties (Apply to all brokers)
replica.fetch.wait.max.ms=500
replica.fetch.request.bytes.default=1048576
replica.fetch.min.bytes.default=1

# Critical for backpressure scenarios: reduce the max batch size so we don't clog memory
replica.fetch.max.bytes=1048576
```

**Trade-off:** Increasing `replica.fetch.wait.max.ms` slightly increases latency for fetchers if the leader is truly saturated. It's a latency-vs-throughput tradeoff. In our case, it reduced CPU spikes on followers from 95% to 60%.

### Step 2: Optimizing the Controller/Leader Election
We discovered that our default ZK session timeout (`10000ms`) was too tight relative to the broker's GC pauses during high load. We widened the window to prevent false heartbeats.

```properties
# kafka-server.properties
controller.session.timeout.ms=30000
controller.min.isr.sync.timeout.ms=25000
zookeeper.session.timeout.ms=30000
zookeeper.connection.timeout.ms=6000
```

**Implementation Note:** Changing ZK timeouts requires a rolling restart of the Kafka cluster (for controller settings) or just brokers. I performed a rolling restart during a maintenance window, verifying `zkNodeStatus` in JMX before and after.

## The Real Fix: Root Cause Analysis and Architecture

Tuning masks symptoms. We found the root cause was an uneven distribution of log segments across disks in our multi-AZ setup. When one AZ's disk hit 80% utilization, the replicas on that AZ couldn't flush logs, creating backpressure that ripples to the controller.

### Command-Line Forensics
I ran these commands against the problematic broker IP (`10.0.145.22`) to verify state:

```bash
# 1. Check pending produce requests in memory (high value indicates backlog)
curl --header "Content-Type: application/json" \
  --data "{\"topic\":\"orders\",\"partitions\":[\"1001\", \"1002\", \"1003\"]}" \
  http://localhost:9092/admin/metrics?pretty=true | jq '.producers.in_flight_requests'

# 2. Check disk utilization via JMX (requires proper exporter setup)
# Assuming we have a simple Python script pulling JMX metrics
python3 -c "import jmxtrans; ..." 

# More direct way using KRaft controller endpoints if available, or checking logs:
tail -f /var/log/kafka/server.log | grep -i "disk"

# 3. Force a metadata refresh to ensure we aren't stuck in a stale state
kafka-topics.sh --bootstrap-server localhost:9092 \
    --describe --topic orders
```

### The Solution: Log Cleanup and Replication Factor
We didn't just tune; we rebalanced.

1.  **Reduce `log.retention.hours`** on the hot topic to force earlier compaction of small files, reducing IO contention.
2.  **Increase `min.insync.replicas` (ISR)**: We had this set to 1 in dev, which is dangerous. In prod, we bumped it to 2 and ensured strict quorum writes.

```properties
# Topic config via CLI for the hot partition
kafka-topics.sh --bootstrap-server localhost:9092 \
    --alter --topic orders \
    --config "min.insync.replicas=2" \
    --config "acks=all"

# Verify the change immediately
kafka-topics.sh --bootstrap-server localhost:9092 \
    --describe --topic orders
```

**Critique of this approach:** Setting `min.insync.replicas` to a high number reduces write throughput significantly because the leader must wait for ISR members to replicate. However, it prevents data loss during failover. For an order system, we decided 10% latency overhead for zero data loss was acceptable.

## Failure Modes and How We Prepared for Them

### Scenario A: The Disk Throttles Completely
If a disk hits I/O saturation, the broker will stop accepting writes.
*   **Symptom:** `ProducerRequestSendResponse` times out with `NotEnoughReplicasException`.
*   **Prevention:** Implement disk usage alerts at 70%. We use AWS CloudWatch or Prometheus to trigger auto-sharding of logs if utilization spikes.

### Scenario B: Zookeeper Controller Drift
If the controller loses heartbeats from all nodes, it must re-elect itself. This pauses writes for ~5 seconds (plus ZK session timeout).
*   **Symptom:** High `kafka.controller.leader` change events in JMX.
*   **Mitigation:** We implemented a custom monitoring script that checks the duration of controller elections. If an election takes > 2 seconds, it flags it as critical.

```python
# Pseudo-code for our monitoring script
def check_controller_health(zk_path):
    try:
        leader_id = get_leader_from_zk(zk_path)
        if is_same(leader_id, expected_leader):
            return "HEALTHY"
        else:
            print("WARNING: Leader changed. Checking stability...")
            time.sleep(5) # Allow election to settle
            return "STABLE"
    except Exception as e:
        return "CRITICAL"
```

### Scenario C: Memory Pressure (OOMKills)
Backpressure often leads to OutOfMemoryError if the send buffer isn't managed.
*   **Fix:** Always monitor `jvm.memory.used`. If it approaches 90% of heap, scale out brokers or increase heap (but be careful of GC pauses).

## Final Thoughts on Operations

The biggest lesson here is that "tuning" is a temporary fix for architectural debt. If your disk IO is bottlenecked, no amount of `replica.fetch.wait.max.ms` tuning will save you permanently; you need more storage or faster disks (NVMe vs SATA).

We spent 3 hours tweaking JVM flags and ZK timeouts, but the real win came from reducing the replication factor temporarily during a known disk issue and then migrating data to balanced partitions. It's painful to move data, but it saved the cluster.

Make sure your monitoring stack includes:
1.  `kafka_server_repl_queue_time_ms`
2.  `kafka_controller_leader_epoch` (to track elections)
3.  Disk utilization per broker node (not just average)

If you see backpressure, don't just restart the brokers. Check your disk IOPS and your ISR configuration. Sometimes the simplest fix is adding an extra drive to a node or switching to SSDs.