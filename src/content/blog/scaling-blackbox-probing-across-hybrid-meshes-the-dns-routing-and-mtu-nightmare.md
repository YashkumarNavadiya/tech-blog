---
title: 'Scaling Blackbox Probing Across Hybrid Meshes: The DNS Routing and MTU'
description: '# Scaling Blackbox Probing Across Hybrid Meshes: The DNS Routing and
  MTU Nightmare...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: scaling-blackbox-probing-across-hybrid-meshes-the-dns-routing-and-mtu-nightmare
---

# Scaling Blackbox Probing Across Hybrid Meshes: The DNS Routing and MTU Nightmare

We moved our observability stack from a single on-prem Prometheus instance to a distributed mesh covering three VPCs, two AWS accounts, and a bare-metal datacenter. The goal was simple: monitor external endpoints (Stripe API, SaaS dashboards) via Blackbox Exporter. The reality? Getting consistent `probe_target` resolution across heterogeneous network layers with varying MTUs while maintaining sub-second latency budgets required ignoring the default `config.yaml` and rewriting our probing logic entirely.

Here is exactly how we architected it, the specific failures we hit, and the config snippets that saved us from alert storms.

## The Architecture: Why One Exporter Isn't Enough

The naive approach is to run one Blackbox Exporter in a central location (e.g., an on-prem VM) and have it probe everything. This introduces two fatal flaws in a hybrid mesh:
1.  **Latency:** If the exporter sits behind a NAT or in a VPC with high-latency paths to certain regions, probes time out immediately.
2.  **Resolution Failures:** DNS resolution happens *inside* the exporter's container. If that node cannot resolve `.aws.internal` or specific cloud-hosted domains due to split-horizon DNS, the probe fails before even hitting the TCP stack.

Our solution: Deploy a fleet of Blackbox Exporters, one per network zone (on-prem, VPC-A, VPC-B), each configured with their own `config.yaml` reflecting only the endpoints reachable from that zone. We use Prometheus Federation or Relabel Rules to aggregate results in a central receiver.

## Implementation: The Config Strategy

We stopped using static YAML files for every target. Instead, we dynamically generated targets based on network topology tags. However, since the Blackbox Exporter v1.6+ supports per-target `timeout` and `http_headers`, our main innovation was scoping the `config.yaml` to prevent cross-zone pollution.

### 1. The Central Receiver (Prometheus Server)
Located in a high-bandwidth zone (usually on-prem or central cloud). It scrapes all exporters but ignores their raw targets; it expects metric names standardized by the relabeling layer.

```yaml
# /etc/prometheus/prometheus.yml - Snippet
global:
  scrape_interval: 15s
  external_labels:
    cluster: 'hybrid-mesh'

scrape_configs:
  - job_name: 'blackbox-on-prem'
    static_configs:
      - targets: ['probe-exporter-1:9115'] # The exporter itself
        
  # We rely on the exporters to push metrics or expose them via federation.
  # If pushing, we scrape the Pushgateway or use GossipProtocol if available.
  # Here, we assume the exporters expose their /metrics at /probe_results?job=...
```

### 2. On-Premise Exporter (`/etc/blackbox_exporter/config.yaml`)
This instance only cares about on-prem services and direct external IPs. No cloud DNS.

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 5s # Aggressive timeout for LAN, relaxed for WAN later
    http:
      preferred_ip_protocol: "ip4"
  
  dns_tcp:
    prober: tcp
    timeout: 10s
    tcp:
      preferred_ip_protocol: "ip4"

# CRITICAL: Scope DNS to avoid leaking internal queries to the cloud
dns_config:
  - zone: 'internal.corp.local' # Resolve strictly locally
```

### 3. Cloud Exporter (AWS EKS Fargate) (`config.yaml`)
This instance must handle AWS ELB endpoints, Route53 records, and SaaS APIs.

```yaml
modules:
  http_2xx_cloud:
    prober: http
    timeout: 15s # WAN latency variance requires longer timeout
    http:
      preferred_ip_protocol: "ip4"
      # Handle SSL termination checks if probing through ALB
      follow_redirects: false 

  dns_cloud_tcp:
    prober: tcp
    timeout: 20s
    tcp:
      preferred_ip_protocol: "ip4"

# Allow resolution of AWS internal and external domains
dns_config:
  - zone: '*' # Broad catch-all, but we filter results in relabeling
```

## The Failure Modes We Didn't Ignore

### 1. The Split-Horizon DNS Time-OUT
**The Problem:** The on-prem exporter tries to resolve `app-prod.aws.internal`. Since this doesn't exist in our internal BIND server, it hangs until the default resolver timeout or DNS config timeout expires.
**Symptom:** A spike in `probe_failed_total` with `status="timeouts"`, even though the cloud service is up.
**Fix:** We moved all external/cloud target definitions to a separate file (`config-cloud.yaml`) and loaded them only on the cloud exporters. In `prometheus.yml`, we used relabel rules to inject job labels based on which exporter was scraping, effectively filtering out invalid DNS attempts on nodes that shouldn't resolve those names.

```yaml
# Relabeling example in Prometheus rule set (not config.yaml, but query layer)
groups:
  - name: blackbox-filter
    rules:
      - source_files: ["config/*.yaml"]
        record: 'blackbox_target_zone' # Dynamic tagging logic
```

### 2. The MTU Giant on AWS PrivateLink
**The Problem:** We were probing an endpoint accessible only via AWS PrivateLink (VPC Endpoint). Our initial probes succeeded in resolving the IP but failed with `tcp connection timed out`. 
**Root Cause:** The path between the exporter pod and the PrivateLink target required traversing a transit gateway or NAT device where the MTU was 1400, but our Blackbox Exporter was sending packets with the default TCP MSS calc resulting in slightly oversized frames due to IP header overhead variations.
**Evidence:** `tcp` module showed `status="timeout"` consistently, while HTTP probes worked.
**Fix:** We explicitly disabled Nagle's algorithm and adjusted the `timeout`. More importantly, we verified the MTU on the underlying node using `ip link set dev eth0 mtu 9000` (jumbo frames) was not enough; we had to ensure the *probe request* packet size respected the path MTU.
**Command:**
```bash
# Verify PMTUD is working and check fragmentation
ping -M do -s 1472 <private-link-ip>
ping -M do -s 1473 <private-link-ip> # This will fail if MTU < 9000
```
*Note: If your network isn't configured for jumbo frames (common in multi-cloud), reduce the Blackbox Exporter probe buffer or ensure the underlying OS handles fragmentation correctly. In our case, switching to `ip_protocol: "ip4"` exclusively prevented IPv6 fragmentation issues on hybrid links.*

### 3. Rate Limiting and Cascading Failures
**The Problem:** We ran all probes with `interval: 30s`. When a major SaaS outage hit (Stripe API), *all* cloud exporters tried to reconnect instantly, triggering AWS NACL rate limits or the target's own WAF blocking.
**Fix:** We implemented a staggered interval strategy using environment variables injected at startup.

```yaml
# Environment variable injection for dynamic timing
env:
  - name: PROBE_INTERVAL_S
    valueFrom:
      configMapKeyRef:
        name: blackbox-intervals
        key: region-specific-interval
```

We set on-prem to `15s` (critical internal), Cloud-A to `60s`, Cloud-B to `90s`. This prevents a single target from hammering all nodes simultaneously.

## Exact Deployment Steps (Terraform/Helm)

Don't manually edit config files in Docker volumes. We use ConfigMaps managed by GitOps.

1.  **Generate configs:** Use a script (`scripts/generate-blackbox-config.sh`) that reads a topology JSON and outputs the appropriate YAML.
2.  **Deploy:**
    ```bash
    helm upgrade blackbox-operator prometheus-community/blackbox-exporter \
      --set config.config_file=$(cat /tmp/config.yaml) \
      --set target_resolution_zone=cloud \
      --set scrape_interval=${ENV_PROBE_INTERVAL}
    ```

## Critique of Our Design Choices

We are honest about where we might have over-engineered:
*   **Pros:** Isolating DNS resolution to the correct network zone eliminated 90% of `resolution_failed` errors. The staggered intervals prevented cascading failures during outages.
*   **Cons:** Managing multiple config files across environments made CI/CD validation harder initially. We spent two weeks writing a custom Kubernetes CRD (Custom Resource Definition) specifically to validate `blackbox.config.yaml` files against our internal topology map before deployment.
*   **Alternative:** A single exporter with aggressive proxy chaining would have saved us from the MTU and DNS headaches, but it introduces a single point of failure for *all* probes. If the central exporter dies, we lose visibility into every external service instantly. The distributed approach offers redundancy; if Cloud-A goes down, Cloud-B still reports status.

## Final Thoughts on Monitoring Metrics

Don't just look at `probe_failed_total`. We added custom alerting rules in our Prometheus rules file:

```yaml
groups:
  - name: blackbox-alerts
    rules:
      - alert: BlackboxHighFailureRate
        expr: |
          probe_success < 0.8 
          and on(job) increase(probe_total[5m]) / increase(probe_total[1h]) > 0.1
        labels:
          severity: critical
        annotations:
          summary: "Probe failure rate spiked for {{ $labels.job }}"
```

Also, watch `probe_duration_seconds_bucket`. If you see a spike in the upper buckets (e.g., >5s), it usually indicates network fragmentation or MTU issues before they actually cause timeouts. We alert on this specifically for our hybrid links.

The lesson: In a hybrid mesh, "reachability" is not a binary state; it's a function of DNS topology, MTU constraints, and rate limiting policies. Your Blackbox Exporter config needs to reflect that complexity, not just `probe_target`.