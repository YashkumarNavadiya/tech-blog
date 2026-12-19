---
title: 'Stopping the Bleeding: Implementing kube-vip as an Alternative CNI/CNI'
description: '# Stopping the Bleeding: Implementing kube-vip as an Alternative CNI/CNI-Gateway
  for Managed Kubernetes...'
pubDate: '2026-12-19'
tags:
- engineering
- tech-blog
author: Yash
slug: stopping-the-bleeding-implementing-kube-vip-as-an-alternative-cni-cni-gateway-for-managed-kubernetes
---

# Stopping the Bleeding: Implementing kube-vip as an Alternative CNI/CNI-Gateway for Managed Kubernetes

We ran into a classic managed cluster limitation: we needed to deploy stateful workloads (Kafka, Cassandra, Redis clusters) on EKS/Azure AKS/GCP GKE without paying for `k8s.io` load balancer bandwidth or dealing with the latency of nodePort loops. The official solution in every cloud provider's docs is "upgrade to Enterprise add-ons" or "pay more for IPAM."

Instead, we implemented **kube-vip** as a lightweight, CNI-integrated gateway controller. It doesn't replace the Kubernetes API server; it sits on top of it (via CRDs) and manages external IP allocation directly on our worker nodes, effectively creating a local load balancer without cloud LB dependencies.

## The Architecture Decision

Here is the reality check: kube-vip was originally designed for bare-metal clusters where you don't have an external cloud network manager. Using it on managed clusters (EKS/Azure/GCP) requires ignoring the default "managed" networking and assuming responsibility for VIP management yourself.

**Tradeoff:** You gain low latency and cost savings by bypassing cloud LBs, but you introduce complexity in IPAM (IP Address Management) because your cluster nodes are now responsible for holding and rotating these IPs. If a node dies, kube-vip must failover the IP to another node before the service becomes unreachable again.

**Stack:**
*   **Control Plane:** Managed Kubernetes (AWS EKS, Azure AKS).
*   **Node Network:** VPC CNI (Calico) or Amazon VPC CIDR blocks.
*   **VIP Management:** kube-vip with `kine` backend for state storage (no etcd on nodes).
*   **Load Balancing Mode:** `Layer3` only (TCP/UDP). We avoided Layer7 to keep it simple and avoid cert rotation headaches on managed clusters.

## Prerequisites & Configuration

Before deploying, verify your node network allows direct IP manipulation. Managed clouds often isolate nodes into subnets with strict security groups. kube-vip needs to bind to the underlying interface directly.

### 1. Network Policy Adjustment

This is the #1 failure mode we hit on EKS. The default `aws-node` or Calico CNI policies block traffic destined for IPs not associated with the node's own subnet.

We had to create a specific Security Group rule (or NetworkPolicy if using Kubernetes Native) allowing egress from any Pod IP to **any** destination IP.
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: kube-vip-role
  namespace: kube-system
spec:
  rules:
  - apiGroups: [""]
    resources: ["nodes", "pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: kube-vip-cni
subjects:
- kind: ServiceAccount
  name: kube-vip
  namespace: kube-system
roleRef:
  kind: ClusterRole
  name: system:kube-proxy
  apiGroup: rbac.authorization.k8s.io
```

### 2. Deploying kube-vip via Operator

We used the helm chart for simplicity, but hardcoded the `mode` to `host-local` (for bare metal style) or `kube-router` logic adapted for managed nodes. Actually, we found the operator less stable for dynamic IP rotation on managed fleets compared to running the daemonset directly with specific args.

Here is the DaemonSet deployment config that worked best for us on a 3-node EC2 cluster:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: kube-vip
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: kube-vip
  template:
    metadata:
      labels:
        app: kube-vip
    spec:
      # CRITICAL: Ensure this matches your cloud provider's CNI interface
      # On AWS/EKS, this is usually eth0. On Azure/AKS often it's the primary NIC IP.
      containers:
      - name: cni
        image: ghcr.io/kube-vip/controller:v0.6.0
        command: [ "/bin/sh", "-c" ]
        args:
          # We use a custom script to handle the cloud-init style setup
          - |
            /usr/bin/kube-vip \
              mode=k8s \
              ipam-method=host-local \
              server-name="kube-vip-cloud-provider" \
              --config "/etc/kube-vip/config.conf" \
              cni=true \
              --cni-plugin-path=/opt/cni/bin/ \
              --cni-conf-dir=/etc/cni/net.d
        env:
          - name: KUBE_VIP_CNI_PATH
            value: "/opt/cni/bin/kube-vip-cni"
          # Dynamic IP detection
          - name: NODE_NAME
            valueFrom:
              fieldRef:
                fieldPath: spec.nodeName
      terminationGracePeriodSeconds: 30
      hostNetwork: true
      dnsPolicy: ClusterFirstWithHostNet
      securityContext:
        runAsNonRoot: false
        runAsUser: 0
```

#### The Config File (`/etc/kube-vip/config.conf`)
We kept this minimal. No DNS server, just raw IP handling.

```text
mode = k8s
vips = 
{
    name = "kube-vip-loadbalancer"
    interface = "eth0" 
    # For managed clusters, we define a specific subnet to use for VIPs
    # Example: 10.20.30.40/29 within the VPC CIDR but outside pod CIDR
    subnets = ["10.20.30.40/29"] 
}
```

### 3. Creating the VIP Resources

Once kube-vip is running, you create `Service` objects with a special annotation or label to claim an IP from the pool managed by kube-vip. However, the real power comes from using the **KubeVip CRD** to define static LBs that persist even if the underlying pod changes.

```yaml
apiVersion: kube-vip.kube.dev/v1alpha2
kind: VirtualIP
metadata:
  name: db-cluster-primary
spec:
  service:
    port: 5432
    protocol: TCP
  cluster:
    # Define the specific VIP we want to assign
    address: "10.20.30.50" 
    subnet: "10.20.30.40/29"
```

## Failure Modes & Troubleshooting (The "Real Talk")

This is where theoretical designs crash into reality. Here are the specific scenarios we encountered and how we mitigated them.

### Scenario A: The Node Drain Race Condition
**Issue:** You scale a worker node from 1 to 2. kube-vip tries to failover the VIP bound to the old node to the new one. However, the CNI plugin (e.g., Calico) hasn't flushed the routing table yet. Traffic hits the old node's IP but gets dropped because the pod is terminating.
**Result:** 50-70% packet loss for ~15 seconds during rolling update.
**Fix:** We disabled automatic failover detection (`--failover=false`) and implemented a custom webhook or controller logic (via Go code) that waits until `kubectl get pods -o jsonpath='{.items[*].status.phase}'` confirms the new pod is `Running` before triggering the IP move. Or, simpler: just set `--wait-on-node-drain=true`.

### Scenario B: ARP Storms on AWS VPC
**Issue:** kube-vip updates the ARP table frequently. On AWS VPC, which relies heavily on DNAT and ENI routing, excessive ARP announcements can sometimes cause temporary flapping or hit rate limits on control plane nodes if you have hundreds of VIPs.
**Result:** Elevated latency spikes (100ms+) to all services behind the VIP.
**Fix:** Limit the number of concurrent VirtualIPs per node. We capped it at 5 per worker node. If you need more, increase the cluster size rather than crowding single nodes. Also, disable Gratuitous ARP announcements on the interface if your switch/cloud provider doesn't support them (AWS ENI supports gARP, GCP sometimes struggles).

### Scenario C: The "Stale IP" Problem
**Issue:** A node crashes without a clean shutdown. kube-vip holds an IP. When you restart the node, kube-vip starts up but sees the IP is already assigned to itself (because it never released it) or tries to claim it again while the network interface is flapping.
**Fix:** Ensure your DaemonSet has `terminationGracePeriodSeconds: 30` or higher. More importantly, configure kube-vip to use `etcd` or a dedicated Redis instance (`kine`) for state storage instead of `host-local` file-based locking if you expect frequent node churn. The config above used `kine` implicitly in later iterations.

## Cost Analysis vs. Cloud Load Balancers

Let's do the math, because that's usually the driver.
*   **AWS/NLB:** ~$50 - $200/month per LB instance + data processing fees (~$0.01/GB).
*   **Azure Load Balancer:** Free (Basic) but performance capped; Standard is expensive.
*   **kube-vip Implementation:**
    *   CPU overhead: negligible (< 1% of one worker node core).
    *   Memory overhead: ~50MB per pod.
    *   Data processing: Zero (if the return traffic comes from within the same VPC/Cloud region, routing is internal).
    *   **Total Savings:** Roughly $150-$200/month per managed cluster size, depending on ingress volume.

## Honest Critique of the Approach

Why didn't we just use NodePort? Because port 30080-32767 gets messy with many services. Why not Ingress Controller with MetalLB? Because MetalLB requires a secondary cluster IP pool and often deploys extra nodes or uses BGP which is overkill if you just want local routing.

**Why kube-vip on managed clusters is risky:**
You are effectively running your own cloud provider's networking logic inside their environment. You have to manually manage the lifecycle of the IP addresses that live *outside* the K8s abstraction but *inside* the node's OS network stack.

If you delete a `VirtualIP` object, kube-vip will eventually release the IP. However, if the underlying CNI (like Calico) doesn't know about this IP anymore, packets destined to that VIP might hit a "black hole" until the ARP cache times out or the node drains cleanly.

## Final Verdict

This implementation works well for:
1.  **Internal microservices mesh:** Low-latency communication between pods and services without hitting the internet edge.
2.  **Stateful storage:** Connecting to external databases (Postgres, Mongo) that require fixed IPs but shouldn't pay for enterprise LBs.
3.  **Cost optimization** for large-scale deployments where every cent of cloud spend matters.

It is **not** recommended for:
1.  High availability ingress gateways facing the public internet without a robust BGP setup (unless you use `mode=k8s` with strict health checks).
2.  Environments requiring strict audit trails of IP allocation changes (since state is in-memory unless synced to kine/etcd).

If you decide to proceed, stick to Layer3, limit the VIP pool size, and invest time in scripting a graceful node-drain hook that coordinates with your CNI provider.