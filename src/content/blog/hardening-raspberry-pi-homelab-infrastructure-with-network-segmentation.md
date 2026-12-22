---
title: Hardening Raspberry Pi Homelab Infrastructure with Network Segmentatio
description: '# Hardening Raspberry Pi Homelab Infrastructure with Network Segmentation...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-raspberry-pi-homelab-infrastructure-with-network-segmentation
---

# Hardening Raspberry Pi Homelab Infrastructure with Network Segmentation

Running multiple RPi Zero or 4 units in a homelab is great for cost-efficiency, but it introduces significant surface area. If your DNS resolver gets hit with malware because one Pi was compromised via an unpatched SSH exploit, you want that outbreak contained to just that subnet. Physical VLANs are overkill for small setups; software-defined networking (SDN) is the pragmatic path.

Below are three implementation paths based on your host hardware constraints. I will skip the theoretical benefits and focus on what actually runs in production today.

### Architecture Decision: Control Plane vs. Data Plane
Before writing a single command, decide where your control plane lives.
1.  **Host-based (iptables/nftables + ebtables):** Best if your main host is Linux-only and you don't need Windows VMs. Zero dependencies.
2.  **Open vSwitch (OVS) with OVSDB:** Best for hybrid environments or if you plan to run OpenStack later.
3.  **Pi-hole/Dnsmasq + Firewall rules:** The "lazy" but effective approach if you already have a centralized DNS/filtering instance.

*My recommendation:* Start with Host-based `nftables` (the modern successor to iptables) on your main host. It handles L2 isolation via bridge filtering and L3/L4 policies natively without the overhead of OVS.

---

### Implementation Path 1: Linux Host using Nf_tables and Bridge Filtering
This assumes you have a standard Debian/Ubuntu/Raspberry OS host running `systemd` and `netfilter`.

#### Step 1: Create Logical Interfaces and Bridges
We do not create physical switch ports for VLANs; we create logical interfaces on the host that map to bridge memberships.

```bash
# Create VLAN sub-interfaces on your primary eth0 (e.g., eth0@10 = Management, eth0@20 = Internal)
ip link add link eth0 name eth0.10 type vlan id 10
ip link add link eth0 name eth0.20 type vlan id 20

# Create bridges for each segment
ip link add name br-mgmt type bridge
ip link add name br-lab type bridge

# Bring them up and assign IPs (static for now, avoid DHCP conflicts)
ip link set dev eth0.10 up
ip link set dev eth0.20 up
ip addr add 192.168.10.1/24 dev eth0.10
ip addr add 192.168.20.1/24 dev eth0.20

# Attach VLAN interfaces to bridges (Enable L2 isolation)
brctl addif br-mgmt eth0.10
brctl addif br-lab eth0.20
ip link set dev eth0.10 master br-mgmt
ip link set dev eth0.20 master br-lab
```

**Critical Check:** Ensure your PIs connect via the physical switch port corresponding to the VLAN ID you intend to use, or configure trunking if using a managed switch. If using an unmanaged consumer switch (like cheap TP-Link), you must plug them into different ports that have been configured for access mode, or rely on `macvlan`/`veth` pairs which complicate DHCP. **Stick to VLAN tagging with the upstream switch.**

#### Step 2: Configure Nf_tables Ruleset
The real hardening happens here. We use `nftables` because it handles bridge filtering (`meta bridge ifname`) cleanly.

Save this to `/etc/nftables.conf`. Note the explicit "forward" chain rules which provide L3 isolation.

```nft
table inet filter {
    chain input {
        # Allow established/related
        ct state established,related accept
        
        # Security baseline: Only allow ICMP ping to diagnostics
        icmp type echo-request reject reason "ping-only"
        
        # Drop everything else inbound
        drop
    }

    chain forward {
        # Segment Isolation Logic: PIs in 'lab' (eth0.20) cannot talk to Mgmt (eth0.10)
        # unless explicitly allowed (e.g., for Pi-hole upstream).
        
        ip saddr 192.168.10.0/24 ip daddr 192.168.10.1 goto accept # Allow Mgmt to itself
        
        # STRICT ISOLATION: Drop traffic between segments
        meta iifname "br-mgmt" oifname "br-lab" drop
        meta iifname "br-lab" oifname "br-mgmt" drop
        
        ct state established,related accept
        icmp type echo-request accept # Allow ping between same subnet
        tcp dport 22 ip saddr != 192.168.10.0/24 & ip daddr != 192.168.10.1 drop
        
        # If you have a Pi-hole on the Mgmt network, allow Lab to reach it for DNS
        meta iifname "br-lab" oifname "br-mgmt" tcp dport 53 accept 
        ip saddr 192.168.20.0/24 ip daddr 192.168.10.x tcp dport 53 accept

        drop
    }

    chain output {
        # Allow host to talk to its own segments
        oifname "lo" accept
        oifname "eth0.10" accept
        oifname "eth0.20" accept
        
        # Block host from initiating connections to sensitive ports on lab segment?
        # Optional policy: restrict specific outgoing ports if needed.
    }
}
```

Apply the config:
```bash
nft -f /etc/nftables.conf flush
nft -f /etc/nftables.conf list
systemctl enable nftables
systemctl start nftables
```

#### Step 3: DHCP Scoping via dnsmasq (or `dhcpcd`)
Do not use a single DHCP server for all VLANs unless you want massive broadcast storms if the lease daemon crashes. It is cleaner to scope your main router/firewall or run separate `dnsmasq` instances if you are advanced, but usually, one `dnsmasq` with per-interface config works fine.

Add this block to `/etc/dnsmasq.conf`:
```text
interface=eth0.10
dhcp-range=192.168.10.50,192.168.10.150,12h
dhcp-option=3,192.168.10.1
dhcp-option=6,8.8.8.8

interface=eth0.20
dhcp-range=192.168.20.50,192.168.20.150,12h
dhcp-option=3,192.168.20.1
# If you have a local Pi-hole on 10.x, override DNS here:
dhcp-option=6,192.168.10.10
```

Restart dnsmasq: `systemctl restart dnsmasq`.

---

### Failure Modes and Critiques (The "Honest" Section)

**1. The "One Bad Day" Single Point of Failure**
*Issue:* This entire setup resides on one host. If your main Pi 4 kernel panics, you lose all segmentation immediately.
*Mitigation:* Run `keepalived` between two physical NICs if your router allows BFD, or simply accept the risk for a homelab. Don't bother with HA for a $150 setup unless you have enterprise SLAs.

**2. The NAT Hairpinning Trap**
*Issue:* If you place this host behind a residential ISP router (CGNAT), your internal segmentation breaks for external services. PIs trying to fetch updates might fail if the upstream router does not handle asymmetric routing correctly with your specific `iptables` rules.
*Fix:* Ensure your NAT table (`nat` in `nftables`) has `MASQUERADE` rules defined *before* the bridge filters if traffic is leaving the host physically but logically routed elsewhere.

**3. DHCP Storms on Layer 2**
*Issue:* By default, Linux bridges forward multicast/broadcast (ARP requests) freely. If a misconfigured Pi starts broadcasting excessive packets, your other Pi's will hang.
*Critique:* The `brmf` module or explicit bridge filtering rules (`type filter`) are often ignored. I explicitly set `bridge forward-delay 0` and ensure no rogue bridges exist.

**4. Wi-Fi Isolation Issues**
*Issue:* If you plug PIs directly into the host's WiFi (using `wlan0`), segmentation is messy because wireless clients share a single SSID/broadcast domain usually.
*Solution:* Always use Ethernet backhaul. If you must use WiFi, put all AP clients on one VLAN and keep management off WiFi, or set up separate Access Points with 802.1X (too complex for homelab).

**5. The "Root" Misconfiguration Risk**
*Issue:* In my own testing, I once forgot to reload `nftables` after editing the file, leaving an old insecure ruleset active while a new one was queued. Always use `nft list tables` before applying. Also, ensure `firewalld` is stopped if using raw `nftables`; running both causes stateful conflicts and drops legitimate traffic.

### Final Thoughts on Tooling

Don't install `ovs-controller` or `vxlan` unless you specifically need them for cloud-like scaling. Over-engineering leads to 30-minute debugging sessions where you can't ping your own VM because the kernel module isn't loaded correctly.

For a Raspberry Pi cluster:
1.  **OS:** Raspberry OS Lite (no GUI, less attack surface).
2.  **Network:** Host-based `nftables` with VLAN tagging.
3.  **Management:** Use SSH key-only access; disable password auth on all interfaces except the management VLAN (`10`).

If you find yourself needing dynamic IP allocation across dozens of PIs without a complex router, consider moving the DHCP/DNS logic to a dedicated Pi running `dnsmasq` in a privileged container (Docker/Podman) mounted as a bridge service. But start simple: Static IPs for servers, DHCP for IoT/Garbage bins, strict firewall rules between them.