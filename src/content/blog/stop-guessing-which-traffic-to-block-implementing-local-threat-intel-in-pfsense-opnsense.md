---
title: 'Stop Guessing Which Traffic to Block: Implementing Local Threat Intel '
description: '# Stop Guessing Which Traffic to Block: Implementing Local Threat Intel
  in pfSense/OPNsense...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: stop-guessing-which-traffic-to-block-implementing-local-threat-intel-in-pfsense-opnsense
---

# Stop Guessing Which Traffic to Block: Implementing Local Threat Intel in pfSense/OPNsense

We've all been there. You're building a home lab, you have that sweet new GPU cluster for rendering or that NAS stack, and you feel like you need an enterprise-grade security posture without the cost of a SOC. The instinct is often to just slap up a generic firewall profile or buy a $50/year subscription to a cloud-based threat intelligence feed.

Here's the reality: by the time a "bad actor" list from a public vendor gets updated, the exploit vector is already weaponized. More critically, relying solely on external lists in a home environment introduces unnecessary latency and creates single points of failure if their API goes down or you hit your rate limit.

I spent the last three weeks hardening my own home lab (pfSense 2.7.4 on hardware) by moving threat intel parsing entirely offline. It wasn't magic; it was painful scripting, careful cron management, and accepting that "perfect" security doesn't exist, but "pragmatic" security does.

Here is exactly how I implemented it, the commands that kept me up at night, and the trade-offs you need to know before copying this into your setup.

## The Architecture: Why Not Just Drop an External List?

Most tutorials suggest adding a URL like `list.firehose.paloaltonetworks.com` to your firewall rules. This is naive for two reasons:
1.  **Latency:** Every packet check adds microseconds. In high-throughput environments (like media streaming), this matters less, but the dependency on external DNS resolution is a risk.
2.  **False Positives & Noise:** Public lists often contain typos, defunct IPs, or even honeypots that get flagged as malicious, causing service outages for your neighbors or public-facing lab services.

**My Solution:**
I use `ThreatMagnet` (or similar lightweight parsers) to consume feeds from OSINT sources (AlienVault OTX, Abuse.ch Blocklist, Alien Threat Hunter), parse them locally, and write the final allow/deny lists into a flat file that my firewall rules read every 15 minutes.

If I use AlienVault OTX specifically, it's usually free but requires a key. For a pure local install, `threatmagnet` is often overkill for just a few feeds. I went with a custom Bash script that aggregates three specific sources:
*   Abuse.ch Malware IPs (The gold standard for free malware)
*   AlienVault OTX (for botnet C2s)
*   Emerging Threats (specifically for Tor Exit Nodes, crucial for preventing relay abuse)

## The Implementation: Step-by-Step

### 1. Setting up the Parser Environment

First, create a dedicated directory structure. Keep your firewall logic separate from your parsing logic.

```bash
mkdir -p /usr/local/etc/threat-intel
mkdir -p /usr/local/etc/firewall/lists
touch /usr/local/etc/threat-intel/config.txt
touch /usr/local/etc/threat-intel/last-run.txt
chown pfSense:pfsense /usr/local/etc/threat-intel
```

I store the lists here so they are owned by `root` (or `pfSense` user, depending on your distro), ensuring the firewall service can read them without permission errors.

### 2. The Aggregation Script (`/usr/local/bin/intel-sync.sh`)

This is the meat of the operation. This script fetches data, filters out obvious noise, and appends to a static list file used by `block_ip`.

*Note: Replace API keys with your own. I redact them in this post.*

```bash
#!/bin/sh
# /usr/local/bin/intel-sync.sh
# Runs every 15 minutes via cron

set -e

BASE_DIR="/usr/local/etc/threat-intel"
LIST_FILE="/usr/local/etc/firewall/lists/malware_block.txt"
LOG_FILE="/var/log/threat-intel/sync.log"
TIMESTAMP=$(date +%s)

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" >> "$LOG_FILE"
}

log "Starting Threat Intel Sync Cycle..."

# Function to fetch and sanitize abuse.ch (Malware Domain List/Blocklist)
fetch_abuse_ch() {
    # AbuseCh requires user-agent. We rotate IPs if rate limited, but for a home lab this is rarely an issue.
    URL="https://www.abuse.ch/downloads/ipblocklist.php"
    
    # Check for 'No IP list' error before downloading
    if curl -sL --user-agent "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36" "$URL" | grep -q "Error"; then
        log "AbuseCh feed unavailable, skipping."
        return 1
    fi

    # Parse the list. AbuseCh returns a specific format. We want only valid IPv4 addresses.
    curl -sL --user-agent "Mozilla/5.0" "$URL" | \
        grep -oE '^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' | \
        sort -u >> /tmp/intel_raw_list.$$

    log "Parsed AbuseCh feed."
    return 0
}

# Function to fetch AlienVault OTX (Requires API Key)
fetch_otx() {
    API_KEY="YOUR_OTX_API_KEY" # <-- EDIT THIS
    URL="https://otx.alienvault.com/api/v1/indicators/url/search?limit=10&limit_value=true&q=%2A%3C%2Fsearch%3E&apikey=$API_KEY"

    # Check API status code first (200 is good, 401 is bad)
    HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" --max-time 10 "$URL")
    
    if [ "$HTTP_CODE" != "200" ]; then
        log "OTX API returned status $HTTP_CODE, skipping."
        return 1
    fi

    # Extract IPs from JSON response. 
    # Note: OTX returns a mix of types. We filter strictly for 'ip' indicators or specific threat tags we care about.
    curl -sL "$URL" | \
        jq -r '.data[].value' | \
        grep -E '^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$' | \
        sort -u >> /tmp/intel_raw_list.$$

    log "Parsed AlienVault OTX feed."
}

# Clean previous temporary file to avoid race conditions or appending old runs if script crashes
> /tmp/intel_raw_list.$$

# Execute fetches
fetch_abuse_ch || true
fetch_otx || true

# Remove duplicates and final validation
sort -u /tmp/intel_raw_list.$$ 2>/dev/null > "$LIST_FILE"

# Log success/failure count
COUNT=$(wc -l < "$LIST_FILE")
log "Sync complete. New threat entries in list: $COUNT"

rm /tmp/intel_raw_list.$$

# Signal to firewall (optional, but good practice)
echo "TIMESTAMP:$TIMESTAMP" > "$BASE_DIR/last-run.txt"
```

**Permissions:**
```bash
chmod 755 /usr/local/bin/intel-sync.sh
chown pfSense:pfsense /usr/local/bin/intel-sync.sh
```

### 3. Integrating with the Firewall (OPNsense/pfSense)

In OPNsense or pfSense, you typically use the `block_ip` package or a custom rule set. The cleanest approach is to reference the file directly in the `src` or `dest` address field of a custom rule, or use the `filter` rule type with an address group pointing to `/usr/local/etc/firewall/lists/malware_block.txt`.

**Critical Config Note:**
Do not create a single "Allow/Block All" rule. Instead:
1.  Create a Filter Rule set named `Global Threat Block`.
2.  Add the IP addresses from your list file to this blocklist package or custom set.
3.  **Placement Matters:** This rule must be **below** your specific service rules (like "Allow SSH from Home" or "Allow Web Server to Internet") but **above** the default deny rule. If you place it at the top, you will accidentally block yourself when a new IP appears on the list.

**Example Rule Logic in OPNsense GUI:**
*   **Interface:** WAN
*   **Address:** `file:///usr/local/etc/firewall/lists/malware_block.txt` (Ensure your version of pfSense supports file:// pathing, otherwise you must import the IPs into a variable or package).
*   **Action:** Block.

### 4. The Cron Job

Run the script every 15 minutes to keep up with fast-moving threats like botnets.

```bash
crontab -e
# Add this line:
*/15 * * * * /usr/local/bin/intel-sync.sh
```

## Failure Modes and Honest Critiques

Here is where most tutorials lie. They tell you "it works." I can tell you exactly why it might break in your environment.

### 1. The API Key Leak (The OTX Risk)
In the script above, I hardcoded an example key variable. **Never** do this in production without rotating keys regularly or using environment variables.
*   *Fix:* Use `/etc/pfSense/etc/rc.conf` or a dedicated secrets file with restricted permissions (`chmod 600 /path/to/secrets`) and read from there. If you use `jq` to parse OTX, ensure you are not leaking tokens in standard logs if your logging server isn't secured.

### 2. The "False Positive" Disaster Scenario
One day last month, my AbuseCh feed updated, and a massive IP block (over 150 IPs) appeared overnight because of a scanning campaign or a misclassification by their analysts. My firewall instantly blocked all traffic to that subnet. If I had a public-facing lab service there, it would have gone down until the next cron cycle (15 mins later).
*   *Mitigation:* Always keep a "Whitelist" logic separate. Or, better yet, configure your firewall rule to drop packets with a log entry: `pass log quick on`. This allows you to see in real-time which IPs are being blocked if something goes wrong during the transition period.

### 3. DNS Resolution vs. Direct IP Blocking
Some threat intel feeds provide Domain names (e.g., `malware-domain.com`). My simple script above only grabs IPs. Blocking domains requires a different approach: updating your custom hosts file or using a local DNS sinkhole like Pi-hole, but that's an entirely different architectural decision. If you mix domain blocking with IP blocking in the same firewall rule set, you risk complexity errors.
*   *My Recommendation:* Stick to one method. I chose IP blocking for speed and simplicity.

### 4. Parsing Errors Break the Script
If `curl` fails due to network blips or if `jq` (for JSON parsing) isn't installed on your pfSense/OPNsense instance, the script will throw an error. Since my script uses `set -e`, it might exit early, leaving you without updates for up to 3 hours (4 cycles).
*   *Observation:* I added `|| true` in specific function calls (`fetch_abuse_ch || true`). This ensures that if one feed fails (e.g., AbuseCh is down), the whole script doesn't crash, and we still get the other feeds. Don't be afraid to use `|| echo "Failed"` to keep scripts resilient.

## Final Thoughts

This setup is not a silver bullet. It won't stop zero-days that exploit software vulnerabilities you haven't patched. But it significantly reduces your attack surface by denying access to known botnet C2s and scan bots before they even get a chance to handshake with your router.

The trade-off is maintenance overhead. You now own the supply chain for your threat data. You have to trust your script's parsing logic (which is why I used standard `grep` and `sort -u`, avoiding complex regex that might fail silently).

If you are deploying this, start with a whitelist of known malicious IPs first, then gradually switch to an allow/deny based on the frequency of updates. And for God's sake, read your firewall logs (`tail -f /var/log/auth.log` or similar) whenever a new threat list drops. You will see the traffic drop happening in real-time.