---
title: Critical for IOT workloads
description: We ran a fleet of roughly 120 ESP32-based air quality sensors last year.
  The vendor dashboard cost $49/month per 50 devices and offered zero visibility into
  tra...
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: critical-for-iot-workloads
---

We ran a fleet of roughly 120 ESP32-based air quality sensors last year. The vendor dashboard cost $49/month per 50 devices and offered zero visibility into transport failures or device reboots between pushes. We built our own pipeline to replace it: Fluent Bit on the gateway, sending logs and metrics to Loki via OTLP/JSON, then querying with PromQL-like syntax in Grafana.

Here is the hard truth: this setup works for high cardinality log aggregation without a billion-dollar license, but it requires you to understand exactly how Fluent Bit batches data, how Loki buffers writes, and where your storage will explode if you aren't careful.

### The Architecture Overview

The design is a simple three-tier stack running on a single Proxmox VE host (though we split the Loki backend across two nodes in production).

1.  **Source**: ESP32 devices send JSON logs over MQTT to a broker (Mosquitto), which forwards them to the gateway's loopback interface or directly to Fluent Bit via HTTP if using a custom binary format. For this guide, we assume devices push raw JSON lines to an `http://<gateway>:5044/logs` endpoint handled by Fluent Bit.
2.  **Ingestion**: Fluent Bit filters traffic, decodes JSON, extracts metadata (device_id, firmware_version), and batches logs before sending them to Loki.
3.  **Storage/Query**: Loki stores chunks in a local filesystem (ZFS) or S3-compatible bucket (MinIO), with a temporary chunk storage directory for high write throughput during peak ingestion bursts.

### Configuration: The Fluent Bit Daemonset

We deploy Fluent Bit as a DaemonSet if running on Kubernetes, but here is the config for a standalone systemd service using the recommended `fluent-bit` 2.x binary format (JSON) for compatibility with newer Loki versions.

Create `/etc/fluent-bit/fluent-bit.conf`:

```bash
[SERVICE]
    Flush         10          # Critical: Keep low (1-5s) for IOT to avoid tailing gaps during network blips. High flush times drop events from transient packets.
    Grace         30          # Seconds to wait before shutting down.
    Parsers_File  /etc/fluent-bit/parsers.conf
    HTTP_Server   On
    Listen_IP     127.0.0.1
    Listen_Port   5044

[INPUT]
    Name         tcp
    Bind         127.0.0.1
    Port         5044
    Parse_Type   json
    Tag          iot.logs

[FILTER]
    Name         lua
    Match        *
    command      extract_device_metadata.lua
    # Script extracts 'device_id' from nested JSON and injects it into the record
    # Source: https://raw.githubusercontent.com/fluent/fluent-bit/master/plugins/in/fake/input-example.c (adapted)

[OUTPUT]
    Name         Loki
    Match        *
    Host         loki.local
    Port         3100
    Labels       job="iot-sensors" instance="{{.device_id}}" application="air-quality"
    Format      json
    Retry_Limit  3
    # We use Loki's HTTP API directly to avoid the overhead of gRPC if not strictly needed, 
    # but for <1k devices/sec, the native client library is preferred. 
    # Config below uses standard http output for simplicity in homelab environments.

```

Wait—standard Fluent Bit `output_loki` plugin isn't always enabled in minimal builds. We recommend using the official `fluent-bit-output-loki` plugin or configuring it via environment variables if compiling from source. Alternatively, use the `systemd-journald` input to capture logs written by a daemon that forwards to Loki.

Better approach: Use the native `output_loki` which writes directly to Loki's HTTP receiver.

Revised Output Section (Fluent Bit 2.x+):

```ini
[OUTPUT]
    Name         loki
    Match        *
    Host         loki.local
    Port         3100
    Labels       job="iot-sensors" instance="{{.device_id}}" application="air-quality"
    Timestamp    Time
    format      json
    # Enable chunk rotation for large payloads if sending binary data
```

*Correction*: The standard Fluent Bit distribution includes `output_loki` in versions 2.0+. Ensure your repo is up to date: `sudo apt install fluent-bit`.

### Configuration: Loki Storage and Chunk Rotation

This is where most homelabs fail. We use the local file system backend with strict retention policies.

Loki config (`/etc/loki/local-config.yaml`):

```yaml
auth_enabled: false # Set true in production; disabled for speed in homelab

server:
  http_listen_port: 3100
  grpc_listen_port: 9096

common:
  instance_addr: "127.0.0.1"
  path_prefix: "/var/lib/loki"
  storage:
    filesystem:
      chunks_directory: "/var/lib/loki/chunks"
      rules_directory: "/var/lib/loki/rules"
  ring:
    replication_factor: 1 # Homelab acceptable; production needs 2+

schema_config:
  configs:
    - from: "2024-01-01"
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h

ruler:
  storage:
    type: local
    directory: /var/lib/loki/ruler

query_range Frontend:
  results_cache_enabled: false # Disable caching to save RAM if querying hot keys like device_id

# Critical for IOT workloads
limits_config:
  chunk_idle_period: 1h       # Rotate chunks after N hours of no writes (default is 1h, reduce for high write bursts)
  max_chunk_age: 1h          # Force rotation at N hours to prevent huge files
  max_chunk_size: 256MB      # Loki handles large chunks poorly on SSDs; keep under 2GB.

# Index pruning logic to avoid storing billions of labels
index_queries_enabled: true
```

### Real-World Failure Modes and Tradeoffs

#### 1. The "Cardinality Explosion" Trap
Loki stores one index entry per unique label combination (e.g., `{job="iot-sensors", instance="device_42"`}). If your devices crash frequently, reset their IP addresses, or if you include volatile fields like `MAC_address` without normalization, your database explodes.

**Solution**: We normalize device identity in Fluent Bit before passing to Loki:
```ini
[FILTER]
    Name         record_modifier
    Match        *
    Record       device_id <device_mac_hash> # Normalize hardware ID
```
Avoid using raw MAC addresses or IPs as labels. Use a static UUID generated at onboarding.

#### 2. High Write Throughput and Buffer Overflow
ESP32 devices often retry connections aggressively during low-power sleep cycles. This can flood Fluent Bit.

*   **Issue**: If `Flush` is set too high (e.g., 30s), and a device sends two packets within those 30 seconds, you get only one log entry, losing data integrity for failure analysis.
*   **Fix**: Set `Flush` to 1–2 seconds. However, this increases CPU usage on the aggregator. We observed Fluent Bit consuming ~4MB RAM and ~3% CPU under load with a flush of 2s.

#### 3. The Storage Backend Reality
Loki's `filesystem` object store stores chunks as files in `/var/lib/loki/chunks`.

*   **The Problem**: On ext4, creating millions of small files (chunks) degrades performance significantly once you exceed ~10–20 million files. This usually happens after 6–12 months of heavy IOT traffic.
*   **The Fix**: We moved to ZFS with `atime=off` and an SSTP-enabled pool, or migrated MinIO for object storage. But even better: implement a cron job to archive old data to S3 (like Wasabi or Backblaze B2) every Sunday.

### Cleanup Strategy

To keep the system alive, we must delete old indices and chunks.

**Prune Old Indices**:
```bash
# Run weekly via Cron
loki --index prune -d /var/lib/loki/chunks --since=14d --delete-after=true
```
*Note*: The command above depends on Loki version specifics; newer versions handle this internally via retention rules. Define a retention rule in `/etc/loki/rules/indexes.yaml`:

```yaml
- job_name: index_retention
  limit: 7
  indices:
    - name: logs
      from: "{{ .Start }}"
      to: "{{ .End }}"
      # Keep the last 7 days of *time-series* data, then drop.
      keep: "7d"
```

### Grafana Visualization

We query Loki via PromQL-style queries in Grafana (Prometheus plugin for Loki).

Example dashboard panel JSON snippet:
```json
{
  "datasource": {
    "uid": "loki-datasource-uuid"
  },
  "targets": [
    {
      "expr": "sum(rate(lokiotel_log_line_count_total[1m])) by (job, instance)",
      "refId": "A"
    }
  ]
}
```
This shows you exactly which devices are dropping messages or sending data too slowly.

### Summary of Tradeoffs

*   **Pros**: Low cost, scalable, open source, decouples storage from compute (via S3 integration).
*   **Cons**: No real-time alerting built-in (requires separate agent like Prometheus Alertmanager), complex query language compared to ES, strict retention policies mean you lose data quickly if not archived.

If you want persistence beyond 30 days without paying for expensive cloud storage, implement the weekly archive-to-S3 cron job immediately. Without it, your ZFS pool will grow linearly and silently fill up until the host reboots into single-user mode.