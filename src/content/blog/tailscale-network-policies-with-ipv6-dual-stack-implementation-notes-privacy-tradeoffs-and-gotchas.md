---
title: 'Tailscale Network Policies with IPv6 Dual-Stack: Implementation Notes,'
description: '# Tailscale Network Policies with IPv6 Dual-Stack: Implementation Notes,
  Privacy Tradeoffs, and Gotchas...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: tailscale-network-policies-with-ipv6-dual-stack-implementation-notes-privacy-tradeoffs-and-gotchas
---

# Tailscale Network Policies with IPv6 Dual-Stack: Implementation Notes, Privacy Tradeoffs, and Gotchas

We recently migrated a set of internal microservices from standard Tailscale routing to a strict egress-deny policy model while enabling IPv6 for local link-local communication. The goal was twofold: reduce surface area for data exfiltration by enforcing "default deny" at the control plane level, and leverage `tunneled` IPv6 addresses for privacy-preserving source addressing (hiding internal IPv4 topology from external peers).

Below are the specific configuration steps, command-line verification methods, and the painful lessons learned during the rollout.

## Architecture Overview

The setup relies on Tailscale's built-in `tailscaled --policy-file=...` capability (or equivalent ACLs in the UI) to define a "default deny" firewall rule for all traffic leaving the tunnel, with explicit allow-rules for specific pods/services. We are running a dual-stack node where:
1.  **IPv4**: Used for internet egress and standard Tailscale routing.
2.  **IPv6**: Used for local cluster communication (link-local style) and routed via the tunnel to external Tailscale peers, preserving privacy by replacing internal subnet IPs with `ts.net` addresses.

## Step 1: Enabling IPv6 on Nodes

Before applying policies, we must ensure nodes accept IPv6 packets. This is critical because Tailscale assigns a unique IPv6 address per node (if `advertise-routable-ipv6` is set or configured via ACLs).

**Check current state:**
```bash
# On a Debian/Ubuntu based Tailscale node
ip -6 addr show dev tailscale0
ip -6 route show
```

If IPv6 is missing, you often need to add the `netstack` feature flag or ensure the underlying OS kernel supports it (most modern Linux kernels do out of the box). Note that on macOS and Windows, Tailscale handles this transparently once enabled in the GUI.

For Linux systemd integration:
```bash
# Ensure the net.ipv6.conf.all.disable_ipv6 is not set to 1 globally if you want to use it.
# However, Tailscale manages its own interface flags.
```

**Critical Tradeoff:** Enabling IPv6 increases the memory footprint of the `tailscaled` binary slightly due to dual-stack socket handling, but negligible on modern RAM profiles (adds ~5-10MB RSS). The main cost is the complexity of managing two address families in your security policies.

## Step 2: Defining Network Policies with Default-Deny

We do not rely solely on the default "accept all" behavior. We configure a policy file that explicitly denies everything unless permitted.

Create a `policy.json` (using the new Tailscale ACL format or `tailscale up --policy-file=` syntax):

```json
{
  "action": "accept",
  "sources": ["group:engineering/*"],
  "ports": [80, 443, 8443],
  "protocols": ["tcp"]
},
{
  "action": "accept",
  "sources": ["10.96.0.0/12", "fd7a:115c:a1e0::/56"], // Example internal CIDRs and local IPv6 links
  "ports": [5432],
  "protocols": ["tcp"]
},
{
  "action": "accept",
  "sources": ["*"],
  "ports": [443, 80],
  "protocols": ["udp"], // DNS over UDP/TCP needs explicit handling if strict
  "destinations": ["0.0.0.0/0", "::/0"] 
}
```

**Apply the policy:**
If using the CLI:
```bash
sudo tailscale up --policy-file=policy.json
```
If using the UI (Enterprise plans): Go to Control Plane -> Policies -> Edit Policy and paste the JSON structure mapped to Tailscale's ACL blocks.

### Verification Command
To verify that the policy is active and blocking unintended traffic:
```bash
# Generate a log of denied packets on a specific node
sudo tcpdump -i tailscale0 -c 100 -vvv | grep "drop" || true
```
*Note: `tailscaled` logs dropped packets to the kernel netfilter table. Use `iptables -L INPUT -n -v` to see drop counters if you have enabled `-F` flushing or custom rules.*

## Step 3: Privacy-Preserving IPv6 Addressing

When Tailscale routes IPv6, it assigns an address from a delegated prefix (e.g., `fd7a:115c...`). This hides the internal hostnames and subnet structures from anyone sniffing the Tailscale wire or peers connected to the same Tailscale node.

**The Configuration:**
In your `tailscaled` command line arguments or systemd service file:
```ini
[Service]
ExecStart=/usr/bin/tailscaled --state-file=/var/lib/tailscale/state --socket-activation \
  --advertise-routable-ipv6=false \
  --prefer-primary-path=true \
  --policy-file=/etc/tailscale/policy.json
```

**Wait, why `--advertise-routable-ipv6=false`?**
This is a crucial design choice. If we advertise routable IPv6 (global unicast), external attackers can scan our public IPv6 ranges on the internet to map which Tailscale nodes exist. By setting this to false and relying solely on the control-plane assigned `ts.net` IPv6 addresses (or link-local within the tunnel), we ensure that:
1.  We do not leak internal subnet topology via DNS SRV or address scanning.
2.  External peers only see the Tailscale mesh addresses, not our internal private subnets.

**Failure Mode:** If you enable `advertise-routable-ipv6` without proper firewall rules, a compromised node inside your Tailscale network can use its advertised global IPv6 address to port scan other networks or attempt MITM if DNS resolution is manipulated. We found that disabling it forced us to route strictly over the Tailscale tunnel for all IPv6 traffic, which we preferred for audit logging consistency.

## Step 4: Handling Local Link-Local vs. Routed IPv6

A common confusion arises when mixing local link-local IPv6 (fe80::) with routed Tailscale IPv6 (ts.net).

**Scenario:** You have a Kubernetes pod trying to talk to a database.
*   **Pod A (Tailscale)**: Has IPv4 `10.x.x.x` and IPv6 `fd7a::x:x`.
*   **Database B (On-prem, no Tailscale)**: Only has local LAN IP.

If you try to peer Database B via Tailscale without NAT64, it won't work because NAT64 is not the default behavior in standard Tailscale deployments.

**Solution:** Use `tailscale --advertise-routable-ipv6` *only* for nodes that need to act as gateways, or strictly rely on IPv4 for cross-site communication and use IPv6 only within the trusted Tailscale mesh where privacy is paramount.

In our implementation, we restricted all external-facing services to IPv4 over the tunnel unless they were behind a dedicated NAT64 gateway node (which adds significant complexity). For the pure privacy testbed, we disabled global IPv6 advertising entirely and accepted that we lose some "modern internet feel" but gained strict isolation.

## Real-World Failure Modes & Debugging

### 1. The "Silent Drop"
When implementing `--policy-file`, Tailscale drops packets silently by default unless you have enabled logging for denied flows. This made debugging "Why can't I ping google.com from this pod?" incredibly frustrating initially.

**Fix:** Add a temporary rule to log drops:
```bash
# Temporarily add a logging rule before removing it
sudo iptables -A Tailscale-out -p tcp --dport 443 -m conntrack --ctstate NEW -j LOG --log-prefix "TSC-DROP-OUT:"
# Check logs
journalctl -u tailscaled -f | grep TSC-DROP
```

### 2. IPv6 Prefix Misalignment
If you enable IPv6 but your `advertise-routable-ipv6` logic conflicts with your existing BGP or static routes, you might get routing loops where traffic destined for `::/0` gets sent out the tailscale0 interface instead of the eth0 interface.

**Symptom:** High latency on internet-bound DNS queries.
**Resolution:** Explicitly ensure `default-route` is set in the node config if you are mixing routed prefixes. In our CLI setup:
```bash
sudo tailscale up --set-auto-accept=false --policy-file=policy.json --advertise-routable-ipv6=false
```
This forces all traffic through the explicit policy rules, preventing accidental route leaks.

### 3. DNS Resolution Failure with IPv6 Only
If you configure the node to prefer IPv6 exclusively for Tailscale and your internal DNS server isn't dual-stack or doesn't support `AAAA` records correctly for your Tailscale peers, service discovery breaks.

**Debugging:**
```bash
nslookup <peer-name> 100.x.y.z # Replace with your Tailscale IP
# If this fails but IPv4 works, check /etc/resolv.conf or the DNS server config.
```

## Final Critique of the Approach

Is disabling routable IPv6 advertising and relying on `ts.net` addresses a best practice?

*   **Pros:** Significant reduction in attack surface for mapping internal topology. Simple policy definition ("allow specific ports, deny all"). Consistent source IP masking (the destination sees `ts.tailscale.net`, not your internal hostname).
*   **Cons:** Higher operational overhead if you need to debug connectivity issues. You lose the ability to use IPv6 as a backup path for internet egress unless you run a complex NAT64/DNS64 setup, which contradicts the "simplicity" of Tailscale. The learning curve for developers accustomed to IPv6 link-local semantics on local networks is steep; they often expect `ping 169.254.x.x` or similar behaviors that don't cross the tunnel in the same way.

**Recommendation:** Use this architecture if your threat model includes external adversaries trying to map your network via passive traffic analysis. For standard internal dev ops, IPv4-only with ACLs is often sufficient unless you specifically need the privacy guarantees of IPv6 source masking. Always test failover scenarios (kill `tailscale`) before flipping switches in production.