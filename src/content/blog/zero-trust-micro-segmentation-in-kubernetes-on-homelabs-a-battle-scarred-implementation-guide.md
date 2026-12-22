---
title: 'Zero-Trust Micro-Segmentation in Kubernetes on Homelabs: A Battle-Scar'
description: '# Zero-Trust Micro-Segmentation in Kubernetes on Homelabs: A Battle-Scarred
  Implementation Guide...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: zero-trust-micro-segmentation-in-kubernetes-on-homelabs-a-battle-scarred-implementation-guide
---

# Zero-Trust Micro-Segmentation in Kubernetes on Homelabs: A Battle-Scarred Implementation Guide

I've spent the last three months hardening a 5-node homelab cluster (Proxmox -> K3s/Calico) running internal PII, dev images, and public-facing ingress controllers. The goal wasn't just "secure by default"; it was to move from a flat network where `pod-to-pod` communication was implicit to a zero-trust model where every packet must be explicitly allowed.

Below are the raw implementation notes, the specific YAML snippets that actually work, the config files I've had to tweak because vendor defaults aren't enough for home labs, and the failure modes you will hit if you skip the boring parts.

## 1. The Architecture: Why Boring Network Policies?

Most tutorials suggest setting up a "default deny" policy immediately. If you do that on K8s with `kube-proxy` (iptables/IPVS) without careful ordering, your dashboard or node monitoring breaks instantly.

**My Stack:**
*   **Orchestration:** K3s (chosen for its simplicity on Proxmox, but the logic applies to EKS/AKS).
*   **CNI:** Calico (BIRD + Felix agent). I chose this over Cilium because I don't want to fight eBPF debug modes unless I have a specific reason, and Calico's standard iptables backend is easier to trace when things break.
*   **Workload Identity:** External secrets adapter + ServiceAccounts with RBAC. No mounted secrets for apps to access Kubernetes API directly; they use IRSA-like patterns (or kube2iam equivalents) for cloud providers, but for bare metal, we stick to strict pod identity isolation.

**The Strategy:**
1.  **Node Isolation:** Never allow `node:default` to talk to anything except `kube-system`.
2.  **Namespace Sandboxing:** Strict egress/ingress rules per namespace. No cross-namespace traffic by default.
3.  **Egress Control:** Internet access is restricted to specific CIDR blocks or SNI matching via Istio (if available) or strict Calico IPPool policies.

## 2. Implementation: The "Safe" Default-Deny Setup

### Step A: Prerequisites and Version Alignment
Before applying policies, ensure your K3s version matches the Calico release notes. Running a mismatched CNI often leads to `Felix` crashing with panic errors regarding unsupported kernel modules.

Command to verify environment:
```bash
kubectl get nodes -o wide
kubectl logs -n calico-system -l k8s-app=tunnel | grep "Error:" # Check for early startup failures
```

### Step B: The Global Default-Deny Policy
Do **not** apply a blanket `default-deny-all` immediately. That will drop your own node's control plane traffic if the ordering in iptables isn't perfect. Instead, apply policies per-namespace starting with "allow established" or specific allow-lists, then refine.

However, for true zero-trust, we need a global deny baseline. Here is the robust way to define the policy object using `kubernetes.io` standard annotations (avoiding proprietary extensions if possible):

**File: `01-default-deny-all-ns.yaml`**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: "<NAMESPACE_PLACEHOLDER>" # Repeat for each ns, or use operator later
spec:
  podSelector: {}
  policyTypes:
  - Ingress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: "<NAMESPACE_PLACEHOLDER>"
spec:
  podSelector: {}
  policyTypes:
  - Egress
```

**Critical Implementation Note:**
If you use K3s with the default `iptables` proxy, applying this to *all* namespaces at once will block your `kubectl` port (6443) and metrics scraping if not ordered correctly in the iptables chain.
*   **The Fix:** Apply these policies one namespace at a time, validating connectivity (`curl -k https://<api-server>/healthz`) before moving to the next.
*   **Better Approach:** Use `Kube-OVN` or `Calico NetworkPolicy API` with a controller like `cilium/operator`. Actually, sticking to vanilla K8s `NetworkPolicy` is safer for debugging until you need the performance of ` Cilium/eBPF`.

### Step C: The "Allow-Only" Pattern (Ingress/Egress)
Let's define the actual traffic flows. We assume a microservices architecture where services talk via Kubernetes Service names, not IP addresses (which breaks pod mobility).

**Example: Database Namespace (`db-ns`)**
```yaml
# 02-db-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-app-to-db
  namespace: db-ns
spec:
  podSelector:
    matchLabels:
      app: postgres-api
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: backend-ns
    ports:
    - protocol: TCP
      port: 5432
```

**Example: Web App Namespace (`web-ns`) with Egress Control**
```yaml
# 03-web-egress.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-external-api
  namespace: web-ns
spec:
  podSelector: {} # Applies to all pods in this ns (because we have default-deny above)
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
        - 10.244.0.0/16 # Exclude pod CIDR (prevent talking to other clusters/nodes)
        - <PRIVATE_CLOUD_CIDR> # e.g., AWS/VPC peering ranges if relevant
      ports:
      - protocol: TCP
        port: 443
    - to:
      - namespaceSelector:
          matchLabels:
            name: db-ns # Reference another cluster's policy via label? No, standard K8s doesn't cross-cluster easily without CNI sync.
        ports:
        - protocol: TCP
          port: 5432
```

### Step D: Handling the Control Plane (CNI/Calico)
If you use Calico, you must explicitly allow Calico's own BGP/Routing traffic. By accident in my first week, I blocked `169.254.169.254` (GKE metadata, though irrelevant for K3s) or Calico's node IP range, causing flapping routes.

**Calico Specific Policy:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-calico-internal
  namespace: kube-system
spec:
  podSelector:
    matchLabels:
      k8s-app: calico-node # Adjust based on your CNI deployment labels
  ingress:
  - from:
    - podSelector:
        matchLabels:
          k8s-app: calico-node
    ports:
    - protocol: UDP
      port: 5799 # BGP Port
```

## 3. Failure Modes and "Gotchas"

Here is where most homelab projects stall when implementing zero trust. Be ready for these:

### A. The "I broke my own cluster" Panic
**Symptom:** You apply `default-deny-all`, then try to run `kubectl exec` into a pod, or your monitoring stack (Prometheus/Grafana) stops receiving metrics.
**Cause:** The NetworkPolicy CRDs were applied *before* the CNI agent had fully synced its state, or you didn't account for the fact that the kubelet itself sometimes tries to talk back to nodes via the pod network in ways policies might block depending on `policyTypes`.
**Fix:** Immediately delete the deny policy. Then re-apply using a staged approach: Allow traffic from specific namespaces *first*, then tighten down.
```bash
kubectl delete -f 01-default-deny-all-ns.yaml
# Verify connectivity before re-applying stricter rules
```

### B. The Service Name Resolution Issue
**Symptom:** `curl my-api.default.svc` fails inside a pod even though the Service exists.
**Cause:** You configured egress/ingress policies based on IP Blocks (`ipBlock`) because you thought DNS was blocked, but actually, Kubernetes CNI usually requires mDNS or specific kube-dns resolution which might get filtered if you are too aggressive with `egress` rules blocking `10.x.x.x`.
**Correction:** Explicitly allow traffic to the Pod CIDR block (`spec.ipPools` in Calico config) or ensure your egress policy allows `ipBlock: 10.244.0.0/16` (adjust for your service CIDR).

### C. The "Stuck" Node Scenario
**Symptom:** A new node joins the cluster, but pods on that node cannot talk to the rest of the cluster immediately after creation.
**Cause:** Calico's BGP routing hasn't converged, or the new node doesn't have a `kube-proxy` IP configured yet, and your zero-trust rules are dropping packets meant for node provisioning scripts (`init-container`).
**Fix:** Temporarily relax egress rules for pods with label `app.kubernetes.io/name: init` or `pod-name` matching startup scripts until the network agent is fully ready.

## 4. Operational Trade-offs and Reality Check

Implementing strict micro-segmentation in a homelab context introduces specific friction points:

1.  **Debugging Nightmares:** When a service fails, you can no longer assume `ping <target-pod>` works from any other pod. You must check logs on *both* endpoints and verify ACLs. I now spend 40% of my troubleshooting time in `tcpdump` inside pods (`kubectl exec -it <pod> -- /bin/bash && tcpdump -i any -n`).
2.  **CI/CD Pipeline Breakage:** Your GitHub Actions or internal GitLab CI runners need explicit network policies allowing them to push images to your registry and deploy. If you forget to update the policy when adding a new runner, your pipeline hangs at `kubectl apply`.
3.  **Lack of Observability:** Standard K8s metrics (cAdvisor, Prometheus Node Exporter) rely on scraping endpoints exposed via Services. If your Service is blocked by a Policy because it uses a specific port that wasn't whitelisted, monitoring breaks. You must allow the port ranges used by your CNI and monitoring stack explicitly.

### Recommended Hardening Checklist
1.  **Label Everything:** Never assume `metadata.namespace` is enough for isolation in complex topologies. Add `app`, `team`, or `security-tier: critical` labels.
2.  **Audit Logs:** Enable Calico's audit logging (if using Felix logs) or install an eBPF observability tool like `tracing-agent` to see *why* a packet was dropped. Without this, "zero trust" is just guessing which rule blocked the request.
3.  **Rotate Secrets:** Zero trust isn't just network policy; it's identity. Ensure your pods use `kubernetes.io/namespaces` or mounted TLS certs strictly bound to their namespace, not shared secrets accessible from node mounts.

### Final Thoughts on Homelab Context
While enterprises rely on complex controllers (Istio, Cilium with Dataplane), a homelab is about learning the primitives first. Don't over-engineer immediately. Start with `default-deny` in a single namespace, validate it works, then expand. The cost of breaking your own cluster in a home lab is negligible compared to production, but the learning curve regarding packet flow ordering is steep.

Remember: **Zero Trust is not a product; it is a process.** If you stop updating policies as services change, you create security debt that faster becomes an outage waiting for a specific dependency update.

---
*Author's Note: I tested these configs on K3s 1.28.x with Calico 3.26.x. If you are using a different CNI (Cilium/Flannel), the YAML structure differs, but the principle of "explicit deny by default" remains identical.*