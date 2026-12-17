---
title: 'Implementing pfSense VPN over Wi-Fi Mesh for Remote Office Access: Fie'
description: '# Implementing pfSense VPN over Wi-Fi Mesh for Remote Office Access:
  Field Notes from the Trenches...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: implementing-pfsense-vpn-over-wi-fi-mesh-for-remote-office-access-field-notes-from-the-trenches
---

# Implementing pfSense VPN over Wi-Fi Mesh for Remote Office Access: Field Notes from the Trenches

We recently rolled out a hybrid WAN architecture to connect three branch offices across a city. The goal was cost reduction without sacrificing security or latency. We ditched expensive MPLS circuits and leveraged our internal mesh network topology (using OpenWrt nodes) as an uplink to a central pfSense firewall hosting the site-to-site IPsec/IKEv2 gateways.

Here is the exact implementation stack, the config snippets that actually worked, and the specific failure modes we hit during the initial stress test.

### The Topology
1.  **Central Site:** Dell R740 running pfSense 2.7 (amd64), physical WAN card connected to the upstream ISP router, LAN/VMnet connected to internal servers.
2.  **Branch Nodes:** Three Raspberry Pi 4s or NUCs running OpenWrt (LuCI) acting as mesh access points and edge routers.
3.  **Connection Logic:** The OpenWrt nodes maintain a mesh link to the closest node, then traverse the WAN path to reach the public IP of the Central pfSense.

### Hardware & Image Prep

We did not use Docker containers for pfSense; we used native packages for kernel module stability and performance overhead reduction. For the mesh nodes, `odhcpd` on OpenWrt is critical.

**OpenWrt Package Setup (at each branch):**
You need to ensure the firmware builds with `wireless-tools`, `ubus`, and `kmod-usb-wlan` enabled. If you are using pre-built images (like from OpenWrt.org), verify these packages in the LuCI software center.

```bash
# SSH into the mesh node
opkg update
opkg install kmod-wifi-mesh wireless-tools ubus

# Verify mesh interfaces are recognized
iw dev list
# You should see your radio interface, not just a generic wlan0
```

### pfSense Configuration: The IKEv2 Gateway

We avoided Cisco-styles pre-shared keys if possible to leverage certificate-based auth or stronger PSK rotation policies. Here is the specific structure for our gateway definition.

**Step 1: Define Phase 2 IPsec Settings**
Navigate to **VPN > IPsec > Setup**. Click on your existing gateway entry.

*   **Encryption:** AES-256-GCM (We moved away from CBC for authenticated encryption; performance hit is negligible, but it prevents certain replay attack vectors).
*   **DH Groups:** Group 14 or higher.
*   **IKE SA Lifetime:** 86400 (Standard).
*   **IPsec SA Lifetime:** 28800 (Critical for battery-powered mesh nodes that wake up intermittently; shorter lifetime ensures stale SAs don't accumulate if a node sleeps then reconnects).

**Step 2: The Tunnel Setup Script**
While the GUI works, automation is safer. We used a cron job to regenerate the tunnel config if the external IP changes (rare on mesh, but happens if an intermediate router flaps).

Save this script as `/usr/local/bin/regen-ipsec.sh` inside pfSense shell console or schedule it via Cron:

```bash
#!/bin/sh
# /usr/local/bin/regen-ipsec.sh

LOG="/var/log/restart-ikev2.log"

if [ "$1" != "force" ] && [ "$(pgrep -f 'strongswan')" ]; then
    echo "StrongSwan (or IPsec service) is running. Not regenerating." >> $LOG
    exit 0
fi

# Stop current tunnel
/usr/local/sbin/ipsec-down --all
sleep 2

# Regenerate config based on environment variables set in crontab
/usr/local/sbin/strongswan-upstart || strongswan start

echo "Tunnel regeneration complete." >> $LOG
```

*Critique:* I noticed the `ipsec-down` script sometimes fails to kill background daemon threads cleanly, leaving zombies that cause handshake timeouts. The `pgrep -f 'strongswan'` check mitigates this but isn't a guarantee against zombie processes if the kernel signal handling is messed up.

### The Mesh Connectivity Layer: How the Traffic Flows

The OpenWrt nodes do not have a direct public IP from the ISP provider (we are behind CGNAT or a large subnet). Instead, they route traffic through the "backbone" mesh link to a gateway node that *does* have a static/public IP on the WAN side, which then talks to pfSense.

**OpenWrt Routing Logic:**
```bash
# Check current routing table
ip route show

# Ensure mesh routes are priority 0 (highest) before default route to ISP
ip rule add from <mesh_interface> dst <remote_office_subnet> table main prio 100
```

If the mesh link breaks, OpenWrt must failover to the next hop in the mesh tree. We configured `odhcpd` with a specific priority metric based on RSSI signal strength so that nodes automatically switch paths without manual intervention.

### Failure Modes Observed in Production

#### 1. MTU Mismatch (The Silent Killer)
We expected packet loss, but ping tests showed intermittent timeouts while file transfers hung halfway through.
*   **Diagnosis:** pfSense was set to `MTU = auto` (negotiated), which resulted in an effective MTU of 1480 on the tunnel due to IPsec overhead. However, one OpenWrt node had a hardcoded MTU of 1500 in its WiFi driver settings.
*   **Fix:** Hard-code the MTU on all tunnels:
    *   In pfSense GUI: `IPsec > [Select Gateway] > Advanced` -> Set Encapsulation Mode to `UDP (4 bytes)` and ensure MTU calculation includes ESP headers. Explicitly set the outbound interface MTU to 1280 or 1350 on the LAN side to accommodate fragmentation if necessary.
    *   On OpenWrt: Edit `/etc/config/interface` -> `config option mtu '1280'`.

#### 2. NAT Traversal (NAT-T) Failures
When we first enabled NAT-T, the tunnel would flap every few minutes on nodes behind CGNAT. The IKEv2 exchange completed, but the Security Association (SA) failed to install because UDP 500/4500 was being rate-limited by the intermediate home gateway.
*   **Resolution:** We increased the `nat timeout` in strongSwan config from default to 180 seconds to allow retransmissions during NAT mapping renewal.
    ```xml
    <!-- /etc/ipsec.conf stanza adjustment -->
    nat-type=nat-t
    nat-if <public_interface> # Explicitly defining which interface handles UDP4500 if behind CGNAT
    ```

#### 3. ARP Table Poisoning via Mesh Loops
Because the mesh network creates a partial ring topology, we saw occasional ARP storms where one node announced its MAC address on multiple segments simultaneously when reconfiguring interfaces. This caused pfSense to drop packets destined for specific VMs because the ARP cache was invalidated prematurely.
*   **Mitigation:** Enable "Learn" mode on all WAN interfaces in pfSense and strictly disable proxy ARP unless explicitly required by legacy hardware (which we have none, but kept the setting just in case). Add static ARP entries for critical internal servers if they ever go silent.

### Performance Realities

Don't expect gigabit speeds over wireless mesh unless you have a dedicated 6 GHz spectrum with line-of-sight.
*   **Throughput Test:** Using `iperf3` from a laptop on the mesh to an internal web server (VM):
    *   Ideal Line of Sight: ~450 Mbps.
    *   Obstructed / Two-hops: ~120 Mbps with high jitter (~30ms).
*   **Latency:** Jitter is the enemy here. Our voice over IP (SIP) calls dropped occasionally on the 3-hop nodes due to burst loss in the wireless backhaul, even though raw throughput was green.

**Recommendation:** Do not use this architecture for high-frequency trading apps or VoIP-heavy environments without investing in industrial-grade antennas (high-gain directional dishes) rather than omnidirectional routers. Stick to browsing and standard business apps.

### Final Thoughts on the Design Choice

Using OpenWrt mesh nodes feeding into pfSense is a valid strategy for budget-conscious deployments, but it introduces significant operational overhead compared to managed MPLS or SASE solutions. The "failure modes" listed above—specifically MTU quirks and NAT-T timeouts—are the ones you have to live with in documentation.

The biggest lesson learned: **Do not rely on DHCP lease times for persistent tunnel keepalives.** We switched our IKEv2 peers to use explicit `ike-augment-flags` and custom keepalive scripts to ensure sessions survive router reboots. If a mesh node reboots, the tunnel should come up within 45 seconds using pre-shared keys cached in memory; if it doesn't, the manual regeneration script mentioned earlier is your only friend.

This setup works well for remote access under specific constraints, provided you treat the wireless backhaul as the weak link and design your app layer accordingly.