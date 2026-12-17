---
title: kubernetes-integration-metrics-for-cybersecurity-threat-detection
description: '### Exposing Kubernetes Secrets to the Noise Floor: Integrating Metrics
  for Threat Detection...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: kubernetes-integration-metrics-for-cybersecurity-threat-detection
---

### Exposing Kubernetes Secrets to the Noise Floor: Integrating Metrics for Threat Detection

We stopped treating K8s metrics as just "how much CPU is left" six months ago. After a failed credential injection attack on a staging cluster, we realized our Prometheus setup was blind to lateral movement patterns. We needed to inject security-relevant telemetry into the existing observability stack without triggering alert storms or violating our own data minimization principles.

Here is how we architected the pipeline, the specific metrics we exposed, and where we still regret some of our design choices.

#### The Architecture: Ephemeral Exports vs. Permanent Storage

The biggest lesson learned early on was **never** store sensitive security logs (like full kube-audit logs with tokens) in long-term storage buckets like S3 or Cold Storage unless you have a strict lifecycle policy that deletes them after 24 hours. We moved to an ephemeral architecture:

1.  **Ingestion**: `kube-rbac-audit-logs` -> Kafka (partitioned by namespace).
2.  **Enrichment & Filtering**: A stream processor (Fnate or custom Go binary) that strips PII and IP addresses before writing to Prometheus.
3.  **Storage**: Short-term retention in Thanos/MinIO. Long-term analysis happens by replaying from the Kafka topic if needed, not by scanning cold DBs.

#### Step 1: Instrumenting the Runtime (The `kube-rbac-audit` Source)

Kubernetes Audit Log is the single source of truth for API server calls. However, sending the raw JSON to Prometheus is a bad idea because you'll exceed cardinality limits instantly.

**The Implementation:**
We deployed a sidecar container in a DaemonSet pattern that captures the audit log stream and exposes it as a time-series metric.

**Deployment YAML (`audit-metrics-daemonset.yaml`):**
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: k8s-audit-metrics-sidecar
spec:
  selector:
    matchLabels:
      app: audit-sidecar
  template:
    metadata:
      labels:
        app: audit-sidecar
    spec:
      containers:
      - name: audit-stream-processor
        image: ghcr.io/your-org/kube-audit-metrics-exporter:v0.4.2 # Custom fork required
        volumeMounts:
        - name: audit-log
          mountPath: /var/log/audit.log
        args:
        - "--log-file=/var/log/audit.log"
        - "--export-path=metrics://kube-apiserver-audit"
        - "--rate-limit=1000/s" # CRITICAL: Prevents Prometheus scrape loops from crashing the node
        - "--drop-namespace= kube-system,kube-public" 
        - "--sanitize-payload=true"
      volumes:
      - name: audit-log
        hostPath:
          path: /var/log/kubernetes/audit.log
          readOnly: true
```

**Critical Trade-off:** We had to drop `kube-system` and `kube-public` namespaces immediately at the ingestion layer. The cardinality of pod restarts in those namespaces is too high for Prometheus aggregation, and the data there rarely correlates to application-layer threats. If we kept it, our scrape loops would hit `503 Service Unavailable` on the nodes within an hour of a rolling update.

**Failure Mode:** If the audit log file grows too large before flushing (rare but possible during high churn), the sidecar crashes and restarts.
*   **Mitigation:** We set up a separate systemd unit on the host to rotate `/var/log/kubernetes/audit.log` every 10GB. Without this, we saw memory pressure on etcd nodes causing cascading restarts of our collectors.

#### Step 2: Exposing Key Security Metrics in Prometheus

We didn't just dump everything into `http://prometheus.metrics`. We built specific recording rules to detect anomalies before they become incidents. Here are the exact PromQL queries and alerting rules we deployed.

**A. Privilege Escalation Detection**
We track `kube_request_count` labeled by `verb:impersonate`, `resource:users`, and `subresource:focused`.

*   **Metric Definition:** (Recorded in a custom rule file)
    ```promql
    # Rate of impersonation requests per 5 minutes
    rate(kube_apiserver_request_duration_seconds_count{verb="impersonate", method="POST"}[5m]) > 0.1
    ```

*   **Alert Rule:**
    ```yaml
    - alert: SuspectedPrivilegeEscalation
      expr: |
        (kube_apiserver_request_duration_seconds_count{job="kubernetes-apiserver", verb="impersonate"} 
          / kube_apiserver_request_duration_seconds_count{}) > 0.05
      for: 5m
      labels:
        severity: page
        group: security-critical
      annotations:
        summary: "High volume of impersonation requests detected in {{ $labels.cluster }}"
        runbook_url: "https://wiki.internal/runbooks/priv-esc"
    ```

**B. Secret Leakage via Error Patterns**
Sometimes, secrets leak because the API server returns a 403 Forbidden with an error message that accidentally includes a token (very specific to certain OIDC providers). We monitor `kube_apiserver_response_codes_total`.

*   **Metric Logic:** Look for spikes in `code="403"` combined with `resource="secrets"` or `resources="tokens"` where the latency spikes unexpectedly (>50ms) which indicates an error page load.
    ```promql
    rate(kube_apiserver_response_codes_total{job="kubernetes-apiserver", code="403", resource=~".*secret.*"}[1m]) > 0.5
    ```

**C. Lateral Movement via Pod-to-Pod Traffic (eBPF)**
Standard kube-proxy metrics don't tell you if a compromised pod is scanning the network. We integrated XDP/eBPF via Cilium with custom egress policies.

*   **Metric Exposure:** We exposed `cilio_connection_count` and `cilio_egress_port_hit`.
*   **The Query:** Detects a single pod initiating connections to >50 distinct IPs in <1 minute (scanning behavior).
    ```promql
    increase(cilio_connection_count{direction="egress"}[1m]) > 100 
      and count(cilio_egress_ip_destination) by (pod) > 50
    ```

#### Step 3: Integration with Security Tools (SIEM/SOAR)

You cannot rely on Prometheus alerts alone; you need to forward the enriched context to your SIEM (e.g., Splunk, Datadog, or ELK). We use a `blackbox-exporter` variant configured to push specific label sets to our Loki instance for log correlation.

**The Pipeline Config (Prometheus Rule Group):**
```yaml
groups:
- name: security-thresholds
  rules:
  - record: threat:lateral_scan_rate
    expr: |
      sum(rate(cilio_connection_count{direction="egress", state="Established"}[1m])) 
        by (namespace, pod_name) 
        / count(sum(kube_pod_info) by (pod_name))
```

**Failure Mode:** Cardinality Explosion.
When we first enabled `cilio_connection_count`, our Prometheus TSDB crashed within 2 hours because every new IP connection added a new time series. We had to immediately drop the `destination_ip` label and aggregate at the namespace/pod level only, keeping raw egress IPs in Kafka for offline replay.

*   **Lesson:** Always pre-aggregate high-cardinality data (like IP lists) before writing to TSDB. Do not store `sum(metric{label: dest_ip})` directly. Write a recording rule to a lower cardinality bucket first.

#### Implementation Checklist & Honest Critique

**What worked:**
1.  **Sidecar Pattern**: Decoupling the audit log processing from the API server ensures we don't degrade cluster performance if our security tooling is flaky.
2.  **Label Sanitization**: Stripping specific labels (like full usernames or request bodies) at ingestion saves storage costs and prevents PII exposure in case of a DB breach.
3.  **Ephemeral Kafka Storage**: Allows us to re-ingest data for forensic analysis without permanently polluting our main metrics store.

**Where we struggled:**
1.  **Latency Budget**: The stream processing node (Go binary) adds ~200ms latency before data hits the alerting rule. This is fine for "page me" alerts but makes real-time blocking hard. We are currently moving to a `Sigstore`-compatible approach for immediate policy enforcement, which bypasses the metrics layer entirely.
2.  **False Positives on Auto-Scaling**: During cluster autoscaling, the rate of pod creation mimics lateral movement. We tuned the `for:` duration of alerts to 15 minutes instead of 5, which reduces sensitivity slightly but cuts noise by 90%.
3.  **Debugging Difficulties**: When an alert fires, it's hard to tell if it's real or a flapping metric because we stripped so much context. We now require all security alerts to include a `source` label pointing back to the raw Kafka topic offset for manual verification.

#### Final Recommendation

Do not try to build this from scratch using vanilla Prometheus and Kubernetes APIs. The cardinality limits of Prometheus are unforgiving for security telemetry.

**Recommended Stack:**
*   **Ingest**: Fluent Bit -> Kafka (raw JSON)
*   **Process**: Apache Flink or Kafka Streams (filter/sanitize/enrich)
*   **Store**: Thanos (object storage backend) with short retention (7-14 days max for hot data).
*   **Long-term Forensics**: Elastic Stack (replay from Kafka topics only when triggered).

If you are implementing this now, start by exposing the audit log via `kube-audit` and ingesting it into a buffer. Do not write to Prometheus immediately. Validate your detection logic against known attack vectors (like the Kubernetes Pwned dataset) before enabling pages.