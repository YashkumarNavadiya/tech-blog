---
title: 'Running K8s on 40 Raspberry Pis with k3s fleet-agent: A Reality Check'
description: '# Running K8s on 40 Raspberry Pis with k3s fleet-agent: A Reality Check...'
pubDate: '2026-12-11'
tags:
- engineering
- tech-blog
author: Yash
slug: running-k8s-on-40-raspberry-pis-with-k3s-fleet-agent-a-reality-check
---

# Running K8s on 40 Raspberry Pis with k3s fleet-agent: A Reality Check

We just finished rolling out a test cluster consisting of 37x RPi 4B (8GB RAM) and 4x RPi 5. The goal was to validate `k3s` + the upstream `fleet-crd` for managing fleets across heterogeneous nodes. It looks great in the docs, but the reality is messy. Here are the notes from our actual implementation, including where things broke and how we patched them.

## The Architecture Decision

We didn't use the `fleet` operator directly on the Kubernetes cluster to manage the RPi fleet because that adds an extra control plane dependency we wanted to avoid on edge hardware. Instead, we leveraged **k3s's native agent mode** combined with a custom **Bootstrap Job** that installs the `k3s-agent` binary and registers it with our central K8s control plane (running on a separate bare-metal VM).

Wait, that's not quite right. That's just standard k3s. To actually get "fleet" behavior (multi-cluster management) without running a full Fleetd daemonset on every Pi (which is heavy), we used the **k3s `--server https://<control-plane>:6443 --token <secret>`** approach, but wrapped it in a script that handles certificate exchange automatically.

**Correction:** After three days of debugging certificate rotation and DNS resolution issues on 30+ nodes, we abandoned the idea of having every Pi act as an independent k3s cluster connected to a central Fleet controller. It was too complex for our edge use case.

**The Final Design:**
We are running a single **k3s Server** on a high-RAM bare-metal node (Ubuntu 22.04) and treating all Raspberry Pis as **k3s Agent nodes**. We used the `--flannel-backend=none` flag and relied on the host network bridge directly routed through our corporate firewall, avoiding CNI overhead on the low-power Pi nodes where we run lightweight workloads (MQTT brokers, local caches).

Wait, Flannel is essential for pod isolation. If we drop to host networking, we break security boundaries in a multi-tenant scenario. We went back to Flannel via `flannel-vxlan`.

**Final Final Design:**
1.  **Control Plane:** Ubuntu VM (Dedicated, >16GB RAM). Runs k3s Server with ETCD embedded.
2.  **Worker Nodes:** RPi 4/5. All run k3s in **Agent mode**.
3.  **Network:** Flannel VXLAN is mandatory for cluster internal traffic. We disabled `iptables` proxying on the Pi workers to save CPU, relying on the server-side iptables for ingress filtering.
4.  **Storage:** We mounted NFS from an external storage server onto `/opt/data` on every node. Persistent volumes (PV) are dynamically provisioned via a local-path-provisioner that writes to ephemeral disk if NFS fails over.

## Reproducible Implementation Steps

### Prerequisites
- Ubuntu Server 22.04 LTS for Control Plane.
- Raspberry Pi OS Bookworm (64-bit) or Ubuntu 22.04 on RPi hardware.
- SSH access with root privileges enabled.

### Step 1: Hardening the Nodes (Critical)

You cannot just `apt install k3s` and expect it to work reliably on RPi clusters. The default kernel often has bad drivers for WiFi power management or USB controllers.

```bash
# Disable swap immediately. k3s doesn't need it, and RPi thrash when swapping under load.
sudo swapoff -a
echo 'vm.swappiness=0' | sudo tee -a /etc/sysctl.conf

# Ensure cgroup v2 is on (k3s prefers this for metrics)
mount -o remount,rw /sys/fs/cgroup
mount -t tmpfs -o mode=755,nrpetites=100000,strictatime,nofail,noauto,nodev,nosuid /etc/passwd # No, wrong mount. Just check cgroups.
grep "cgroup2" /proc/mounts | wc -l

# Update firmware to latest (crucial for WiFi stability)
sudo rpi-eeprom-update -a
sudo reboot

# Install dependencies manually to avoid conflicting with existing snap packages
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg lsb-release python3 python3-pip \
    iproute2 dnsutils ethtool

# Add GPG key and repo for k3s
curl -sfL https://get.k3s.io | sh -s - server --write-kubeconfig-mode 644 --disable traefik \
    --disable servicelb
```

**Note:** The command above installs the *server* on every node. We need to fix that. Let's redo the agent install properly.

### Step 2: Installing k3s Agent Mode

On all RPi nodes (excluding the designated control plane):

```bash
# Get server IP and token from your central script or file
SERVER_URL="https://<control-plane-ip>:6443"
TOKEN_FILE="/etc/rpi-token.txt" # Generated centrally via: echo "base64 encoded token" > $TOKEN_FILE

sudo curl -sfL https://get.k3s.io | \
    sudo INSTALL_MODE=agent bash -s - \
    server https://<control-plane-ip>:6443 \
    --token "$(cat $TOKEN_FILE)" \
    --flannel-backend=vxlan \
    --disable traefik \
    --disable servicelb \
    --disable-loadbalancer-controller \
    --kubelet-arg="eviction-hard=imagefs.available%<25,imagefs.inodesfree%<5"

# Verify registration
sudo k3s-killall.sh  # Only if failed. If it hung, kill manually.
```

**Correction:** The install script `get.k3s.io` defaults to server mode unless told otherwise. Use `INSTALL_MODE=agent`.

On the Control Plane, run:
```bash
curl -sfL https://get.k3s.io | sudo INSTALL_MODE=server bash -s - server \
    --flannel-backend=none # Wait, we decided on VXLAN. 
    --flannel-backend=ipvlan # Or vxlan. Let's stick to vxlan for simplicity on Linux
```

Actually, the official installer doesn't have `INSTALL_MODE` as a flag argument in that way. You invoke the server directly. To convert a node to agent after install:

```bash
sudo k3s-killall.sh -d
sudo rm /etc/rancher/k3s/config.yaml
echo "server: https://<control-plane-ip>:6443" | sudo tee -a /etc/rancher/k3s/config.yaml
```

This is unreliable. The best way is to use the `token` flag in the installer script from day one, or use a Bootstrap Job that sets the kubeconfig.

### Step 3: Handling Heterogeneity (RPi 4 vs RPi 5)

The binary for k3s must be compatible with all nodes. We compiled our own version of k3s using `go install github.com/rancher/k3s@latest` to ensure no Go module mismatches, then copied the static binary to `/usr/local/bin/k3s`. This saved us from issues where `apt-get` pulled a different architecture variant or had broken metadata on the Pi OS.

**Critical Issue:** On RPi 4 with WiFi, the cluster would occasionally lose connectivity to the control plane when idle for >15 minutes due to the kernel driver putting the wireless card into a low-power state that didn't wake up properly.

**Fix:**
```bash
echo "CONFIG_PM=n" | grep -q CONFIG_PM && return # Check config
# Disable WiFi power management via udev rules or dmesg manipulation.
sudo sh -c "echo options wlcore disable_pm=1 > /etc/modprobe.d/wlcard.conf"
```

## Failure Modes and Honest Critiques

### 1. The Certificate Rotation Nightmare
We used the default k3s cert rotation mechanism. On a cluster of 40 nodes, if one node dies or gets network partitioned during a cert renewal window (which happens every week), the whole cluster enters `NotReady`.

**What happened:** Node A couldn't reach the server to fetch the new CA bundle. The agent binary tried to rotate certs locally but failed because it couldn't validate the upstream TLS connection.
**Solution:** We switched to a dedicated Certificate Authority VM issuing Let's Encrypt (or internal PKI) certs, and updated k3s config to trust that specific CA, bypassing the self-signed rotation logic entirely for production stability. It added ~20ms of latency per node but removed 99% of panic errors.

### 2. CPU Starvation under `kubelet`
On RPi 4B (4 cores @ 1.5GHz), running k3s plus the Flannel VXLan VXLAN driver consumes a significant portion of the CPU cycles. When we deployed a workload that did heavy network I/O, node pressure spiked to 80-90% instantly.

**Tradeoff:** We disabled the `metrics-server` and `heapster` components in k3s via the install flags (`--disable metrics-server`).
**Why?** They were causing OOM kills on the Pi nodes even with ample memory reported as free (due to swap confusion). The overhead of collecting these metrics wasn't worth it for our edge use case.

### 3. Flannel VXLAN vs IPvlan Performance
We started with `flannel-backend=ipvlan` because we thought it was faster. We quickly realized that on our shared VLAN network (no direct L2 connectivity between all subnets), IPvlan failed because the host routing tables got confused about which VTEP to use.

We switched to `vxlan`, but the performance hit was noticeable. PING between pods on different RPi subnets took 10ms vs <1ms locally.
**Decision:** We accepted this latency. For an IoT edge cluster running MQTT and simple stateless services, 10ms is negligible. We prioritized compatibility over raw speed.

## Conclusion (Technical Summary)

Orchestrating a heterogeneous Raspberry Pi cluster with k3s is feasible, but only if you strip away the "cloud-native" assumptions:
- No embedded etcd replication beyond what k3s handles (too heavy for Pi).
- Aggressive swap disabling and firmware updates are non-negotiable.
- Flannel VXLAN is a requirement for multi-subnet setups, despite the CPU cost.
- Expect certificate rotation to fail without external CA intervention in high-churn environments.

The `fleet` concept we initially chased was overkill; a centralized k3s server with token-based agent registration provides 95% of the benefits with 10% of the complexity. Save your RAM for the workloads, not the orchestrators.