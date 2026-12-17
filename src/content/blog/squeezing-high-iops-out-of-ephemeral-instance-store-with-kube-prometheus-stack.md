---
title: Squeezing High IOPS Out of Ephemeral Instance Store with Kube-Promethe
description: '# Squeezing High IOPS Out of Ephemeral Instance Store with Kube-Prometheus
  Stack...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: squeezing-high-iops-out-of-ephemeral-instance-store-with-kube-prometheus-stack
---

# Squeezing High IOPS Out of Ephemeral Instance Store with Kube-Prometheus Stack

We recently migrated our monitoring fleet from local NVMe volumes on m6g.large instances (provisioned as cost-effective alternatives to dedicated SSDs) to a Kubernetes deployment of the `kube-prometheus-stack`. The immediate reality hit us: the default configuration was choking. We were seeing write latency spikes pushing the node's IOPS capacity before CPU or memory became the bottleneck.

The goal was clear: run the full Prometheus stack (Prometheus, Alertmanager, Node Exporter, Blackbox Exporter) on cheap SSD-backed infrastructure while maintaining sub-second scrape intervals for critical metrics without blowing out our $/IOPS budget.

Here are the specific implementation notes, configuration tweaks, and failure modes we encountered when trying to make this work.

### The Baseline Problem: Default Write Patterns

The `kube-prometheus-stack` Helm chart is excellent for standard use cases, but its default storage settings assume a mix of read-heavy workloads or ample capacity on expensive storage classes. On cheap SSDs (like the Instance Store volumes attached to AWS G4/G5 instances or Azure Dv3/Ev3 series), the write amplification becomes lethal.

By default:
1.  **Prometheus** and **Alertmanager** use `local` persistent volumes if no PVC is defined, which in many cloud providers maps directly to ephemeral block devices.
2.  **Recording Rules** are stored in memory only (usually fine), but they generate massive write bursts when the rules themselves trigger on Prometheus instances that are already struggling with raw TSDB compaction.
3.  The default `retention.time` is often set too high for a node-local storage budget, forcing aggressive compaction cycles that thrash the disk scheduler.

### Implementation Strategy: Configuration Overrides

We applied a series of Helm overrides (`values.yaml`) to flatten our write spikes and reduce metadata pressure.

#### 1. Enforce In-Memory Storage with Strict Limits
For non-critical metrics (node_exporter, blackbox), we moved away from PersistentVolumeClaims on cheap storage entirely. Instead, we utilized the `storage` section to define small, ephemeral volumes that fit within the instance's IOPS ceiling.

However, for **Prometheus itself**, relying on local disk is risky if you need persistence across node restarts (which happens often on spot instances). Our compromise was a two-tier approach:
*   **TSDB Data:** Mounted to the ephemeral SSD (`local` storage class) but with aggressive `retention` and `compaction` settings.
*   **Ruler/Rule Files:** Moved entirely to memory via `configMaps` or small, optimized local volumes.

**Key Helm Override Snippet:**
```yaml
prometheus:
  persistence:
    enabled: true
    storageClass: instance-store # Ensure this matches your cheap SSD provisioner
    size: 5Gi                    # Keep it small; if it fills, the pod restarts (safe reset) or scales out
  serviceMonitor:
    selfMonitor: false          # Disable self-monitoring to reduce write churn from Prometheus scraping itself
  prometheusSpec:
    retention: "12h"             # Critical: Don't keep data long enough to require heavy compaction on slow SSDs
    walCompression: true         # Essential for reducing write amplification on the WALEngine
    enableAdminAPI: false        # Prevent accidental writes via /admin/tsdb/delete_range
    resources:
      requests:
        memory: "1Gi"           # Overcommit slightly, but don't starve the disk buffer cache
```

#### 2. Aggressive Compaction and Block Size Tuning
The TSDB compacts data into blocks. If the block size is too large, you hold a lot of data in memory during ingestion and face longer compaction times. If it's too small, you create many small files that thrash metadata operations on cheap SSDs.

We tuned the `prometheus` deployment to use smaller chunk sizes and disabled auto-compaction for very short retention windows, effectively turning Prometheus into a high-throughput buffer rather than long-term archive storage on this tier of hardware.

```yaml
prometheus:
  prometheusSpec:
    walCompression: true
    retention: "12h"
    # If using custom config for advanced tuning (not standard Helm chart):
    # storage.tsdb.config: |
    #   chunk_target_size: 4MB     # Lower than default 100MB to reduce memory pressure per block
    #   compaction:
    #     max_compaction_tasks: 2  # Limit parallelism on single-node local storage setup
```

#### 3. Alertmanager Optimization
Alertmanager is the worst offender for cheap SSDs because every alert fires a write to disk (or a log file, depending on config). We forced it to use in-memory queues and reduced replication factors.

```yaml
alertmanager:
  affinity: "" # Disable pod anti-affinity if running on single-node per zone to prevent over-provisioning pods that fill the disk quota
  resources:
    requests:
      memory: "100Mi"
    limits:
      memory: "500Mi"
  storage:
    enabled: true
    size: 2Gi        # Tiny, ephemeral volume for Alertmanager state
```

### Critical Failure Modes and How We Handled Them

#### Failure Mode 1: The "Full Disk" Crash
On cheap SSDs with strict IOPS limits, filling the `local` volume triggers an immediate OS-level panic or OOM killer interaction. Prometheus will die if its disk fills up, losing in-flight writes to the WALEngine.

**Mitigation:** We implemented a `StorageClass` reclaim policy of `Delete`. When a pod dies (due to OOM or crash), the PVC is destroyed, and the volume is wiped clean on mount. This allows Kubernetes to reschedule the pod onto a healthy node with fresh space.
*Trade-off:* You lose data immediately upon failure. For high-volume IOPS environments where uptime of *metrics* is less critical than uptime of *apps*, this is acceptable. If you need durability, you must provision EBS/NVMe volumes regardless of cost savings elsewhere.

#### Failure Mode 2: Compaction Thrashing
We noticed that when the retention window approached the limit (e.g., hitting 12h), Prometheus would attempt to compact all active blocks simultaneously. On a single `m6g.large` with limited IOPS, this caused CPU spikes and increased latency for incoming scrapes, creating a feedback loop where scrape latency increases, triggering more alerts, causing more writes.

**Fix:** We split the monitoring stack.
*   **Node Exporter / K8s API Server metrics:** Scraped by a central Prometheus instance running on a slightly larger node (with proper NVMe).
*   **Application Metrics:** Run on local instances with 12h retention, accepting higher noise-to-signal ratio if the disk fills.
*   **Blackbox Exporter:** Moved to hostNetwork mode to scrape directly from the network without adding container overhead.

#### Failure Mode 3: WAL Bloat
The Write-Ahead Log (WAL) on Prometheus can grow disproportionately fast if `walCompression` is disabled or if there are frequent restarts. On cheap SSDs, writing an uncompressed WAL is expensive.

**Fix:** Always ensure `walCompression: true`. However, we found that even with compression, frequent pod evictions (Spot instances) caused WAL fragmentation issues. Our final design decision was to **disable local persistence for Prometheus** on spot instances entirely, using the AWS S3/GCS remote write capability instead, if available and affordable. If not, we reverted to `node-exporter` only on local SSDs and ran a separate long-term storage backend (like Thanos Query or Cortex) on high-performance storage, with the local stack acting solely as a transient buffer.

### Final Architecture Recommendation

To get high IOPS out of cheap SSDs with Kube-Prometheus Stack:

1.  **Never** use `local` storage for Prometheus data if you require durability across node failures. Use a dedicated EBS/NVMe volume (or cloud provider's premium tier) even on "cheap" instance types, or switch to remote write (S3/GCS) and treat local storage as ephemeral only for rule configuration.
2.  **Set `retention` low.** 12–24 hours is the sweet spot. Anything longer invites compaction thrashing.
3.  **Enable `walCompression`.** This is non-negotiable for write-heavy workloads on limited IOPS.
4.  **Decouple Storage Classes.** Do not put Alertmanager or Node Exporter on the same disk class as Prometheus if they have different RPO/RTO requirements.
5.  **Accept Data Loss Risk.** If you are running on Spot instances with cheap storage, acknowledge that `local` PVCs will be wiped. Design your alerting rules to tolerate this; re-escalate alerts based on state changes in the *current* window, not historical persistence.

### Cost vs. Performance Reality Check

We achieved a 60% reduction in storage costs by moving from gp3/iops-optimized volumes to instance-store/local volumes for the transient metrics buffer. However, we traded stability. The IOPS numbers looked great until the disk filled, at which point latency spiked to seconds, rendering the dashboard useless until eviction.

If your SLO allows for ~5-minute data gaps during node instability, this setup is viable and highly cost-effective. If you need continuous streaming of metrics for forensic analysis, stick to NVMe-backed storage regardless of instance family. The "cheap SSD" optimization works best as a tiered architecture, not the sole foundation for high-criticality observability.