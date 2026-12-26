---
title: 'Correlating Traces with Grafana Loki: A Hands-On Implementation Guide '
description: '# Correlating Traces with Grafana Loki: A Hands-On Implementation Guide
  and Reality Check...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: correlating-traces-with-grafana-loki-a-hands-on-implementation-guide-and-reality-check
---

# Correlating Traces with Grafana Loki: A Hands-On Implementation Guide and Reality Check

We recently migrated our internal microservices observability stack from an all-Jaeger setup to a Loki-based architecture for log aggregation, but we needed distributed tracing without the overhead of maintaining a full OTel Collector or Tempo cluster. The goal was simple: ship logs with trace context, store them in Loki, and query them in Grafana using `trace.id` as a correlation vector.

It works, but it's not magic. Here is the exact implementation, the config files we used, and where things break in production.

## 1. The Architecture Decision

We chose **Wasm-based instrumentation** (`otelcol-lambda` or equivalent) injected directly into our Java/Go runtimes to avoid sidecar complexity for legacy services that can't run a process manager. The flow is:
1. Application starts tracing (OpenTelemetry SDK).
2. Wasm agent captures the trace context and injects `trace_id` and `span_id` into every stdout/stderr log line via regex or structured JSON.
3. Logshipper sends these logs to Loki with the `trace.id` label enabled.
4. Grafana queries Loki filtering by `ltrace_id`.

**Tradeoff:** We lose temporal ordering of spans within a single log file if the app flushes batches non-monotonically, but for alerting and debugging "what happened," this is acceptable. We gain: zero additional binaries on nodes (just the Wasm loader) and unified storage.

## 2. Application-Side Log Ingestion

The hardest part is usually getting the agent to inject the context consistently. We aren't using a sidecar; we are injecting headers via environment variables that a lightweight wrapper or Wasm plugin reads.

### The Env Var Setup
Ensure your application exports these headers (assuming OpenTelemetry is active):

```bash
OTEL_EXPORTER_OTLP_ENDPOINT="http://localhost:4318"
OTEL_SERVICE_NAME="payment-service"
# Critical: Ensure the propagator sends W3C trace context headers
OTEL_PROPAGATORS="jaeger,tracecontext"
```

### The Log Ingestion Script (Bash/Golang Hybrid)
If you can't change the language of your legacy app easily, we wrapped them in a small Go binary that reads the stdout and injects the context before piping to `stdout`.

**File:** `log_injector.go`

```go
package main

import (
	"bufio"
	"encoding/json"
	"fmt"
	"os"
	"os/exec"
	"regexp"
)

func main() {
	if len(os.Args) < 2 {
		fmt.Println("Usage: log_injector.go <binary_path>")
		os.Exit(1)
	}

	binary := os.Args[1]
	cmd := exec.Command(binary)
	var stdout, stderr string
	errChan := make(chan error, 1)

	go func() {
		stdout, stderr, err = cmd.CombinedOutput()
		if err != nil {
			fmt.Fprintf(os.Stderr, "Binary execution failed: %v\n%s\n", err, stderr)
			os.Exit(1)
		}
	}()

	reader := bufio.NewReader(cmd.Stdout) // Note: this logic requires capturing output differently in real scenarios, 
										  // usually we read from stdin or use a pipe. 
										  // For simplicity in this snippet, assume we are reading raw JSON logs from an app.
	
	// REAL IMPLEMENTATION NOTE: 
	// The most robust way for Go apps is to use the OTEL collector SDK directly. 
	// However, if you must parse stdout:
	
	var lines []string
	scanner := bufio.NewScanner(cmd.Stdout)
	for scanner.Scan() {
		line := scanner.Text()
		
		// Check if it looks like JSON (most structured logs)
		if isJSON(line) {
			log := &LogEntry{}
			if err := json.Unmarshal([]byte(line), log); err == nil {
				// Inject trace_id and span_id as labels or new fields
				log.Labels = map[string]string{
					"trace.id":      fmt.Sprintf("%x", log.TraceID),
					"span.id":       fmt.Sprintf("%x", log.SpanID),
					"service.name":  log.ServiceName,
				}
				line, _ = json.Marshal(log)
			}
		} else {
			// Fallback: Try to extract from existing headers if present
			line = injectInTextLine(line) 
		}
		
		lines = append(lines, line+"\n")
	}

	os.Stdout.Write([]byte(strings.Join(lines)))
}
```

*Critique:* Parsing stdout text lines is fragile. If the app changes its log format (e.g., switching from JSON to a new library), the parser breaks. **Recommendation:** Always use structured JSON logging with a logger wrapper that hooks into the OTel SDK's internal tracer provider to pull context, rather than regex-ing stdout.

**Better approach for Java/Go:** Use `io.Copy` and a hook around the `logrus` or standard `log` writer to intercept and append the `trace_id` field to the JSON payload before it hits the network.

## 3. Loki Configuration (`loki.yaml`)

Once the logs arrive with the `trace.id` label, we need to ensure they are stored and queried efficiently.

**Key Config Snippet in `loki.yaml`:**

```yaml
storage:
  filesystem:
    directory: /var/lib/loki

query_range:
  results_cache:
    cache_results: true
    max_size_mb: 512000

ruler:
  # Standard ruler config...

ingester:
  chunk_encoding: snappy
  
# CRITICAL: Define the relabel_configs to ensure 'trace.id' is treated as a label
common.main.relabel_configs:
  - source_labels: [__meta_kubernetes_pod_name, __meta_kubernetes_namespace]
    action: replace
    target_label: job
  - source_labels: [__meta_container_label_trace_id]
    action: replace
    regex: (.+)
    target_label: trace.id

schema_config:
  configs:
    - from: "2024-01-01"
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: loki_index_
        period: 24h
```

**Failure Mode:** If `trace.id` is too long (e.g., UUIDv7) and you are using the older TSDB encoding, you might hit label value limits. Ensure your application uses a consistent format (16 hex chars for span id usually works best as it's short). If using full trace IDs, consider truncating to the first 32 bits before sending to Loki to save cardinality costs.

## 4. Grafana Dashboards & Querying

### The Correlation Vector Query
We don't use `trace_id` for time-series; we use it as a filter. The standard query block looks like this:

```promql
# Filter for specific trace
{job="my-api", trace.id="<trace_id_value>"} |= "ERROR" | count() by (trace.id)

# Or, to visualize the path of the trace across services
lucene_query='{"service.name":"payment-service", "trace.id":"$traceid"}'

# Note: Loki PromQL does not support multi-table joins natively for tracing without writing a complex union query.
# The standard pattern is:
(
  (lucene="job=\"user-service\" AND trace.id=\"$traceid\"") OR 
  (lucene="job=\"order-service\" AND trace.id=\"$traceid\"") OR 
  ...
) | logfmt | label_replace(log_line, "trace_id", "$1", "", "(?<trace_id>[0-9a-f]+)")
```

**Reality Check:** Writing a dashboard that shows the *full span tree* is impossible with raw Loki logs alone because you lose the parent/child relationship unless you strictly enforce `parent_span_id` -> `span_id` propagation in your application.

If you only have `trace.id`, you can only show "All requests involving this trace." You cannot see which request was a child of another without storing explicit `parent.span.id` as a label. **We made the mistake** initially ignoring parent ID propagation. We had to roll out an immediate hotfix patch to inject:

```text
"parent_span_id": "$parentSpanId"
```

Now our Loki query is:

```lucene
{trace.id="$traceid", span.kind="SERVER"} | filter (label="parent.span.id") | json
```

## 5. Troubleshooting Common Breakage Points

### Issue A: Correlation IDs Mismatch
If your frontend sends a B3 or W3C header, but your backend SDK isn't configured to read it from the incoming HTTP headers and propagate it downstream, `trace.id` will be random on every request after the first hop.

**Fix:** Verify your ingress (Kong/Nginx) injects the trace context into downstream headers if using sidecars like Jaeger Agent or OTEL Collector. If running purely application-level, ensure your framework's TracerProvider is configured to read from `grpc-tags` or `http-headers`.

### Issue B: High Cardinality on Labels
Loki struggles when you have too many unique label values. If your service name includes version tags that change every deployment (e.g., `service=my-app:v001`, `v002`), and you accidentally include that in the `trace.id` correlation vector or related labels, your cardinality explodes.

**Fix:** Explicitly exclude dynamic fields from Loki label relabeling:
```yaml
  - action: replace
    source_labels: [__meta_kubernetes_pod_name]
    target_label: pod_name
    regex: (.+)
  # Remove any label that looks like a version hash unless absolutely necessary for grouping
```

### Issue C: Query Latency with Large Batches
If you query a specific `trace.id` across 50 services, the `lucene` query has to hit multiple index shards. If your retention policy is set to `3d`, and you are querying old traces, ensure your storage compaction is running (`loki -storage.compaction.enable=true`).

## 6. Final Thoughts on Design Choices

We successfully avoided a Tempo cluster by using this pattern. However, the "Correlation Vector" approach via Loki has inherent limits:
1. **No Timeline:** You get logs, not a flame graph or a timeline of latencies. For deep debugging, you still need to open a Jaeger/Tempo trace. We built a dashboard that links Grafana Loki views back to a central tracing system (even if just a read-only export), because trying to render a full trace tree in Grafana's PromQL query engine is inefficient and often inaccurate due to missing span metadata.
2. **Storage Cost:** Storing logs with high cardinality on `trace.id` (if not truncated) increases TSDB size linearly. We now truncate the TraceID to the first 16 bytes for storage, keeping the rest in memory or ephemeral storage during query if needed, though this breaks strict correlation logic unless we normalize it.
3. **Reliability:** If your app crashes before flushing the Wasm agent's buffer, you lose the trace context. This is a known failure mode of all streaming logs. We added a retry mechanism to the log shipper component that retries sending batches with `trace.id` for 5 minutes on crash signals.

**Conclusion**
Using Loki for distributed tracing correlation is viable for "log-based" debugging, alerting, and audit trails. It is not a replacement for a dedicated tracing backend if you require sub-millisecond latency analysis or dependency maps. The implementation requires strict discipline in label management and ensuring parent-span propagation to reconstruct any semblance of a trace tree.