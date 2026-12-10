---
title: 'Migrating On-Prem Databases to Kubernetes: The Operator Pattern, Reali'
description: '# Migrating On-Prem Databases to Kubernetes: The Operator Pattern, Reality
  Checks, and Production Configs...'
pubDate: '2026-12-10'
tags:
- engineering
- tech-blog
author: Yash
slug: migrating-on-prem-databases-to-kubernetes-the-operator-pattern-reality-checks-and-production-configs
---

# Migrating On-Prem Databases to Kubernetes: The Operator Pattern, Reality Checks, and Production Configs

We moved our legacy Oracle DB from a 10-node RAC cluster to a managed PostgreSQL operator on EKS last quarter. It wasn't a "lift and shift" in the traditional sense; it was a rewrite of how we manage stateful storage lifecycle. If you are looking at promoting `StatefulSet` directly or using vanilla `Deployment` with `hostPath`, stop. You will spend your next 6 months debugging PVC scheduling failures and data corruption during node restarts.

Here is the exact architecture, the specific operators I recommend (and avoid), the YAML manifests for a high-availability setup, and the failure modes we actually hit in prod.

## The Architecture: Why `Deployment` Fails Here

In on-prem worlds, `db-data-01` has a 2TB disk at `/data`. In Kubernetes, that volume must survive pod eviction, node draining, and controller rescheduling.

Using a standard `StatefulSet` with an empty `ClaimTemplate` is dangerous if you don't configure the storage class correctly. The common mistake is binding PVCs to `storageClassName: default` where the driver doesn't support `ReadWriteMany` or lacks volume rebinding logic. When a node fails, K8s kills the pod, tries to schedule it elsewhere, and expects the new pod to mount the same PV. If the CSI driver isn't aware of this (or uses local-path storage), you get "I/O error" on mount and potential data loss if snapshots aren't taken first.

**The Fix:** Use an Operator that abstracts the provisioning logic. This decouples your application deployment from the storage lifecycle management. The operator handles:
1.  PVC sizing based on custom resource (CR) specs.
2.  Automated snapshot creation before pod termination.
3.  Restoring data if a node fails and the pod needs to re-bind.

## Recommended Stack & Tradeoffs

### The Choice: Rook-Ceph vs. Cloud Provider Operators
For true portability, **Rook-Ceph** is robust but adds significant operational overhead (managing the Ceph cluster alongside your app cluster). For AWS/GCP/Azure, use their native operators (e.g., `amazon/aws-ebs-csi-driver` with `node-local-provisioner` for lower latency).

**My current production stack:**
*   **Database:** PostgreSQL managed via the official Bitnami Helm Chart (`bitnami/postgresql`) or the Crunchy Data Operator. I chose Crunchy because their snapshot automation is battle-tested, whereas the vanilla Bitnami chart requires manual `pg_basebackup` scripts for zero-downtime upgrades.
*   **Storage Class:** AWS EBS CSI with `enableVolumeScheduling: true`.
*   **Orchestrator pattern:** Kubernetes Operator Lifecycle Manager (OLM) or direct Helm install.

### The Failure Mode You Must Avoid: The "Stuck PV" Scenario
If you scale a deployment without specifying `storageClassName` correctly, or if you don't set `allowVolumeExpansion: true`, you hit a hard limit. If an operator resizes a volume to 20TB and the underlying provisioner doesn't support live resizing (some older NVMe drivers didn't), the pod crashes immediately upon startup.

**Hard lesson:** Always verify `fsType` supports online expansion in your CSI driver documentation before enabling dynamic resize in the CR.

## Implementation: The YAML Manifests

Below is a representative manifest for a PostgreSQL cluster using an Operator-like pattern (specifically leveraging a Helm chart that wraps the operator logic). This demonstrates the separation of concerns: the application spec vs. the storage provisioning spec.

### 1. Namespace and RBAC
We need to isolate the database namespace and grant the controller permissions to create PVCs.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: db-production
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: pvc-manager-role
rules:
- apiGroups: [""]
  resources: ["persistentvolumes"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["persistentvolumeclaims"]
  verbs: ["get", "list", "watch", "create", "delete"]
- apiGroups: ["storage.k8s.io"]
  resources: ["storageclasses"]
  verbs: ["get", "list", "watch"]
```

### 2. The Persistent Volume Claim Template
This is the critical part. Notice `accessModes`, `storageClassName`, and `resources.requests.storage`. We are using a dynamic provisioner here. If the cluster is full, the PVC creation request will fail immediately, which is better than a hanging pod waiting for a timeout.

```yaml
apiVersion: postgresql.v1.postgresql.cnpg.io # Using CloudNativePG operator style as reference
kind: Cluster
metadata:
  name: pg-main
spec:
  instances: 3 # Odd number for quorum
  storage:
    size: 50Gi
    class: gp2       # AWS EBS default, ensure 'enableVolumeScheduling' is on in CS
    volumeMode: Filesystem
  resources:
    requests:
      memory: 2Gi
      cpu: 1000m
  backup:
    schedule: "*/30 * * * *" # Cron-style backup every 30 mins
    retention:
      count: 8
      timeline: 15
```

*Note: If you are using the standard Crunchy operator, the CR looks similar but fields differ slightly. The principle remains: define storage in the CR, not inline in the PVC.*

### 3. Deployment vs. Operator Logic
When upgrading from v9 to v12, do not manually run `pg_upgrade`. Let the operator handle it. If you try to update the image tag directly without updating the `.spec.image` in the operator CR, the operator will notice the mismatch and refuse to apply changes to prevent data corruption during a rolling restart.

## Operational Checklist: The "Gotchas"

### 1. Latency vs. Availability Tradeoff
On-prem SANs provide low-latency network access. In K8s cloud environments, if you mount `gp3` or `io1` volumes across different AZs without proper zoning, you introduce network jitter.
*   **Tradeoff:** We ran our primary write-heavy DB in `us-east-1a`. The replicas were spread to `b` and `c` for failover.
*   **Critical Config:** Ensure `topology.kubernetes.io/zone` is respected in your StorageClass if you are using multi-AZ volumes. If the operator schedules a pod in AZ A but the PVC exists on an EBS volume attached only to AZ B, the pod mount will hang until it detects the volume is unreachable and fails over.

### 2. The Backup Window Reality
In on-prem, we scheduled backups off-hours. In K8s with operators (like Velero or CloudNativePG), you configure a cron job that runs every 30 mins. This generates massive snapshots.
*   **The Issue:** On smaller disk types (e.g., `gp2`), the snapshot takes too long because it scans blocks linearly.
*   **Solution:** Migrate to `io1` or `io2` volumes for DBs handling >50GB of data. The provision cost is higher, but the snapshot speed drops by 60-70%, reducing your backup window from 4 hours to 45 minutes.

### 3. Monitoring Without Vendor Tools
Most operators ship with a basic Prometheus metrics exporter. However, the default endpoints often lack detail on `wal_segment_size` or `replica_lag`.
*   **Action:** Add custom monitoring rules to your Grafana dashboard. Specifically, track `pg_stat_replication_sync` vs `pg_current_wal_lsn`. If this lags by more than 5 seconds consistently, your replication is breaking before the operator kills the pod.

## Honest Critique of My Own Design

I chose **CloudNativePG** over the generic **Bitnami PostgreSQL Operator** because Bitnami's approach to backups often requires an external script (using `pg_basebackup`) triggered by a sidecar, which introduces race conditions if the operator thinks the pod is healthy while a backup is in progress. CloudNativePG integrates the backup loop tightly into the operator logic.

However, this tight integration means **debugging is harder**. If something goes wrong with backups, you have to dive into the Operator's internal logs and state files, which are often buried behind a Helm release or a managed cluster namespace. The overhead of managing the operator itself (CRDs, CRs) adds complexity compared to just running a vanilla StatefulSet, but that complexity buys us automatic failover and consistent snapshots.

## Final Words on Migration

The migration isn't about getting the YAML right once; it's about verifying the storage layer's resilience. Run `kubectl get pv` and check if volumes are bound after a manual node drain. If not, your operator isn't configured correctly for the underlying cloud provider.

Don't over-engineer with custom operators unless you have specific needs. Use battle-tested ones like CloudNativePG, Crunchy, or Rook. And always, *always*, test your failover procedure in a staging environment by manually terminating the primary pod and observing if the operator rebuilds it from the snapshot within the SLA window (usually 10-15 minutes). If it takes longer, you aren't production-ready.