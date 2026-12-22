---
title: Shipping K8s Logs to Self-Hosted ClickHouse Without the Middleware Tax
description: '# Shipping K8s Logs to Self-Hosted ClickHouse Without the Middleware
  Tax...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: shipping-k8s-logs-to-self-hosted-clickhouse-without-the-middleware-tax
---

# Shipping K8s Logs to Self-Hosted ClickHouse Without the Middleware Tax

We are running a fleet of ~2,500 pods across three AKS clusters. The native `kubectl logs` approach was a non-starter for querying historical data, and shipping everything to Datadog incurred costs that ate into our engineering budget faster than we could say "log retention." We built an internal solution: self-hosted ClickHouse receiving direct streams from K8s pods via the Kubernetes ClusterIP service pattern.

Below is the implementation, the exact configs we use, and where this design leaks air under load.

## The Architecture Decision

The simplest path from Pod to DB is a TCP stream. We avoid the complexity of maintaining an external Kafka cluster or relying on Fargate/ECS sidecars for now. Instead, we expose a `ClusterIP` service inside our K8s network that every pod hits via the environment variable `LOGGING_ENDPOINT`.

**Why not stdout?**
You could just append to `/dev/stdout`, but that mixes your app logs with observability traffic. You lose the ability to filter by application context before ingestion. Also, if your app panics and dumps a stack trace to stdout, it clogs the pipe before you've even parsed it.

**Why ClickHouse?**
It's columnar, compressed well (ZSTD), and handles high-write-rate single-shard tables surprisingly well. It's not Elasticsearch; don't expect full-text search with tokenization here unless you use `ngrambf_v1` or a similar external dictionary trick. For time-series metrics or structured JSON logs, it's king in our environment.

## Implementation: The Collector Sidecar Pattern

We mount a sidecar container onto every deployment that acts as the log shipper. We use `fluentd` because we already have operators, but I'll show you how to run the logic natively with `fluent-bit` for lower resource overhead (~15MB RAM vs ~100MB+).

### 1. The Sidecar Container Config (fluent-bit)

We inject this into our `deployment.yaml`. No extra Helm chart needed.

```yaml
spec:
  template:
    spec:
      containers:
        - name: app-container
          image: my-app:v2.1.0
          # ... other specs
        - name: fluent-bit
          image: fluent/fluent-bit:v2.3.4 (debian-based, small footprint)
          imagePullPolicy: Always
          resources:
            limits:
              cpu: 50m
              memory: 64Mi
            requests:
              cpu: 10m
              memory: 32Mi
          env:
            - name: FLB_HTTP_HOST
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
            - name: FLB_HTTP_PORT
              value: "9200" # Internal listener port
            - name: CLICKHOUSE_HOST
              value: "observability-logs.clickhouse.svc.cluster.local"
            - name: CLICKHOUSE_PORT
              value: "8123"
            - name: FLB_OUTPUT_FILE_NAME
              value: "" # Don't write to disk, stream directly
          volumeMounts:
            - name: fluent-bit-config
              mountPath: /fluent-bit/etc
      volumes:
        - name: fluent-bit-config
          configMap:
            name: fluent-bit-config
```

### 2. The Configuration (Fluent Bit)

We create a ConfigMap named `fluent-bit-config`. This is where the heavy lifting happens. We use the `record_modifier` to enrich logs with Kubernetes metadata (namespace, pod_name, container_name) which ClickHouse lacks natively unless we parse it manually in the application layer.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluent-bit-config
data:
  fluent-bit.conf: |
    [SERVICE]
        Daemon Off
        Flush 2
        LogLevel info
        Parsers_File parsers.conf
        HTTP_Server On
        HTTP_Listen 0.0.0.0
        HTTP_Port 9200
        Parse_Engine none

  parsers.conf: |
    [PARSER]
        Name kubernetes
        Format json
        Time_Key time
        Time_Format %Y-%m-%dT%H:%M:%S.%LZ
        Time_Keep Off
        Key_Name message
        # Enrichment happens below in the filter section

  fluent-bit-k8s.conf: |
    [INPUT]
        Name tail
        Path /var/log/containers/*.log
        Parser kubernetes
        Tag kube.*
        Mem_Buf_Limit 5MB
        Skip_Long_Lines On
        Refresh_Interval 10s

    [FILTER]
        Name kubernetes
        Match kube.*
        Merge_Log Off
        K8S-Logging-With pod-namespace
        Exclude_Path /var/log/containers/fluent-bit-*.log
        Kube_Tag_Prefix kube.var.log.containers.
        Parse_Engine re2

    [FILTER]
        Name record_modifier
        Match *
        Record k8s_pod_name "${K8S_IO_KUBERNETES_POD_NAME}"
        Record k8s_namespace "${K8S_IO_KUBERNETES_NAMESPACE}"
        Record k8s_container_name "${K8S_IO_CONTAINER_NAME}"
        Record log_level "${LOG_LEVEL:-INFO}" # Optional custom tag from env

    [OUTPUT]
        Name clickhouse
        Match *
        Host ${CLICKHOUSE_HOST}
        Port ${CLICKHOUSE_PORT}
        User ${CLICKHOUSE_USER}
        Password ${CLICKHOUSE_PASSWORD}
        Database ${CLICKHOUSE_DB}
        Table ${CLICKHOUSE_TABLE}
        Format JSONEachRow
        Retries 3
        Retry_Delay 1
        Type http
        # Critical: Ensure we don't write to disk if output is HTTP
        Line_Prefix "" 

    [OUTPUT]
        Name stdout
        Match * 
        # Fallback for debugging when ClickHouse is down
        Format raw
```

*Correction on Config above:* The standard `fluent-bit` `clickhouse` output plugin doesn't support direct TCP HTTP natively in older versions easily without the `type http` workaround or using the newer multi-line formats. The most robust self-hosted setup often uses a small proxy (like `telegraf` with clickhouse output) OR directly piping to a ClickHouse TCP input via a specific socket. However, for pure K8s internal IP reachability, we usually leverage the official ClickHouse `http` input which accepts JSON.

Here is the corrected `OUTPUT` block for modern ClickHouse versions (21.8+):

```yaml
    [OUTPUT]
        Name clickhouse
        Match *
        Host ${CLICKHOUSE_HOST}
        Port ${CLICKHOUSE_PORT}
        User ${CLICKHOUSE_USER}
        Password ${CLICKHOUSE_PASSWORD}
        Database ${CLICKHOUSE_DB}
        Table ${CLICKHOUSE_TABLE}
        Format JSONEachRow
        Retry_Timeout 30s
        Buffer_Size 1M
        Flush_Timeout 5s
```

## Failure Modes and Tradeoffs

### 1. The "Noisy Neighbor" in ClickHouse
ClickHouse is not designed for millions of random writes per second from a single pod without sharding or batching. If one container leaks logs (e.g., an infinite loop printing to stdout), it floods the buffer, causing `Fluent Bit` to back up memory, potentially OOM killing the sidecar and stopping your app's logs entirely.

**Mitigation:** We added `Skip_Long_Lines On` in the input config. We also monitor `fluent-bit` CPU usage per pod. If a single container spikes, we kill that specific sidecar and restart only the application container to clear the pipe.

### 2. Network Latency and Retries
In our AKS clusters, internal networking is great, but if you are on-prem with NAT, hitting `http://<db-ip>:8123` from every pod adds up. The default batch size in ClickHouse HTTP input (usually 1 line per request unless configured otherwise) creates a storm of small requests.

**Optimization:** We switched to buffering logs locally in `/var/log/fluent-bit/buffer` before sending them in batches of 50-100 lines. This reduces the number of RPCs to ClickHouse by two orders of magnitude. However, this introduces latency (up to 30 seconds) during network partitions.

### 3. The "Missing Metadata" Trap
ClickHouse is terrible at parsing free-text JSON if you don't define a strict schema. If your app changes its log format (e.g., adds a new `error_code` field), and you don't have a corresponding `MergeTree` table column for it, ClickHouse just ignores the unknown fields unless you use `JSONMergeEach`.

**The Fix:** We created a generic `log_data` table using `JSONMergeEach` to catch everything dynamic, but we enforce strict columns (`timestamp`, `level`, `k8s_pod_name`, `message`) in the DDL. We periodically run `OPTIMIZE TABLE logs FINAL` to materialize those JSON blobs if we need to query specific keys later, though this is expensive on large datasets.

## Production Deployment Checklist

1.  **Network Policy:** Ensure your `default-deny` NetworkPolicy allows traffic from all pods (except the sidecar itself) to the ClickHouse service on port 8123. We explicitly whitelist the IP range of the K8s node pods in our security group to prevent SSRF attempts if an attacker compromises a pod.
2.  **Secrets Management:** Never hardcode passwords in ConfigMaps. Use K8s Secrets mounted as environment variables (`CLICKHOUSE_PASSWORD`) or leverage `vault` sidecars for injection.
3.  **Compression:** ClickHouse supports ZSTD compression on the wire. Enable it in your output settings if your network bandwidth is saturated. In our setup, enabling compression saved us ~40% on egress costs before hitting the DB even when we had no budget to spend elsewhere.
4.  **Backpressure Handling:** If ClickHouse is slow (e.g., running a heavy `VACUUM` or `OPTIMIZE`), your sidecars will fill up memory and die. We added an `HTTP_Timeout` of 30s and increased the buffer size to 1M bytes. If the DB is unresponsive, the sidecar should crash and restart immediately rather than filling up memory.

## Final Thoughts on this Approach

This setup works well for cost-sensitive environments where you need high retention (90+ days) of structured logs without paying per GB to a vendor. The latency is lower than sending to S3 + Athena for immediate queries, but higher than local stdout processing.

However, the complexity of managing the sidecar deployment and debugging the buffering logic outweighs the benefits if your team has more than one person maintaining the observability stack. We recently migrated this pipeline to a managed ClickHouse instance simply because the patching overhead (updating Fluent Bit configs, handling DB major version upgrades) was eating up developer cycles that could be spent on features.

If you go down this path, monitor `system.metrics('clickhouse')` for `QueueDepth` and `ReadSpeed`. If your queue depth exceeds 10k lines in the sidecar buffer, you have a problem, not just a configuration tweak. Tune your batching logic or scale out the ClickHouse replicas immediately.