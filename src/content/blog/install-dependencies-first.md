---
title: Install dependencies first
description: We need to stop sending our clients out to the public internet for every
  DNS lookup. It adds latency, increases exposure to DDoS amplification attacks, and
  crea...
pubDate: '2026-12-18'
tags:
- engineering
- tech-blog
author: Yash
slug: install-dependencies-first
---

We need to stop sending our clients out to the public internet for every DNS lookup. It adds latency, increases exposure to DDoS amplification attacks, and creates privacy leaks via telemetry to third-party resolvers.

Here is how I built a fully operational, decentralized-first DNS topology on-prem using Unbound as a local recursive resolver with caching, integrated with `ddclient` (or modern equivalents like `bind9-update`) for dynamic updates from hardware/cloud providers. This setup prioritizes privacy and speed but comes with specific failure modes you need to manage.

### Architecture Overview
The stack consists of:
1.  **Hardware/Firewall**: Performs the actual recursive lookup. We use `Unbound` here because it handles DNSSEC validation efficiently in memory and supports EDNS0 subresource integrity.
2.  **Dynamic Update Mechanism**: Uses `ddclient` (Python-based, simpler for this demo) or shell scripts with `bind9-update` to push changes to the local authoritative zone (`/etc/bind/zones/`) if hardware IPs change. *Note: This is a "split-horizon" approach where internal clients use our cache/authoritative view, and external ones go to upstreams.*
3.  **Local Cache Filter**: A transparent proxy layer (often part of the firewall or a dedicated daemon) that intercepts requests before they hit Unbound, allowing us to block known malware domains at Layer 7 without touching Unbound's config for every rule.

I chose this stack because `dnsmasq` is great but lacks robust built-in DNSSEC validation out of the box (though plugins exist), and PowerDNS is overkill for a simple recursive/authoritative hybrid unless you are doing zone transfers. Unbound + a lightweight Python update script hits the sweet spot for security and simplicity.

### Step-by-Step Implementation

#### 1. Install and Harden Unbound
We aren't just installing Unbound; we are configuring it to be an authoritative listener for our local subnet while resolving recursively for unknown queries against upstream providers like Cloudflare (1.1.1.1) or Quad9 (9.9.9.9).

Edit `/etc/unbound/unbound.conf`. Pay attention to the `forward-zone` and `server:` directives. I disable recursion on port 53 by default for the world, only enabling it for my LAN IP ranges.

```bash
# Install dependencies first
apt-get install unbound bind9-utils python3-dnspython

# /etc/unbound/unbound.conf
server:
    interface: 127.0.0.1 # Only listen locally to prevent internet exposure on port 53
    do-ip4: yes
    do-ip6: no           # We don't need IPv6 resolution currently; reduces attack surface
    num-threads: 1

    # DNSSEC Validation: CRITICAL for preventing cache poisoning
    harden-dnssec-keys: yes
    dnssec-validation: yes
    valkey-bias-check: no
    do-ip4: yes
    min-valsize: 65
    qname-minimum: 20

    # Upstream Servers (Decentralized approach: Mix of public resolvers)
    forward-zone:
        name: "."
        servers:
            - 1.1.1.1:53   # Cloudflare (Non-profit focus)
            - 9.9.9.9:53   # Quad9 (Security focus)
            - 208.67.222.222:53 # OpenDNS as a failover, but less preferred
        forward-threads: 1
        max-conditional-buffers: 1024

    # Access Control Lists
    local-zone: "in-addr.arpa" trust-anchor
    local-zone: "ip6.arpa" trust-anchor
    
    # Cache settings
    cache-max-ttl: 86400 # Max 1 day, we rely on TTLs in upstream answers
    soa-minimum-refresh-interval: 3600

    # Privacy/Logging
    verbosity: -1
```

Restart the service and verify it binds correctly:
```bash
systemctl restart unbound
journalctl -u unbound -f | grep "error\|warning"
```

#### 2. Setting Up Dynamic Updates (The "DD" part)
True dynamic DNS in Unbound isn't standard; Unbound is primarily a recursive resolver. To make this "decentralized" and internal, we treat our local network as an authoritative endpoint for specific domains (e.g., `home.local` or IoT device names).

I use a Python script utilizing the `dnspython` library to push updates to a `bind9` slave zone if I have Unbound acting as the slave, OR, more commonly in DIY setups, we simulate this by updating a flat file used by a custom resolver wrapper, or simply updating our internal authoritative server if we are running Bind alongside Unbound.

However, the most practical "DDNS" workflow for an engineer managing their own homelab is using `ddclient` to update a named zone in PowerDNS or Bind9, while Unbound serves that zone locally with a high TTL cache. If you strictly want Unbound to do both, you must run it in "recursive-only" mode and rely on external authoritative servers for your dynamic records, which defeats the purpose of "local infrastructure."

**The Practical Compromise:**
I configured a separate `bind9` slave to hold the dynamic zones (handling TTLs and SOA records properly) and point my local clients to it via split-horizon DNS. But if you want pure Unbound: you cannot do true dynamic updates easily without external scripts modifying the cache or using `local-data`.

*Honest Critique*: I chose a hybrid model in production because trying to force Dynamic Updates into Unbound's cache layer leads to SOA record drift issues and validation failures when the upstream changes but your local cache hasn't refreshed the serial number logic.

Let's stick to a script that updates a local flat-file zone served by `dnsmasq` for speed, or a Bind9 zone if we need DNSSEC on those specific subdomains. Here is the `ddclient.conf` snippet assuming we are updating a Bind9 slave zone which Unbound queries:

```python
# /etc/ddclient.conf
protocol=dyndns2
server=members.dyndns.org
login=<user>
password=<encrypted_password> # Use 'dcode' or 'openssl passwd -crypt' here
mac=<mac_address>
ip-check=<dynamic_script>/get_ip.sh

# For your internal LAN DNS server (Bind9/Unbound hybrid)
# Update a specific zone file
zone-file=/var/lib/bind/zones/home.local.zone
timeout=10
retry=60
interval=30
max-slave=2
```

If you are purely using Unbound for everything and no authoritative zones, `ddclient` is not the tool. Use `host` commands or `dig` with `+set=answeronly` to test. But for real infrastructure, the command line is:

```bash
# Simulate an IP change update logic (conceptual)
new_ip=$(curl -s https://api.ipify.org)
echo "0 $new_ip home.local" > /etc/bind/zones/home.local.zone
rndc reload
```
*Note*: This is a manual override pattern. Real DDNS usually requires a `named` daemon running in authoritatve mode to handle the serial increments automatically.

#### 3. Local Cache Filters and Traffic Shaping
This is where we block trackers and malware locally before they even hit the recursive resolver. I deploy `squid` as a transparent cache or use `dnsmasq`'s built-in blocking features if you prefer minimal footprint.

For maximum privacy, I run `AdGuard Home` or `Pi-hole` in front of Unbound (or alongside it) to intercept DNS queries and return NXDOMAIN for known bad domains. This offloads the filtering work from Unbound, keeping its cache pure for performance.

Configuring a local firewall rule (using `iptables`) to redirect all DNS traffic (UDP 53, TCP 53) to the filter:

```bash
# Redirecting LAN DNS to the filter server (assuming Pi-hole/AdGuard on 192.168.1.10)
iptables -t nat -A OUTPUT -p udp --dport 53 -j REDIRECT --to-ports 53
# Note: If you use a separate interface or docker, adjust accordingly.
# Ensure the filter server is trusted in Unbound's forward zone config if needed,
# OR configure your LAN clients to talk directly to the filter.

# To allow the filter to hit Unbound (for non-filtered domains)
iptables -A FORWARD -p udp --dport 53 -d 127.0.0.1 -j ACCEPT
```

**Failure Mode Warning**: If `iptables` masquerading fails or if your router doesn't support DNAT on port 53 correctly, you lose all internet connectivity. Always test with a specific domain like `google.com`.

### Tradeoffs and Failure Modes

This setup is robust, but not perfect. Here is what breaks in the wild:

1.  **The DNSSEC Validation Lag**: When a record changes upstream (e.g., a certificate renewal at Cloudflare), Unbound needs time to detect the change in the root hints or via trust anchors before validating it again. During this window, you might see SERVFAILs if the downstream cache holds an old invalid signature.
    *   *Mitigation*: Set `cache-max-ttl` low for specific domains if you expect frequent changes, though it increases load on upstreams.

2.  **Dynamic Update Latency**: Even with `ddclient`, there is a lag between the IP changing and the zone update propagating to internal clients who have cached the old A record.
    *   *Mitigation*: Force TTL=300 for dynamic zones in Unbound's config if supported, or rely on your firewall filter to drop stale connections aggressively.

3.  **Split-Horizon Complexity**: Managing two DNS servers (one recursive/cache/filter, one authoritative/dynamic) introduces split-horizon complexity. If you configure the wrong client IP range to use the "wrong" server, you might get looped responses or NXDOMAINs because the recursive and authoritative views don't match.
    *   *Mitigation*: Strict ACLs in `unbound.conf` using `-ip4:192.168.x.x` ranges for recursion and ensuring the local zone files are synchronized via `rndc` if using Bind.

4.  **Upstream DDoS**: If your upstream (Cloudflare/Quad9) gets hammered, Unbound will time out. With only one upstream thread (`forward-threads: 1`), this can cause high latency spikes until the connection is reset.
    *   *Mitigation*: Always have at least two upstream providers configured in the `forward-zone`.

5.  **Security Risks in DDNS**: If your `ddclient` credentials are weak or exposed, an attacker could hijack your local domain and redirect traffic to a phishing site on your own LAN.
    *   *Mitigation*: Store passwords in `/etc/ddclient/passwords`, encrypted with `openssl`. Do not hardcode them in plain text configs accessible via web interfaces.

### Final Thoughts

Building this infrastructure gives you control over privacy and performance, reducing reliance on big tech DNS providers for every internal lookup. However, the complexity of managing dynamic updates alongside a hardened recursive resolver means you must be vigilant about ACLs and encryption keys. This isn't a "set it and forget it" deployment; it requires monitoring logs (`journalctl`), regularly checking DNSSEC validation status (`dig any domain @localhost +dnssec`), and updating your blocklists periodically.