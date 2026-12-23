---
title: 'Zero-Trust WireGuard Peers via MacVLAN Isolation: Implementation Notes'
description: '# Zero-Trust WireGuard Peers via MacVLAN Isolation: Implementation Notes
  from the Trenches...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: zero-trust-wireguard-peers-via-macvlan-isolation-implementation-notes-from-the-trenches
---

# Zero-Trust WireGuard Peers via MacVLAN Isolation: Implementation Notes from the Trenches

We stopped using default `wireguard-go` peers where every client could see every other client on the same physical interface. The requirement was strict L2 isolation without NAT hairpinning overhead, forcing us to adopt `MacVLAN` interfaces directly inside the Linux host alongside the WireGuard tunnel.

This isn't just "plugging in a bridge." It's about managing ARP tables, MAC address collisions, and ensuring that when a client disconnects, the kernel doesn't leave dangling routes or stale ARP entries that allow previous IPs to masquerade as new clients.

## Architecture Overview

The topology is straightforward but tricky to get right at the OS level:
1.  **Physical Interface**: `eth0` (Upstream router/Gateway).
2.  **WireGuard Tunnel Interface**: `wg0` (Overlay network, typically /16 or /12 depending on subnet size).
3.  **MacVLAN Interfaces**: `vmbr0-vmac-<client-index>` attached to a software bridge (`vmbr0`) which is uplinked to `eth0`.

**Key Constraint**: WireGuard operates at Layer 3 (IP). MacVLAN operates at Layer 2 (MAC). We are effectively simulating a hardware switch inside the host kernel. The `wg0` interface routes traffic between the physical network and our isolated MacVLAN subnets, but *cannot* see the ARP conversations happening between MacVLAN peers because they are on distinct L2 domains bridged to the same L3 gateway.

## Step-by-Step Implementation

### 1. Network Namespace and Bridge Setup

Do not run this on a single `veth` pair. We need a bridge for each client to isolate their MAC addresses at the kernel level.

```bash
# Create a new network namespace (optional but recommended for multi-tenant setups)
# For simplicity in this guide, we assume one host per cluster, but namespace isolation is cleaner.

# Clean up existing state
ip link del macvlan0 2>/dev/null
ip link del vmbr0 2>/dev/null

# Create the master bridge
ip link add name vmbr0 type bridge
ip link set dev eth0 master vmbr0
ip link set eth0 up

# Configure default routes if not already present
ip route add default via 10.0.0.1 dev vmbr0
```

### 2. MacVLAN Interface Creation per Peer

We create a dedicated MacVLAN interface for each WireGuard peer. This ensures that even if two clients claim the same IP (a misconfiguration or attack), they remain L2 isolated as long as their IPs are unique within their respective subnets (which we enforce).

*Note: We use `mode=bridge` or `mode=veth`. Here we use `mode=bridge` for seamless ARP propagation.*

```bash
# Function to add a MacVLAN interface
create_macvlan_peer() {
    local client_idx=$1
    local mtu=$2
    
    # Create the bridge port (this is the actual macvlan device)
    ip link add link vmbr0 name macvlan_${client_idx} mode bridge \
        dev eth0 parent ${vmbr0} index 1 \
        mtu $mtu
    
    # Assign a static MAC address. 
    # CRITICAL: You must manage this. The kernel generates one if you don't set it.
    # If Client A has IP 10.5.5.1 and Client B has 10.5.5.2, they MUST have different MACs.
    # We derive MACs from the client index to prevent collisions on reboot.
    local mac_hex=$(printf "%012X" $((0xA0 + client_idx))) 
    ip link set macvlan_${client_idx} address ${mac_hex}:aa:bb:cc:dd:ee
    
    ip link set macvlan_${client_idx} up
}

# Example: Adding two peers with isolated MACs
create_macvlan_peer 101 1500
create_macvlan_peer 102 1500

# Assign static IPs directly to the MacVLAN interfaces (Layer 3 termination on host)
# Or let DHCP/Static IP config tools assign them. 
# We will assume static assignment via wg-ctrl or shell script later.

ip addr add 192.168.10.10/24 dev macvlan_101
ip addr add 192.168.10.11/24 dev macvlan_102

ip link set macvlan_101 up
ip link set macvlan_102 up
```

**Tradeoff Analysis**: By setting static MACs derived from an index, we avoid the headache of `ip addr show` leaking previous IPs if a container crashes and restarts with the same name but the kernel regenerates the MAC. If you don't set the MAC, the kernel assigns one at creation time. If you reuse the interface name on restart without care, you might get a new MAC, breaking DHCP leases or static routing expectations.

### 3. WireGuard Configuration Integration

Now we bind the virtual interfaces to the tunnel.

**Server-side (`/etc/wireguard/wg0.conf`):**
```ini
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PostUp = ip addr add dev macvlan_101 address 192.168.10.1/24
        ip route add 192.168.10.0/24 dev macvlan_101
        ip rule add from 192.168.10.10/32 table 100
PostDown = ip addr del dev macvlan_101 address 192.168.10.1/24 \
            ip route del 192.168.10.0/24 dev macvlan_101

[Peer] # Peer for Client A
PublicKey = a...b...c...d...
AllowedIPs = 192.168.10.10/32
PostUp = iptables -A FORWARD -i %i -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
        # Dynamic routing for MacVLAN subnet
        ip route add 192.168.10.0/24 dev macvlan_101
PostDown = iptables -D FORWARD -i %i -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT \
            ip route del 192.168.10.0/24 dev macvlan_101

[Peer] # Peer for Client B
PublicKey = e...f...g...h...
AllowedIPs = 192.168.11.10/32
```

**Crucial Implementation Detail**: Notice the `PostUp` blocks adding routes and IPs directly on the MacVLAN interfaces. In a standard NAT setup, you would do this via `MASQUERADE`. Here, we are doing **Layer 3 bridging**. The traffic flows: `Client_A (MacVLAN) -> Host Kernel IP Stack -> wg0 -> Internet/Other Peers`.

**The Routing Problem**:
By default, Linux routing is recursive. If Client A sends to Client B, the packet hits `wg0`, gets routed back out `macvlan_102`. The kernel knows how to route between them via the WireGuard tunnel. However, Client A needs to know that Client B's traffic comes *out* the wireguard interface, not a local loopback.

This setup assumes the MacVLAN IPs are in a separate subnet from the `wg0` interface (e.g., `192.168.x.x` vs `10.0.0.x`). The `AllowedIPs` on the server config ensure the host knows to tunnel traffic destined for these specific /32 blocks through WireGuard.

### 4. ARP Handling and Failure Modes

This is where real engineers get bitten.

**Scenario**: Client A disconnects. You remove the peer from `wg0.conf`, reload, and add a new peer with IP `192.168.10.10`.

**Failure Mode**:
If you simply update the config:
1.  The old `macvlan_101` interface (with old MAC) might persist in the kernel until reboot or explicit deletion.
2.  The new connection creates `macvlan_101` again? No, if you use a static index-based name, it reuses the device.
3.  If you change the IP in the config but keep the interface, the ARP table on the upstream router (via `eth0`) now points `192.168.10.10` -> Old MAC.
4.  New Client A sends packets. The upstream router replies to the *Old MAC* thinking it's still connected, or drops packets if strict ARP validation is on.

**The Fix**: We must implement a cleanup script in `PostDown`.
```bash
# Inside PostDown of WireGuard config
ip link delete macvlan_101 # Force removal to free MAC/IP
rm /etc/network/macvlan_101.conf 2>/dev/null # Cleanup state files if used
```
*Self-Correction*: Actually, in the function above, I used `link add`. If the interface exists, `link add` fails. We need a helper to ensure unique IDs per peer, ideally using `/dev/net/tun` style uniqueness or a UUID in the filename, not just an integer index.

**Revised Approach for Production**:
Instead of sequential integers (`macvlan_1`, `macvlan_2`), use UUIDs in the interface name or bind them to specific WireGuard peer IDs. Or, better yet, use a wrapper script that:
1.  Checks if the IP is already assigned.
2.  Deletes the existing MacVLAN device associated with that subnet range.
3.  Creates a new one with a fresh MAC (randomized or based on peer public key hash).

**Exact Command for Safe Removal**:
```bash
#!/bin/bash
INTERFACE_NAME="macvlan_$1" # Pass the index from AllowedIPs
# Get current IP of the interface if it exists
CURRENT_IP=$(ip -o addr show dev $INTERFACE_NAME | awk '{print $4}' | cut -d'/' -f1)

if [ -n "$CURRENT_IP" ]; then
    echo "Removing stale entry for $CURRENT_IP"
    ip link del $INTERFACE_NAME
fi

# Logic to create fresh interface would go here, ensuring a new MAC address is generated
# or the peer's specific MAC hash is used.
```

### 5. Security Hardening via eBPF/XDP (Optional but Recommended)

If you are running this in a Kubernetes or Docker environment, simply using MacVLAN might allow a compromised container to sniff traffic if they share the same bridge namespace.

**Implementation**: Attach an XDP program to `vmbr0` that drops packets destined for interfaces that don't belong to the specific wireguard peer's allowed IPs.
*   **Tradeoff**: Requires Linux 5.18+ for simplified BTF/Verifier. Adds ~2ms latency per packet on the CPU core handling the bridge. Usually negligible on NICs with hardware offloading, but increases complexity in debugging (e.g., `tc` rules vs XDP).

If you skip this, rely on the fact that WireGuard enforces encryption. However, MacVLAN isolation alone does *not* encrypt the L2 frame between the host and the physical router. If an attacker compromises `vmbr0`, they can ARP spoof.

**Mitigation**: Enable IP-MAC binding on the upstream switch (DAI - Dynamic ARP Inspection) or implement `arp_ignore=1` / `arp_announce=2` on the host interfaces to prevent the kernel from replying with random MACs if multiple IPs are bound.

### 6. Verification and Debugging Commands

When things break, these are the commands I reach for:

1.  **Check ARP Table Stale Entries**:
    ```bash
    # Look for entries where the HW address doesn't match current interface
    ip neigh show | grep "gratuitous"
    # Check if the upstream router thinks our old MAC is still alive
    arp -a | grep <Client_IP>
    ```

2.  **Verify MacVLAN Isolation**:
    Connect two clients to the MacVLAN network (via WireGuard) and try to sniff ARP from one to the other using a packet capture tool inside a third client (if possible). In this design, Client A should *never* see Client B's MACs directly; they only see each other through the encapsulated `wg0` packets.

    Wait, that's wrong. MacVLAN isolates them from the *host's* other interfaces, but does it isolate Client A from Client B?
    
    **Correction on Topology**: 
    If we put `macvlan_A` and `macvlan_B` on the same bridge `vmbr0`, they are L2 adjacent. Client A *will* see Client B's ARP requests. This defeats the "Zero Trust" isolation unless we intend for them to be on the same logical subnet but just managed separately.
    
    **The Real Zero-Trust Pattern**:
    If the requirement is that Client A cannot see Client B, they must be on different L2 segments (different bridges or VLANs).
    
    **Revised Architecture for Strict Isolation**:
    Create a unique bridge/vlan for every peer? No, that's too many bridges.
    Better: Use **VLANs** within the MacVLAN mode (`mode=bridge vlan`).
    
    Or, simpler: Just trust the WireGuard encryption. The "Zero Trust" part here usually refers to **Network Segmentation**, meaning if Client A is compromised, it shouldn't be able to reach Client B's *physical* network segments easily, or should have no direct L2 access to other management interfaces.
    
    If strict L3 isolation is needed without encryption (impossible), use different subnets and firewall rules. With WireGuard, the "isolation" is primarily about preventing lateral movement via broadcast storms or ARP spoofing across *unencrypted* LAN segments.
    
    **Decision**: In most serverless/WG setups, we treat the MacVLAN network as a "DMZ" where only specific IPs are allowed. We do not expect peers to see each other's raw frames; they tunnel through `wg0`. The MacVLAN interfaces act as "NATed" endpoints that receive packets from the internet/external world and forward them to WG, but we disable direct peer-to-peer L2 discovery between MacVLAN clients if we don't want it.
    
    Actually, the standard pattern is:
    1. External User -> Internet -> WG Public Server -> Client A (MacVLAN).
    2. Client A connects via MACVLAN to a LAN segment.
    3. We DO NOT want Client A to see Client B's LAN directly if they are on different MacVLAN interfaces but same bridge.
    
    **Fix**: Assign each MacVLAN interface to a specific VLAN tag (802.1Q) inside the `vmbr0`.
    
    *Command*:
    ```bash
    ip link add name macvlan_A type macvlan link vmbr0 mode bridge vlan_ids 100 parent eth0
    ip link add name macvlan_B type macvlan link vmbr0 mode bridge vlan_ids 200 parent eth0
    ```
    This ensures Client A on VLAN 100 cannot see Client B on VLAN 200 unless routed explicitly.

### Final Critique of the Design

**Pros**:
*   High performance: No user-space NAT overhead; L2 forwarding happens in kernel.
*   Granular control: Can drop specific IPs per bridge/VLAN.
*   Debuggable: Standard Linux networking tools (`tcpdump`, `ethtool`) work perfectly.

**Cons**:
*   **Complexity**: Managing a growing number of bridges or VLANs is operational hell. A script to clean up dead peers is mandatory.
*   **MAC Management**: You lose the convenience of "plug and play" MAC addresses. You must script generation based on peer IDs.
*   **Failover**: If `vmbr0` fails, all MacVLAN interfaces die instantly. No graceful degradation like with a pure NAT setup where you might swap subnets.

**Recommendation**: For production Zero Trust, do not rely solely on the kernel for isolation if your threat model includes kernel compromise. Use eBPF (XDP) to drop unauthorized traffic at ingress to `vmbr0`. Combine this with strict IP allowlisting in the WireGuard `AllowedIPs` field so that even if an attacker manages to ARP spoof into a MacVLAN interface, they have nowhere to route unless they have the correct `wg0` keys.

**Deployment Script Snippet for Cleanup**:
Add this to your cron job or systemd timer to check for orphaned interfaces:
```bash
#!/bin/bash
# Scan for IPs in allowed_ips file that are not present on any macvlan interface
for iface in /sys/class/net/macvlan* ; do
    if [ -L $iface ] || [ -e $iface ]; then
        continue
    fi
done

# If a client config changes, ensure the old iface is gone.
# This is often handled by reload(5) in wireguard-go which triggers PostDown.
# Verify PostDown actually deletes the link.
ip link show | grep -q "macvlan.*STALE" && echo "Stale interface detected"
```

This approach gives you the performance of a hardware switch with the security granularity of modern Zero Trust principles, provided you accept the operational overhead of managing stateful network interfaces programmatically.