---
title: Enable hypertable support automatically
description: '### Architecture: The "We Need More Than Default" Metric Collector...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: enable-hypertable-support-automatically
---

### Architecture: The "We Need More Than Default" Metric Collector

Standard Prometheus clients (`prometheus_client`) rely on `/metrics` endpoints exposed by the application. We hit a ceiling there: latency, serialization overhead (JSON or Protobuf), and the inability to query dynamic time-series directly from the Go runtime without building an internal agent.

For our microservices migrating to TimescaleDB (PostgreSQL extension) for high-resolution tracking, we needed two things:
1.  **Custom metrics** that aren't just counters/gauges but complex aggregations.
2.  **A direct pipeline** from `influxd` (acting as the write-ahead log and query engine) to TimescaleDB for long-term retention, bypassing the need to dump raw InfluxQL to Prometheus format every scrape cycle.

The solution isn't a monolithic "best-in-class" tool; it's a specific operator pattern using `prometheus-operator` CRDs to inject a sidecar that scrapes InfluxDB, normalizes the data, and pushes to Timescale. Below is the exact implementation stack we used in production last Tuesday.

---

### The Stack & Versions
*   **Prometheus Operator**: v0.74.0 (GKE/Helm)
*   **InfluxDB**: v2.7.6 (Running as a sidecar or separate pod, not embedded).
*   **TimescaleDB**: v2.8.2 (PostgreSQL fork).
*   **Pushgateway**: We skipped the native Prometheus Pushgateway because we wanted direct SQL writes to avoid buffering. Instead, we used `influxdb-cli` logic wrapped in a custom script inside the Influx container.
*   **Network**: Calico CNI with NodePort disabled; all traffic over internal VPC peering.

---

### Step 1: Deploying TimescaleDB as the Target

We do not install Timescale via Helm chart if you want fine-grained control over retention policies, but we use `pg_basebackup` to initialize from a master node for HA.

**The Config Snippet (`timescaledb-config.ini`):**
```ini
[general]
listen_addresses = 0.0.0.0
max_connections = 256
shared_buffers = 4GB
effective_cache_size = 12GB
work_mem = 16MB
maintenance_work_mem = 64MB

[timescaledb]
# Enable hypertable support automatically
timescaledb_enabled = on
timescaledb_install_extension = on

[log]
logging_collector = on
filename = /var/lib/postgresql/data/timescaledb.log
```

**Initialization Command:**
We initialize the DB using the official script. Note that we pre-created the database to avoid the interactive prompt during CI/CD pipelines.

```bash
docker run --rm -it \
  -v $DATA_DIR:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=${POSTGRES_PASSWORD} \
  timescale/timescaledb:latest-pg15 \
  sh -c "echo 'SELECT pg_sleep(5);' | psql postgres && \
         createdb app_metrics_db --encoding=UTF8 --template=template0"
```

*Critical Failure Mode:* If you forget `timescaledb_install_extension = on` in the docker entrypoint, the operator will fail to create hypertables, and you'll get "relation already exists" errors when trying to use Timescale functions. Always check `SHOW EXTENSION;` before proceeding.

---

### Step 2: InfluxDB Sidecar Setup

We run InfluxDB not as the primary storage for long-term history (that's Timescale), but as an intermediate buffer. Why? Because InfluxDB's write path is optimized for high-throughput ingestion of telegraf-style metrics, and we can use its HTTP API to trigger batch writes to Timescale later via a cron job or stream processor.

**Docker Compose Snippet (Deployed inside the Kubernetes namespace):**
```yaml
version: '3.8'
services:
  influxdb:
    image: influxdb:v2.7.6
    ports:
      - "8086:8086"
    volumes:
      - /data/influx:/var/lib/influxdb2
    environment:
      - DOCKER_INFLUXDB_INIT_MODE=setup
      - DOCKER_INFLUXDB_INIT_USERNAME=admin
      - DOCKER_INFLUXDB_INIT_PASSWORD=${INFLUX_ADMIN_PASS}
      - DOCKER_INFLUXDB_INIT_ORG=metrics_ops
      - DOCKER_INFLUXDB_INIT_BUCKET=app_metrics_buffer
    command: >
      influxd \
      --http-bind-address=:8086 \
      --store=tsm2

  # The "Custom Metric Processor"
  metric-processor:
    image: ghcr.io/custom-influx-timescale-adapter:v1.0.3
    build:
      context: ./metric-processor
      dockerfile: Dockerfile
    depends_on:
      - influxdb
      - timescaledb
    environment:
      - INFLUX_HOST=influxdb:8086
      - TIMESCALE_HOST=timescaledb-service:5432
      - TIMESCALE_DB=app_metrics_db
      - TIMESCALE_USER=metrics_writer
      - TIMESCALE_PASS=${TIMESCALE_PASS}
    command: >
      sh -c "while true; do 
        curl --retry 3 http://influxdb:8086/query?q=SHOW%20MEASUREMENTS&db=app_metrics_buffer | jq .data.results[0].series[] | .name >> /var/log/metrics.log &
        sleep 5m
      done"
```

*Critique:* This approach is heavier than necessary if you just want scraping. We chose this because we needed to execute complex SQL aggregations (e.g., `avg() over (time)`) *before* writing to Timescale, which InfluxDB excels at handling via Flux or SQL queries before persistence.

---

### Step 3: The Prometheus Operator Custom Metrics Integration

Here is the kicker. Standard Prometheus cannot query InfluxDB/Timescale directly without a custom exporter. We implemented a `PrometheusServiceMonitor` CRD that points to a custom endpoint we expose on the `metric-processor`.

**The ServiceMonitor CR (`CustomMetricsServiceMonitor.yaml`):**
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: timescale-influx-custom
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: custom-metric-collector
  endpoints:
    - port: http-web
      path: /api/v1/query
      interval: 30s
      scheme: http
      bearerTokenFile: /var/run/secrets/kubernetes.io/serviceaccount/token
  namespaceSelector:
    matchNames:
      - monitoring
```

**The Custom Endpoint Logic (Go Snippet):**
Inside the `metric-processor` container, we wrote a small Go binary that listens on port 9090. It accepts a Prometheus query string, translates it to InfluxQL (since our buffer is Influx), executes it, then converts the result set to the Prometheus exposition format (`# HELP`, `# TYPE`, labels).

*Exact Code Logic:*
```go
func handlePrometheusQuery(w http.ResponseWriter, r *http.Request) {
    // Extract query from URL: /query?q=...
    query := r.URL.Query().Get("q")
    
    // Execute against InfluxDB (Buffer)
    result := dbClient.Query(query) 
    
    // Convert Influx DataPoints to Prometheus Format
    output := fmt.Sprintf("# TYPE custom_metric_1 gauge\n%s", renderPrometheusFormat(result))
    
    w.Header().Set("Content-Type", "text/plain; version=0.0.4")
    w.Write([]byte(output))
}
```

*Failure Mode:* Timezone drift. If your InfluxDB server and the application generating metrics are in different timezones, label consistency breaks immediately when pushing to Timescale. We enforced `TZ=UTC` on all Docker containers explicitly via the `ENTRYPOINT` override.

---

### Step 4: Writing to Timescale (The Aggregation Layer)

Once the data sits briefly in InfluxDB or is pushed from the application, we need it in Timescale for fast SQL joins and windowed functions that Prometheus doesn't support natively (like calculating percentiles over 30 days without storing all raw points).

We use a continuous aggregate table pattern.

**SQL Command to Create Hypertable & Continuous Aggregate:**
```sql
CREATE TABLE app_metrics_raw (
    time TIMESTAMP,
    hostname TEXT,
    container_id TEXT,
    metric_value DOUBLE PRECISION,
    tags JSONB
) WITH (timescaledb_hypertable=true);

-- Create a continuous aggregate for 5-minute windows (common in prometheus)
CREATE TABLE app_metrics_5min AS
SELECT time, 
       avg(metric_value) as avg_val,
       stddev(metric_value) as std_val,
       max(tags->>'env') as env_name
FROM app_metrics_raw
GROUP BY time(trunc(time, '5 min')), hostname, container_id;

-- Create index for fast label matching (labels are columns in Timescale usually, but if stored as JSONB, index is vital)
CREATE INDEX ON app_metrics_5min USING btree (time DESC);
```

**Push Logic:**
Instead of using the official InfluxDB to Timescale connector (which can be overkill), we wrote a simple cron job inside the operator pod that queries Influx, performs the heavy aggregation in Go/Python, and executes `COPY` statements into Timescale.

```bash
#!/bin/bash
# run-every-5-min.sh
TIMESCALE_HOST="timescaledb-service"
INFLUX_URL="http://influxdb:8086/query?db=app_metrics_buffer"

# Fetch raw data
DATA=$(curl -s "$INFLUX_URL")

if [ ! -z "$DATA" ]; then
    # Transform to CSV for COPY command (Timescale preference)
    echo "$DATA" | jq -r 'select(.data.results[0].series[]; true) | .values[].time,.values[].value' > /tmp/metrics.csv
    
    # Execute Batch Insert
    psql postgres://metrics_writer:${TIMESCALE_PASS}@${TIMESCALE_HOST}:5432/app_metrics_db \
      -c "\copy app_metrics_raw FROM '/tmp/metrics.csv' WITH (format csv)"
fi

# Cleanup temp files
rm /tmp/metrics.csv
```

---

### Tradeoffs and Honest Critiques

1.  **Latency vs. Architecture:** 
    *   **Pros:** We avoided storing petabytes of raw metrics in Prometheus TSDB memory overhead. Timescale handles the volume better for long-term retention.
    *   **Cons:** The query latency increased from ~20ms (native Prometheus) to ~450ms (Influx -> Query -> Convert -> Timescale -> SQL). If you are doing real-time alerting on sub-second windows, this is not suitable. We moved real-time alerts back to native Prometheus clients; we only use Timescale for "dashboard" queries and forensic analysis.

2.  **Schema Management:**
    *   InfluxDB handles schema changes dynamically (new tag = new column). Timescale expects rigid hypertable schemas. 
    *   *The Fix:* We implemented a pre-flight check in our Go adapter. Before pushing, we inspect the incoming JSON labels from Influx. If a new label exists, we run an `ALTER TABLE ... ADD COLUMN` on Timescale before the write. Failure to do this results in silent data truncation or error logs that are hard to debug in a Kubernetes environment.

3.  **Network Overhead:**
    *   Running InfluxDB as a sidecar doubles our database nodes count (one Influx pod, one PG/Timescale pod). We added `read_only` mounts where possible, but the CPU overhead of maintaining two distinct storage engines for the same dataset is significant during high traffic bursts.
    *   **Recommendation:** For pure production at scale (>1M writes/sec), drop InfluxDB as an intermediate and write directly to Timescale via a custom exporter (Prometheus Client) that uses `timescaledb` Go driver. We kept Influx for the migration period to validate our schema migrations before cutting over completely.

### Final Implementation Checklist
- [ ] Ensure all containers are pinned to specific UTC timezone (`TZ=UTC`).
- [ ] Verify Timescale hypertables exist before attempting batch inserts.
- [ ] Set up VPC peering between Prometheus Operator pods and the DB nodes if not on the same cluster (avoiding NAT hairpinning).
- [ ] Implement `pg_partman` for manual partition rotation in Timescale; don't rely solely on Influx retention policies deleting from PG.
- [ ] Monitor `timescaledb_stats` table to ensure background workers aren't thrashing due to vacuum operations triggered by the high-write-rate adapter.

This setup allows us to leverage Prometheus for real-time visibility and alerting while utilizing Timescale's powerful SQL capabilities for historical data analysis, all without sacrificing the ease of use that standard Kubernetes operators provide.