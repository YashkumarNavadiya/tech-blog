---
title: 'Check the INTERNAL-IP and EXTERNAL-IP columns for :: addresses'
description: '### Hardening IPv6 DaemonSet Networks: From Deployment to Zero Trust
  via NetworkPolicies...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: check-the-internal-ip-and-external-ip-columns-for-addresses
---

### Hardening IPv6 DaemonSet Networks: From Deployment to Zero Trust via NetworkPolicies

We recently migrated our edge monitoring layer from a dual-stack overlay to pure IPv6 on K3s (v1.28+), replacing the legacy Flannel with Cilium for eBPF-based networking. The goal was to eliminate NAT46 translation overhead and ensure end-to-end encryption compatibility with new IoT sensors that only support IPv6.

The biggest headache wasn't the daemonset installation; it was the security posture of the underlying network. By default, an uncontrolled Kubernetes cluster on IPv6 leaks every pod IP across all nodes unless explicitly restricted. Here is exactly how we hardened the `cni` and `kube-proxy` components, enforced strict egress/ingress policies, and managed the reality that "default deny" doesn't automatically apply to CNI interfaces until configured correctly.

#### 1. The Hardening Checklist: Before You Apply Policies

You cannot secure a network you don't understand. Before applying NetworkPolicies, we had to address three specific IPv6 failure modes observed in our test environment:

1.  **Link-Local Leakage:** Nodes were advertising `fe80::` addresses on all interfaces, allowing lateral movement between node management interfaces and pod workloads.
2.  **Default Acceptance:** Kubernetes NetworkPolicies are not enabled by default. An empty cluster allows traffic from any IPv6 source to any destination (including the kube-apiserver).
3.  **DNS Resolution Failures on Link-Local:** Many legacy DNS resolvers choke on `fe80::` addresses without proper scope handling, leading to pod crashes during startup.

**Actionable Step:** Ensure your Kubernetes version is >= 1.25 (for stable IPv6 support) and that you have disabled IPv4 entirely if the hardware doesn't require it. In our case, we stripped the `ipv4: true` flag from the `CiliumClusterPolicies` spec to prevent accidental mix-and-match routing.

#### 2. Deploying the Hardened DaemonSet (Cilium)

We chose Cilium over Calico because of its native eBPF map management, which handles large-scale IPv6 address ranges better than traditional iptables rulesets on x86. However, standard deployments often miss the `enableIPv6: true` flag in the core resources, leaving us with an accidental fallback to IPv4-only logic.

**Critical Config Flag:**
When applying the manifest for the `cilium` Helm chart (or operator), you must explicitly enforce the daemonset configuration:

```yaml
helm install cilium oci://registry.cilium.io/charts/cilium \
  --namespace kube-system \
  --set global.enabled=true \
  --set clusterPolicies.enabled=true \
  --set k8sResources.limits.cpu=100m \
  --set k8sResources.limits.memory=256Mi \
  --set ipv4=false \
  --set ipv6=true \
  --set enableIPv6=true \
  --set autoDirectNodeRoutes=false \
  --set enableCNIHostNetwork=true
```

**Why `autoDirectNodeRoutes=false`?**
Enabling this creates direct routes between nodes via their IPv6 link-local addresses without going through the global prefix. While faster for local traffic, it opens a massive attack surface if the link-local segment is compromised. We disabled it to force all node-to-node communication through our centralized gateway (or load balancer), centralizing inspection.

**Verification Command:**
```bash
kubectl get nodes -o wide
# Check the INTERNAL-IP and EXTERNAL-IP columns for :: addresses
# Verify no fe80:: routes exist in the routing table except on lo
ip -6 route show | grep default
# Should point to your IPv6 gateway, not a link-local neighbor
```

#### 3. Implementing Zero Trust: NetworkPolicies for Pods and DaemonSets

The most common mistake is assuming that the CNI plugin creates the policy; it only creates the connectivity. We applied `NetworkPolicy` resources globally to every namespace.

**Default Deny Policy (Applied Cluster-Wide)**
This snippet goes into a dedicated `cni-default-policies` namespace or via an Operator. Note the use of `eth0` (or `enpXs0`) instead of generic interface names, as IPv6 MAC address stability matters less than interface consistency for ACLs.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ipv6
  namespace: kube-system # Start here, then clone per namespace
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ipv6-daemonset
  namespace: kube-system
spec:
  podSelector: 
    matchLabels:
      k8s-app: cilium # Or specific label like 'app.kubernetes.io/name=cilium'
  policyTypes:
  - Egress
  egress:
  - to:
    - podSelector: {} # Allow DNS first
    ports:
    - protocol: TCP
      port: 53
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-internal-metrics
  namespace: monitoring
spec:
  podSelector:
    matchLabels:
      app: prometheus-node-exporter
  egress:
  - to:
    - ipBlock:
        cidr: fdb3:ca1a::/48 # Your specific IPv6 datacenter range
        except:
        - 2001:db8::/32       # Block known bad actors/malware ranges if needed
      ports:
      - protocol: TCP
        port: 9100
```

**The DNS Exception:**
You cannot block all egress without allowing UDP/TCP 53. However, relying on the cluster DNS (CoreDNS) IP is risky because CoreDNS often binds to `::` or `fe80::`. We pinned CoreDNS to listen on a specific IPv6 address and updated the `/etc/resolv.conf` symlink in containers to point there:

```bash
# Update Helm values for CoreDNS to force IPv6 only listener if desired
# Or update the DaemonSet manifest directly
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: coredns
  namespace: kube-system
spec:
  template:
    spec:
      dnsPolicy: Default
      containers:
      - name: coredns
        image: coredns/coredns:1.10.1
        args:
        - "-config"
        - /etc/coredns/Corefile
```

*Self-Correction during implementation:* We initially blocked all egress to external IPs, but realized that some IPv6 prefixes (like `2001:db8::`) are reserved for documentation and not routable on the public internet. Our firewall dropped packets trying to reach these reserved ranges, causing high latency errors in logs. We updated our policies to explicitly allow traffic to `fc00::/7` (Unique Local) ranges while dropping `2001:db8::/32`.

#### 4. Handling Failure Modes and Troubleshooting

Even with perfect config, IPv6 on Kubernetes has nasty failure modes.

**Failure Mode A: The "Silent Drop"**
If a pod tries to reach an external IPv6 address that isn't in your allowlist, `kube-proxy` (or Cilium's eBPF) silently drops the packet. You don't get a connection timeout; you get immediate closure.
*   **Debug:** Use `tcpdump` on the node host, not inside the pod container. Container networking namespaces filter traffic before it hits the kernel stack sometimes.
    ```bash
    sudo ip -6 monitor show
    # Look for DROP reason: POLICY or INVALID_ARGUMENT
    ```

**Failure Mode B: Link-Local Address Confusion**
Pods often acquire a link-local address (`fe80::...`) on their eth0 interface via SLAAC. If your NetworkPolicy only specifies the Global Unicast IP (`fdxx:...`), traffic to/from the link-local address fails because the policy engine ignores non-specified IPs.
*   **Fix:** Either disable SLAAC in your DHCPv6 server (preferred for production) so pods *only* get global addresses, OR configure your NetworkPolicy `ipBlock` CIDRs to encompass the entire /64 subnet where the pods reside.
    ```yaml
    # Bad practice if subnets change
    ipBlock:
      cidr: 2001:db8:abcd:1234::/64 
    
    # Better approach: Allow whole prefix, deny everything else
    ```

**Failure Mode C: Service Discovery via mDNS vs IPv6**
Apple devices and some legacy IoT use `_http._tcp.local.` (mDNS) over IPv6 link-local. This relies on multicast (`ff02::c`). Firewalls or strict NPS often block multicast, breaking health checks for these specific services.
*   **Workaround:** Disable mDNS discovery in your application deployment args and rely strictly on Kubernetes Service DNS (`xxx-svc.namespace.svc.`).

#### 5. Final Review of the Architecture

The final state of our cluster involved:
1.  **Cilium DaemonSet** running with `ipv6: true`, `enableIPv6: true`, and `autoDirectNodeRoutes: false`.
2.  **Cluster-wide NetworkPolicies** enforcing default deny, with explicit allowlists for the IPv6 datacenter CIDR (`fdxx::/8` equivalent) and reserved ranges we needed to tolerate.
3.  **CoreDNS** configured to serve queries exclusively on IPv6.
4.  **No SLAAC**: Pods received global addresses via DHCPv6-PD (Prefix Delegation) from our router, ensuring a one-to-one mapping between Pod IP and NetworkPolicy rules.

This approach significantly reduced our blast radius. A compromised node can no longer pivot to other nodes or the internet without explicit egress rules. The tradeoff was increased complexity in initial setup and reliance on DHCPv6 clients inside containers, but for an infrastructure team managing IPv6 edge devices, the control gained is worth the engineering overhead.