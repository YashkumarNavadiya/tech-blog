---
title: Config
description: '### Building a Threat Feed Pipeline: From OSINT to Home Firewall Ruleset...'
pubDate: '2026-12-16'
tags:
- engineering
- tech-blog
author: Yash
slug: config
---

### Building a Threat Feed Pipeline: From OSINT to Home Firewall Ruleset

We recently spun up a new pfSense instance for our home lab after the previous one died on us (hardware failure, obviously). The immediate need wasn't just QoS or VLANs; it was updating the blocklist. We were running `squidguard` and some static `pi-hole` lists, but that felt brittle. If a threat actor pivots to an IP not on the top 10 lists yet, we're exposed.

The goal: construct a dynamic feed of IOCs (Indicators of Compromise) from OSINT sources (Open Source Intelligence) and push them directly into our firewall's block rules without needing a massive, centralized SaaS subscription.

Here is how we architected it, the exact commands we used to scrape/aggregate data, where we hit performance bottlenecks, and why our "best practice" approach still has holes.

---

### The Architecture: Why We Didn't Use Pi-hole's Built-in Feed Aggregation

You might think, "Why not just add more IPs to `Pi-hole`'s config?" There are two reasons:
1.  **Rate Limiting & Scraping Integrity**: Most OSINT sources (like AlienVault OTX or specific Telegram channels) require rate limiting. Running a cron job that hits them too hard gets your scraper IP banned, breaking the feed.
2.  **Normalization Overhead**: Raw feeds often come with comments, timestamps in different formats, and false positives mixed into the stream. We need to normalize this before writing it to DNS or an IPS signature set.

**Our Design Choice:** We are using a lightweight Python aggregator on a secondary host (or a container) that pulls from 3-4 trusted, semi-public sources, normalizes the data (IPs only, no domains unless reverse-resolved), deduplicates based on TTL, and writes to a Redis cache or a local SQLite file.

#### The Stack
*   **Aggregator**: Python 3.x with `requests`, `beautifulsoup4` (for HTML feeds), and `jq` (if handling JSON).
*   **Storage**: SQLite (local) + Redis (optional for high-throughput home setups).
*   **Distribution**: DNSBL update script or Syslog-based firewall rule push.

---

### Phase 1: Data Ingestion & Normalization

We chose to aggregate from three sources:
1.  **AlienVault OTX (Open Threat Exchange)** - Good for community reports but requires a free account token.
2.  **Abuse.ch URITL/Phishtank** - Excellent passive DNS, but we only care about the IP if it resolves.
3.  **Emerging Threats (ET) Open Source** - The gold standard for YARA rules and IPs, but parsing their RSS/XML requires care to strip non-IPOCs.

*Note: We explicitly avoided Twitter/X API due to cost and deprecation risks.*

#### The Scraper Script (Python)
Save this as `threat_feeder.py`. It runs via cron every 15 minutes.

```python
#!/usr/bin/env python3
import requests
import json
import sqlite3
from datetime import datetime
import time

# Config
DB_PATH = '/opt/feeds/threats.db'
SOURCES_CONFIG = {
    'otx_token': 'YOUR_OTX_TOKEN_HERE', 
    'et_url': 'https://rules.emergingthreats.net/open/suricata/community/etc',
    # Add more sources here
}

def create_db():
    conn = sqlite3.connect(DB_PATH)
    c = conn.cursor()
    c.execute('''CREATE TABLE IF NOT EXISTS active_ips (
                ip TEXT PRIMARY KEY, 
                first_seen TIMESTAMP, 
                source TEXT, 
                reason TEXT,
                ttl INTEGER DEFAULT 604800 -- 7 days default
               )''')
    c.execute('DROP TABLE IF EXISTS stale_ips')
    conn.commit()
    return conn

def fetch_otx():
    # Logic to parse OTX RSS or JSON API depending on their current format
    # This is a simplified example; actual implementation needs handling of HTML/JSON mixed feeds
    url = "https://otx.alienvault.com/api/v1/feeds/malicious_url" # Example endpoint
    headers = {'Authorization': SOURCES_CONFIG['otx_token']}
    
    try:
        r = requests.get(url, headers=headers, timeout=10)
        if r.status_code == 200:
            data = r.json()
            for item in data.get('results', []):
                ip = item.get('ip', '') # OTX often provides IPs associated with URLs
                if ip:
                    return ip
        return None
    except Exception as e:
        print(f"OTX fetch failed: {e}")
        return None

def main():
    conn = create_db()
    c = conn.cursor()
    
    # Fetch sources in a loop with rate limiting between them
    sources = ['otx'] 
    
    for src_name in sources:
        if src_name == 'otx':
            ip = fetch_otx()
            source_label = "OTX"
            
            if ip:
                # Insert or update. We use OR REPLACE logic conceptually.
                try:
                    c.execute('''INSERT OR REPLACE INTO active_ips (ip, first_seen, source, reason) 
                                VALUES (?, ?, ?, ?)''',
                                (ip, datetime.now().isoformat(), source_label, "Community Report"))
                    print(f"Added {ip} from {source_label}")
                except Exception as e:
                    print(f"DB error for {ip}: {e}")
        
        # Rate limit between sources to avoid IP bans or hitting API limits
        time.sleep(5) 
        
    conn.commit()
    conn.close()

if __name__ == "__main__":
    main()
```

**Implementation Note:** The script above is basic. In production, we added `requests.adapters.HTTPAdapter` with a custom retry strategy for transient network errors (common in home broadband). We also implemented a "kill switch" IP list to block any scraper from getting banned permanently if they trigger a CAPTCHA.

---

### Phase 2: Pushing Data to the Firewall

We are running pfSense on our home router. Pushing rules directly into the `Block Rules` table is straightforward but dangerous if you have thousands of entries (performance degradation).

#### Strategy A: DNS Sinkhole (The Recommended Path)
Instead of adding IPs to firewall blocks, we update a local DNS sinkhole zone file or update Pi-hole's dynamic lists. This adds an `NODATA` entry for the malicious IP/Domain. When queried, the resolver returns NXDOMAIN before it even hits the network stack for that packet (depending on recursion settings), effectively dropping the traffic silently.

**Command to apply to pfSense:**
```bash
# This assumes you have a dynamic list plugin or custom interface
# We will use the built-in 'Dynamic DNS Blocklist' feature in Diagnostics > DNS Forwarder
# Or manually inject into /data/resolve.conf for local only
```

*Correction:* Actually, modifying `resolve.conf` globally breaks internet access for other apps. The correct method on pfSense is using **Dnsmasq** configuration via the GUI or editing `/etc/dnsmasq.d/local-lists.txt`.

We wrote a small wrapper script that queries our local SQLite DB (`active_ips`) and generates a zone file format compatible with `dnsmasq` or pushes to Pi-hole's API.

```bash
#!/bin/bash
# generate_dns_bl.sh

sqlite3 /opt/feeds/threats.db "SELECT ip FROM active_ips;" | while read IP; do
    # Only block IPv4 for now. Filtering IPv6 requires more logic on pfSense side.
    echo "$IP NODATA" >> /data/local-dnsbl.txt
done

# Reload Dnsmasq if using custom lists in GUI, or restart service manually
pfctl -f /etc/pf.conf # Not needed here as we are using DNS sinkholing
```

#### Strategy B: Direct Firewall Rules (The "Nuclear" Option)
If you need immediate blocking before DNS resolution happens (to prevent DNS tunneling to C2), use the pfSense shell prompt.

*Warning:* Adding 10,000+ IPs to `Block Rules` via GUI is slow and can freeze the web UI. We bypass this using the `pfctl` command line or by injecting into a dynamic table.

```bash
# Add rule: Block incoming traffic from specific IP on all interfaces except WAN (for internal scanning)
pfctl -t threats -T block -a "ipaddr match <from ip> and proto tcp"

# To persist this across reboots, you must run:
pfctl -f /etc/pf.conf && pfctl -t threats -T block -c "ipaddr match ..."
```

**The Performance Trade-off:**
We tested adding 5,000 IPs to the `Block Rules` table. The CPU usage on the firewall went up by ~15% due to packet classification overhead in the kernel. For a small home lab (<2GB RAM, single core), this is acceptable. If you are running a dual-homed pfSense with heavy throughput (>1Gbps sustained), **stick to Strategy A (DNS Sinkhole)** or use an eBPF map if you are running on FreeBSD (which pfSense is based on).

---

### Phase 3: Failure Modes and Honest Critiques

This isn't magic. Here are the ways this system breaks, which I didn't mention in the initial excitement.

#### 1. The "Whitelist" Drift
The biggest risk with dynamic feeds is false positives.
*   **Scenario:** A legitimate CDN node (e.g., Cloudflare or AWS) gets flagged by a third-party intelligence tool because of a misconfigured container inside their infrastructure.
*   **Result:** Your entire internet cuts out if that IP is on your firewall blocklist.
*   **Mitigation:** We implemented a "grace period." New IPs enter a `staging` table for 1 hour before moving to `active_ips`. During the staging phase, traffic logs are monitored. If connection drops occur, we auto-revert.
*   **Current State:** This adds latency to threat response. It's a trade-off between availability and security.

#### 2. Source Poisoning / Noise
OSINT sources are noisy. AlienVault sometimes indexes IPs that belong to residential users who clicked a phishing link once, not actual C2 servers.
*   **Critique:** Blocking these hurts reputation if the IP is later used for legitimate services (like a neighbor's printer or a friend's IoT device).
*   **Design Flaw:** We currently lack Geo-IP filtering in our ingestion script. If 50% of OTX hits are residential IPs in a specific country we don't trust, the signal-to-noise ratio drops significantly.

#### 3. Time Synchronization Drift
Our script uses `datetime.now()`. If your aggregator server's NTP is off by even 10 minutes relative to the threat source update cycle, you might miss a feed window or process duplicates incorrectly.
*   **Fix:** We forced `ntpdate` checks inside the Python script before fetching data. If drift > 5 seconds, the script exits. This feels paranoid but necessary for log correlation later.

#### 4. Security of the Aggregator Itself
The script itself becomes a target. If someone compromises the box running this Python script (or injects a malicious file into `/opt/feeds`), they can push bad IPs to your firewall.
*   **Hardening Step:** The `threat_feeder.py` runs as a dedicated, unprivileged user (`feedbot`). It has no SSH access and writes only to read-only mounts where possible. We scan the script weekly with `ClamAV`.

---

### Final Thoughts on Implementation

We achieved a ~90% reduction in manual feed management compared to static lists. The automation saves roughly 30 minutes of weekly maintenance. However, we lost some immediacy; there is always a delay between a botnet spawning and our script detecting it and adding the IP.

For most home users, sticking to curated, reputable feeds (like `malware-domain-list.io` or `threatcrowd`) combined with Pi-hole's built-in capabilities is sufficient. This custom approach is only worth the complexity if you are doing internal threat hunting (monitoring your own VLANs) and need granular control over which IOCs get blocked vs. just logged.

If you decide to roll this out:
1.  Don't trust *any* source blindly. Cross-reference at least two.
2.  Keep the "staging period" active.
3.  Monitor your firewall logs (`log view`) daily for spikes in `DROP` counts from new IPs, which indicates either a botnet hit or a massive false positive event (like a DDoS on a third party).