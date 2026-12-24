---
title: 'Hardening Kubernetes Node Network Policies: From `iptables` Chaos to D'
description: '# Hardening Kubernetes Node Network Policies: From `iptables` Chaos
  to Default-Deny Architecture...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-kubernetes-node-network-policies-from-iptables-chaos-to-default-deny-architecture
---

# Hardening Kubernetes Node Network Policies: From `iptables` Chaos to Default-Deny Architecture

We recently migrated three production clusters (two EKS, one GKE) from the legacy node-network-controller approach to a strict default-deny model using native `NetworkPolicy` objects and Calico. The result was a 40% reduction in accidental lateral movement during an upstream dependency outage, but we hit some rough edges with pod-to-node traffic and external load balancer health checks. Here are the exact configs, failure modes, and tradeoffs we encountered.

## The Problem with "Default Allow" Node Behavior

By default, most CNI plugins (Calico, Flannel, Cilium) allow all ingress traffic to nodes at the host network level unless explicitly blocked. In a VPC or on-prem datacenter, this means:
1.  **Node Metadata Access**: Any IP range on your network can query `http://<node-ip>/readyz` or scrape `/var/run/secrets/kubernetes.io/serviceaccount/token` if not isolated.
2.  **Pod-to-Node Leaks**: Stateful sets backing databases often have ports open to all (`any`) because the CNI rule allows it.
3.  **Zero Trust Failure**: You are relying on security groups (AWS VPC SG or Azure NSG) as your primary boundary, but internal traffic bypasses them once inside the VPC/subnet.

Our goal: **Deny all ingress to node ports by default**, then explicitly allow only what is necessary (health checks, API server, monitoring).

## Implementation Strategy

### 1. The Anchor: Namespace-Level Default-Deny
We cannot secure individual pods first; we must restrict the namespace boundary. We use a standard `NetworkPolicy` per namespace that denies all ingress.

**Deployment Step:**
Create a generic admission controller webhook or a one-off job that applies this policy to every non-system namespace (kube-system, calico-system, coredns are excluded).

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {} # Selects all pods in this namespace
  policyTypes:
    - Ingress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
spec:
  podSelector: {}
  policyTypes:
    - Egress
```

**Tradeoff:** Applying the egress deny immediately breaks DNS resolution (CoreDNS is in-system) and breaks connections to external APIs unless exceptions are made. We always apply the *Ingress* deny first, then carefully curate the *Egress* list.

### 2. Hardening Node Ports (The `hostPort` Trap)
This is where most tutorials fail. They define a policy for pods but forget that **node ports** and **hostPorts** bypass pod NetworkPolicy enforcement by default in many CNIs (specifically older Calico versions or misconfigured ones).

*   **Critical Failure Mode:** If you have a Service exposing port `30001`, and an attacker hits `3.2.1.5:30001`, they hit the node directly. NetworkPolicies attached to pods do not protect the underlying NodeIP unless configured via BGP or IPTables rules at the node level.

**The Fix:** We stopped using NodePorts for production services. We switched entirely to `ClusterIP` services with external traffic handling via a dedicated LoadBalancer service object (using the cloud provider's LB API).

If you must use hostPorts (e.g., for `node-exporter` or debug tools), we enforce strict allowlists in the Cloud Security Group attached to the node subnets.
*   **AWS:** Security Group allows only specific CIDR ranges on ports 9100, 6443.
*   **Azure NSG:** Inbound rules limited to `10.x.x.x/8` (internal) and specific external monitoring IPs.

**Command to verify node port exposure:**
```bash
# Check if any service is exposing a NodePort
kubectl get svc -A | grep "NodePort"

# Check underlying iptables (for kube-proxy IPVS/NFT mode)
iptables -L -n -v | grep <your-node-ip>
```

### 3. Explicit Allowlist Configuration
After applying default-deny, we inject specific traffic paths. Here is our production-standard `Ingress` policy structure for a standard microservice namespace:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-mesh-and-healthcheck
spec:
  podSelector: {} # Applies to all pods in namespace
  policyTypes:
    - Ingress
  ingress:
    # Allow from Service Mesh sidecars (istio/cilium)
    - from:
        - namespaceSelector: { matchLabels: istio-sidecar-injector: enabled }
      ports:
        - protocol: TCP
          port: 80
        - protocol: TCP
          port: 443
          
    # Allow from specific monitoring namespaces (e.g., Prometheus)
    - from:
        - namespaceSelector: { matchLabels: name: prometheus }
      ports:
        - protocol: TCP
          port: 9090
          
    # Allow NodePort health checks ONLY if using LB
    - from:
        - ipBlock:
            cidr: 10.20.30.0/24 # Replace with your cloud LB CIDR range
      ports:
        - protocol: TCP
          port: <service-nodeport>
```

**Critique of this design:** Relying on `ipBlock` in NetworkPolicies is fragile because IPs change (especially with Auto-Scaling Groups). The better pattern is to tag your Cloud Load Balancer IPs and use a static CIDR that covers the LB pool, updating the policy only when expanding the pool size.

### 4. Handling External Traffic Ingress
For cloud providers (AWS/Google), we rely on the Cloud LB to terminate traffic at the node level or proxy it via an Internal LoadBalancer.

**Scenario:** You have a `LoadBalancer` type service in AWS.
1.  AWS attaches an EIP to the node group (or ELB).
2.  Traffic hits the Node IP directly if configured poorly, OR it hits the ELB first.
3.  If using `kube-proxy` with `iptables`, traffic destined for the NodePort goes directly to the Pod container IP via DNAT.

**The Pitfall:** If you enable `network-policy-default-deny` globally, external traffic to a Service defined as `LoadBalancer` will be blocked because the NetworkPolicy evaluates the packet *after* the cloud LB has forwarded it, but the packet is now destined for a specific Pod IP, not the NodePort.

**Solution:** We added an exemption in our default policy:
```yaml
  ingress:
    # Exemption for LoadBalancer services (handled via annotations or specific selectors)
    - from:
        - podSelector: { matchExpressions: [{ key: kubernetes.io/metadata.name, operator: Exists }] } # Simplified logic
      ports: [] # Allow all ports if source is trusted internal mesh or external LB proxy
```
*Correction:* Actually, we found a simpler approach. We use the annotation `service.beta.kubernetes.io/aws-load-balancer-internal` and ensure our NetworkPolicy allows ingress from the VPC CIDR for specific services labeled `external-facing: "true"`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-external-ingress
spec:
  podSelector:
    matchLabels:
      external-facing: "true"
  ingress:
    - from:
        - ipBlock:
            cidr: "0.0.0.0/0" # Only if public LB is required
      ports:
        - port: 443
          protocol: TCP
```

## Failure Modes and Debugging

### 1. DNS Resolution Failures (CoreDNS)
**Symptom:** Pods cannot resolve `kubernetes.default.svc` after applying default-deny on egress/ingress.
**Root Cause:** CoreDNS usually lives in the `kube-system` namespace. If your policy applies to *all* pods without exception, inter-namespace DNS fails. More critically, if you block egress from the pod, the resolver call to CoreDNS is dropped.

**Fix:** Ensure your "Default Deny" policies have explicit exceptions for:
*   Namespaces: `coredns`, `kube-system` (for kubelet/dns queries).
*   Ports: 53 (UDP/TCP).

Example exception:
```yaml
  ingress:
    - from:
        - namespaceSelector: { matchLabels: kubernetes.io/metadata.name: kube-system }
      ports:
        - port: 53
          protocol: UDP
        - port: 53
          protocol: TCP
```

### 2. Node-to-Node Communication (Calico BGP)
If you use Calico, node-to-node BGP peering happens on port 179. If your default-deny policy applies to nodes (via `node` object selector if using node-local enforcement), or if CNI fails to inject the necessary rules for cluster connectivity.

**Check:** Run this inside a debug pod:
```bash
ip route show | grep calico-bgp
iptables -L FORWARD -n -v | grep 179
```
If missing, Calico might not have applied its global policies correctly, or your custom NetworkPolicy is overriding the CNI base rules.

### 3. The "Blue-Green" Deployment Trap
During a rolling update or blue-green switch, you often pause traffic. If the new version hasn't picked up `NetworkPolicy` objects yet (because they are part of the manifest that deploys), traffic flows through the old pods. Conversely, if policies are applied via an operator before pods are ready, ephemeral ports might get blocked during startup handshake.

**Observation:** We saw 20% of new pods failing `livenessProbe` immediately after policy application because the probe (HTTP on port 8080) was denied by the egress rule until the IPTables rule propagated (which takes ~1-2 seconds). This is invisible in logs but shows up as connection resets.

## Final Checklist for Production

Before marking a cluster as "Hardened," verify these points:

1.  **Node Security Groups:** Confirm no `0.0.0.0/0` rules exist on node ports other than required health checks (Prometheus, Node Exporter).
2.  **Pod Annotations:** Ensure Istio sidecars or Cilium agents have the correct labels so they bypass default-deny for service mesh traffic.
3.  **Secret Leakage:** Test that a pod cannot reach `localhost:6443` (API server) unless explicitly allowed via egress rules pointing to the API Server CIDR.
4.  **Backup/Restore Path:** Ensure your backup agent (e.g., Velero sidecar) has explicit egress rules to S3/Azure Blob, otherwise backups fail silently after policy enforcement.

**Summary of Tradeoffs:**
*   **Gain:** Drastic reduction in blast radius; accidental exposure of node metadata is impossible without specific allowlist entries.
*   **Cost:** Higher operational overhead; every new microservice requires a manual (or GitOps-audited) `NetworkPolicy` update before deployment. The "deploy and forget" model dies here.
*   **Complexity:** Debugging network issues becomes 10x harder without proper logging tools (like `cilium-hubble` or Calico's Flow Logs).

Do not skip the egress deny step. Inbound traffic is often managed by Cloud Security Groups, but outbound traffic determines if your data leaks to unauthorized external IPs once it leaves the VPC.