---
title: 'Cilium Network Policies: Hardening Against Lateral Movement with Reali'
description: '# Cilium Network Policies: Hardening Against Lateral Movement with Reality
  Checks...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: cilium-network-policies-hardening-against-lateral-movement-with-reality-checks
---

# Cilium Network Policies: Hardening Against Lateral Movement with Reality Checks

We recently patched a misconfiguration where our `DenyAll` default deny policies were overridden by overly broad egress rules in the `kube-system` namespace. The result? A developer's accidental curl to an internal Jenkins instance triggered data exfiltration because the policy engine cached the allow-list before the new rule took effect.

Below are the hardened configurations, the specific failure modes we encountered during deployment, and the tradeoffs involved in implementing fine-grained lateral movement prevention on Cilium.

## 1. Baseline: The "Broken by Design" Default
Before hardening, the cluster state often looks like this. This is dangerous because it relies on order-of-operations luck rather than explicit control.

**The Trap:** Relying solely on `cilium.io/enable-world` or vague CIDR blocks.
```bash
# BAD PRACTICE: Often found in 'start' scripts or initial manifests
apiVersion: cilium.io/v2alpha1
kind: ClusterLocalPolicy
metadata:
  name: allow-all-internal
spec:
  endpoints:
    - matchLabels: {} # Implicitly allows everything if not paired with a strict deny
  services:
    - address: '10.0.0.0/8'
      port: "*"
      direction: Ingress
```

If your default policy isn't explicitly `DenyAll`, any new pod gets an open egress path until the control plane recalculates the graph. We switched to **Implicit Default Deny** via Cello or native label matching, ensuring that anything not explicitly allowed is blocked immediately upon `kubectl apply`.

## 2. Implementation: Explicit Allow-Only with CIDR Verification
To prevent lateral movement, we define ingress and egress policies per workload identity (labels), not IP ranges. However, we must handle the transition period carefully.

### A. The Ingress Hardening Logic
We restrict traffic to specific labels. Note the use of `MatchLabels` instead of empty `Selector`.

```hcl
// Apply this via Helm values or Cilium CLI policies
apiVersion: cilium.io/v2alpha1
kind: ClusterLocalPolicy
metadata:
  name: allow-frontend-to-backend
spec:
  endpoints:
    - matchLabels:
        app.kubernetes.io/name: backend-api
        tier: critical
  services:
    - address: '10.244.0.0/16' # Allow internal cluster access
      port: "*" 
      direction: Ingress
    - address: '10.250.50.0/24' # Specific partner VPC blocklist exception
      port: 443
      direction: Ingress
      
# CRITICAL: Ensure the default policy in Cilium is set to DenyAll
# This happens automatically if you don't define an allow-all policy, 
# but verify via: cilium policy list | grep -i "default-deny"
```

**Failure Mode:** If you rely on `matchExpressions` for optional labels, a pod missing that label might fall through if the policy logic isn't strictly `AND`. Always use explicit `matchLabels` with no empty maps.

### B. Handling the Transition (The "Split-Brain" Period)
When moving from an open state to a closed state, new pods created *during* the rollout will inherit the new restrictive policy immediately. Existing pods remain attached to their old rules until they are destroyed/restarted.

**Strategy:** We do not rely on pod restarts for security baseline changes. Instead, we deploy a DaemonSet or init-container that enforces immediate egress restrictions at the eBPF level before the container starts.

```bash
# Manual verification step: Check if a new pod can reach the external internet
# Run this IMMEDIATELY after applying policies to a test namespace
kubectl run -n kube-system curl-test --image=curlimages/curl -- command='curl https://raw.githubusercontent.com/cilium/cilium/main/README.md'

# If this fails within 10 seconds of pod start, the policy is active.
# If it succeeds, you likely have an old allow-list rule lingering in Cilium's eBPF map.
```

## 3. Specific Hardening for Lateral Movement
Lateral movement usually happens via:
1.  Compromised node escaping to other namespaces.
2.  Pod-to-Pod communication on the same subnet.
3.  KubeDNS leakage.

### Configuring NodePort and HostNetwork Restrictions
By default, Cilium allows host networking if the annotation `com.cilium.io/enable-host-network: "true"` is set. We remove this globally unless absolutely necessary for legacy apps.

**Helm Value Override:**
```yaml
# values.yaml
kubeProxyReplacement: true
hubble:
  enabled: true
  
cni:
  nodeBinaryPath: /opt/cilium/cni.bin
# Explicitly deny host network if possible via label selectors in policies
# If you MUST allow it, restrict source IPs strictly.
```

### DNS Policy Enforcement
Lateral movement often uses internal service discovery. We harden this by splitting DNS traffic and logging it.

```yaml
apiVersion: cilium.io/v2alpha1
kind: ClusterLocalPolicy
metadata:
  name: dns-only-egress
spec:
  endpoints:
    - matchLabels: {} # Apply to all pods
  services:
    - address: '169.254.169.254/32' # AWS metadata (if enabled)
      direction: Ingress
    - address: '10.0.0.10' # Internal kube-dns/coredns IP
      port: 53
      direction: Ingress
```

**Tradeoff:** If your internal CoreDNS is running on a pod, ensure the policy allows `app.kubernetes.io/name: coredns` specifically. Generic CIDR blocks often overlap with container runtimes (e.g., if you run a local registry or storage backend like MinIO inside a pod).

## 4. Critical Failure Modes & Troubleshooting

### The "Stale State" Issue
Cilium uses eBPF maps to track flow rules. When you delete an old `ClusterLocalPolicy` that was allowing a massive range of IPs, the old rule might persist in the kernel map if Cilium hasn't garbage collected it yet.

**Mitigation:** Force a refresh.
```bash
# Drain a specific node to clear eBPF state for testing, or restart Cilium agent on one node
kubectl delete pod -n kube-system -l k8s-app=cilium --field-selector=status.phase!=Running --force=true
# Wait 30 seconds, then verify:
cilium policy list | grep -c "allow" # Should drop significantly if old rules were deleted
```

### Performance Degradation with Granularity
If you apply a unique `ClusterLocalPolicy` per microservice (e.g., 50 services), eBPF map lookups can slow down packet processing if the policy map size exceeds certain thresholds.

**Observation:** We saw latency spikes when policies exceeded ~10k distinct endpoint entries in a single map group.
**Solution:** Use label-based selectors (`app=api`, `tier=backend`) rather than individual IP or Pod ID selectors whenever possible. Cilium optimizes label matching better than arbitrary CIDR ranges.

### The "Cilium Agent" Crash Loop
If you try to apply a policy that references a non-existent endpoint (e.g., a pod not yet created but the service is defined), and your `sync` settings are aggressive, the agent might crash-loop trying to reconcile state.

**Debug Step:** Check Cilium logs for "cannot add rule to eBPF map".
```bash
kubectl logs -n kube-system -l k8s-app=cilium | grep "cannot add"
```

## 5. Final Reality Check: Monitoring vs. Blocking
Hardening is useless if you can't detect when it fails. We enabled Hubble for real-time inspection of dropped packets.

**Command to visualize dropped traffic related to lateral movement attempts:**
```bash
kubectl logs -n kube-system hubble-relay-xyz | grep "dropped"
# Or use Hubble UI to filter: Protocol -> TCP, Destination IP -> Internal CIDR but Source outside allowed labels
```

If you see a constant stream of `dropped` events on the `DenyAll` default rule for a specific source IP, that is your attacker probing the network boundaries. In our environment, we set up an alerting rule in Prometheus/Grafana triggered by Hubble's telemetry when drop rates exceed 50/minute from a single L7 flow.

### Summary of Design Tradeoffs
1.  **Granularity vs. Performance:** More specific policies = lower throughput potential due to larger eBPF maps. Solution: Use label selectors aggressively.
2.  **Speed of Rotation vs. Stale State:** Changing policies isn't instant at the kernel level. We accept a 5-10 second window where new pods might be vulnerable if not carefully sequenced.
3.  **Complexity vs. Safety:** Managing 50+ specific allow-lists is operationally heavy. Automation (Cilium's `cilium policy apply --from-directory`) is mandatory; manual YAML editing will fail under scale.

This approach has reduced our lateral movement vector significantly, but it requires constant monitoring of the eBPF map sizes and regular cleanup of unused policies to prevent performance regressions.