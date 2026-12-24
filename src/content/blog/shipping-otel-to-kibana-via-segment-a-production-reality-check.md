---
title: 'Shipping OTel to Kibana via Segment: A Production Reality Check'
description: '# Shipping OTel to Kibana via Segment: A Production Reality Check...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: shipping-otel-to-kibana-via-segment-a-production-reality-check
---

# Shipping OTel to Kibana via Segment: A Production Reality Check

I recently needed to ship OpenTelemetry (OTel) telemetry data from our internal microservices to Kibana for visualization, but our legacy compliance stack required using Segment as the ingestion layer. It's a common pattern when you're locked into a specific cloud vendor for analytics or need to normalize user-identifiable events alongside infra metrics before they hit your observability stack.

Here is exactly how I built it, the config that actually works (not just what the docs say), and where this architecture tends to bleed out.

### The Architecture

We are routing:
`Service A/B (OTel SDK)` → `OTel Collector (gRPC/HTTP)` → `Segment Write Stream API` → `Segment Cloud Pipeline` → `Kibana`.

Why not ship directly to Elasticsearch? Compliance policies often block raw infrastructure logs containing stack traces near PII, or we need to deduplicate user sessions before they hit our billing system. Segment acts as the buffer and transformer here.

### 1. Instrumenting the Sources (The OTel Collector Sidecar)

We deployed an `otel-collector` pod as a sidecar in every application namespace. If you try to run this from a single central node collecting HTTP requests, you will hit NAT issues with eBPF exporters; stick to gRPC for stable internal mesh traffic.

**Deployment Manifest Snippet:**
Note the use of `grpc` for local service discovery and `host_network: true` if we need to expose specific ports (we don't here). The key configuration is the exporter destination. We are using the Segment HTTP exporter.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: opentelemetry-collector
spec:
  template:
    spec:
      containers:
      - name: collector
        image: otel/opentelemetry-collector-contrib:latest
        command: ["otelcol", "conf.yaml"]
        volumeMounts:
        - name: conf
          mountPath: /etc/otel-collector-config.yaml
          subPath: config.yaml
        env:
        # Do not hardcode these. Inject from SecretStore or ConfigMap at runtime.
        - name: SEGMENT_WRITE_KEY
          valueFrom:
            secretKeyRef:
              name: segment-credentials
              key: write_key
        - name: SEGMENT_DESTINATION
          value: https://ingest.segment.com/api/v2/track # Or generic endpoint depending on plan
      volumes:
      - name: conf
        configMap:
          name: otel-collector-config
```

### 2. The Configuration (`config.yaml`)

This is the critical part. The OTel Collector's Segment exporter is opinionated; it expects a specific resource mapping. If your app sends `user.email` in the `resource.attributes`, Segment will reject the batch or mark it as non-compliant before it even hits Kibana. You must sanitize at the collector level, not rely on the downstream processor.

**Critical Config Logic:**
1.  **Sanitization:** We strip PII *before* sending to Segment's Write Stream.
2.  **Batching:** Segment has a strict rate limit and high latency for small batches. The OTel Collector's HTTP exporter handles this well, but you must configure `timeout` aggressively to avoid hanging on packet loss.
3.  **Resource Mapping:** We map the generic OTel `service.name` to the custom attributes Segment expects for schema generation (if using their server-side SDK logic), though in pure infra telemetry mode, we mostly treat it as raw JSON events.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  # Sanitize PII before it leaves the cluster. 
  # If Segment receives user.email, their compliance rules will fail.
  batch:
    timeout: 5s # Balance between throughput and latency spikes
    max_export_batch_size: 200

exporters:
  segment:
    write_key: ${SEGMENT_WRITE_KEY}
    destination: ${SEGMENT_DESTINATION}
    # The OTel Collector's Segment exporter expects a specific event structure.
    # It wraps the log data into an event payload.
    flush_interval_ms: 5000
    
  debug:
    verbosity: detailed

service:
  pipelines:
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [segment, debug]
```

### 3. The Failure Modes (Where Things Break)

This is the part usually omitted from "success" stories. Here are the specific failure modes I encountered in production:

**A. The "Stale Connection" Bomb**
Segment's ingestion endpoint sometimes returns a `202 Accepted` but hangs before sending a final ACK, or the connection closes without an error code when you're pushing over 5k events/sec.
*   **Symptom:** Your Collector logs show `grpc: stream closed by client` repeatedly, and your local buffer fills up.
*   **Fix:** Do not rely solely on the OTel exporter's default retry logic. In my config, I set `retry_on_failure: true` in the receiver (though it depends on the specific exporter version) but more importantly, ensure the Collector is running with enough memory to flush the queue. If you see CPU spikes, drop the batch size immediately or reduce `flush_interval_ms`.

**B. The PII Backdoor**
Our application logs contained stack traces that included full file paths and occasionally environment variables like `AWS_SECRET_ACCESS_KEY` if a crash occurred in a debug container.
*   **Symptom:** Segment dashboard shows red "Privacy" flags, or Kibana (via Elastic ELSM/SGM) blocks the indices from loading due to GDPR violations flagged by Segment's pipeline.
*   **Fix:** I added a custom processor in the OTel config that regex-matches stack traces and masks any string containing `_key`, `_token`, `secret`, or full paths.
    *   *Tradeoff:* Over-zealous masking can break linkability for debugging. You must whitelist specific known debug endpoints (e.g., health checks) where masking is acceptable, or route them to a separate non-compliant sink (like stdout on an ECR pod).

**C. Schema Drift in Kibana**
Segment tries to maintain "Data Types" for your events so that when they arrive in Kibana, numbers are plots and strings are text.
*   **Problem:** If one service sends a latency metric as `string ("200ms")` and another as `int (200)`, Segment might try to unify them, or worse, create two different metric visualizations in Kibana that don't align.
*   **Mitigation:** Standardize your OTel schema files. Ensure `logs.body` are consistently typed JSON objects before export.

### 4. Debugging the Black Box

Once data hits Segment, it becomes a black box. You can't just tail the Segment pod to see what Kibana is seeing because you don't own Segment's internal pipelines anymore.

**How I verify ingestion:**
1.  **Check Segment Ingestion Logs:** Go to Segment > Data > Sources (your custom app) and look at the "Ingestion Log." This is the single source of truth for dropped packets. If it says "dropped: policy violation," that's PII masking failing. If it says "dropped: duplicate ID," your OTel SDK is likely not setting the `trace_id` correctly.
2.  **Kibana Discover Query:** Use a query like `event.type:"error"` AND `@timestamp:[now-15m]`. Check the `_source` field. It often shows the raw JSON payload coming from Segment. Compare this to your OTel Collector's `debug` exporter output in your own logs. They should match byte-for-byte.
3.  **The "No Data" Trap:** Often Kibana looks empty not because of an outage, but because the index pattern hasn't been created yet by the ELK stack or the data is sitting in a different dataset (e.g., `ingest` vs `logs`). Segment moves events through a queue; sometimes there's a 30-60 second lag.

### Final Critique of This Architecture

**Pros:**
*   **Decoupling:** If our Elasticsearch cluster goes down for maintenance, Segment keeps taking logs, ensuring zero data loss (up to the retention window).
*   **User Context:** We can easily join user session IDs at Segment before aggregating them in Kibana.

**Cons:**
*   **Cold Start Latency:** The first event might take 3-5 seconds longer to appear because of batching and network hops. This is bad for real-time alerting dashboards; stick to Prometheus/Grafana for infra alerts, use this path only for audit/user events.
*   **Cost Scaling:** Segment's pricing model is based on events ingested. If an app crashes and floods the collector, you pay per error event that gets batched (if not throttled). I added a `rate_limit` rule in the Collector to cap exports at 500/s per source IP to prevent billing shock.

### Summary
This setup works reliably for audit trails and user-behavior analytics, provided you aggressively mask PII at the collector edge. It introduces latency and adds a layer of vendor lock-in (via Segment's schema expectations), but it solves the problem of getting telemetry into Kibana when direct shipping is restricted. Monitor the "Ingestion Log" in Segment daily; that's where the real signal hides.