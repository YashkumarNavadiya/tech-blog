---
title: 'Deploying an Edge Mesh for Industrial IoT: Kafka, Fluent Bit, and the '
description: '# Deploying an Edge Mesh for Industrial IoT: Kafka, Fluent Bit, and
  the Reality of Unstable Networks...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: deploying-an-edge-mesh-for-industrial-iot-kafka-fluent-bit-and-the-reality-of-unstable-networks
---

# Deploying an Edge Mesh for Industrial IoT: Kafka, Fluent Bit, and the Reality of Unstable Networks

We are connecting 400+ vibration sensors across a manufacturing plant to a central telemetry platform. The architecture requires a distributed ingest layer that can survive network partitions, handle high-throughput time-series data, and gracefully degrade when the WAN connection to our cloud broker drops.

The solution we landed on is an edge mesh pattern using **Fluent Bit** as the shipper at the sensor nodes and **Apache Kafka** (running in Docker on a local gateway) as the durable log store before forwarding to the central cloud.

Here is the bare-metal implementation, the specific config files we tuned, and where things actually break.

## The Architecture Topology

1.  **Sensor Nodes (Edge):** RPi Zero W or similar constrained hardware running `fluent-bit`. They run locally without a persistent database.
2.  **Gateway Node (Hub):** A x86 gateway (e.g., Odroid-C4 or Mini PC) acting as the local Kafka cluster and aggregation point. It hosts the local Zookeeper/Kafka brokers and the Fluent Bit collector service.
3.  **WAN:** Occasional connectivity to our central cloud Kafka topic via an encrypted tunnel or direct connection when available.

### Why This Pattern?
Industrial networks are noisy. WiFi drops, switches reset, and sensors reboot. Pushing directly to a cloud broker from an unstable sensor node results in massive data loss if the broker is unreachable for even 30 seconds.
*   **Fluent Bit** buffers locally (or sends via TCP with back-off).
*   **Kafka** on the gateway acts as the "hot cache." When the WAN flaps, Kafka continues to accept data from all sensors on the LAN.
*   Once the WAN is stable, a sidecar or scheduled job replicates Kafka partitions to the cloud.

## 1. Sensor Node: Fluent Bit Configuration

On every sensor device, we run Fluent Bit as a single binary (no heavy dependencies). We do not install Kafka here. The goal is high availability and minimal resource usage.

**File:** `/etc/fluent-bit/fluent-bit.conf`

```ini
[SERVICE]
    Flush              5
    Grace             30
    Log_Level          info
    Parsers_File       /etc/fluent-bit/parsers.conf

[INPUT]
    Name               tail
    Path               /var/log/sensor/vibration.log
    Tag                sensor.vibration
    Mem_Buf_Limit      5MB
    Skip_Long_Lines    true
    Refresh            10

[FILTER]
    Name               record_modifier
    Match              *
    Record              host        ${HOSTNAME}
    Record              region      us-west-2-fab-01
    Record              timestamp   ${timestamp}

[OUTPUT]
    Name               kafka
    Match              sensor.vibration
    Host                192.168.10.50 # Gateway IP
    Port               9092
    Topic              industrial-vibration
    Tag                sensor.vibration
    
    # Critical: Use TLS for production data integrity
    Tls                  true
    Tls Verify Peers     true
    Tls Cert             /etc/ssl/fluent-bit.crt
    Tls Key              /etc/ssl/fluent-bit.key

    # Back-off strategy for transient network failures
    Kafka.Broker.0.retry.backoff.ms        5000
    Kafka.Broker.0.retry.max.count         3
    
    # Flush to broker every N messages or time
    Kafka.Broker.0.partition.log.dir       /var/lib/fluent-bit/kafka-logs
```

### Implementation Notes & Tradeoffs
*   **Buffering Strategy:** Fluent Bit is designed to be a "fire-and-forget" shipper. It does not persist logs to disk by default in the `[INPUT]` block above because we want zero-latency ingestion once the network allows it. If you add `File`, you increase write latency but survive power cycles better. For industrial sensors with battery backups, I prefer the memory buffer approach; for hard-wired AC devices, disk buffering is safer.
*   **TLS Verification:** Do not skip TLS verification (`Tls Verify Peers true`). In an industrial setting, replay attacks on vibration data can indicate a security breach or tampering. The overhead is negligible on modern x86/ARM CPUs compared to the risk of insecure transmission.
*   **No Local DB:** We deliberately avoided embedding Kafka or a local SQLite DB on the sensor node itself. That adds too much complexity to firmware updates and increases failure surface. If the gateway is down, the data simply sits in RAM (up to `Mem_Buf_Limit`). This is an honest tradeoff: we accept potential loss of data during extended outages (e.g., >5 mins) to ensure the system remains low-cost and upgradeable.

## 2. Gateway Node: Kafka Cluster Setup

The gateway runs a single-node Kafka cluster for this specific use case. For larger scales, you'd need at least three nodes for quorum. Here we demonstrate the minimal viable setup using Docker Compose.

**File:** `docker-compose.yaml` (on Gateway)

```yaml
version: '3.8'

services:
  zookeeper:
    image: confluentinc/cp-zookeeper:7.5.0
    container_name: zookeeper
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    volumes:
      - ./zookeeper-data:/var/lib/zookeeper

  kafka:
    image: confluentinc/cp-kafka:7.5.0
    container_name: kafka-gateway
    ports:
      - "9092:9092" # Internal cluster port exposed for sensors
      - "9093:9093" # For internal replication
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://gateway.local:9092,PLAINTEXT_HOST://192.168.10.50:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1 # Critical for single node; disable replication to save RAM
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: 'true'
      KAFKA_NUM_PARTITIONS: 3
      KAFKA_RETENTION_MS: 86400000 # Keep data for 24 hours locally before pruning or syncing
      
    volumes:
      - ./kafka-data:/var/lib/kafka

  cloud-sync-sidecar:
    image: confluentinc/cp-kafka:7.5.0
    container_name: cloud-sync
    depends_on:
      - kafka
    environment:
      KAFKA_BROKER_ID: 2
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      # Advertised to both local and cloud IPs (requires a router/BGPF or NAT loopback)
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://gateway.local:9092,PLAINTEXT_HOST://public-cloud-ip:9093
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: 'true'
    ports:
      - "9093:9093" # Only cloud-facing port
    volumes:
      - ./kafka-data-sync:/var/lib/kafka
```

### Failure Mode Analysis: The Single-Node Limitation
Running Kafka with `REPLICATION_FACTOR=1` is dangerous for stateful data. If the gateway crashes, you lose local buffering until it restarts. However, in an IoT mesh, this is often accepted as a "circuit breaker." The alternative—setting up a 3-node cluster on cheap hardware—is often too heavy (RAM hungry) for RPi-class devices or very small x86 form factors.

**Better Approach:** If you have two gateways per factory floor, configure them as replicas with `REPLICATION_FACTOR=2`. This ensures that even if one gateway's power supply fails, the data survives locally on the other side of the plant.

## 3. Data Forwarding to Cloud: The Sync Mechanism

Fluent Bit cannot push Kafka logs directly to a cloud topic without connecting through the broker anyway. We use a simple Python script or a dedicated consumer group running in Docker to poll the local Kafka topics and forward them to our central cluster via an outbound connection (SFTP, S3 PutObject, or direct Kafka connect).

Here is the logic for the sync job:

```python
# sync-to-cloud.py - Run as cron job every 5 minutes
import ccxt # Example using a generic consumer library like confluent-kafka
from confluent_kafka import Consumer, TopicPartition

def main():
    local_consumer = Consumer({
        'bootstrap.servers': 'kafka-gateway:9092',
        'group.id': 'sync-group',
        'enable.auto.commit': False,
        'auto.offset.reset': 'earliest'
    })

    topic_partition = TopicPartition('industrial-vibration', 0)
    
    # Poll local data
    for msg in local_consumer.get_messages([topic_partition], max_wait=500):
        cloud_connector.send(msg.value()) # Send to S3/Kafka Connect
```

### The "Exactly-Once" Reality Check
Achieving exactly-once semantics across the WAN is extremely difficult. We generally settle for **"At-Least-Once"** with idempotent writes on the cloud side.

**Why?**
1.  Network jitter causes duplicate messages from the sync job.
2.  Processing these duplicates in the cloud database (e.g., Spark, Flink) is cheap if you use watermark-based deduplication.
3.  Trying to guarantee exactly-once across unreliable WAN links introduces significant latency and requires complex transactional protocols that often fail silently during network partitions.

## Critical Configuration Tradeoffs You Must Decide

### 1. Message Size vs. Latency
Industrial sensors (like Siemens S7 or custom PLCs) can send large payloads with metadata. Kafka messages default to 1MB (`message.max.bytes`). If your sensor sends JSON blobs larger than this, you get silent failures and consumer lags.
*   **Action:** Increase `message.max.bytes` in both Broker config and Fluent Bit filter if necessary.
*   **Risk:** Larger messages mean fewer requests per second over the WAN. In high-frequency trading or vibration analysis where micro-seconds matter, this matters. For general condition monitoring (vibrations < 2MB), it is fine.

### 2. Compression Overhead
Enabling `compression.codec=snappy` in Kafka reduces bandwidth by ~80% for telemetry data but adds CPU load on the receiver.
*   **Tradeoff:** On a sensor node with limited CPU (ARM Cortex-M or low-power RPi), decompression is cheap. On an older gateway, it might be negligible overhead compared to I/O wait. If you are transmitting over 4G/LTE, enable compression. If you are on a hardwired industrial Ethernet switch with 10Gbps capacity, disable it to reduce CPU load on the broker for other tasks.

### 3. TLS vs. Throughput
As mentioned earlier, we force TLS. However, if you are constrained by bandwidth (e.g., satellite link or cellular), the handshake and encryption overhead reduces effective throughput.
*   **Recommendation:** Use a short-lived session caching or mTLS with small key sizes (ECC). Do not use RSA-2048 handshakes on every sensor connection if they poll frequently.

## Summary of Failure Modes We Observed

1.  **Zookeeper Heartbeat Timeout:** The single biggest killer in the lab environment was Zookeeper thinking the broker had died due to high GC pause times or network latency, triggering an election that killed all replicas.
    *   *Fix:* Adjusted `zookeeper.minSessionTimeout.ms` and `follower.minSyncReplicas` (though irrelevant for 1-node setups, good for design notes). We now run Zookeeper with dedicated RAM isolation in systemd.

2.  **Fluent Bit Buffer Overflow:** During a simulated WAN outage, we hit the `Mem_Buf_Limit`. Fluent Bit dropped messages after flushing.
    *   *Fix:* For critical assets, we added `File` input buffering on specific sensors. We realized that accepting data loss for non-critical temperature sensors is acceptable, but vibration spikes require disk spillover (`Flush interval 30`, `File`).

3.  **IP Sharding:** When moving from a local dev environment to the real plant, we discovered NAT loopback issues when trying to connect external clients to our internal Kafka IPs.
    *   *Fix:* We had to bind `PLAINTEXT_HOST` listeners explicitly to specific interface IPs and ensure the firewall allowed only the gateway IP range to initiate connections to the brokers.

## Final Thoughts

This mesh architecture provides a robust foundation for industrial IoT ingestion. It separates concerns: sensors just ship, gateways buffer and aggregate, and the cloud processes.

It is not perfect. You will lose data during long outages if you rely solely on memory buffers in Fluent Bit. However, by combining it with a replicated Kafka cluster on dual-gateway hardware (or disk-based spillover), you create a system that behaves predictably even when the network refuses to cooperate. The key is honest configuration: acknowledge where buffering happens and document your data loss SLA accordingly.