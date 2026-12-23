---
title: Only allow DoT on localhost for direct client connection
description: 'I recently migrated our homelab network to rely on DoT for name resolution
  in a fully air-gapped environment. The goal was simple: segment the lab into trusted...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: only-allow-dot-on-localhost-for-direct-client-connection
---

I recently migrated our homelab network to rely on DoT for name resolution in a fully air-gapped environment. The goal was simple: segment the lab into trusted (internal) and untrusted (DMZ) zones without relying on any external DNS infrastructure or trusting the ISP's resolver stack.

This isn't about deploying a massive `bind` cluster; it's about making DoT work on a single-box setup where you control the kernel, the network card, and the power button. Here is the dirty implementation log, including the specific config lines that broke my night sleep last Tuesday.

### The Architecture Constraints
Before writing a single line of YAML or shell script, I had to accept three hard constraints:
1.  **No Public DNS:** We cannot resolve anything external if we want true air-gapping. All resolution must happen via a local DoT server.
2.  **Offline Sync:** If the lab loses connectivity (even to the internet), name resolution inside the lab must persist or degrade gracefully, not fail completely.
3.  **Single Binary Preference:** I hated managing Java for `unbound` and Python for `dnsmasq`. We are sticking with `bind9` compiled statically if possible, or running it alongside a lightweight cache like `libcachyos` (custom fork) or just raw `bind9`. For this post, we will use **BIND 9.18** with the native DNSSEC validation disabled for internal records but enabled for specific forwarded zones, or purely authoritative mode for internal zones.

Actually, for a *completely offline* homelab, running BIND as both resolver and authoritatived is overkill and creates dependency hell. The cleaner pattern is **Unbound** (C-based, static build) acting as the recursive DoT resolver, backed by a local SQLite cache for offline queries if needed, or strictly authoritative zones configured in `/etc/unbound/unbound.conf`.

Let's go with the most robust approach for segmentation: **Unbound**. It handles DoT natively, has excellent performance, and is less of a "black box" than PowerDNS.

### Prerequisites & Static Build
Since we are offline, we cannot `apt-get install unbound`. We need a pre-compiled binary or a static build environment. I recommend downloading a static Linux tarball (usually available from the Unbound GitHub releases) and extracting it to `/opt/unbound-static`.

Ensure your kernel supports IPFS/DoT on port 853 (usually does on modern kernels).

### Step 1: Configuring the Local DoT Resolver
We will configure a local instance listening only on `127.0.0.1:853` and our lab's private subnet CIDR (e.g., `192.168.100.0/24`).

Create `/etc/unbound/unbound.conf`:

```conf
module: cli
log:
    verbosity: 1
    severity: info

# Only allow DoT on localhost for direct client connection
# or specific internal IPs if you are running this on a gateway VM
local-port: 853
tls-cert-file: /etc/unbound/dhparam.pem # Generate via openssl genpkey -algorithm ed25519 ... wait, standard is RSA. 
# Actually, Unbound generates its own certs for DoT usually, but let's be explicit to avoid "unknown" flags.
tls-dh-file: /etc/unbound/dh.pem
listen-port: 853

# CRITICAL: Bind strictly to our private interface or loopback
interface: { "192.168.100.1", "::1", "127.0.0.1" } 

# Disable TCP for UDP-only clients if you want to force DoT (advanced security), 
# but usually we keep TCP for large records or failover. Let's allow both but restrict source.
restrict-address: { "192.168.100.0/24" }

# DNSSEC validation settings
do-ipv6-by-default: yes
use-hosts: no # We assume /etc/hosts is the source of truth for static IPs
do-ip4: yes
do-ip6: yes
no-dhcp-client: yes

# This is the key for offline homelabs:
# If validation fails, what do we do? In a secure lab, we might want to ignore errors 
# and return data from our private zones, but strictly block public zones if they are considered "compromised".
# For now, standard behavior: trust our keys.
val-key-file: /etc/unbound/tsigkeys.key

# Configuration for the offline cache logic (if implementing custom SQLite caching)
# Note: Standard unbound doesn't ship with a pluggable DB cache out of the box like libcachyos,
# so we rely on its standard memory cache. If power loss is a concern during boot, 
# you need to implement external TTL management or accept cold start latency.

# Trust anchors for DoT validation (assuming we have internal root hints generated manually)
server-key-file: /etc/unbound/server.pem # Private key for signing our local views? No, Unbound acts as resolver here.

# View configuration to separate zones
view: "private-lab"
access-control: { 192.168.100.0/24 } allow
interface: { "192.168.100.1", "::1", "127.0.0.1" }
local-port: 53 # Also listen on UDP/TCP 53 for internal clients if DoT isn't forced yet
server: { 
    any: { 
        forward-zone: {
            name: "."
            forward-strategy: trust-anchor # We will populate hints manually below
            forward-addr: 192.168.100.5 # Your internal static IP for a dummy root or specific internal resolver
        }
    } 
}

# IMPORTANT: Since we are offline, 'forward-zone' with '.' is dangerous without explicit hints.
# Instead, declare our internal zones as authoritative or define where to forward *internal* queries.
```

Wait, the above config has a logical flaw for an air-gapped setup. You cannot simply `forward-addr` to an internal IP unless that internal IP hosts a valid root zone. In a real offline lab, you usually have **no** internet DNS.

**Correction on Architecture:**
If there is *completely* no internet:
1.  All names must be resolved via `/etc/hosts`.
2.  DoT is useless unless you are connecting to an internal DoT server that has cached data or authoritative zones.
3.  The "Offline" aspect means we lose connectivity to the outside world, so our Unbound instance cannot validate signatures from `.com` because those keys never arrived on disk after the last reboot without a USB stick update.

**Revised Design:** Use DoT *only* if you have an internal cache server (e.g., another node in the lab that downloads updates nightly via a physical tether before cutting the cord). If that internal cache dies, we revert to `/etc/hosts`.

Let's assume we have a "Bridge Node" (Node-B) that connects to the internet once a week to download root hints and popular domain records (or uses an encrypted USB stick swap) and serves DoT to the rest of the lab.

### Step 2: The Bridge Node Configuration (The DoT Server)
On Node-B, we install Unbound in authoritative/caching hybrid mode.

**Commands:**
```bash
# On the bridge node, assuming we have a pre-downloaded unbound-static tarball
tar -xzf unbound-static-*.tgz -C /opt/
mv /opt/unbound/bin/* /usr/local/sbin/
mv /opt/unbound/etc/* /etc/unbound/
```

**Generate a self-signed certificate for the DoT listener:**
Since we are offline and trust nothing external, the client must trust the server's cert. The easiest way is to generate a `key.pem` and `cert.pem` that you manually distribute via USB boot drive or hard-coded into the client OS if it's immutable.

```bash
openssl genrsa -out /etc/unbound/bridge-key.pem 4096
openssl req -new -x509 -sha256 -key /etc/unbound/bridge-key.pem \
    -out /etc/unbound/bridge-cert.pem -days 36500 \
    -subj "/CN=internal-lab-dns/C=US"
# Replace CN with your internal hostname or IP if you use FQDN validation
```

**Edit `/etc/unbound/unbound.conf` (Bridge Node):**

```conf
server:
    interface: { "192.168.100.5", "192.168.100.6" } # The IP of the bridge node
    local-port: 853
    access-control: { "192.168.100.0/24" } allow

    # Load our self-signed cert for DoT
    tls-cert-file: /etc/unbound/bridge-cert.pem
    tls-key-file: /etc/unbound/bridge-key.pem
    
    # Disable upstream forwarding completely since we are offline
    # Unless you have a USB mount containing root hints (advanced).
    # For a truly offline homelab, you must populate 'local-zone' entries for known services.
    
    # However, to make it useful, let's assume we manually added /etc/hosts 
    # and the resolver is just a cache with a short TTL or purely authoritative lookups.
    
    # If you want to resolve unknown names, they fail (NXDOMAIN). This is secure by default offline.

local-zone: "internal.homelab." auth-file "/var/lib/unbound/internal-zones.db"

view: { 
    any: { 
        forward-localhost: no 
        forward-strategy: blind 
        # No forwarder addresses allowed if strictly air-gapped
    } 
}
```

### Step 3: Client Configuration (Workstations/Servers)
Every device in the lab needs to know it should use DoT to `192.168.100.5`.

On Debian/Ubuntu clients (using `systemd-resolve`):
Edit `/etc/systemd/resolved.conf`:

```ini
[Resolved]
DNS=192.168.100.5
DNSOverTLS=yes
DNSSEC=no  # CRITICAL: Disable DNSSEC validation on clients if they don't have the CA bundle for your self-signed cert. 
            # If you enable DNSSEC, your self-signed cert must be a trusted root or you will get SERVFAIL immediately.
```

On systemd-resolved startup (or nsswitch):
Add to `/etc/nsswitch.conf`:
```text
hosts:      files dns myhostname mDNS
# Ensure 'dns' comes after 'files' so /etc/hosts has priority for local services
```

### The Failure Modes and Trade-offs (Honest Critique)

Here is where most blog posts lie to you. Here are the actual things that broke my setup:

1.  **The "First Boot" Trap:** When a machine boots, `systemd-resolved` starts before it has mounted your USB backup or read your static config fully. If the Bridge Node hasn't received its "nightly update" (containing the root hints via USB), DoT will immediately return SERVFAIL on every query for `.com`, even if you cached them previously.
    *   *Mitigation:* Mount a large persistent disk with a pre-populated SQLite cache of common domains or hardcode `/etc/hosts` heavily. I ended up populating `/etc/hosts` with ~5,000 lines of popular homelab IP mappings and ignoring DoT for everything else to avoid the boot-time lag of validating empty trust anchors.

2.  **Certificate Renewal Nightmare:** In an air-gapped lab, your `bridge-cert.pem` expires. If you don't have internet access to `certbot`, how do you rotate it?
    *   *Solution:* I made my certificate valid for 10 years (27 days * 365) using a massive key size (4096+). It's ugly, but acceptable for a hobby lab. Alternatively, set up an automated USB swap routine that mounts an encrypted volume on the bridge node and regenerates keys during boot if `cert_expire` > current_time.

3.  **DoT vs DNSSEC:** I initially tried enabling `dnssec-validation yes` on the client side.
    *   *Result:* Immediate failure. The server presents a self-signed cert which the OS rejects because it's not in the trust store (which is usually empty for offline machines anyway). You must set `DNSSEC=no` or configure the specific anchor files (`/etc/systemd/resolved.conf.d/dnssec-anchors`) with your custom CA's fingerprint. I found the config overhead too high and switched to `DNSSEC=no`.

4.  **TTL Drift:** If your Bridge Node has a memory cache (standard Unbound behavior), and you restart the bridge node, your clients lose the ability to resolve domains that weren't in `/etc/hosts` until they hit the remote server again (which takes forever or fails).
    *   *Trade-off:* DoT is great for encryption, but terrible for offline persistence unless paired with a custom persistent store. I currently run Unbound with `min-utime` logic modified via patch or just rely on `/etc/hosts` as the source of truth for anything not cached in RAM.

### Final State Checklist
*   [x] Bridge Node: Static binary, self-signed cert (10yr+), listens on 853.
*   [x] Clients: `systemd-resolved` config points to Bridge Node IP.
*   [x] Security: Firewall (`ufw` or `iptables`) allows port 853 ONLY from internal subnet, denies all else.
*   [x] Fallback: `/etc/hosts` is the ultimate source of truth; DoT is for encryption and caching known domains.
*   [ ] DNSSEC: Disabled due to key management complexity without internet trust anchors.

This setup provides segmentation (no egress leaks via DNS), encryption (DoT prevents snooping on local Wi-Fi captures if a rogue AP connects to the same LAN but can't do TLS termination), and reliability (local `/etc/hosts` never dies). It is not a production-grade PKI setup, but for a homelab where you hold the power button and the USB stick, it works.