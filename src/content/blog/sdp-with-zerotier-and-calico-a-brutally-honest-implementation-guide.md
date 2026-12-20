---
title: 'SDP with ZeroTier and Calico: A Brutally Honest Implementation Guide'
description: '# SDP with ZeroTier and Calico: A Brutally Honest Implementation Guide...'
pubDate: '2026-12-20'
tags:
- engineering
- tech-blog
author: Yash
slug: sdp-with-zerotier-and-calico-a-brutally-honest-implementation-guide
---

# SDP with ZeroTier and Calico: A Brutally Honest Implementation Guide

I've spent the last two years trying to get a reliable, zero-trust overlay working across hybrid environments. The dream of "just run `ztctl up` and boom, secure network" is nice in marketing decks, but in reality, it requires careful composition of ZeroTier (for the global reachability) and Calico (for the L2/L3 segmentation and policy).

Below are my field notes from a production deployment that I actually use. There is no magic; there are specific versioning constraints, kernel requirements, and failure modes you need to know about before you spin up the first node.

## The Architecture Reality Check

Don't try to run Calico's BGP on top of ZeroTier's NAT-heavy routing without understanding why that breaks.
*   **ZeroTier Core Role:** Pure connectivity provider. It handles the UDP 443 tunneling, establishes the virtual LAN ID (network), and gives every node a reachable IP (`<zt-ip>`). It does not handle complex VRFs or policy enforcement efficiently on its own.
*   **Calico Role:** The brain. It runs in "Only Nodes" mode (not Felix DaemonSet) to act as the orchestrator of the subnet logic. Since Calico relies on BGP for peer-to-peer routing, we need ZeroTier's global IPs to be the Calico node IPs, not the underlying cloud/public IPs.

**The Critical Constraint:** Calico expects a direct or low-latency L3 link to its peers. If your underlying transport (e.g., via a restrictive corporate firewall) introduces asymmetrical routing, BGP sessions will flake out. ZeroTier's NAT-traversal is usually fine *if* you ensure the `ztctl start` command on every node resolves to a single egress IP or you use public IPs directly.

**Current Stack (as of late 2023/early 2024):**
*   **ZeroTier:** v1.6.x (v2 is not production-ready for enterprise scale yet).
*   **Calico:** Kubernetes version 3.25+ (Felix 1.0+ recommended) or standalone Felix with Bird/BIRD2.
*   **Kernel:** Linux 5.15+. If you are on 4.19 or older, expect kernel module loading issues with the latest ZT drivers.

## Step 1: ZeroTier Foundation (The Plumbing)

Do not skip the network creation steps. The default security posture changes based on your admin key settings, but for a self-hosted SDP, we want to be explicit.

1.  **Create the Network:**
    Go to `ztctl.net` (or your custom dashboard), click "New Network", and set:
    *   Name: `prod-sdp`
    *   Access Control: `Admin only` (Do not enable "Anyone can join" unless you have a massive, trusted IoT fleet).
    *   Admin Key: Generate a strong key.

2.  **Install the CLI and Start:**
    We use the binary approach for reproducibility across OSs (Debian, RHEL, Windows, macOS).

    ```bash
    curl -s https://install.zerotier.com | bash
    sudo ztctl start
    sudo ztctl join <NETWORK_ID>
    sudo ztctl status
    ```

    **Verification Command:**
    Check that your local interface got a `zt` IP.
    ```bash
    ip addr show | grep zt
    ```
    *Note:* If you see `unknown` for the interface name, check `/etc/hosts`. Edit `/etc/hosts` to map `<zt-ip>` to `node1.yourdomain.local`, etc.

3.  **Firewall Hardening (The Most Common Failure Mode):**
    ZeroTier traffic leaves on port 443 (TCP) and enters on port 443 or 9000 (UDP). If your cloud provider (AWS/Azure/GCP) blocks 443 egress for private subnets, this fails.
    
    *   **Action:** Whitelist port 443 TCP/UDP for the subnet range of your ZeroTier network.
    *   **Critical Check:** Run `ztctl peers` on a remote node. If the local peer doesn't appear, check for asymmetric routing. Sometimes the response path goes back through a different IP than the request came in (e.g., Cloud NAT vs Local NAT).

## Step 2: Integrating Calico with ZeroTier IPs

This is where most tutorials fail. They tell you to assign Calico IPs to underlying cloud IPs, but then rely on ZeroTier for reachability. This breaks BGP. We must treat the ZeroTier interface as the primary L3 path for routing decisions.

### Configuring Felix (The Controller)

If you are running a standalone stack (not K8s), we need `birdc` or `bird` to handle the BGP protocol, but Calico uses a daemon (`calico-node`) that embeds Bird.

**Download and Install Calico:**
Use the official release tarball for exact version matching.
```bash
wget https://github.com/projectcalico/calico/releases/download/v3.25.0/calicoctl-v3.25.0.tar.gz
tar -xvf calicoctl-v3.25.0.tar.gz
cd calicoctl-*/
cp bin/* /usr/local/bin/
```

**Configuration File (`calico.yaml`):**
Create a config that binds Calico to the ZeroTier interface. Do not use `veth` interfaces created by CNI if you are using ZeroTier for the primary routing plane; instead, map Calico's internal subnet to the ZT IPs.

```yaml
---
kind: Config
apiVersion: projectcalico.org/v3
metadata:
  name: calico-config
spec:
  logSeverityScreen: Info
  nodeAddress: <YOUR_ZERO_TIER_PUBLIC_OR_LOCAL_IP> # Must be reachable by peers
  ipPools:
    - cidr: 10.42.42.0/24
      encapsulation: None # CRITICAL: Do not use VXLAN over ZT usually, it adds latency/hops. Use BGP-only.
      import: default-route
      natOutgoing: false
  bgp:
    alwaysvertise: true
    as: <AS_NUMBER> # Pick a number > 64512 if you prefer IPv4 AS space flexibility, or keep default
    listenPort: 179
    globalPeerMaximumCount: 100
  featureInheritedFromCloudProvider: false
```

**Deploying the Daemon:**
If using K8s:
```bash
kubectl create -f calico.yaml
# Wait for status to go from Pending -> Ready
kubectl get pods -n kube-system
```

If Standalone (Linux):
We need a systemd service. Create `/etc/systemd/system/calico-node.service`:

```ini
[Unit]
Description=Calico Node
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStartPre=-/usr/bin/pkill -HUP calico-felix
ExecStart=/opt/cni/bin/install
ExecStop=-/sbin/start-stop-daemon --stop --quiet --pidfile /var/run/calico/node.pid
Restart=on-failure
RestartSec=10s
TimeoutStartSec=0

[Install]
WantedBy=multi-user.target
```

*Self-Correction Note:* I tried running Felix as a systemd unit directly, but hitting race conditions during container restarts. The embedded bird inside the `calico-node` pod/daemon is much more robust because it handles the BGP state machine better than an external script calling Bird. Stick to the official binary deployment if possible.

## Step 3: Verifying Connectivity and Policy

Now we test the SDP logic.

1.  **Connectivity Test:**
    From Node A (ZT IP: `100.64.x.y`), ping Node B (ZT IP: `100.64.a.b`).
    ```bash
    ping -c 4 100.64.a.b
    ```
    Expected: RTT < 5ms if both are in the same ZT network and close geographically. If > 100ms, you have a routing loop or AS path issue.

2.  **Calico Policy Enforcement:**
    Create a policy on the controller (if using K8s, apply via `kubectl` manifest). Let's create an explicit deny-all except specific pods:

    ```yaml
    apiVersion: projectcalico.org/v3
    kind: GlobalNetworkPolicy
    metadata:
      name: allow-internal-sdp-only
    spec:
      selector: all() # Apply globally
      types:
        - Ingress
        - Egress
      order: 100
      namespaceSelector: all()
      egress:
        - action: Allow
          selector: has(zt.peer) # Logic to allow traffic from peers in the ZT network
    ```

    *Real Talk:* This YAML syntax is tricky. In pure Calico (non-K8s), you often have to edit `/etc/calico/etc/calico.yaml` and `calicoctl apply -f policy.yaml`. If the policy isn't taking effect immediately, restart the Felix daemonset:
    ```bash
    kubectl rollout restart deployment calico-node -n kube-system
    ```

3.  **Debugging BGP:**
    Calico uses eBGP under the hood. If routing stops updating, check the BGP peers.
    ```bash
    birdc -w
    # Look for "Established" status.
    ```
    Common failure: Neighbor is not established. Cause: Wrong AS number mismatch or route filtering on the peer firewall blocking TCP 179.

## Failure Modes and Troubleshooting

I've seen these break deployments repeatedly. Here's how to fix them without reinstalling everything.

### 1. "Peer unreachable" despite ZT showing as active
*   **Symptom:** `ztctl peers` shows green, but pings fail.
*   **Root Cause:** You are routing through the underlying cloud provider's NAT incorrectly. Calico tries to advertise routes via the underlying interface, but packets leave via the ZeroTier interface.
*   **Fix:** Ensure that `ip route add <subnet> via <zt-ip>` exists on all nodes before starting Calico. Or, configure Calico to ignore routing announcements for subnets that aren't reachable directly.
    ```bash
    # Check current routes
    ip route show calico-ipv4-pool-cidr
    ```

### 2. Kernel Module Loading Errors (`ztctl: error loading kernel module`)
*   **Symptom:** ZeroTier won't start, or the tunnel drops.
*   **Root Cause:** Outdated kernel modules or missing headers on RHEL/CentOS older than version 7.x with backports.
*   **Fix:**
    ```bash
    sudo modprobe zerotier
    # If it fails, you likely need to rebuild the module or upgrade kernel
    sudo dnf update kernel
    ```
    On Debian/Ubuntu:
    ```bash
    apt-get install --reinstall linux-headers-$(uname -r)
    sudo modprobe zerotier
    ```

### 3. BGP Session Flapping in K8s Environments
*   **Symptom:** Pods lose network connectivity intermittently; Calico logs show "BGP session reset".
*   **Root Cause:** The ZeroTier interface is coming up/down due to container restart cycles, disrupting the BGP adjacency which has a hold timer.
*   **Fix:** Tune the `birdc` timers in the Calico config. Increase the hold time slightly if your ZT link is unstable:
    ```yaml
    bgp:
      holdTime: 180
      keepAlive: 60
    ```
    *Note:* This isn't a fix for the underlying instability, just buying you time to reconnect.

### 4. Asymmetric Routing (The Silent Killer)
*   **Symptom:** Ping works one way, not the other; RSTP packets get dropped.
*   **Root Cause:** Traffic returns via a different egress gateway than it left from (e.g., Cloud NAT vs Direct Internet). Calico assumes return traffic follows the same path unless explicitly told otherwise.
*   **Fix:** Disable BGP source-address verification for local segments if necessary, or ensure your cloud provider's security groups allow the BGP response on the specific IP used by ZT.

## Final Thoughts and Honest Critique

This architecture works, but it is not "set and forget."
*   **Pros:** ZeroTier gives you instant global reachability without managing massive peering tables. Calico provides the strict segmentation and compliance logging that raw ZeroTier lacks.
*   **Cons:** You are mixing two control planes (ZT for reachability, Calico for policy). If ZT changes IPs (common during reboots if not locked down), Calico must rebuild its BGP table quickly. This adds a small window of latency where policies aren't active.
*   **Recommendation:** For high-availability clusters, consider using ZeroTier only for management traffic and keeping the data plane on the native VPC/VNet CIDRs with Calico VXLAN/IPIP. Using ZT as the *primary* data plane works well for hybrid setups (on-prem to cloud) where native routing is impossible due to firewall constraints, but don't rely on it for stateful workloads without rigorous testing.

If you follow the steps above—specifically ensuring BGP peering happens over the stable ZT IPs and not cloud NATs—you will have a robust SDP that scales better than most managed SASE solutions for internal company data.