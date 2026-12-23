---
title: 'Debugging LLM Traces: Building a Trace-Through Stack in the OTEL-Prome'
description: '# Debugging LLM Traces: Building a Trace-Through Stack in the OTEL-Prometheus-Grafana
  Stack...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: debugging-llm-traces-building-a-trace-through-stack-in-the-otel-prometheus-grafana-stack
---

# Debugging LLM Traces: Building a Trace-Through Stack in the OTEL-Prometheus-Grafana Stack

We recently migrated our inference layer to vLLM and integrated it into an existing OpenTelemetry (OTEL) pipeline. The immediate pain point wasn't latency metrics; it was debugging why a specific prompt generation request hung for 45 seconds before timing out. Standard APM dashboards showed the queue depth and token generation rate, but they didn't tell us *which* internal function call was blocking execution inside the GPU server process.

Below is the exact implementation of a stack-trace tracing pipeline specifically tuned for LLM inference workloads, including the Python instrumentation code, OTEL collector config, Prometheus rules to avoid cardinality explosions, and Grafana dashboard logic.

## The Core Problem: Black Box Inference
When an LLM call fails or hangs, the error often manifests at the application level (e.g., `asyncio.TimeoutError` in FastAPI). However, the root cause is frequently inside the C++ extension of vLLM, the CUDA kernel launch, or a resource contention issue (OOM killer) that standard loggers miss.

Standard OTEL setup captures HTTP spans (`http.server.request`) and database queries. For LLMs, we need to capture the semantic span `gen_ai.infer` *and* inject stack traces into specific span events when the duration exceeds a threshold.

## 1. Instrumentation: The Python Patch
We cannot rely solely on `opentelemetry-instrumentation-vllm` because it treats the whole generation as one monolithic span. We need to break down the lifecycle and attach stack traces.

**Dependency Installation:**
```bash
pip install opentelemetry-sdk opentelemetry-exporter-otlp-proto-http \
  opentelemetry-instrumentation-fastapi opentelemetry-instrumentation-cuda \
  opentelemetry-semantic-conventions genai-inference-protocol
# Note: cuda instrumentation is experimental. We use a custom span processor for stability.
```

**Custom Span Processor for Stack Traces:**
We need a custom `SpanProcessor` that hooks into the error context and captures the full stack trace as an OTel Event, rather than just an exception attribute which truncates long traces.

*File: `llm_trace_processor.py`*

```python
from opentelemetry.trace import Span
from opentelemetry.sdk.trace import ReadableSpan
import traceback
import logging
import json

logger = logging.getLogger("llm-trace-stack")

class LLMTraceEnrichingProcessor:
    def __init__(self, error_threshold_ms=5000):
        self.error_threshold_ms = error_threshold_ms

    def on_end(self, span: ReadableSpan):
        if span.status.is_ok():
            # Even happy paths might have slow subsystems; we keep metadata
            return

        # If the span finished but with an error (status_code=2), capture the stack
        if span.status.code == 2:
            try:
                exc_type, exc_value, exc_traceback = sys.exc_info()
                stack_detail = traceback.format_exception(exc_type, exc_value, exc_traceback)
                
                # Construct a map-friendly event payload
                events = []
                for line in stack_detail:
                    if not line.strip(): continue
                    line_obj = {"message": line}
                    events.append(line_obj)

                span.events.append({
                    "name": "stack.trace.capture",
                    "timestamp": span.end_time,
                    "attributes": {
                        "exception.type": exc_type.__name__,
                        "exception.message": str(exc_value)[:500], # Truncate long msg for cardinality
                        "trace_depth": len(events)
                    },
                    "data": events # Store full raw lines as string array if schema supports, 
                                  # or send to a sidecar log aggregator
                })
                
                logger.warning(f"Captured stack trace for span {span.name}: {exc_type}")
            except Exception as e:
                logger.error("Failed to enrich span with stack trace", exc_info=True)

import sys
# Inject into FastAPI app or vLLM loader logic here
```

**Critical Tradeoff:** Storing the full Python traceback object inside an OTel Event is dangerous for cardinality. If every line of a unique stack trace becomes an attribute value, PromQL queries explode and fill disk in hours.
*Solution:* We serialize the raw traceback lines into the `data` field of the OTel Event (which has higher cardinality tolerance than attributes) or pipe to a separate log shipper (e.g., Loki) keyed by TraceID. For this setup, we use the latter approach.

## 2. The OTEL Collector Configuration
The collector must aggregate traces from the vLLM app and the sidecar Python agent, then push to Prometheus and Jaeger/Tempo.

*File: `otel-collector-config.yaml`*

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  # Resource processing to ensure consistent labels
  batch:
    timeout: 1s
    scheduled_delay: 5s
  memory_limiter:
    check_interval: 5s
    limit_mib: 8000
    spike_limit_mib: 2000

exporters:
  prometheus_remote_write: # Direct write to Prometheus if using Riemann, else use remote_write exporter
    endpoint: "http://prometheus:9090/api/v1/otlp"
  
  # If not using direct write, standard logging for Jaeger
  otlp/jaeger:
    endpoint: jaeger-collector:4317

extensions:
  health_check:
    endpoint: 0.0.0.0:13131

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, memory_limiter]
      exporters: [prometheus_remote_write, otlp/jaeger]
```

**Failure Mode Note:** If `memory_limiter` hits the spike threshold during a heavy inference batch, OTEL drops traces. This is by design to prevent OOM on the collector side, but it results in "silent data loss" for debugging long-running calls. We configured this at 8GB per container; for LLMs with high memory footprint, this needs tuning upward.

## 3. Prometheus Side: Aggregating without Explosion
Prometheus does not natively support full stack traces in its time-series database. We use the `opentelemetry_collector` connector or scrape `/metrics`. However, we must define PromQL queries to surface anomalies without triggering `cardinality_limit_exceeded`.

We define a metric to count "Stack Trace Events" per minute.

*File: `prometheus-rules.yml`*

```yaml
groups:
  - name: llm-trace-alerts
    rules:
      - record: llm_stack_trace_high_volume_per_trace
        expr: sum(rate(otlp_span_event{scope_name="llm-instrumentation", "name"=~"stack\\.trace\\.capture"}[5m])) by (trace_id) > 0.1
        
      - alert: LLMInferenceHangDetected
        expr: rate(http_server_request_duration_seconds_count{status_code!~"2.."}[5m]) / 
                sum(rate(http_server_request_duration_seconds_count[5m])) * 100 > 5
        for: 2m
        annotations:
          summary: "High error rate detected, check stack traces in Grafana."
```

**Reality Check:** We rarely alert directly on the stack trace metric because we want to investigate manually. The `alert` rule above flags when errors occur; the actual investigation happens in Grafana using Jaeger/Tempo links, not by querying raw text from Prometheus (which isn't supported for logs/events).

## 4. Grafana Visualization: From Metric to Source Code
Grafana cannot display a full Python stack trace as a rendered HTML page easily due to escaping issues and length. The best practice is to link the OTel trace ID directly to Jaeger or Tempo, which *can* render the full trace tree including our custom events.

**Grafana Dashboard Logic:**
We create a panel that queries `opentelemetry-collector` metrics for latency percentiles (p99) per endpoint (`/v1/chat/completions`). If p99 > 5s, we trigger a query to fetch the most recent failed traces.

*Dashboard Query Example (using Jaeger backend):*
```json
{
  "datasource": {
    "type": "jaeger",
    "uid": "jaeger-backend"
  },
  "queries": [
    {
      "refId": "A",
      "queryType": "search",
      "target": {
        "traceQuery": {
          "attributes": {
            "gen_ai.operation.name": "infer"
          }
        },
        "limit": 20,
        "sort": "startTime:desc",
        "filterStatus": "error" // Filter only for spans with errors to show the stack trace context
      },
      "datasUid": "jaeger-backend"
    }
  ]
}
```

**The "Trace Through" Implementation:**
In the Grafana panel, we add a custom link. When a user clicks a slow span:
1.  The ID is extracted from the OTel metadata (`trace_id`).
2.  We inject this ID into our internal bug tracker (Jira) or push it to a temporary Redis DB for debugging sessions.
3.  Grafana renders a "Timeline" view. Our custom `stack.trace.capture` event appears as a marker on the timeline.
4.  Clicking that marker expands the "Raw Event Data" section, showing the serialized stack lines fetched from our sidecar log storage (Loki), linked via TraceID.

## 5. Real-World Failure Modes & Mitigations

### A. Context Propagation in Microservices
If you have a Python app calling an LLM service on another host, the OTel propagation header (`traceparent`) must be preserved.
*   **Issue:** gRPC or older REST clients often strip headers or use different formats (W3C vs B3).
*   **Fix:** Ensure all internal services explicitly set `opentelemetry-propagators-w3c-tracecontext`. Verify the payload header length; vLLM sometimes truncates large traces.

### B. The "Cardinality Death Spiral"
If you capture stack traces for *every* request, Prometheus metrics storing these traces will crash the cluster within a week of high load.
*   **Mitigation:** Only enable the stack trace injection logic (the `LLMTraceEnrichingProcessor`) when an exception occurs. In our production code, we wrap the inference call and only instantiate the processor if `exc_info()` is truthy. This reduces overhead to near-zero during happy paths while keeping debug capability active on failure.

### C. GPU OOM Masks Traces
If a GPU OOM kills the process (`SIGKILL`), Python doesn't get a chance to generate an exception, and thus no OTEL span with a stack trace is generated. The span just dies.
*   **Mitigation:** We configure the Kubernetes node affinity to place LLM pods on nodes with sufficient memory headroom. Additionally, we monitor `container_memory_rss` in Prometheus. If it spikes near the limit, we alert *before* the OOM kill happens, allowing us to pre-emptively scale out or evict non-critical pods.

### D. Privacy and PII in Stack Traces
Stack traces often contain file paths that might be sensitive (e.g., `/mnt/user-data/config.json`).
*   **Mitigation:** We implemented a redaction function inside the `LLMTraceEnrichingProcessor` that regex-replaces internal IPs and specific path patterns before serializing to the event data.

## Summary
Building a stack-trace aware monitoring stack for LLMs requires moving beyond standard latency metrics. By instrumenting the Python layer to capture exceptions into OTel Events, configuring the collector with memory limits, and visualizing via Jaeger integration within Grafana, we gain visibility into the "black box" of inference engines. The key constraint is strictly limiting stack trace ingestion to error paths to avoid cardinality explosions in Prometheus.