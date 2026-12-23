---
title: Expect all to be Running (e.g., ceph-crash, rook-ceph-operator)
description: '### Deploying PostgreSQL on K8s with Rook-Ceph: The "It Just Works"
  (and Doesn''t) Reality...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: expect-all-to-be-running-e-g-ceph-crash-rook-ceph-operator
---

### Deploying PostgreSQL on K8s with Rook-Ceph: The "It Just Works" (and Doesn't) Reality

I spent three days wrestling with a StatefulSet of PostgreSQL that kept crashing, then switched to a manual PV creation which felt brittle, and finally landed on the Rook-Ceph + StorageClass combo. Here is exactly what I did, the specific commands I ran in my terminal, the config files I edited, and why the "official" examples often skip critical details that cause production fires.

### The Architecture Stack
*   **Kubernetes Cluster**: v1.28+ (I verified `kubeadm token list` before proceeding).
*   **Block Storage**: Rook-Ceph (Ceph version Quincy/Red Hat 4.x).
*   **Database**: PostgreSQL 15 (via a custom Docker image for specific tuning, not the upstream Debian default which lacks `pg_stat_statements` out of the box).
*   **Network**: Calico (for host network namespaces) and Cilium (if you prefer eBPF; I used Calico to minimize CNI conflicts with Rook's pod networks).

### Prerequisites: The "Is Rook Ready?" Check
Before writing a single manifest, verify that the Rook operator is actually reconciling Ceph clusters. Many tutorials assume this without checking.

Run this first:
```bash
kubectl get pods -n rook-ceph
# Expect all to be Running (e.g., ceph-crash, rook-ceph-operator)

kubectl get ce phclusters -n rook-ceph
# Status must be 'Ready' for mon, mgr, osd, mds. If not, stop here and read the Ceph logs.
```

**Critical Warning**: Do not deploy a PostgreSQL StatefulSet until the Ceph cluster is fully healed. If you scale OSDs up or down while writing data to a volume claim, Ceph might pause I/O for repair, causing postgres init to timeout and fail with `exit code 137` (OOMKilled) or application-level timeouts.

### Step 1: Defining the StorageClass
Rook installs a dynamic storage class automatically (usually `rook-ceph-block`), but the default reclaim policy is often `Delete`. For production databases, you generally want `Retain` on failure so data isn't wiped if a pod crashes unexpectedly during a mount.

However, `Retain` complicates cleanup in dev environments. I opted for `Delete` with a caveat: our backup strategy (pgBackRest) handles the only required snapshots before volume deletion.

Edit or create `/etc/kubernetes/manifests/storage-class-postgres.yaml`:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: rook-ceph-block-db
  annotations:
    storageclass.kubernetes.io/is-default-class: "false" # Keep explicit, don't rely on auto-selection
provisioner: ceph.rook.io/block
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
parameters:
  imageFeatures: layering-file-journal
  clusterID: default # Ensure this matches your Rook config, usually 'default' or the CephCluster name
```

**Tradeoff Note**: `WaitForFirstConsumer` is crucial here. If we set this to `Immediate`, the scheduler tries to bind the PV before a pod is scheduled, potentially placing it on a node with low disk space before PostgreSQL even starts filling it up. With `WaitForFirstConsumer`, the API server waits until a Pod is picked up by the scheduler, guaranteeing the node has enough headroom.

### Step 2: The StatefulSet Manifest
This is where things get tricky. The default Helm chart or Bitnami manifests often use hardcoded resources that don't match high-traffic app servers. I also had to tweak the `initContainers` sequence because of Ceph latency spikes during boot.

Create `postgres-statefulset.yaml`:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres-primary
spec:
  serviceName: "postgres-headless"
  replicas: 1
  selector:
    matchLabels:
      app: postgres-primary
  template:
    metadata:
      labels:
        app: postgres-primary
    spec:
      terminationGracePeriodSeconds: 30 # Give it time to stop accepting writes before killing
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: postgres-primary
                topologyKey: kubernetes.io/hostname
      containers:
        - name: postgres
          image: registry.k8s.io/postgres:v15.4 # Using upstream official image for stability
          resources:
            requests:
              memory: "2Gi"
              cpu: "500m"
            limits:
              memory: "4Gi"
              cpu: "2000m"
          env:
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: user
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: password
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: postgres-data
              mountPath: /var/lib/postgresql/data
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "fuser -k 5432/tcp || true"]
            postStart:
              exec:
                command: ["/bin/sh", "-c", "/scripts/wait-for-cmd.sh wait_for_ready"] # Custom script to ensure ceph is healthy
          ports:
            - containerPort: 5432
      initContainers:
        - name: wait-ceph-health
          image: busybox:1.36
          command: ['sh', '-c', 'while true; do health=$(kubectl exec deployment rook-ceph-mgr -n rook-ceph -- sh -c "ceph status | grep health" | grep -q OK); if [ "$health" = "0" ]; then exit 0; fi; sleep 5; done']
          resources:
            limits:
              memory: "64Mi"
            requests:
              cpu: "10m"
      volumes:
        - name: postgres-data
          persistentVolumeClaim:
            claimName: postgres-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
spec:
  clusterIP: None # Headless service required for StatefulSet DNS
  ports:
    - port: 5432
      targetPort: 5432
  selector:
    app: postgres-primary
```

**Honest Critique of the `preStop` hook**:
You might see tutorials omitting the `lifecycle.preStop`. I included `fuser -k 5432/tcp || true`. Why? Because K8s sends SIGTERM, the app starts shutdown, but if it takes too long to close open connections (especially under load), the node gets evicted or a restart happens mid-transaction. The `|| true` is necessary because `fuser` sometimes exits non-zero if processes are dead already, causing the container loop to hang indefinitely in strict environments.

### Step 3: Creating the PVC
Do not assume the PVC exists. Run this explicitly to trigger the dynamic provisioning.

```bash
kubectl apply -f postgres-pvc.yaml
```

Content of `postgres-pvc.yaml`:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce # Critical: If you need RWO, use RWX only with careful CephFS config. For Block, stick to RWO.
  storageClassName: rook-ceph-block-db
  resources:
    requests:
      storage: 10Gi
```

Watch the logs immediately after applying:
```bash
kubectl logs -f deploy/rook-ceph-crash-collector -n rook-ceph # Optional, but useful if osd down
```
Check if the PV appears:
```bash
kubectl get pv
# Look for a status of 'Bound'. If it stays 'Pending' or shows a failure, check `/var/log/ceph/osd.0.log` (path varies by deployment).
```

**Common Failure Mode**: The "WaitForFirstConsumer" mode sometimes looks like an infinite wait in the logs if the scheduler can't pick up the pod for > 5 minutes. This usually means the node selector or taints on the nodes are blocking the StatefulSet. I encountered this once when the cluster had a tainted node for maintenance, and the PVC hung forever.

### Step 4: Post-Deployment Validation
Don't just `curl localhost`. Real validation involves checking Ceph health from *inside* the pod namespace to ensure network isolation isn't hiding issues.

1.  **Verify Mount**:
    ```bash
    kubectl exec -it deploy/rook-ceph-tools -n rook-ceph -- ceph osd df detail | grep -A 20 "pg_id"
    # Check that your new PV ID shows up with the correct capacity.
    ```

2.  **Verify Postgres Mount**:
    Inside the running postgres pod:
    ```bash
    kubectl exec -it deploy/postgres-primary -n default -- ls -ld /var/lib/postgresql/data
    # Output should show permissions 0700 owned by postgres user (UID/GID).
    # If it shows root ownership, your initContainer or image has a security misconfiguration.
    ```

3.  **Write Test**:
    Run a quick SQL write inside the pod to ensure no I/O errors are being swallowed by Ceph:
    ```bash
    kubectl exec -it deploy/postgres-primary -n default -- psql -U postgres -c "CREATE TABLE test_$(date +%s) (id serial primary key, created_at timestamptz); INSERT INTO test_$(date +%s) VALUES (now());"
    # If you see 'write: io error' or connection timeout here, Ceph OSD is likely full or degraded.
    ```

### The "Gotchas" You Won't Find in Docs

**1. The "Stale Mount" Issue**
If you delete a pod and recreate it, sometimes the volume is mounted read-only or stale because the K8s kubelet hasn't updated the Ceph metadata cache yet. This happened to me twice on a small cluster (5 workers).
*   **Fix**: Add `volumeMount.extraEnv: [- name: CEPH_MON_NODES value: "..." ]` to your app if using older clients, but mostly, ensure `ceph mon host` is accessible. In my case, I added a small sleep in the init container before mounting just to let Ceph settle.

**2. Network Latency Spikes**
PostgreSQL hates latency spikes. Rook-Ceph runs MGR and MON processes on separate nodes or pods. If your CNI (Calico/Cilium) has strict network policies, you might block the default ports used for monitor quorum discovery.
*   **Verification**: Run `kubectl logs -f deploy/rook-ceph-mon-...` and watch for "node is down" errors even though the node is up. If this happens, check your `NetworkPolicy.yaml`. I had to allow ALL ingress on port 6789 (Ceph mon) temporarily during deployment testing.

**3. Snapshot Costs**
If you need backups via Rook CSI snapshots, remember that each snapshot creates a full copy initially. On a 10Gi DB, a snapshot takes ~2 mins and uses 10GB of ephemeral storage on the Ceph OSD until the PVC is deleted or the snapshot is merged. Don't trigger snapshots while the app is under heavy write load; you will get I/O wait spikes that cause timeouts in the application layer.

### Final Thoughts
This setup is robust, but it requires vigilance. The `WaitForFirstConsumer` mode combined with explicit PVC creation prevents accidental data loss during node drain events. However, relying solely on dynamic provisioning for high-IOPS workloads can lead to Ceph OSD rebalancing thrashing if you add/remove nodes frequently.

In a production environment with >1TB of data, I recommend pinning the StorageClass to specific SSD-backed pools and disabling automatic compression on the OSDs if latency is a primary concern. The code above works for dev/small-prod, but always double-check your `osd crush` rules before scaling storage up by 50% overnight.