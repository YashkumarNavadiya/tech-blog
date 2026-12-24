---
title: K8s Node Isolation Strategy for Segregating Dev and Prod Clusters
description: '# K8s Node Isolation Strategy for Segregating Dev and Prod Clusters...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: k8s-node-isolation-strategy-for-segregating-dev-and-prod-clusters
---

# K8s Node Isolation Strategy for Segregating Dev and Prod Clusters

I've spent the last six months re-architecting our multi-environment K8s setup. The previous approach—a single large cluster with `namespace` labels to distinguish environments—was technically feasible but operationally toxic during incident response. Production workloads constantly bumped into limits, debug tools were injected into live paths, and a panic-click in `dev` once took down a payment processing node.

The result: we now use strict **node-level isolation** for production criticality, while maintaining separate clusters or dedicated node pools for development. Below are the exact implementation notes, configs, and failure modes I encountered.

---

## Architecture Overview

We split our control plane into three distinct entities:
1.  **`prod-cluster.kube-system`**: Single-node control plane + `prod-worker-pool` (dedicated nodes).
2.  **`dev-cluster.kube-system`**: Shared control plane on a separate VPC/subnet + `dev-worker-pool`.
3.  **`staging-cluster.kube-system`**: Bridged between the two, using strict taints to prevent accidental prod data ingress.

This setup allows us to:
*   Apply zero-downtime node upgrades without affecting dev workloads.
*   Safely drain and replace nodes in prod while devs are still building on their separate instances.
*   Enforce stricter security policies (e.g., no `hostNetwork` or raw socket access) at the kubelet level, not just via RBAC.

---

## Step 1: Cluster Bootstrap with Specific Taints

When bootstrapping worker nodes in production, we apply **taints** immediately to prevent accidental scheduling of dev/staging workloads. This is a hard barrier that cannot be bypassed by users without cluster admin rights.

### Production Worker Node Configuration
On each prod node (using kubeadm as an example), add the taint before joining:

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16 \
    --node-name=prod-worker-01 \
    --ignore-preflight-errors=NumCPU,Swap

# After applying default manifest and CNI plugin (calico/flannel), apply taints:
kubectl taint nodes prod-worker-01 critical=true:NoSchedule
kubectl taint nodes prod-worker-01 security-hardened=true:NoSchedule
```

**Dev workers** should NOT have these taints, but they will have their own dedicated pool. If you accidentally schedule a dev pod to a prod node, the pod will fail with `PodFailedScheduling` or `Evicted`.

---

## Step 2: Node Affinity and Pod Disruption Budget (PDB) Strategy

In production, we use strict node affinity rules combined with PDBs to ensure that even if you schedule a test workload (which shouldn't happen due to taints), it never impacts critical stateful sets.

### Example Prod Deployment Snippet
```yaml
apiVersion: apps/v1
metadata:
  name: payment-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payment-api
  template:
    metadata:
      labels:
        env: prod
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: kubernetes.io/hostname
                operator: In
                values:
                - prod-worker-*
      # Limit CPU/RAM burstiness to avoid starvation
      resources:
        requests:
          cpu: "500m"
          memory: "2Gi"
        limits:
          cpu: "1000m"
          memory: "3Gi"
---
apiVersion: policy/v1
metadata:
  name: payment-api-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: payment-api
```

### Dev Environment Differences
Dev deployments often run without affinity constraints because we want devs to spin up ephemeral pods freely. However, we enforce `nodeSelector: env: dev` on the control plane nodes themselves, ensuring dev pods never hit prod infrastructure.

---

## Step 3: Egress Filtering via Network Policies (Prod Only)

One of the biggest risks in mixed deployments is developers leaving debug services exposed to public IPs or internal networks they shouldn't access. In production clusters, I enforce a default-deny egress policy unless explicitly allowed.

### Prod NetworkPolicy
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  # Allow DNS resolution
  - to:
    - namespaceSelector: {}
      port:
      - protocol: TCP
        port: 53
    # Allow outbound HTTPS only (adjust ports per service)
  - to:
    - ipBlock:
        cidr: 8.8.8.0/8
        except:
        - 10.0.0.0/8
```

In dev clusters, I relax this by commenting out the CIDR restrictions so devs can hit random APIs for testing. The key difference? **Prod nodes have strict firewall rules (iptables/nftables) applied directly to the host**, rejecting any traffic not initiated from within the cluster. Dev hosts use a looser iptables rule set allowing all outbound traffic.

---

## Failure Modes and Tradeoffs

### 1. The "Debug Pod" Trap
**Scenario:** A developer accidentally schedules a pod with `debug` label to `prod-worker-01`.  
**Result:** Since the node is tainted (`critical=true:NoSchedule`), the pod never gets scheduled. If they used `kubectl apply -f <file> --dry-run=client`, it would pass validation but fail at scheduling. Worse, if they bypassed taints using a privileged service account (not recommended but possible in poorly configured RBAC), they might accidentally deploy an image with `root:root` user and high memory footprint, causing OOM kills on other services.

**Mitigation:** Use node selectors that match distinct hardware tags. For example, label prod nodes with `node-role.kubernetes.io/master=false;cluster-role=prod-critical`. Dev nodes use `cluster-role=dev-general`. This makes manual inspection trivial before adding workloads.

### 2. Node Upgrade Failures
**Scenario:** We upgrade Kubernetes version on the control plane for prod but forget to update worker node OS images, leading to CNI plugin incompatibility.  
**Result:** Pods start draining but never reschedule. If the new version requires a newer kernel module (e.g., `nf_conntrack`), and your kernel isn't updated, you'll see errors like `failed to bind mount cni-bin`.

**Mitigation:** Always maintain a rolling update strategy where each worker node is individually drained and rebooted one by one. Use the `kubectl drain --ignore-daemonsets --delete-emptydir-data` flag carefully; note that `--force` can break stateful apps if not managed via StatefulSets with persistent volumes properly backed up.

### 3. Data Ingestion from Dev
**Scenario:** A developer deploys a monitoring agent (like Prometheus) in dev, accidentally mounting a PVC that references `/var/lib/etcd/data` or similar paths on a shared volume driver (e.g., EBS).  
**Result:** Dev data corrupts prod storage or vice versa.

**Mitigation:** Use distinct cloud provider tags (`aws:availability-zone`, `gke:zone`) and ensure each cluster uses its own unique persistent volume ID prefixes. In GKE/EKS, explicitly tag the VPC subnet so that even if networking overlaps, the underlying storage IDs are different. Never reuse PVs across environments unless they are empty or sanitized via scripts.

---

## Operational Checklist for Production Nodes

Before promoting a node to `prod`, run these checks:
1. **Kernel modules**: Ensure `overlayfs`, `aufs`, and CNI-specific modules are loaded correctly.
2. **Swap disabled**: K8s best practice mandates no swap on production nodes to prevent OOM killer surprises.
    ```bash
    sudo swapoff -a
    sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
    ```
3. **Auditd enabled**: Capture all audit events related to file changes on `/var/log`.
4. **SELinux/AppArmor**: Enforce strict mode; disable any permissive rules that allow unrestricted filesystem access.
5. **Network policies**: Confirm that `kube-proxy` rules are correctly applied and do not expose internal ports (like 10250 for kubelet) externally.

---

## Final Thoughts

Separating dev and prod by node isolation isn't just about labels—it's about changing the operational model. Dev becomes a "fire-and-forget" environment where mistakes are expected and contained. Prod becomes a tightly controlled fortress where every change is vetted, tested in staging, and applied incrementally.

The tradeoff is increased infrastructure cost (more clusters or nodes), but given the frequency of outages caused by dev-prod interference, it's worth the investment. If you're hesitating to implement taints or separate node pools, remember: **the cheapest downtime is the one that happens while you're debugging a problem you created in another environment.**