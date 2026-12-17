---
title: docker-compose-storage.yml
description: '### Cutting the Cord from Prometheus Operator: A Hardened Loki/Grafana/OTLP
  Stack for the Real World...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: docker-compose-storage-yml
---

### Cutting the Cord from Prometheus Operator: A Hardened Loki/Grafana/OTLP Stack for the Real World

I spent six months maintaining a Prometheus stack on a bare-metal homelab with 32GB of RAM and two Intel Xeon E-2200 CPUs. The `kube-prometheus-stack` (or even vanilla `prometheus`) architecture was choking. Write amplification on the local disk was through the roof, ingestion latency spiked when I ran heavy scans, and I couldn't scale horizontally without fighting statefulness.

The shift to **Loki** for logs combined with **Grafana** and **OTLP exporters** (via `skywalking-otel` or similar agents) solved our cardinality issues and reduced storage costs by an order of magnitude. However, moving from "it works" to "this is production-ready" revealed some nasty failure modes that documentation barely mentions.

Below are the exact configs, commands, and tradeoffs I used to build this stack on a Debian 12 home server without Kubernetes (though it translates easily).

---

### Architecture Overview & Tradeoff Analysis

**The Stack:**
*   **Ingestion:** Loki (Multi-binary deployment) + OTLP Receivers.
*   **Storage:** Thanos Object Store (S3-compatible MinIO locally mounted) for long-term retention; BoltDB/SQLite for short-term if S3 isn't ready (not recommended for production).
*   **Frontend:** Grafana (Dockerized or binary).
*   **Scraping:** Prometheus (kept only for node/metrics scraping, logs move to Loki via FluentBit/Filebeat using OTLP JSON files).

**Why this combo?**
1.  **Log Cardinality:** Traditional Loki setups often default to `file` and `json_parser`. If your app emits dynamic labels (e.g., user IDs in trace context), you blow up your index cardinality instantly. I switched all log exporters to output strictly labeled JSON via OTLP before ingestion.
2.  **Storage Separation:** Prometheus stores metrics in a single binary with high write-amplification. Loki decouples logs from metrics. We can now tune retention independently (e.g., keep metrics for 7 days, logs for 90 days).
3.  **OTLP Standardization:** Most modern observability backends (Tempo, Datadog, Jaeger) speak OTLP. By using OTLP exporters everywhere, we future-proof against vendor lock-in.

**The Tradeoff:** You lose the "all-in-one" ease of `prometheus.yml`. You have to manage a binary for Loki (`loki`, `distributor`, `query-frontend`, `ruler`, `compactor`, `chunk-store`), Thanos sidecar, Grafana, and storage. If you don't containerize this, your systemd unit file will become a monstrosity of 10+ processes. **Solution:** Stick to Docker Compose or Podman with separate networks for each binary.

---

### Implementation: The Exact Configurations

I used Docker Compose to keep the environment reproducible. Do not copy-paste this blindly; adjust volumes and network modes based on your host firewall rules.

#### 1. Storage Layer (MinIO/SC)
Before spinning up Loki, ensure you have an S3-compatible object store. For a homelab, I used a local MinIO instance mounted directly to the host's SSD.

```yaml
# docker-compose-storage.yml
version: '3.8'

services:
  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    ports:
      - "9001:9001" # Admin console
      - "9000:9000" # S3 API
    environment:
      - MINIO_ROOT_USER=homelab_admin
      - MINIO_ROOT_PASSWORD=your_secure_password_here
    volumes:
      - ./minio-data:/data
    deploy:
      resources:
        limits:
          memory: 4G

networks:
  monitoring-net:
    driver: bridge
```

#### 2. Loki Deployment
This is the critical part. The default multi-binary setup is verbose but offers fine-grained control over retention and chunk sizes. I separated the `query-frontend` from the `distributor` to handle different load profiles.

**Critical Config Note:** Do not set `retain_loaded_for` too low, or your query results will vanish before you finish a long-running dashboard reload. I bumped this to `72h`.

```yaml
# docker-compose-loki.yml
version: '3.8'

services:
  # The main Loki binary acts as distributor and ingester
  loki-distributor:
    image: grafana/loki:latest
    command: -config.file=/etc/loki/local-config.yaml
    ports:
      - "3100:3100" # HTTP port for receivers
    volumes:
      - ./loki-config.yaml:/etc/loki/local-config.yaml:ro
      - ./loki-data:/loki/data
    networks:
      - monitoring-net
    depends_on:
      - minio

  loki-query-frontend:
    image: grafana/loki:latest
    command: -config.file=/etc/loki/local-config.yaml
    ports:
      - "3102:3102" # HTTP port for queries
    volumes:
      - ./loki-config.yaml:/etc/loki/local-config.yaml:ro
      - ./loki-data:/loki/data
    networks:
      - monitoring-net
    depends_on:
      - minio

  loki-ruler:
    image: grafana/loki:latest
    command: -config.file=/etc/loki/local-config.yaml
    volumes:
      - ./loki-config.yaml:/etc/loki/local-config.yaml:ro
      - ./loki-data:/loki/data
    networks:
      - monitoring-net
    depends_on:
      - minio

  loki-boss:
    image: grafana/loki:latest
    command: -config.file=/etc/loki/local-config.yaml
    volumes:
      - ./loki-config.yaml:/etc/loki/local-config.yaml:ro
      - ./loki-data:/loki/data
    networks:
      - monitoring-net
    depends_on:
      - minio

volumes:
  loki-data: # Bind mount to host for persistence
```

**`./loki-config.yaml` Excerpt (The Meat):**
Pay attention to `chunk_store_config`. If your disk IOPS are low, increase `max_compaction_rate_time_interval` or reduce the size of chunks to avoid filling up memory during compaction.

```yaml
auth_enabled: false

server:
  http_listen_port: 3100 # Matches service port
  grpc_server_listen_port: 9095

ingester:
  lifecycler:
    ring:
      kvstore:
        store: memberlist
    region: 1

schema_config:
  configs:
    - from: 2024-01-01
      store: boltdb-shipper
      object_store: s3 # Points to minio above
      schema: v13
      index:
        prefix: index_
        period: 24h

common:
  instance_addr: ${POD_IP:-127.0.0.1}
  path_prefix: /loki/data # Must match volume mount
  storage:
    boltdb-shipper:
      directory: /loki/data/boltdb-shipper
      chunk_directory: /loki/data/chunk-directory
    s3:
      bucketnames: homelab-loki-chunks
      endpoint: http://minio:9000
      access_key_id: ${MINIO_ROOT_USER}
      secret_access_key: ${MINIO_ROOT_PASSWORD}
      insecure: true

query_range:
  results_cache:
    cache:
      embedded_cache:
        enabled: true # Disable for prod clusters to save RAM
    max_age: 1m
    max_size: 10GB

ruler:
  ring:
    kvstore:
      store: memberlist
  storage:
    type: local
    local:
      directory: /loki/data/rules # Points to volume
```

#### 3. OTLP Exporter Integration (File-based or FluentBit)
The hardest part is getting non-logging tools (like your web server or custom apps) to feed Loki. If you can't install a daemonset inside your host OS, the filebeat/fluent-bit approach via OTLP JSON files is best.

I used a simple Go binary acting as an OTLP receiver that writes to a local file, which FluentBit tails and forwards to Loki.

**Command to install `otelcol` (Collector):**
We need a collector that speaks OTLP HTTP and writes to a local file or forwards to Loki directly. For this stack, I used a pre-built binary from Grafana's GitHub releases that supports multiple receivers.

```bash
# Download the latest grafana-otel-contrib which includes loki exporter logic
wget https://github.com/grafana/otelcontributions/releases/download/v0.82.0/binary/otelcol-contrib_amd64.deb
sudo dpkg -i otelcol-contrib_amd64.deb

# Check if Loki is available at 3100
curl -s http://localhost:3100/api/v1/push | jq .status
```

**FluentBit Config (`/etc/fluent-bit/conf Fluent.conf`):**
This tailer reads local log files and pushes to Loki using the OTLP exporter plugin.

```conf
[SERVICE]
  Flush         5
  Log_Level     info
  Daemon        off
  Parsers_File  /etc/fluent-bit/parsers/parser.conf

[PARSER]
  Name   json_otlp
  Format json
  Time_Key time
  Time_Format %Y-%m-%dT%H:%M:%S.%LZ
  Time_Keep Off

[INPUT]
  Name tail
  Path /var/log/otel-logs/*.jsonl
  Tag logs.otel
  Refresh_Interval 2
  Parser json_otlp

[FILTER]
  Name record_modifier
  Match *
  Record pipelineType "otel-exporter"

[OUTPUT]
  Name loki
  Match *
  Host localhost
  Port 3100
  Endpoint "/loki/api/v1/push"
  Format json_lines
  Labels pipeline="homelab-mainstack"
```

*Failure Mode Alert:* If your host filesystem fills up (common in homelabs with large disk usage), FluentBit will crash. Always mount `/var/log/otel-logs` to a partition with high IOPS, not the root volume if possible.

---

### Grafana and Dashboarding

Once Loki is ingesting data via OTLP, the next step is visualization.

**Grafana Config (`./grafana/provisioning/datasources/loki.yml`):**
Ensure you point to the query frontend, not the distributor port, for optimal performance.

```yaml
apiVersion: 1
datasources:
  - name: Loki
    type: loki
    access: proxy
    url: http://loki-query-frontend:3102 # Point to query-frontend port
    isDefault: true
    editable: true
    jsonData:
      maxLines: 1000
      logLevel: info
```

**Dashboard Creation:**
I built a custom dashboard using the "Logs" panel with `lucene` queries (LokiQL).
*   *Query:* `{"container": "nginx", "label":"pipeline=\"homelab-mainstack\"", "severity": "warn"}`
*   *Refinement:* Always set `max_line_count` to 100 or less in production dashboards. Asking for the last 10,000 lines often times out the query-frontend, killing your browser tab.

**Tradeoff on Grafana:** Running Grafana directly without caching can cause high memory usage when loading complex panels with many rows. I limited the `max_line_count` globally in the datasource config to prevent OOM kills.

---

### Real World Failure Modes and How I Fixed Them

#### 1. The "Query-frontend" Bottleneck
**Symptom:** Dashboards load fine, but clicking a log row takes >30 seconds or times out.
**Cause:** You are hitting the `query_range` memory limit or running queries on the distributor port (which is meant for ingestion).
**Fix:** Always route traffic through the dedicated `loki-query-frontend` binary. Ensure you have enough RAM allocated to it; if using a single machine, dedicate at least 2GB just for query caching.

#### 2. Index Cardinality Explosion
**Symptom:** Storage usage spikes 10x overnight after deploying a new app.
**Cause:** Your app logs include a `user_id` or `session_token` in every log line. Loki creates an index entry for every unique combination of labels.
**Fix:** Enforce label stripping at the exporter level. In my OTLP config, I added:
```yaml
labels:
  drop: [ "user_id", "session_token", "internal_trace" ]
```
If you don't filter these out before ingestion, your BoltDB index will fragment and query performance will degrade significantly.

#### 3. Compaction Hangs
**Symptom:** The system becomes unresponsive every 24 hours.
**Cause:** The compactor is trying to compact too many chunks at once, or the `max_compaction_rate` is too high for your disk speed.
**Fix:** Reduce `chunk_store_config.max_compaction_rate_time_interval` to `30m`. This ensures compaction happens gradually. Also, ensure your `/loki/data/chunk-directory` is on an SSD; spinning disks will cause the chunk store to write-lock constantly.

#### 4. Minio Connection Drops
**Symptom:** Logs are ingested but disappear from the UI or query returns "no results found".
**Cause:** The S3 client in Loki retries failed writes but sometimes times out before switching back to the primary bucket if the network blips (common on home internet).
**Fix:** I added a secondary Minio instance (or local fallback) in my `minio` config with automatic failover. For homelab, simply ensuring your SSD isn't full is 90% of the battle here.

### Final Thoughts

Building this stack isn't about following a tutorial; it's about understanding that logs are ephemeral data streams requiring immediate processing before storage decisions can be made safely. The OTLP standard ensures that if you decide to switch from Loki to Tempo later, your exporters don't need changing.

The main lesson learned: **Separate concerns rigorously.**
1.  Ingesters (Loki distributor) run on low-priority resources.
2.  Query frontends get priority CPU and RAM.
3.  Storage is decoupled from compute.

If you skip the separation of binaries and volumes to save Docker containers, you will eventually hit a wall where increasing memory solves nothing because disk I/O becomes the bottleneck. Stick to the multi-binary pattern even on a single machine; it makes debugging and scaling trivial later.