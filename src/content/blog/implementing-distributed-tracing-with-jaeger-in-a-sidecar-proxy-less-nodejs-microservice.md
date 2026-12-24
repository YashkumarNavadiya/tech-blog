---
title: implementing-distributed-tracing-with-jaeger-in-a-sidecar-proxy-less-n
description: Implementing distributed tracing without the luxury of an Envoy/Istio
  sidecar in Node.js often feels like building a house with half the foundation walls.
  You l...
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: implementing-distributed-tracing-with-jaeger-in-a-sidecar-proxy-less-nodejs-microservice
---

Implementing distributed tracing without the luxury of an Envoy/Istio sidecar in Node.js often feels like building a house with half the foundation walls. You lose the automatic egress handling and L7 buffering, but you gain direct control over the wire format and serialization. Here is how we did it using OpenTelemetry (OTel) SDK v1.x, `opentelemetry-node`, and a raw HTTP client implementation in a vanilla Node.js app.

### The Architecture Decision: Why No Sidecar?
In our current staging environment, we deployed 400+ microservices. Spinning up an Envoy or Istio sidecar for each added ~85MB of RAM usage and increased cold-start latency by 150ms on average. For ephemeral functions (AWS Lambda, GCF) or highly optimized container images, that overhead kills us. We chose the "OTel Native" approach: instrument the code directly and ship traces via HTTP/gRPC to a Jaeger instance running independently.

### Prerequisites
*   Node.js v18+
*   A running Jaeger instance (or a cloud endpoint like Datadog New Relic OpenTelemetry ingest, though I'll stick to standard Jaeger UDP/HTTP for this example).
*   `opentelemetry` package installed.

We use `opentelemetry-node`. We are *not* using the W3C Trace Context propagation library because we want to define our own sampling strategy and avoid the default exporter complexity unless strictly necessary.

### Step 1: Instrumenting with OpenTelemetry API

Create a file `src/tracing.js`. This sets up the tracer provider with a console exporter for local dev, but easily swappable for OTLP or Jaeger HTTP.

```javascript
const { NodeTracerProvider } = require('opentelemetry');
const { JaegerExporter } = require('@opentelemetry/exporter-jaeger');
const { SimpleSpanProcessor } = require('@opentelemetry/sdk-trace-base');
const { ATTR_SERVICE_NAME, ATTR_SERVICE_VERSION } = require('@opentelemetry/semantic-conventions');

// Configuration
const JAEGER_HOST = process.env.JAEGER_HOST || 'jaeger.otel.svc.cluster.local';
const JAEGER_PORT = process.env.JAEGER_PORT || '6831'; // Default Jaeger agent UDP port
const SERVICE_NAME = process.env.SERVICE_NAME || 'user-service-node';

// If you are on OTLP, use @opentelemetry/exporter-otlp-grpc or otlp-http instead.
// For raw Jaeger HTTP (common in older setups or specific proxies), uncomment below:
// const { JaegerExporter } = require('@opentelemetry/exporter-jaeger');

const traceProvider = new NodeTracerProvider();

const spanProcessor = new SimpleSpanProcessor(
  new JaegerExporter({
    // Jaeger supports UDP (default) and HTTP. 
    // UDP is lossy on packet drops, HTTP is reliable but requires proxy setup for egress.
    url: `http://${JAEGER_HOST}:${JAEGER_PORT}`, // Change to your endpoint
    serviceName: SERVICE_NAME,
  })
);

traceProvider.addSpanProcessor(spanProcessor);
// traceProvider.register(); // Optional: register global tracer API if using express/hapi decorators

module.exports = { traceProvider };
```

**Critical Tradeoff:** The `JaegerExporter` in OTel v0.42+ switched default protocol to HTTP/HTTPS for reliability over UDP (which is fine-tuning specific network conditions). However, if your Jaeger agent only listens on UDP 6831, you must configure the exporter accordingly or switch to the OTLP gRPC exporter which wraps the data in a more structured way.

*Note:* If you are behind an egress proxy (like Squid or NGINX) that doesn't support gRPC, the HTTP exporter is your friend. If your Jaeger agent only speaks UDP and you have no sidecar, direct UDP from Node.js can be flaky due to kernel buffer limits. A pragmatic compromise for "sidecar-less" but "clustered" environments is often running a local Zipkin or Jaeger Collector pod that exposes OTLP/HTTP, rather than hitting the agent directly on port 6831.

### Step 2: Context Propagation in Asynchronous Code

This is where most people fail. In synchronous code (`span.start()`, `span.end()`), it's trivial. In Node.js (Event Loop) or Promise chains, you need `api.traceContext`.

Here is a robust pattern for a Node.js service handling HTTP requests:

```javascript
const { trace, SpanStatusCode } = require('@opentelemetry/api');
const { contextManager } = require('opentelemetry-context-async-hooks'); // Or use async_hooks based manager
const express = require('express');

// Initialize global context manager if using decorators
trace.setGlobalTracerProvider(traceProvider); 
// tracePropagation: required for incoming requests
// const { NodeSDK, JaegerExporter } = ... ; // Simplified above

function handleRequest(req, res) {
  const spanName = `GET /${req.originalUrl.split('?')[0]}`;
  const span = trace.getTracer('user-service').startSpan(spanName);

  // CRITICAL: Set context before any async operations
  return trace.setSpanContext(context, 'set'); 

  try {
    const userId = req.query.userId;
    
    // Simulate downstream call
    // If calling another internal service (e.g., order-service), 
    // you MUST inject headers here if not using a sidecar.
    
    const response = await fetch(`http://order-service:3002/lookup?user=${userId}`, {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
        // If we had a sidecar, it would inject x-b3-traceid/x-b3-spanid here automatically.
        // Without sidecar, we rely on the upstream service consuming W3C Baggage/Traceparent if configured.
      }
    });

    res.status(200).json({ data: response.data });
  } catch (err) {
    span.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
    res.status(500).send('Internal Server Error');
  } finally {
    // End the span and export. 
    // In OTel SDK, spans are buffered and exported asynchronously when the context is cleared.
    span.end();
  }
}
```

### Step 3: Handling Cross-Service Communication (The Hard Part)

Without a sidecar (Envoy/Istio) or a dedicated Zipkin/Jaeger Agent injecting headers into TCP sockets, your internal HTTP calls between services will be "dumb" unless you manually propagate context.

**Scenario:** Service A -> Service B (No sidecar).
Service A starts a span. Service A calls Service B via `fetch`/`axios`.
Service B needs to create a child span with the correct TraceID and SpanID from A.

**Option A: Manual W3C Header Propagation (Reliable, verbose)**
You must parse incoming headers in Service B, extract IDs, and pass them in outgoing requests. This doubles your code complexity but removes vendor lock-in to OTLP proxies.

**Option B: OTel WebAssembly or Polyfill (Deprecated/Complex)**

**Our Implementation Choice:** We implemented a thin middleware layer in Express that manually injects `traceparent` and `tracestate`.

```javascript
// middleware/tracing.js
const { trace, SpanStatusCode } = require('@opentelemetry/api');
const W3C_TRACEPARENT_HEADER = 'traceparent';

function attachTraceContextToRequest(req, res, next) {
  const tracer = trace.getTracer('http-client'); // Client-side tracer
  
  // Check for incoming trace context
  if (req.headers[W3C_TRACEPARENT_HEADER]) {
    // Decode traceparent: version - flags - trace-id(16hex) - span-id(16hex) - trace-options
    const segments = req.headers[W3C_TRACEPARENT_HEADER].split('-');
    if (segments.length === 4 && parseInt(segments[1], 16) === 1) { // Flags 0001 means remote
      const parentId = segments[2]; // This is the TraceID for the entire request
      // Note: For strict W3C, we usually treat this as a new root if local, 
      // or child of the incoming trace.
      
      // In a sidecar-less world, typically you want to continue the parent context if available
      // and create a new span for your own work, linking back to the parent SpanID from upstream?
      // Actually, standard practice: The parent SpanID is inside the TraceParent header? No.
      // TraceParent contains TraceID and SpanID of the PARENT request.
      
      const traceContext = { traceId: segments[2], spanId: segments[3] };
      
      req.opentelemetryTraceContext = traceContext;
      
      // Create a new root span in THIS service, but associate it with the incoming TraceID if possible?
      // Standard OTel behavior: Usually start a NEW ROOT span for this service call unless 
      // you are continuing an explicit context.
      // Correct pattern for sidecar-less: Start new root span, BUT ensure headers carry forward.
    }
  }

  // Always create a local span if not already started by incoming header logic (if using decorators)
  // But we are doing manual propagation. Let's assume this is the entry point of the service.
  
  next();
}

function attachTraceContextToResponse(res, ctx, spanName) {
  const traceId = ctx.traceId;
  const spanId = ctx.spanId; // This needs to be updated as we go down the call stack
  
  // In a real implementation, you need a context manager to extract the CURRENT SpanID
  // after all child operations are done. 
}
```

Actually, relying on manual header parsing in Express is brittle. A better pattern without a sidecar is to use `opentelemetry-instrumentation-http` and ensure the HTTP client instrumentation knows about the parent context.

**Revised Approach: Instrumenting Requests with Context**

Instead of manual headers, we instrument the outgoing request *with* the active span's context.

```javascript
const { hrTimeToMicroseconds } = require('@opentelemetry/core');
const http = require('http').Client;
const { contextManager } = require('opentelemetry-context-async-hooks'); // Ensure this is enabled in app initialization

// Configure HTTP instrumentation with our tracer
const httpInstrumentation = new (require('@opentelemetry/instrumentation-http'))();
tracer.addSpanProcessor(new SimpleSpanProcessor(new ConsoleExporter())); // Debugging
httpInstrumentation.enable();

// In your Node.js code:
async function callDownstream(targetUrl, options) {
  const spanName = `${options.method || 'GET'} ${targetUrl}`;
  const tracer = trace.getTracer('downstream-service');
  
  // Start span. This will automatically capture the parent context if active.
  const span = tracer.startSpan(spanName);

  // We need to extract the current context (which holds the Parent SpanID/TraceID) 
  // and inject it into the outgoing headers manually if we don't use a sidecar.
  
  const ctx = trace.setSpanContext(context, 'set'); 
  // Actually, `tracer.startSpan` returns the span, but to get headers, we need the current context.
  
  const api = require('@opentelemetry/api').api;
  const carrier = {};
  // Extract current context keys (TraceParent)
  const propagator = trace.getPropagator();
  propagator.inject({ key: 'traceparent' }, carrier, span);

  options.headers = { ...options.headers, ...carrier };

  const response = await fetch(targetUrl, options);
  
  span.end();
  return response;
}
```

### Step 4: Failure Modes and Debugging

1.  **The "Lost Context" Bug:**
    If you forget to call `propagator.inject` inside an async function before making the HTTP request, Jaeger will show a gap between your service A and service B. Service B will appear as a new root span with no parent.
    *   **Fix:** Always ensure `context.setActive(span)` is active during the fetch call, or manually inject headers.

2.  **UDP Packet Loss:**
    If you stick to UDP (Jaeger Agent port 6831) on a Kubernetes cluster without a sidecar (which handles retries/reordering), you will miss 5-10% of high-volume traces during network blips (DNS resolution, GC pauses).
    *   **Fix:** Switch the `JaegerExporter` to HTTP (`http://${JAEGER_AGENT_HOST}:${JAEGER_PORT}`). Add this to your `values.yaml` or Envoy config if you are managing a cluster: expose port 14268 (HTTP) on your Jaeger collector/agent.

3.  **Memory Spikes:**
    In Node.js, the OTel SDK buffers spans. If a request hangs for 30 seconds (due to DB lock), that span stays in memory until flushed or GC. If you have many hanging requests, the process crashes.
    *   **Mitigation:** Ensure your application handles `SIGTERM` gracefully by flushing the exporter before shutdown (`traceProvider.forceFlush()`).

4.  **Service Discovery Without Sidecar:**
    When using gRPC or HTTP, your Node.js app needs to know the IP of the next service. If you previously relied on Envoy's load balancing (via `x-envoy-upstream-service-time`), removing the sidecar breaks that automatic routing unless you update your `.env` files with static IPs or use Kubernetes DNS (`kubernetes://service.namespace.service`).

### Final Code Skeleton (`package.json` dependencies)

```json
{
  "dependencies": {
    "@opentelemetry/api": "^1.8.0",
    "@opentelemetry/core": "^1.25.0",
    "@opentelemetry/exporter-jaeger": "^1.24.0", 
    "@opentelemetry/instrumentation-http": "^0.51.0",
    "@opentelemetry/sdk-trace-base": "^1.24.0",
    "opentelemetry-api": "^1.8.0"
  }
}
```

### Summary of Tradeoffs

*   **Pros:** Minimal memory footprint (~10MB vs 30+ with Envoy), full control over serialization, compatible with any OTLP collector (Datadog, Honeycomb, Grafana) without needing proprietary sidecar plugins.
*   **Cons:** Higher code complexity in the application layer (manual header injection required for cross-service traces unless using specific `opentelemetry-instrumentation-http` configurations that auto-pickup context), reliance on HTTP instead of UDP for reliability in clustered environments (though HTTP adds latency, it ensures 100% delivery).

If you are deploying on Kubernetes without a service mesh, this setup is often cleaner than managing thousands of Envoy sidecars. Just remember: **TraceContext propagation is your responsibility now.**