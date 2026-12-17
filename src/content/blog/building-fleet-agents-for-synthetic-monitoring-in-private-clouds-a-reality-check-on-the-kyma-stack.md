---
title: 'Building Fleet Agents for Synthetic Monitoring in Private Clouds: A Re'
description: '# Building Fleet Agents for Synthetic Monitoring in Private Clouds:
  A Reality Check on the Kyma Stack...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: building-fleet-agents-for-synthetic-monitoring-in-private-clouds-a-reality-check-on-the-kyma-stack
---

# Building Fleet Agents for Synthetic Monitoring in Private Clouds: A Reality Check on the Kyma Stack

We stopped shipping custom Python scripts that spun up ephemeral Docker containers every time we needed a synthetic ping. The latency variance was too high, and the noise-to-signal ratio killed our false-positive rates before alerts ever hit PagerDuty. We switched to running lightweight Java agents directly on our control plane nodes within the Kyma (Kubernetes) ecosystem. It wasn't perfect out of the box, but it solved the "noisy neighbor" problem inherent in our hybrid cloud setup.

### The Architecture Decision

The goal was simple: inject an agent into every cluster node to perform periodic L7 and L4 synthetic checks against internal APIs and external DNS targets without bloating the VM memory footprint.

We settled on a modified version of the `synthetix-agent` (based on the open-source project, not the SaaS). The stack is minimal:
1.  **Agent Binary**: A statically linked JAR or Go binary (~45MB). We chose Java because our existing observability stack relies heavily on Micrometer for metrics shipping to Prometheus via JMX.
2.  **Orchestration**: Kubernetes DaemonSet with `nodeSelector` restricted to worker nodes only.
3.  **Storage**: Local ephemeral storage for logs (`/var/log/synthetix`) synced to S3 only on failure or weekly cron jobs. No persistent volume claims for state; agents are immutable and replaceable.

#### Deployment Manifest Snippet

Here is the exact DaemonSet configuration we use. Note the `securityContext` restrictions; we run these as non-root users (`1000:1000`) to prevent privilege escalation if the binary is compromised.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: synthetix-monitoring-agent
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: synthetix-agent
  template:
    metadata:
      labels:
        app: synthetix-agent
    spec:
      # We run as a non-root user to adhere to CIS benchmarks
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      containers:
      - name: agent
        image: our-registry.internal/synthetix-agent:v2.4.1-static
        resources:
          requests:
            memory: "50Mi"
            cpu: "10m"
          limits:
            memory: "128Mi"
            cpu: "200m"
        volumeMounts:
        - name: log-var-log
          mountPath: /var/log/synthetix
          subPath: synthetix # Isolate logs per agent instance logic if needed
        env:
        - name: METRICS_URL
          value: "http://prometheus-svc.monitoring:9090/api/v1/write"
        - name: TARGET_CONFIG_JSON
          value: '/etc/config/targets.json'
        volumeMounts:
        - name: config
          mountPath: /etc/config
          readOnly: true
      volumes:
      - name: log-var-log
        hostPath:
          path: /var/log/synthetix
      - name: config
        configMap:
          name: synthetix-target-config
      # We use hostNetwork only for specific L4 probes requiring direct socket binding
      # For L7, standard network with port-mapping works fine.
      hostNetwork: false 
```

### Configuration Strategy: Centralized vs. Distributed

The biggest pain point in our early iterations was configuration drift. Initially, we tried to patch agent configs via ConfigMap updates. This caused a race condition: an alert would fire *after* the config update but *before* the new target list was applied, leading to missing checks for 2–5 minutes during maintenance windows.

**The Fix:** We switched to a "push-based" secret injection using Sealed Secrets (or external SOPS) for sensitive targets, and a ConfigMap that is immutable except on major version bumps. However, the real breakthrough was allowing agents to read their target list from an internal HTTP endpoint (e.g., `config-api.mesh.internal`) at startup rather than relying solely on mount volumes.

```json
// /etc/config/targets.json example structure
{
  "check_interval_seconds": 60,
  "targets": [
    {
      "name": "internal-gateway",
      "type": "http",
      "method": "GET",
      "url": "https://api-gw.internal:8443/health/live",
      "cert_bundle_path": "/etc/certs/internal-bundle.pem",
      "timeout_ms": 2500,
      "expected_status_code": 200
    },
    {
      "name": "external-dns-resolver-check",
      "type": "dns",
      "target": "vault.private.io",
      "expect_ip_set": ["10.0.x.x", "10.1.x.x"] // Fail if only public IPs returned
    }
  ],
  "alert_on_failure": true,
  "metrics_tag_cluster": "{{ .NodeName }}"
}
```

**Tradeoff:** Loading config from a remote URL adds ~2 seconds to the agent startup time on cold boots. We cache this locally in-memory for the lifetime of the pod, but if we detect a ConfigMap change with a version stamp mismatch, we force a reload. This balance between startup latency and configuration agility was a deliberate compromise.

### Failure Modes We Actually Hit

Don't be fooled by the clean charts; here is where things break in production:

1.  **The "Stuck" Network Namespace:**
    In our private cloud, we use eBPF for traffic filtering. Occasionally, an agent would initialize, start making DNS lookups, and then silently drop packets because the network namespace rules hadn't propagated from the node restart yet. The agent wouldn't crash; it would just timeout every 60 seconds until the kernel netfilter tables synced.
    *   *Mitigation:* We added a `kubelet-ready` check in the agent startup sequence. It sleeps for 15 seconds after container start, querying the Kubelet API. If Kubelet isn't healthy, we don't even spin up the sync loop.

2.  **Certificate Rotation Race Conditions:**
    Our internal CA rotates certificates every 90 days. The agent validates SSL certs on every request. If the rotation happened at minute 59:50 and the client-side cert bundle update propagated at minute 60:05, we saw a 15-second window of failed checks.
    *   *Mitigation:* We now maintain a "pre-rotation" grace period where the agent accepts both old and new root CAs simultaneously for a 5-minute window after CA rotation completes, detected via a special marker file injected by the platform team.

3.  **Memory Pressure on Metal Nodes:**
    On bare-metal nodes running our high-frequency trading cluster, the swap pressure spiked when the GC (Garbage Collector) ran heavy garbage collection on the JVM heap while holding large socket buffers for failed connection pools.
    *   *Observation:* We set hard memory limits (`128Mi`), which sometimes caused OOM Kills during peak load if the agent held onto too many ephemeral sockets from a previous run.
    *   *Current State:* We increased the limit to `256Mi` and added a custom shutdown hook in the Java agent to explicitly close all non-pending connections before exiting, ensuring we don't leave half-open sockets behind when killed by K8s.

### Metrics Export Strategy

We avoided sending raw logs over HTTP; it's too chatty for L7 environments. Instead, we use the Prometheus Pushgateway pattern adapted for our internal mesh.

The agent exposes a `/metrics` endpoint on port `9117`. However, to reduce scrape overhead, we only expose specific counters:
*   `synthetix_checks_total`: Counter incremented per check.
*   `synthetix_duration_seconds_bucket`: Histogram of latencies (buckets at 50ms, 200ms, 500ms, 1s).
*   `synthetix_ssl_expiry_seconds_gauge`: Time remaining until the oldest cert expires among targets.

We do **not** export individual request bodies or detailed stack traces. We ship those to a centralized Loki instance only when the status code is non-2xx. This keeps our Prometheus TSDB manageable and prevents sensitive data leakage into our primary metrics store.

### Honest Critique of the Design

Is this approach future-proof? Not entirely.
The reliance on a static binary inside a container means we miss out on some of the newer Rust-based runtime efficiency gains seen in tools like `curl`-based agents (which use C bindings). However, integrating that into our Java-heavy ecosystem introduced more dependencies and startup noise than switching to a pure Go/Rust agent would have reduced.

The ConfigMap immutability constraint is also a legacy pattern; we are evaluating moving to a sidecar pattern where a dedicated `config-server` pod handles the target list updates via gRPC, pushing config directly into the agent's memory without file system I/O. The current implementation works, but the disk sync introduces unnecessary latency on high-throughput networks.

### Final Words

The setup runs today on 120+ nodes across three availability zones. It catches intermittent network blips in our private mesh that packet loss tools miss because they rely on ICMP (which is often blocked or spoofed). It's not magic, but it gives us a consistent baseline of truth about our synthetic paths. If you're building this for your own hybrid cloud, start with the JVM agent, strip the metrics to only counters/histograms, and write robust shutdown hooks immediately.