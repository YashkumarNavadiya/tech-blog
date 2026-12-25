---
title: Building a Private Tailscale Backbone for Homelab Subnet Routers
description: '# Building a Private Tailscale Backbone for Homelab Subnet Routers...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: building-a-private-tailscale-backbone-for-homelab-subnet-routers
---

# Building a Private Tailscale Backbone for Homelab Subnet Routers

I recently migrated my homelab control plane from a standard wireguard mesh to Tailscale's WireGuard-in-a-box architecture. The goal was straightforward: create a zero-maintenance, automatic-IPAM-managed overlay that survives server reboots and DNS outages in the underlay. Here is the raw implementation, the config files that actually work, and where this design bites you.

### Architecture Overview
The topology uses Tailscale as the only routing layer between physical subnets (LANs). The "underlay" network can be completely broken (e.g., ISP fiber cut, modem reboot), and services remain accessible via their stable IPv4 or IPv6 addresses assigned by Tailscale.

**Prerequisites:**
- A headless node (routed appliance or VM) with a static external IP or consistent hostname.
- Docker installed on all nodes.
- `tailscale` binary available via official repo (`curl -fsSL https://ts.net/install | bash`).

### Step 1: The Subnet Router Node Config

This is the critical piece. We need a device that acts as a bridge between the physical LAN and the Tailscale mesh.

**Hardware Choice:** I used a Raspberry Pi Zero 2 W running a minimal Alpine Linux container, but any ARM64/x86 VM works. The cost of ownership is effectively zero if you already have hardware lying around.

**Critical Config Decision: `tailscaled --socket-path` vs `--stun-server`**
By default, Tailscale tries to use the host network interface for DNS resolution when starting up. If your firewall drops UDP 53 before tailscale finishes binding, you get stuck in a loop waiting for connectivity to establish to report to the control plane.

Add these flags to `/etc/tailscale/default/config.yaml` (or command line args if using systemd override):

```yaml
advertise_tags: [tag:self-host]
accept-routes: true
route-prefixes:
  - 100.x.x.x/32   # Your Tailscale IP block, auto-assigned usually, but good to know
dns-resolve-paths: ["."] 
socket-path: "/run/tailscale.sock"
```

**The Subnet Routing Flag:**
You must enable subnet routing on the router node specifically. In `config.yaml`:

```yaml
advertise-routes:
  - "192.168.1.0/24"   # Physical LAN CIDR
accept-routes: true
```

*Failure Mode Note:* If you omit `accept-routes: true` on the router node, clients in other tailscale nodes cannot reach the physical devices behind this router even if routing is advertised. The packet arrives at the control plane, gets marked "routable," but drops silently because the kernel routing table lacks the explicit entry triggered by that flag.

### Step 2: Automatic IPAM and Lease Management

Tailscale now supports DHCP (DHCPv4 over Tailscale). This is a massive reduction in config time compared to WireGuard + Static IP assignments, but it introduces a subtle race condition.

**The Config:**
Set up an `ipam` block in your `config.yaml`:

```yaml
netfilter-mode: vmsafe
advertise-experimental: true
enable-local-advertise: true
interfaces: [] # Empty array means use the default interface detected by tailscale (usually eth0/veth)
loglevel: info
```

*Correction on Experimental Flag:* As of recent versions, `advertise-experimental` is deprecated for subnet routes. Instead, simply ensure `accept-routes` is true and the machine advertises its own `/24` or `/32`. For full automatic IPAM (assigning IPs to physical LAN clients via tailscale), you need a dedicated DHCP server inside Tailscale (like dnsmasq).

**Deploying Tailscale Dnsmasq:**
Do not use the built-in DHCP; it's too basic. Spin up `tailscale-dns-proxy` or run a sidecar container running `dnsmasq` with this specific config to handle local LAN requests transparently:

```bash
docker run -d \
  --name tailscale-dnsmasq \
  --net=host \
  -e TZ="Etc/UTC" \
  -v /run/tailscale:/run/tailscale:ro \
  -v $(pwd)/config.json:/etc/dnsmasq.conf:ro \
  ghcr.io/tailscale/dnsmasq \
  --no-resolv --bind-interfaces --cache-size=100 --log-debug=/dev/stderr
```

*Real Implementation Detail:* You must mount the `config.json` with the physical interface's MAC address and your physical LAN subnet. If the MAC doesn't match the hardware, Tailscale will drop the connection during handshake because the identity verification fails at the network layer before any IPAM logic runs.

### Step 3: Connecting New Nodes to the Mesh

When adding a new server (e.g., a Pi-hole instance or an old laptop):

1. Install tailscale binary.
2. Run `tailscale up --login-server=login.tailscale.com --accept-dns=false` (initially).
3. If you want automatic routing, add `--advertise-routes=<physical_subnet>` and `--exit-node-allow-l4-devices=true`.

**Troubleshooting the "Lost" Connection:**
The most common issue arises when a server reboots cold. Tailscale holds state in memory; without a running daemon or a persistent volume, you lose your context.
*   **Fix:** Ensure `tailscaled` is managed by systemd and not just run via script. Use `--socket-path=/var/run/tailscale/tailscaled.sock` so that restarting the service preserves the ephemeral state file location if configured to do so (though Tailscale mostly re-authenticates on boot).

### Step 4: Firewall and Security Considerations

This is where things get messy. Tailscale relies on the host firewall for egress filtering in many cases, but also trusts the control plane implicitly once authenticated.

**The Misconfiguration Trap:**
If your physical network allows unrestricted outbound traffic (common in homelabs), you might feel secure because Tailscale restricts inbound connections. However, if an internal device gets compromised, it can still scan the local LAN because Tailscale's routing table directs traffic back to the physical interface via `accept-routes`.

**Mitigation Strategy:**
- Do not run `iptables -P INPUT ACCEPT`.
- Keep `DROP` as default policy on `INPUT`.
- Explicitly allow only `tailscale` UDP port 41641 and DNS (53) in the kernel.
- Disable SSH access to physical LAN devices unless they are explicitly part of the Tailscale mesh.

**Critical Tradeoff:** Enabling `accept-routes` opens your internal network to the overlay. If you ever want to disable a specific subnet route, you must update `config.yaml` and restart `tailscaled`. There is no runtime toggle without a reboot or signal interrupt in many distributions because Tailscale reads the config file at initialization. This means changing IP routing rules requires downtime unless you implement custom logic to hot-reload the config (which breaks state sometimes).

### Failure Modes and "Gotchas"

1. **DNS Propagation Delay:**
   When advertising new routes, DNS propagation isn't instantaneous across all nodes. You may see packets route successfully but fail to resolve names because the local resolver hasn't cached the new prefix-to-name mapping yet. Adding `--resolve-dns=true` to the tailscale daemon helps, but be aware that large networks (>100 IPs) can take a few minutes to stabilize after a reboot of the control plane node.

2. **NAT Traversal Issues:**
   If your ISP has a strict CGNAT or changes your public IP frequently, Tailscale's magicDNS and auto-IPAM might fail to associate correctly with the physical layer if you rely on IPv4 address binding for NAT hole punching attempts within the overlay. Stick to IPv6 for your homelab LAN if possible; it resolves many of these routing ambiguities automatically.

3. **The "Ghost" Route Problem:**
   If a node is removed from Tailscale but the physical interface still has a route advertisement, other nodes may try to send traffic to that dead endpoint, causing timeout loops. Always monitor your `tailscale status --json` output for stale routes and manually purge them if an entire rack goes down unexpectedly.

### Final Thoughts on Design Choices

The tradeoff here is simplicity vs. granularity. Using Tailscale as the sole backbone removes the need for manual static IP management and complex iptables rules, which is great for homelabs where uptime matters more than granular micro-segmentation. However, it locks you into their DNS service and requires accepting a specific set of routing constraints defined by the vendor.

If you are building this for production infrastructure where strict audit trails are mandatory, this solution might not fit without significant custom wrapper scripts to log every route change. For homelab, however, the `tailscaled` daemon combined with automatic IPAM offers the best balance between operational overhead and resilience against physical network failures.

Start small: get one router node working, then expand. Don't deploy to all nodes until you have verified that the DNS propagation behaves as expected in your specific ISP environment.