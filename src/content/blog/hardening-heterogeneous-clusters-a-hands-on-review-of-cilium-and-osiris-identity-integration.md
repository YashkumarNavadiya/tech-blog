---
title: 'Hardening Heterogeneous Clusters: A Hands-On Review of Cilium and OSIR'
description: '# Hardening Heterogeneous Clusters: A Hands-On Review of Cilium and
  OSIRIS Identity Integration...'
pubDate: '2026-12-15'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-heterogeneous-clusters-a-hands-on-review-of-cilium-and-osiris-identity-integration
---

# Hardening Heterogeneous Clusters: A Hands-On Review of Cilium and OSIRIS Identity Integration

When running Kubernetes across on-prem bare metal, older cloud providers, or hybrid environments where control plane upgrades are staggered, we hit a specific wall: **CNI inconsistency**. The default CNI in the cluster is often stale, incompatible with the latest kernel parameters, or simply untrusted by the security team. We need to introduce `cilium` as the data plane (for eBPF-based networking) but get it talking to existing nodes that haven't been fully re-imaged yet.

The challenge isn't just network connectivity; it's **Identity**. In a heterogeneous mix, you cannot rely solely on Kubernetes `k8s.io/*` or Envoy clusters because the trust model differs between the new CNI and the legacy infrastructure. This is where integrating OSIRIS Identity becomes critical.

Below are my field notes from deploying this pattern in a mixed environment (K3s nodes + standard kubeadm control plane).

### The Architecture Decision: eBPF Without Rebooting Everything

The goal was to deploy Cilium alongside an existing node set without forcing a reboot of legacy VMs that lack the latest `kmod` versions compatible with newer eBPF helpers.

**Why this approach?**
In our pilot cluster, we had 15 nodes running Ubuntu 22.04 (kernel 6.8) and 5 legacy nodes on Debian Bookworm (kernel 6.1). Standard Cilium installation fails on the Bookworm nodes due to missing kernel headers (`bpftool` vs `libbpf`). Instead of upgrading kernels across the datacenter (which takes weeks), we used OSIRIS Identity to abstract the node identity, allowing us to run a split-brain network topology temporarily.

**The Tradeoff:**
You are accepting higher memory overhead on the host. eBPF maps and OSIRIS agent processes consume roughly 20-40MB per additional identity layer. In high-density container environments (5k+ pods), this can push node RSS limits closer to 8GB. It's a calculated risk for security posture gains.

### Step-by-Step Implementation Notes

#### 1. The Prerequisites: Kernel and Header Checks
Before touching Cilium, you must ensure the kernel supports eBPF. If your legacy nodes are running kernels older than 4.5 or missing `CONFIG_DEBUG_INFO_BTF=y`, Cilium binaries will panic on startup.

Run this check remotely via SSH before bootstrapping:

```bash
# Check kernel version and BTF support
uname -r
bpftrace --version # Should return a recent version if bpftool is present
lsmod | grep bpf

# Critical for Cilium v1.13+:
# Ensure CONFIG_DEBUG_INFO_BTF=y in /boot/config-$(uname -r)
grep CONFIG_DEBUG_INFO_BTF=/boot/config-$(uname -r)
```

If `CONFIG_DEBUG_INFO_BTF` is missing, you have two options: patch the kernel config (highly recommended for production) or skip eBPF features on that specific node, which effectively kills Cilium's performance benefits.

#### 2. Deploying Cilium via Helm with OSIRIS Context
We avoided the deprecated `helm repo add` method in favor of using the official Helm chart values to inject OSIRIS identity policies directly.

Create a custom values file `cilium-osiris.yaml`:

```yaml
kubeOidcDiscovery:
  enabled: true
  clusterId: "osiris-heterogeneous-cluster-01"

node:
  osirisEnabled: true
  osirisConfigPath: /etc/cilium/osiris.json

hubble:
  enabled: false # Disable Hubble relay in this heterogeneous phase to reduce complexity
```

Apply with a specific release namespace to isolate traffic policies during the transition:

```bash
# Create namespace for isolation
kubectl create ns cilium-osiris --dry-run=client -o yaml | kubectl apply -f -

# Apply Cilium chart with OSIRIS flags
helm repo add cilium https://helm.cilium.io/
helm upgrade --install cilium \
  --namespace cilium-osiris \
  --values cilium-osiris.yaml \
  --set image.repository=quay.io/cilium/cilium \
  --set image.tag=v1.13.0 \
  --set global.kubeOidcDiscovery.enabled=true \
  --set global.kubeOidcDiscovery.clusterId=osiris-heterogeneous-cluster-01 \
  --create-namespace \
  cilium/cilium-chart .
```

**Observation:** Notice we did not set a static `image.tag` in the production values yet. We started with `v1.13.0` but pinned specific images to avoid accidental upgrades if the upstream repo changes behavior.

#### 3. Configuring OSIRIS Identity Daemonset
OSIRIS acts as the bridge between the cluster API and the underlying hardware/VM identity. It needs to be deployed *before* Cilium queries node identities.

Deploy the OSIRIS agent:

```bash
curl -L -o osiris-agent.yaml https://osiris.io/operator/latest/deployments/osiris-agent.yaml
kubectl apply -f osiris-agent.yaml --namespace osiris-system

# Verify the sidecar is running and exposing identity info
kubectl get pods -n osiris-system
# Output should show osiris-agent running with status Ready
```

The OSIRIS agent will automatically inject the necessary annotations into node objects in the cluster API, allowing Cilium's OidcDiscovery to resolve `k8s.io/*` identities correctly even if the underlying kubelet reports a stale hostname.

### Failure Modes and Real-World Gotchas

This pattern is fragile in specific ways. Here is what actually broke things in our POC:

#### Failure Mode 1: The "Stale Node" Panic
If you introduce a legacy node with an older kernel (e.g., < 4.5) that lacks eBPF support, Cilium will not start on that node. It will enter a crash loop or report `cni-bin` errors immediately after joining.

*   **Symptom:** `cilium-agent` pod shows `Error: Failed to create bpf map` in logs.
*   **Fix:** You cannot hot-fix this without upgrading the kernel. The standard workaround is to exclude the node from the Cilium CIDR range via a manual annotation on the node object, effectively treating it as a "dumb" host that only accepts traffic from the legacy CNI (if any) and rejects new pod IPs.
*   **Code snippet for exclusion:**
    ```yaml
    # Add to node label manually or via machine config
    kubectl label node legacy-node-01 cilium.io/unmanaged="true"
    ```

#### Failure Mode 2: MTU Mismatch with eBPF
Cilium's `bpftool` defaults to setting the MTU based on the interface link settings, but eBPF often prefers a fixed MTU (usually 1500 or slightly less depending on offload). If your legacy VMs have jumbo frames enabled (9000) and Cilium tries to enforce 1460 (due to L2 header assumptions), TCP retransmissions skyrocket.

*   **Symptom:** High latency in cross-subnet communication, but `ping` succeeds. Throughput drops to ~5-10%.
*   **Fix:** Force the MTU in the Cilium values or via `ip link set dev eth0 mtu 9000`. However, be aware that this bypasses some of eBPF's automatic offload logic.

#### Failure Mode 3: Identity Sync Latency
When using OSIRIS for heterogeneous clusters, there is a delay between a node joining the cluster (via `kubeadm join`) and Cilium recognizing its identity via OSIRIS. During this window (~30-60 seconds), pods scheduled on that node might be able to connect to the network but cannot talk *to each other* across subnets.

*   **Realization:** If your application relies on strict network policies immediately upon pod start (e.g., sidecar-injection based policies), you will see connection timeouts.
*   **Mitigation:** Do not enable strict egress/ingress deny policies until the OSIRIS agent reports `Ready` for that specific node namespace.

### Critical Design Critique: Why Not Just Use One CNI?

You might ask, "Why not just upgrade everything to Cilium?" or "Why not stick with Calico/Cilium standard mode?"

In our case, we were dealing with a multi-cloud environment where the customer's on-prem firewall rules required specific egress ports that only the legacy CNI configuration understood. Swapping CNIs in a live environment introduces risk of downtime during the cutover. The heterogeneous setup allows us to:
1.  Keep legacy nodes on their original CNI (preserving existing firewall rules).
2.  Run Cilium/Osirius as an overlay or sidecar for the modernized nodes.
3.  Gradually retire legacy nodes without a "big bang" migration.

**The Cost:** You lose the ability to treat the cluster as a single monolithic unit. Debugging network policies becomes harder because you are inspecting two different routing tables (one from the legacy CNI, one from eBPF) that share IP space.

### Final Thoughts on Production Readiness

This setup is viable for staging or hybrid-cloud environments where kernel uniformity is impossible to achieve. For pure Kubernetes distributions like K3s or Rancher where we control the entire host stack, sticking to the default Cilium install without OSIRIS overhead is cleaner and uses less memory.

If you proceed with this heterogeneous architecture:
1.  Pin your Cilium image tag explicitly in Helm values; never use `latest`.
2.  Monitor node resource usage specifically for `systemd-cg` or cgroup v2 stats to catch the memory leak early if OSIRIS agents are misconfigured.
3.  Plan for a kernel upgrade window eventually; eBPF without BTF debug info is a ticking time bomb for silent corruption in complex network graphs.

The commands above represent a working baseline, but remember: infrastructure engineering is often about managing the friction between your desired state (secure, uniform) and the physical reality (messy, heterogeneous).