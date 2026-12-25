---
title: 'Hardening Kubernetes Internal Networking: A Hands-On Guide to CIS Benc'
description: '# Hardening Kubernetes Internal Networking: A Hands-On Guide to CIS
  Benchmarks and Reality Checks...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-kubernetes-internal-networking-a-hands-on-guide-to-cis-benchmarks-and-reality-checks
---

# Hardening Kubernetes Internal Networking: A Hands-On Guide to CIS Benchmarks and Reality Checks

Recently, we audited two EKS clusters running internal-facing APIs. One passed our custom checklist with flying colors; the other had a silent data exfiltration vector open due to a misconfigured Service subnet overlap. The difference wasn't a missing IAM role—it was how we handled internal CIDR planning and egress enforcement.

Below are the specific steps, configs, and trade-offs I applied to align our production clusters with CIS Kubernetes Benchmark v1.8 (specifically 5.2.x controls), focusing on network segmentation. Note: These notes assume an AWS EKS environment using Calico CNI, but the concepts apply to Cilium, Weave, or AWS VPC CNI with minor syntax adjustments.

## 1. Pre-Provisioning: Defining Non-Overlapping CIDRs

### The Problem
The most common failure mode in hybrid cloud setups is overlapping CIDRs between on-prem networks and Kubernetes pod/subnet ranges. If your on-prem subnet is `10.2.0.0/16` and your K8s pods are also assigned from that range, you cannot route securely back to specific hosts without complex BGP or MAC layer spoofing issues.

### Implementation
Before deploying the cluster, ensure your VPC CIDRs do not overlap with known on-prem ranges. In AWS, this is handled in the Control Plane and Worker Node launch configurations.

**Checklist:**
*   **Control Plane Nodes:** Assign a dedicated subnet (e.g., `10.3.0.0/24`). Use PrivateLink for cluster control plane access if possible to avoid exposing endpoints on the public internet.
*   **Worker Nodes:** Use subnets like `10.4.0.0/20`.
*   **Pod CIDR:** Choose a large enough range that doesn't conflict with your data plane. We use `172.16.0.0/16` for pods. This avoids the `10.x.x.x` and `192.168.x.x` blocks reserved for typical corporate LANs.
*   **Service CIDR:** Use `10.244.0.0/16`.

**Verification Command:**
Run this against your worker nodes to ensure no IP conflicts exist in the underlying VPC route tables:
```bash
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=<YOUR-VPC-ID>" | jq '.RouteTables[]?.Routes[].DestinationCidrBlock'
```

**Trade-off:** Restricting the Pod CIDR to a single `/16` reduces the number of nodes you can support if using a `/24` node subnet (32 pods max per node). We mitigate this by using large node subnets (`/20`) and accepting that we cannot scale beyond ~192 pods per AZ unless we shard clusters. The security benefit outweighs the scaling constraint for most enterprise workloads.

## 2. Configuring Calico with Iptables vs. IPTables-NAT

### The Decision
CIS Benchmark 5.2.x recommends `NodePort` is disabled by default and strict egress controls are enforced. Calico supports both `iptables` and `IPVS`. For high-throughput internal networking, `IPVS` is preferred. However, for strict egress filtering, `iptables` offers more granular rule chaining.

### Implementation
In your `values.yaml` for the Calico chart (Helm), we enforce:
*   Disable NodePorts on services.
*   Enable strict Ingress/egress rules.

```yaml
kubeController:
  createNodeRange: false # Prevents automatic range creation, allows manual control
cni:
  type: calico
node:
  disablePortSharing: true
  defaultNATAccounts: false
iptablesBackend: "iptables" # Critical for complex firewall rules
```

**Crucial Step:** Manually apply a NetworkPolicy that denies all ingress and egress traffic by default. Do not rely on the CNI's default "allow everything" behavior.

Create `policy-default-deny.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
spec:
  podSelector: {} # Applies to ALL pods
  policyTypes:
  - Ingress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-egress
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  # Allow access to DNS and NodePort range if strictly required (see Trade-offs below)
  - to:
      - namespaceSelector: {} 
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 443
```

Apply it with care:
```bash
kubectl apply -f policy-default-deny.yaml
```

**Failure Mode Alert:** If you deploy this before your `kube-dns` (CoreDNS) is fully up, your cluster will be unusable. You must rely on the CNI default egress for DNS initially, then restrict it once CoreDNS is confirmed healthy. Alternatively, allow only specific IP ranges for DNS via an `ipset`.

## 3. Securing the Control Plane and etcd Traffic

CIS 5.2.2 specifically addresses securing etcd traffic between control-plane nodes. By default, many CNIs route all traffic through the node's physical NIC. If your API server or etcd pods are on separate subnets from your worker data plane, you need explicit routing rules.

### Implementation
We configure Calico to treat Control Plane nodes as a distinct "workload" group or assign them a specific label, then create a policy allowing traffic only between those nodes and etcd ports.

```yaml
# Sample resource to allow etcd traffic on port 2379-2380 between control plane nodes
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-etcd-communication
spec:
  podSelector:
    matchLabels:
      app: etcd
  policyTypes:
  - Egress
  egress:
  - to:
    - podSelector:
        matchExpressions:
        - { key: node-type, operator: In, values: [control-plane] }
    ports:
    - port: 2379
      protocol: TCP
    - port: 2380
      protocol: TCP
```

**Real-world Note:** If you use AWS VPC CNI instead of Calico, the routing happens at the ENI level. You must ensure your Security Groups attached to the worker nodes only allow `172.x.x.x` (pod range) and not `0.0.0.0/0`. We found that some EKS bootstrapping scripts open up ephemeral ports (`49152-65535`) globally; this is acceptable, but you must filter out non-standard protocols if compliance requires it.

## 4. The NodePort Dilemma and Alternative Access Patterns

### The Trade-off
CIS Benchmark 3.x often suggests restricting NodePorts or disabling them entirely. However, internal services (like monitoring agents, load balancers attached to nodes) rely on NodePorts for connectivity from outside the pod network (e.g., from an EC2 bastion).

**Our Hybrid Approach:**
We do not disable NodePorts globally. Instead, we:
1.  Disable them by default in the Deployment manifest.
2.  Use a dedicated `NodePort-range` that is disjoint from the standard `30000-32767`.
3.  Apply an egress policy that *only* allows traffic to NodePort IPs from specific namespaces (e.g., `monitoring`, `logging`).

```yaml
# Allow only monitoring namespace to reach NodePorts
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-monitoring-nodeport-access
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - ports:
    - port: 30443 # Our custom monitoring range
      protocol: TCP
```

**Critique:** This adds complexity to troubleshooting. If a developer spins up a quick test pod and exposes it on `NodePort`, they are effectively opening the node's firewall. We enforce a policy that alerts (via Prometheus alerting rules) whenever a new Service of type NodePort is created in production namespaces, triggering an incident channel.

## 5. Hardening CNI Plugins for Encryption in Transit

CIS 3.x and 5.x emphasize encrypting pod-to-pod traffic, especially across different AZs or on-prem hybrid links. Calico supports IPsec (via `vxlan` over `ipsec` or direct BGP). However, setting up full mesh IPsec is operationally heavy.

### Implementation
Instead of a full IPsec overlay, we leverage `calico-cni-ipsec-mode: true` combined with `calico-node` configuration to enforce encryption for specific traffic classes.

In our Calico values:
```yaml
cni:
  mode: VXLAN
ipsec:
  enabled: true # Note: This requires strong CA integration and certificate management
  mode: "tunnel"
```

**Reality Check:** In practice, we found that for internal-only Kubernetes clusters within a single VPC, adding overhead of IPsec often slows down north-south traffic due to CPU encryption costs on the node. We reverted to unencrypted VXLAN but enforced strict segmentation via NetworkPolicies. If you have cross-AZ latency requirements where encryption is mandated by regulation, we recommend using AWS EKS with **Amazon EKS VPC CNI** and enabling **AWS PrivateLink** or **CloudMap**, then layering a separate policy engine (like OPA) on top to validate traffic flows rather than relying solely on L3 encryption.

## 6. Failure Modes and Common Pitfalls

1.  **DNS Resolution Loops:** When applying `deny-all-egress` policies, if CoreDNS hasn't picked up its `clusterIP`, pods cannot resolve names.
    *   *Fix:* Ensure the `coredns-deployment` is deployed before applying restrictive NetworkPolicies. Alternatively, allow specific DNS IP ranges (CoreDNS pod IPs) in your egress policy.

2.  **Calico Upgrade Incompatibilities:** When upgrading Calico versions, existing custom `NetworkPolicy` objects might break if the CRD schema changes. Always backup your custom resources before a major version jump. We lost an hour once trying to upgrade from v3.19 to v3.20 without exporting our policies first.

3.  **Stale Routes:** If you use dynamic IPAM (like Kube-router or Calico with BGP), stale routes can appear if a node dies mid-churn. This causes packet loss for pods that were previously connected to the dead node's MAC address.
    *   *Mitigation:* Use `calico-node` with `node-status-reporting-timeout` set lower (e.g., 15s) and enable BGP flap dampening configurations if available.

4.  **The "Allow-All" Trap:** Developers often create a Service with `type: LoadBalancer` or `type: NodePort` for local debugging. If this is not cleaned up or rotated, it creates a wide-open hole.
    *   *Mitigation:* We enforce a GitOps workflow where any Service creation requires a label `app.kubernetes.io/environment: production`. Policies only allow egress for services with this label.

## Final Thoughts on Implementation

Hardening Kubernetes internal networking isn't just about applying CIS checklists; it's about understanding the surface area you're opening. Disabling NodePorts, enabling default-deny NetworkPolicies, and ensuring non-overlapping CIDRs are foundational. However, the most critical step is establishing a governance layer around *who* can create these resources.

I recommend pairing these technical controls with OPA (Open Policy Agent) Gatekeeper or Kyverno rules that automatically reject Service definitions that expose NodePorts without explicit approval workflows. It's annoying for developers initially, but it saves you from nights spent chasing data leaks caused by an intern who spun up a debug pod on `NodePort: 30001`.