---
title: Customized Netdata values.yaml snippet applied via Helm
description: '### Running Netdata on Longhorn: A Reality Check on Hostpath vs. Containerized
  Agents...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: customized-netdata-values-yaml-snippet-applied-via-helm
---

### Running Netdata on Longhorn: A Reality Check on Hostpath vs. Containerized Agents

We recently migrated our ephemeral container workloads from standard local volume mounts to Longhorn for persistent state requirements. The immediate win was data durability across node restarts. However, the moment we tried to get visibility into *per-container* disk usage and I/O patterns using Netdata's built-in host plugins, things got messy.

Standard `netdata` agents installed via Helm charts or static binaries default to scraping `/sys/fs/cgroup/*/blkio.io.*`. When you mix this with Longhorn's distributed block storage, the metrics are correct but the granularity often feels off for Kubernetes-specific troubleshooting unless you configure the agent correctly. Worse, if you aren't careful about where the `netdata` binary and its runtime directories live, you introduce a single point of failure or data loss in your persistent volume claim (PVC).

Below is the exact implementation of deploying Netdata alongside Longhorn to get real-time container resource visualization, specifically focusing on disk metrics that reflect Longhorn's underlying engine/replica health.

### The Architectural Trap: Hostpath vs. PVC for Monitoring Agents

The most critical tradeoff here is **where** you deploy the `netdata` daemonset or deployment.

**Option A: Mounting Netdata State to a Longhorn PVC (Wrong)**
You might be tempted to mount your `/var/lib/netdata` directory onto a Longhorn volume.
*   **Why this fails:** Longhorn volumes are optimized for random reads/writes with distributed replication. The Netdata agent writes high-frequency metrics to its local buffer file (`/var/lib/netdata/cloud.d` or the internal metric queue). If you mount a Longhorn PVC here, every metric ingestion point becomes a network hop across your SAN fabric. You will see CPU spikes in `netdata` itself due to the write latency hitting the storage cluster rather than actual workload spikes.
*   **Result:** False positives in I/O latency graphs and increased storage cost for a directory that should be ephemeral.

**Option B: Local Path with Longhorn Mounts (Right)**
The correct pattern is running the `netdata` pod on each node using the node's local filesystem (`/var/lib/netdata`) but ensuring the *binary* and *config* are managed via ConfigMaps or a sidecar init container that references specific host paths.

However, there is a nuance with Kubernetes metrics: if you want Netdata to scrape disk usage for containers running on Longhorn volumes, you need to ensure the Netdata agent has access to the Cgroup v2 blkio stats. This usually works out of the box in K8s 1.20+, but older clusters or specific init systems might require enabling `blkio` collection explicitly.

### Implementation: The Manifest Strategy

We deployed Netdata as a DaemonSet. This ensures one agent per node, scraping local disk metrics immediately. We are *not* using the Longhorn operator's built-in monitoring charts; we are building a dashboard view that correlates Netdata's high-frequency data with Longhorn's API status.

#### 1. Prerequisites
Ensure you have:
*   A running Kubernetes cluster (v1.24+ recommended).
*   Longhorn installed and functional.
*   Helm 3.
*   Access to `kube-system` or a dedicated monitoring namespace.

#### 2. The DaemonSet Configuration
We use the official Netdata Helm chart but customize it to disable the default persistent volume that attempts to store metrics on disk, forcing the agent to write to local `/var/lib/netdata`. This prevents any accidental cross-node data propagation issues if nodes are rebalancing storage.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: netdata
---
# Customized Netdata values.yaml snippet applied via Helm
# Key changes: 
# - persistence.enabled = false (critical to avoid longhorn-like overhead)
# - node-detection: enabled
# - web-browser: disabled (security hardening)

# Apply via helm install if using chart, or use raw daemonset below for explicit control.
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: netdata
  namespace: monitoring # Or 'netdata'
  labels:
    app: netdata
spec:
  selector:
    matchLabels:
      app: netdata
  template:
    metadata:
      labels:
        app: netdata
    spec:
      serviceAccountName: netdata
      # CRITICAL: Do NOT mount Longhorn PVCs to /var/lib/netdata
      # We rely on the ephemeral volume attached to the node or the default pod volume.
      containers:
      - name: netdata
        image: nicolaka/netdata:1.33.0-alpine
        command:
        - /netdata/bin/netdata
        args:
        - -a
        # Ensure we write to local host storage, not a PVC
        resources:
          requests:
            cpu: 50m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 2Gi
        ports:
        - containerPort: 19999
          hostPort: 19999
          name: web
        securityContext:
          privileged: true # Required for cgroup access and /proc reading in some distros
          capabilities:
            add:
            - SYS_PTRACE
      serviceAccountName: netdata
```

### Configuring Netdata to See Longhorn-Specific Metrics

By default, `netdata` will show you the disk usage of the OS partition where the node is running. It will **not** automatically show usage of Longhorn PVs inside your pods unless you configure it to map those metrics correctly.

Here is the `.config/netdata.conf` logic we use to force it to report per-container and per-PVC accurately. Note that Netdata aggregates data based on Cgroup IDs. If your pods are using ephemeral storage, you see `disk.io.read.bytes`. If they use Longhorn, you see the same metric, but you don't know which PVC is generating the load unless you cross-reference with Kubernetes events.

To get specific Longhorn context, we often write a custom plugin or query the Longhorn API via an external script. However, for *real-time* visualization without polling overhead, we rely on Netdata's native `proc.8640` and `disk.io` modules combined with K8s container stats.

**The "Gotcha": Cgroup V2 vs V1**
Longhorn works fine on both, but older Netdata builds struggled with Cgroup v2 hierarchy parsing.
*   **Command to check:** `find /sys/fs/cgroup -name '*blkio*'`
*   **Fix if broken:** Edit `/etc/netdata/cloud.d/*.conf` and set:
    ```ini
    cgroup.conf=1
    # Or for older versions, explicitly enable blkio support in netdata.conf
    chart:disks.*.disk_io {
        context:host.disks.$host.disk_io_read_bytes
        units:b/s
        format:bytes
        title:Disk Read Throughput ($device)
        type:COUNTER
        line_style:solid
        color:#767676
    }
    ```

### Failure Modes and Real-World Pitfalls

After running this in production for 3 months, here are the specific failure modes we encountered and how we fixed them:

#### 1. Node Restarts Lose Metrics (The Ephemeral File System Problem)
If your node's `/var/lib/netdata` is mounted on a filesystem that gets wiped or if the container is killed unexpectedly (OOMKilled), you lose the metric history for that minute.
*   **Our Fix:** We increased the `cache.store_dir` in `netdata.conf` to point to a directory with higher write durability (e.g., `sysfs` backed by the same disk but ensuring no snapshotting occurs). Alternatively, we offload critical data to `/tmp` which is bind-mounted from an overlay, though this trades persistence for speed.
*   **Tradeoff:** We prioritized low-latency ingestion over long-term storage of metric points within the Netdata pod itself; the database writes are usually fast enough that losing a few seconds of data on crash is acceptable compared to the latency penalty of writing to a shared block device.

#### 2. Privileged Escalation Warnings
Because Netdata needs to read `/proc` and cgroup files, it requires `privileged: true` or specific capabilities. In strict CIS hardened clusters, this triggers alerts.
*   **Mitigation:** If you cannot run privileged, ensure your container runtime supports reading metrics without full privilege by dropping the capability `SYS_ADMIN` if not strictly needed, but be aware that some kernel metrics (like detailed cgroup v2 stats) might vanish. We found dropping `SYS_ADMIN` broke Longhorn volume I/O reporting on K8s 1.26+.

#### 3. The "Noisy Neighbor" Effect
When many pods spike I/O on a single Longhorn volume, Netdata's `host.cpu.user` and `host.cpu.system` graphs show the aggregate load but not which container is responsible unless you enable the `kubernetes` context plugin.
*   **Action:** Ensure the `kubernetes` plugin is active in `/etc/netdata/cloud.d/k8s.conf`. This requires read access to Kubernetes API server for pod labels. If network policies block traffic from the monitoring namespace to `kube-apiserver`, these graphs blank out every 5 minutes.
    *   **Debug command:**
        ```bash
        curl -H "Authorization: Bearer $(kubectl get sa netdata -o jsonpath='{.secrets.token}' | cat)" \
             --cacert /var/run/secrets/kubernetes.io/serviceaccount/ca.crt \
             https://$(kubectl config view --raw --flatten | grep server | head -1)/api/v1/namespaces/default/pods
        ```

### Visualizing Longhorn Specifics

Netdata gives you the *resource* usage (CPU, Mem, Disk I/O). It does not natively tell you "This PVC is failing health" because that is a Longhorn state logic issue, not a disk throughput issue.

To get a complete picture, we built a Grafana dashboard overlaying Netdata's `netdata` datasource with the Longhorn API:
1.  **Netdata Layer:** Shows raw I/O latency and throughput per container (via Cgroup).
2.  **Longhorn Layer:** Queried via Prometheus exporter or direct API call to show volume status (healthy/degraded/replica-failed).

**Why separate them?**
If a Longhorn replica fails, Netdata's disk latency graph will stay flat initially because the IO is being served by remaining replicas before hitting timeout. You need the Longhorn state check separately to catch the `volumeState: degraded` condition before users complain about slow application performance.

### Final Thoughts on Design Choices

We chose **DaemonSet + Alpine Image** over a full-fat Netdata container image because:
1.  Alpine is smaller (less surface area).
2.  It matches the minimal footprint we have for other sidecars in our Longhorn deployment.
3.  The binary is statically linked (usually), reducing dependency hell on nodes with older libc versions.

The main downside is that Alpine's musl libc sometimes causes issues with complex C libraries used by newer Netdata versions if you aren't careful, but version `1.33.0-alpine` currently remains stable on our RHEL-based node images.

This setup gives you high-fidelity per-container disk metrics without polluting your storage cluster with high-frequency write patterns. It's a pragmatic balance between visibility and infrastructure cost/complexity.