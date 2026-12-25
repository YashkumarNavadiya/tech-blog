---
title: Getting Real Metrics Out of the OLM-Cilium Stack (and Why It's Tricky)
description: '# Getting Real Metrics Out of the OLM-Cilium Stack (and Why It''s Tricky)...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: getting-real-metrics-out-of-the-olm-cilium-stack-and-why-it-s-tricky
---

# Getting Real Metrics Out of the OLM-Cilium Stack (and Why It's Tricky)

We recently migrated a non-prod environment from standard kube-proxy to CNI-based routing using Cilium, paired with the Kubernetes Operator Lifecycle Manager (OLM). The goal was declarative network policy enforcement and eBPF-based observability. On paper, it's a clean architecture: `olm` manages the operator packages, which install Cilium CRDs and DaemonSets. In practice, getting actual metrics out of this specific combination revealed some friction points regarding how OLM handles upgrades vs. how Cilium exposes data via eBPF.

### The Setup: What We Actually Deployed

We didn't use Helm or a raw YAML file here; we relied on the official `olm` Catalog Operator and the Community Operators for both Kubernetes (OLM core) and Cilium. This ensures version alignment, but it locks us into specific upgrade paths that can be painful if not monitored correctly.

Our installation relied on these key resources:
1.  **ClusterServiceVersion (CSV)** from the `olm` catalog pinning to a specific Cilium minor version.
2.  **CiliumNetworkPolicy** CRDs managed automatically by the operator.
3.  **eBPF Map** exposure via `cilium-io/node-metrics`.

#### Deployment Snippet (The "Happy Path")

If you are following along, here is the minimal set of files we used to bootstrap the observability stack without writing a custom Operator:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: cilium-dashboards-deploy
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: cilium-metrics-server
  template:
    metadata:
      labels:
        app: cilium-metrics-server
    spec:
      containers:
      - name: prometheus-sidecar
        image: quay.io/prometheus/promtail:latest
        # ... logging config omitted for brevity
```

*Note: We did not deploy a standalone Prometheus server directly in `kube-system` to avoid resource contention. Instead, we utilized the built-in Grafana dashboards exposed by Cilium's eBPF metrics backend.*

### The Tradeoffs: OLM vs. Custom Observability

The biggest friction point wasn't the installation; it was the upgrade mechanism.

**OLM Constraint:** When `olm` triggers an upgrade of the Cilium CSV, it performs a rolling restart of the DaemonSet. However, Cilium's eBPF maps require a specific initialization sequence after the binary restarts. If OLM rushes the rollout (default parallelism settings), you might see a window where:
1.  Nodes drain.
2.  Kernel module reloads.
3.  eBPF programs unpin and repin.

During this ~15-second window per node, metrics reporting via eBPF maps goes silent. Standard K8s kube-state-metrics still work, but the high-fidelity L7 (Layer 7) packet capture stats vanish. We saw queries to the `/metrics` endpoint returning `empty vector` for specific Cilium counters during these windows.

**Our Mitigation:**
We increased the `rollingUpdate.maxUnavailable` on the Cilium DaemonSet YAML injected by the OLM bundle from the default (often 25% or similar) to `10%`. This reduced the total outage window but didn't eliminate it. The alternative—waiting for a perfect "green" state before triggering the next node update—is harder to script cleanly with standard OLM hooks without writing a custom upgrade-operator, which we decided against due to maintenance overhead.

### Exact Commands for Debugging and Verification

If your dashboards look empty after an OLM-driven Cilium upgrade, do not assume it's broken yet. Run these commands in the debug context:

1.  **Check eBPF Map Availability:**
    ```bash
    kubectl -n kube-system exec deploy/cilium-monitoring-agent -- cat /sys/kernel/debug/xcnet/maps | grep cilium_io_node_metrics
    ```
    If this returns nothing or shows zero active maps, the eBPF pinning failed. This usually indicates a race condition during the restart.

2.  **Verify Metric Endpoint Response Time:**
    The OLM-installed Grafana dashboard scrapes from `http://cilium.io:9393/metrics`. Check latency:
    ```bash
    time curl -s http://<cilium-endpoint>:9393/metrics | grep cilio_node_metrics_total | head -n 5
    ```
    If this hangs for >2s, you are scraping a node that is still initializing its eBPF state.

3.  **Inspect the Operator Logs for "Stuck" States:**
    OLM often masks errors by logging generic CSV status updates. Check the underlying Cilium controller logs:
    ```bash
    kubectl -n olm logs deploy/cilium-operator-controller --tail=200 | grep -i "error\|fail\|panic"
    ```
    Look specifically for messages like "failed to install eBPF map".

### Failure Modes We Observed

#### 1. The "Metric Silence" Post-Upgrade
**Symptom:** Grafana panels show flatlines immediately after OLM completes the Cilium upgrade.
**Root Cause:** The eBPF programs on one or two nodes failed to re-pin due to kernel module version mismatches between the image and the host OS.
**Resolution:** We found that `cilium-cni` binary needed a manual rebuild on affected nodes if the host kernel had been patched between versions. Running:
```bash
kubectl -n kube-system drain <node-name> --ignore-daemonsets=true
kubectl scale deploy cilium-node-agent --replicas=0
sleep 30
kubectl scale deploy cilium-node-agent --replicas=$(kubectl get nodes | grep Ready | wc -l)
```
This manual cordon/rebalance trick cleared the stuck eBPF programs.

#### 2. OLM Version Drift with Helm Overrides
We initially tried to pass custom configuration flags via an `olm` subscription parameter override, but discovered that many Cilium components rely on environment variables set at image build time (e.g., default eBPF maps).
**Critique:** Relying on OLM for dynamic configuration injection is fragile. The operator applies defaults from the CSV, and overriding them via a ConfigMap often results in the operator reconciling to *its* desired state (the overrides) rather than respecting your custom config.
**Decision:** We stopped using `olm` subscription parameters for network policy tuning. Instead, we manage a dedicated `cilium-config` ConfigMap and apply it *after* the OLM install completes. This ensures our eBPF maps point to our monitoring namespace correctly.

#### 3. Resource Contention on Metal-Bare-Metal
On our bare-metal nodes, we observed CPU spikes during Cilium's periodic map flushes when combined with heavy OLM reconciliation loops.
**Metric:** `cilium_fiber_runqueue` jumped to >15% in the kernel stats.
**Fix:** We pinned the cilium daemonset to specific cores using `topologySpreadConstraints` and adjusted the cgroup limits for the eBPF program thread.

### Final Thoughts on Architecture

The combination of OLM and Cilium offers excellent self-healing capabilities, but it sacrifices some granular control over the upgrade path. If your observability stack relies heavily on low-latency eBPF maps (like real-time packet inspection), you must accept brief metric silence windows during upgrades as a necessary trade-off for declarative management.

We currently monitor the `cilium-operator-controller` pod events and manually trigger a node drain-restart only if we see "failed to install eBPF map" errors persisting beyond 60 seconds post-upgrade. It's an ugly hack, but given that OLM doesn't expose a native "force-reinit-eBPF-maps" action yet, it remains the most reliable workaround for production stability.

**Next Steps:**
We are evaluating switching to the Cilium operator's built-in upgrade policy (if enabled in newer CSVs) which allows specifying `preservePDB` and longer update windows explicitly, potentially removing the need for manual intervention entirely. Until then, watch those metrics endpoints closely during every patch release.