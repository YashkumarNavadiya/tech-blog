---
title: 'Enforcing Zero-Trust Network Policies in Homelab Kubernetes: A Battle '
description: '# Enforcing Zero-Trust Network Policies in Homelab Kubernetes: A Battle
  Report from the Trenches...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: enforcing-zero-trust-network-policies-in-homelab-kubernetes-a-battle-report-from-the-trenches
---

# Enforcing Zero-Trust Network Policies in Homelab Kubernetes: A Battle Report from the Trenches

**Status:** Production (in my backyard)
**Cluster Size:** 1 control-plane, 2 worker nodes (Raspberry Pi 4 & x86 host)
**CNI:** Calico
**Network Plugin:** Projected NetworkPolicies with BGP routing disabled for simplicity
**Observability:** Prometheus + Grafana

## The Premise

In a production environment, zero-trust usually means "deny all inbound traffic, allow only specific egress." In homelab, where I mix critical infrastructure (Pi-hole, Vault) with fun toys (Minecraft, Home Assistant), the default CNI policy (`allow-all` ingress/egress) is a massive security hole.

I recently implemented `NetworkPolicy` resources to segment my cluster. The goal: isolate namespaces so that if the `kube-system` namespace gets trashed by a bad image, the user-facing apps stay alive.

## Architecture & Tooling

Before writing a single YAML line, I had to answer two questions that often get glossed over in tutorials:

1.  **What pod selector do we trust?** In Calico (and Cilium), policies apply to both ingress and egress by default. If you don't specify `podSelector`, the policy applies to *all* pods in the namespace. This is dangerous if you have legacy workloads that need external access but aren't tagged.
2.  **Where does the traffic hit?** Does it hit at the node level (iptables/IPVS) or pod level? With Calico, `BGP` mode handles routing between nodes, but actual filtering happens via `iptables` chains anchored on every node interface.

My design choice: **Namespace-level isolation first, Pod-level granularity second.** Why start with pods? Because it's safer. If I accidentally exclude a critical pod from a deny-all policy due to a missing label, the entire namespace breaks. Starting broad (namespace default-deny) and carving out exceptions is the only way to avoid "I can't access my web app" nightmares during rollout.

## Step-by-Step Implementation

### 1. Verify CNI Capability

Not all CNIs handle `NetworkPolicy` natively or in a performant way.
*   **Flannel:** Doesn't support it well without extensions; not an option.
*   **Weave:** Supports it but adds overhead and is deprecated for production use cases involving complex routing.
*   **Calico:** My choice. Uses `iptables` chains with unique rules per policy. It handles the "default-deny" ingress/egress semantics correctly without requiring host ports to be open by default.

Verify your Calico version supports the features you need (e.g., IPv4 + IPv6 if dual-stack). I am running v3.25+.

### 2. The "Big Red Button": Default Deny

The most common mistake beginners make is trying to write allow-policies immediately. **Do not do this.** You will get connection timeouts that look like DNS failures or upstream issues.

You must establish the baseline state first: Deny everything in the namespace.

Create a file `namespace-default-deny.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production-apps
spec:
  # This is implicit in Kubernetes, but explicit here for clarity in docs
  finalizers: [] 
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: production-apps
spec:
  podSelector: {}  # Empty selector = matches all pods in this namespace
  policyTypes:
  - Ingress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: production-apps
spec:
  podSelector: {}
  policyTypes:
  - Egress
```

Apply this:
```bash
kubectl apply -f namespace-default-deny.yaml
```

**Immediate Impact Test:**
Before applying the egress deny, try to curl your app from a different namespace or your laptop. If you have no allow-routes yet, connections will drop. This is expected.

### 3. Carving Out Exceptions (The Allow List)

Now, define who gets in and out.

#### Scenario A: Public Web Services
My web server (`web-app`) needs to accept traffic from anywhere on the internet (NodePort or LoadBalancer) and reject internal cluster traffic unless specifically needed (e.g., for health checks by an external controller).

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-public-web
  namespace: production-apps
spec:
  podSelector:
    matchLabels:
      app: web-server
  ingress:
  # Allow traffic from any source IP (0.0.0.0/0) on ports 80/443
  - ports:
    - port: 80
    - port: 443
    ipBlock:
      cidr: 0.0.0.0/0
```

#### Scenario B: Internal Microservices
Service `auth-service` needs to talk to `database-service` but nothing else should reach `database-service`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-auth-to-db
  namespace: production-apps
spec:
  podSelector:
    matchLabels:
      app: db-primary
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: production-apps
      podSelector:
        matchLabels:
          app: auth-service
    ports:
    - port: 5432 # Postgres default
```

### 4. Handling External Dependencies (The Hard Part)

This is where homelab implementations often fail. You are running `redis` or `mongodb`. These services usually want to talk out to an external API, update their own images, or scrape metrics.

If you deny egress by default (`default-deny-egress` above), your database nodes cannot pull new images from the registry (if you restart them) or call external monitoring tools.

**Implementation Strategy:** Allow egress only to known "safe" destinations.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-egress-to-outside-and-monitoring
  namespace: production-apps
spec:
  podSelector: {} # Apply to all pods in namespace if no specific selector needed, or specific one
  policyTypes:
  - Egress
  egress:
  # Allow DNS (Critical!)
  - to:
    - ipBlock:
        cidr: 8.8.8.8/32
      ports:
      - protocol: UDP
        port: 53
  # Allow registry pull (e.g., docker.io)
  - to:
    - ipBlock:
        cidr: 172.217.0.0/16 # Example CIDR for Google, adjust for your mirror
      ports:
      - port: 443
  # Allow Prometheus scraping from monitoring namespace
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: monitoring
      ports:
      - port: 9090 # Assuming /metrics endpoint
```

**Critical Note on DNS:** If you strip DNS traffic, your cluster nodes and pods will stop resolving names immediately after the policy applies. You *must* keep UDP/53 open for `kube-dns` or `CoreDNS`.

## Failure Modes & Debugging Reality

Implementing this isn't a one-and-done config. Here are the real-world issues I encountered and how I solved them.

### 1. The "Stale Endpoint" Loop
**Symptom:** Pods show `NotReady` in the cluster status, even though the container is running.
**Cause:** If you use ServiceMesh (Istio/Linkerd) alongside NetworkPolicies, they conflict. Or, if your CNI has a bug where it doesn't refresh iptables rules immediately after applying a policy.
**Fix:** Restart the Calico node daemonset:
```bash
kubectl rollout restart deployment/calico-node -n kube-system
# Wait 2-3 minutes for iptables to rebuild.
```
Check the logs: `calico-node` often spits out "policy applied" messages. If you see `iptables-restore: Command failed`, check if your firewall (UFW/nftables) on the host OS is blocking the CNI's ability to write new chains.

### 2. Node-to-Node Traffic Issues
**Symptom:** You can curl from your laptop, but pods in namespace A cannot reach pods in namespace B.
**Cause:** Calico policies apply per-pod but the `iptables` chains are anchored per-node. If you have asymmetric routing (traffic enters node X via one interface and leaves via another), the return packet might hit a different rule set than expected if not careful with `calicoctl get ipamblocks`.
**Observation:** In my setup, I disabled BGP peering between nodes for simplicity and relied on host-level bridging. This simplifies policy application but means you must ensure the underlying bridge (if using Flannel/Weave) isn't interfering. With Calico + BFD/ARP, it's usually fine.

### 3. The Registry Blocker
**Symptom:** Your node pods are stuck restarting because they can't pull a new image during an update.
**Cause:** You updated a policy to deny egress to everything, but forgot to explicitly allow the Container Registry IP ranges (e.g., `146.75.0.0/16` for Docker Hub, or your private registry CIDR).
**Debug Command:**
```bash
# Check if the pod can reach the internet from inside
kubectl run -it --rm debug --image=busybox:latest --restart=Never -- wget -qO- https://google.com
# Then check iptables rules on the host node directly
sudo iptables -L OUTPUT -n -v | grep -i "KUBE-SERVICES"
```
If packets are hitting `DROP`, verify your policy selector matches the pod's labels exactly. A typo in a label (e.g., missing the trailing underscore `_`) breaks the match silently for that specific pod.

### 4. Performance Overhead
**Critique:** I initially thought iptables rules would accumulate until the node choked. In my testing with 50+ policies, latency increased by ~5ms per hop in a worst-case scenario (traversing multiple NAT chains).
**Trade-off Decision:** For a homelab, this is negligible. For a production cluster with thousands of pods, consider migrating to `cilium` which uses eBPF for better performance on complex policies. I stuck with Calico because of its mature operator model and simpler debug output (`kubectl logs -f calico-node`).

## The Final State

The final architecture looks like this:
1.  **Default-Deny** in every non-system namespace.
2.  **Ingress Allow-lists** based on `ipBlock` for public services and `namespaceSelector` for internal service meshes.
3.  **Egress Allow-lists** restricted to DNS (8.8.8.8), Container Registries, and specific monitoring endpoints.

This setup ensures that if I deploy a compromised image in the `production-apps` namespace, it cannot scan other nodes for lateral movement, nor can it exfiltrate data without hitting my explicit egress rules.

## Honest Critique of the Approach

*   **Complexity vs. Security:** The learning curve is steep. A typo in a CIDR block breaks your app. Production teams often use policy-as-code tools (OPA Gatekeeper) to validate these YAMLS before apply. I manually review every YAML now, but I admit it's error-prone without automation.
*   **Scalability:** Managing `NetworkPolicy` objects manually for hundreds of microservices is a nightmare. If your homelab grows beyond 20-30 distinct services per namespace, you need an automated way to generate these policies (e.g., using Flux with Kustomize overlays) rather than writing static YAMLs.
*   **Debugging Pain:** Debugging network issues now requires jumping between `kubectl get np`, checking Calico node logs, and manually inspecting `iptables -t filter`. It's not as abstract as just looking at an "Unavailable" status anymore.

## Next Steps

I plan to integrate **OPA/Gatekeeper** next to enforce that all new deployments *must* have a corresponding NetworkPolicy or a specific allow-list annotation. This pushes the complexity from "manual YAML writing" to "declarative constraints," which is the only way to keep this secure at scale.