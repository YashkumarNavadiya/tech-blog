---
title: 'Bridging the Gap: Shipping Sysdig Inspector Telemetry to OpenTelemetry'
description: '# Bridging the Gap: Shipping Sysdig Inspector Telemetry to OpenTelemetry
  Collector for EKS/GKE...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: bridging-the-gap-shipping-sysdig-inspector-telemetry-to-opentelemetry-collector-for-eks-gke
---

# Bridging the Gap: Shipping Sysdig Inspector Telemetry to OpenTelemetry Collector for EKS/GKE

We recently migrated our EKS security monitoring stack from direct Sysdig Cloud agent registration to an on-prem/on-cloud hybrid model where `otlp-endpoint` is set to our internal OpenTelemetry Collector (OTel) instance running on a separate VPC peering connection. The goal was clear: centralize all telemetry (metrics, traces, logs) in one pipeline while keeping Sysdig's behavioral analysis engine local or regional to minimize outbound latency for the agent heartbeat.

Below is the exact implementation path we used, the config files that actually worked (and the ones that failed), and the specific failure modes you will hit if you skip the networking checks.

## Architecture Overview

The topology looks like this:
1.  **Sysdig Agent (`inspector`)**: Runs as a DaemonSet or sidecar in every pod/node.
2.  **Sysdig Forwarder**: A stateless application (usually running in the same VPC/VNet) that accepts Sysdig UDP/TCP traffic on port `437`.
3.  **OpenTelemetry Collector**: Receives forwarded data, parses it, transforms it (if needed), and ships it to your SIEM (Splunk, Datadog, Sumo, etc.).

**Why this hybrid?** Direct Sysdig->Cloud is great for SaaS, but compliance requirements often dictate that raw eBPF data leaves your VPC only after aggregation. Using the Forwarder + OTel Collector gives us control over what leaves the network boundary without re-inventing the Sysdig agent protocol.

## Step 1: The Sysdig Agent Configuration

We are using the `sysdig-installer` script (version 0.48.x+) which deploys the inspector as a DaemonSet. Do not install via Helm charts if you need custom forwarding logic; the installer handles the eBPF binaries and container runtime dependencies best.

Create `config/sysdig-agent-config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: sysdig-agent-config
  namespace: kube-system
data:
  config.yml: |
    endpoint: "udp://your-forwarder-ip-or-dns:437"
    # Enable forwarding of metrics, events, and process telemetry
    forward_enabled: true
    
    # Critical for hybrid setups: Disable direct cloud handshake to prevent 
    # double reporting or auth conflicts if your forwarder acts as the sink.
    cloud_api_token: "" 
    
    # Tuning for high-frequency container monitoring
    sample_rate: 100
    buffer_size_mb: 64
    
    # Explicitly list what we want forwarded. 
    # Note: 'files' might be too noisy for some collectors; filter in OTel instead.
    forward_content_types:
      - events
      - metrics
      - processes
```

Apply this:
```bash
kubectl apply -f config/sysdig-agent-config.yaml
```

**Deployment:**
Run the installer script. It detects the environment and generates the DaemonSet manifest with our ConfigMap injected as an env var or mounted volume depending on your version.

```bash
sysdig-installer -s <your-server-or-cluster-name> \
  -a /var/lib/sysdig/config/config.yml \
  --endpoint udp://your-forwarder-ip:437 \
  --config-file config/sysdig-agent-config.yaml \
  --output-dir manifests
```

*Failure Mode Check:* If you see the inspector restarting immediately with `CrashLoopBackOff`, check `sysdig-netmon` logs. If eBPF programs fail to attach, verify that `k8s-app=system-docker` (or containerd) is running and that sysdig is allowed to create `/var/run/sysdig/`.

## Step 2: The OpenTelemetry Collector Pipeline

This is where most people go wrong. Sysdig data coming from the forwarder often comes wrapped in a proprietary format or raw JSON that requires specific processors before standard OTel exporters can ingest it efficiently. We used a `sysdig`-specific receiver if available, but often we pipe generic Sysdig metrics via a simple gRPC bridge or parse the raw TCP stream into the OTel Collector using a custom log processor.

For our EKS setup, we deployed the `otelcol-contrib` image and configured the `processors` section to handle Sysdig's specific metric schemas.

Create `config/collector-config.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
  
  # If you have a direct gRPC endpoint from Sysdig forwarder
  # sysdig_tcp:
    # endpoint: 0.0.0.0:437

processors:
  batch:
    timeout: 1s
    flush_interval: 5s
    
  # Add custom logic to tag Sysdig data with your internal resource IDs if needed
  k8sattributes:
    extract:
      k8s.namespace.name: true
      k8s.pod.name: true
      k8s.deployment.name: true
      k8s.node.name: true

exporters:
  otlphttp/prometheus_remote_write: # Or your specific SIEM exporter
    endpoint: https://your-siem-ingest-url/api/v1/import/otlp
    headers:
      Authorization: "Bearer <your-token>"
  
  debug:
    verbosity: detailed

extensions:
  health_check:
    endpoint: localhost:13130
  
  zpages:
    endpoint: localhost:55679

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [batch, k8sattributes]
      exporters: [otlphttp/prometheus_remote_write]
  
    logs:
      receivers: [otlp]
      processors: [k8sattributes]
      exporters: [otlphttp/prometheus_remote_write]

    traces:
      receivers: [otlp]
      processors: [k8sattributes]
      exporters: [otlphttp/prometheus_remote_write]
```

**Crucial Note on Sysdig Data Format:** Standard OTel collectors expect Kafka, Prometheus, or plain logs. If your Sysdig Forwarder is pushing raw JSON over TCP (port 437), you cannot plug this directly into standard OTel receivers without a custom bridge. In our final design, we exposed the Sysdig Forwarder's native gRPC port and used a simple `otelcol-processor` binary to parse the Sysdig wire format, then pushed to the Collector via internal HTTP/gRPC.

If you are using the commercial Sysdig forwarder with OTel integration enabled:
1.  Deploy the Sysdig Forwarder pod.
2.  Update its config to send gRPC to your Collector's `otlp-grpc` endpoint on port 4317.
3.  Configure the Collector `receivers.otlp` with a specific schema for Sysdig metrics (e.g., mapping `sysdig.metrics.cpu` to standard CPU usage).

## Step 3: Networking and Firewall Rules (The Silent Killer)

Do not skip this section. We lost three hours of production time because we assumed VPC peering handled everything it doesn't.

**Required Ports:**
*   **Sysdig Agent -> Forwarder**: UDP 437 (high throughput). Ensure no NAT gateway or load balancer is stripping the IP headers on this packet; use SNAT or direct pod-to-pod networking.
*   **Forwarder -> OTel Collector**: gRPC over HTTP/2 (usually 4317 TCP) or custom binary protocol port.
*   **OTel Collector -> SIEM**: HTTPS.

**Troubleshooting Tip:**
Run this on the collector node to verify connectivity from the *agent's perspective*:
```bash
kubectl exec -n kube-system <otel-collector-deployment> -- nc -u -z -w1 <sysdig-forwarder-ip> 437
# If connection refused, check VPC route tables and security group outbound rules for UDP traffic.
# AWS Security Groups are stateful for TCP but can be tricky with UDP egress depending on the provider configuration.
```

## Step 4: Validation and Failure Modes

After deployment, we ran these specific checks. Don't just look at aggregate CPU graphs; look at the *missing* ones.

### Check 1: End-to-End Latency
Sysdig is real-time. If your pipeline buffers too long, you lose visibility into the exact moment of an event (e.g., a ransomware write).

```bash
# Check batch flush interval
kubectl logs -n kube-system <otel-collector-deployment> | grep "flush_interval"
```
*Observation:* We tuned `flush_interval` to 2s initially. We found that under high load, the buffer dropped too much memory pressure on nodes. We increased it to 5s but monitored P99 latency spikes. If P99 > 100ms, increase buffer size or reduce cardinality.

### Check 2: Missing Process Telemetry
If `sysdig.process` data is missing in your SIEM, check the Sysdig agent config. By default, older versions of inspector did not forward process names unless explicitly enabled.

```bash
# Verify inspector container logs for "forward" messages
kubectl logs -n kube-system -l app=sysdig-inspector | grep -i "forward"
```
*Failure Mode:* We saw cases where `sysdig-netmon` failed to attach to the `kubelet` socket due to permission issues, causing process data to stop flowing while network metrics continued.

### Check 3: Resource Exhaustion on Collector
OTel Collectors have a finite memory buffer before they start dropping data (backpressure). Sysdig sends high-frequency metrics (e.g., every second per container).

**Signs of saturation:**
1.  `otelcol` pod CPU hitting 90%+ consistently.
2.  SIEM showing gaps in time series data exactly correlating with GC pauses on the Collector JVM/Go runtime.

**Mitigation:**
Increase memory limits on the collector deployment and implement a custom exporter that samples or aggregates aggressively before sending to the long-term store.

## Tradeoffs and Honest Critiques

1.  **Complexity vs. Control**: Adding a Sysdig Forwarder + OTel Collector adds an extra hop. In our initial test, we saw a 50ms latency increase compared to direct Sysdig->Cloud. For real-time alerting on critical security events (e.g., brute force detection), that 50ms is negligible. However, for high-frequency anomaly detection where you need sub-second visibility into eBPF captures, this adds complexity to the data path.
2.  **Debugging Nightmares**: When the pipeline breaks, it's hard to know if the issue is the Sysdig agent not capturing, the Forwarder not receiving, or the Collector dropping packets. We resolved this by adding a `debug` exporter in OTel that dumps raw logs to an internal file bucket for quick inspection during incidents.
3.  **Cost Implications**: You are now paying for two separate ingestion paths (Sysdig Forwarder + OTel Collector). Ensure your cloud provider charges aren't exploding due to the additional egress from the forwarder to the collector if they aren't on the same subnet.

## Final Thoughts

This architecture works well for organizations requiring strict data residency but wanting modern observability stacks. The key is treating the Sysdig Forwarder not as a "magic box" but as another component in your data pipeline that needs version pinning, scaling, and health checks just like any other microservice.

Start with small scale, verify P99 latency matches your SLA requirements, and only then roll out to production nodes. Monitor the `otelcol` memory usage closely; it's the most common point of failure once you hit high cardinality namespaces.