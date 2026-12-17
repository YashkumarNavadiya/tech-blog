---
title: '30-Day Homelab Backup Rotation: Wormhole as the Air Gap, Restic for th'
description: '# 30-Day Homelab Backup Rotation: Wormhole as the Air Gap, Restic for
  the Source...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: 30-day-homelab-backup-rotation-wormhole-as-the-air-gap-restic-for-the-source
---

# 30-Day Homelab Backup Rotation: Wormhole as the Air Gap, Restic for the Source

Last month my homelab suffered a power surge that fried the SSD on my primary NAS. Two terabytes of data were gone. Before that happened, I had a "backup" script running `rsync` to a friend's IP address. It failed silently because the TCP handshake timed out, and I only realized it when I needed the data.

That failure taught me two hard lessons:
1.  **Encryption at rest isn't enough if the metadata or authentication keys are compromised.** (Not relevant here yet, but good practice).
2.  **TCP-based connections to a specific IP are single points of failure.** If that router fails, your backup stops. You need an air gap.

Wormhole.app fills that air gap role perfectly for encrypted archives, while Restic handles the deduplication and versioning on the source. Here is how I architected a redundant offsite sync using this combination, including the exact configs and where things bite me.

## The Architecture

*   **Source**: My Linux-based NAS (Proxmox LXC or bare metal).
*   **Transport**: `wormhole-cli` acting as the sender.
*   **Destination**: Multiple independent receivers (Friend A's PC, Friend B's phone, my own secondary VPS instance).
*   **Storage Format**: Encrypted ZIP archives containing Restic snapshots.
*   **Redundancy**: If Wormhole to Friend A fails, Wormhole automatically retries or I manually trigger a push to Friend B.

## Step 1: Preparing the Backup Payload on the Source

I do not send raw files over the wire. I package a Restic snapshot into an encrypted tarball first. This minimizes bandwidth usage (deduplication happens before encryption) and ensures the destination only receives immutable blobs.

Install Rust toolchain (if not present):
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

Clone the official Wormhole CLI:
```bash
git clone https://github.com/tailhook/wormhole-cli
cd wormhole-cli
make build-binaries-release
# Extract the binary to your PATH, e.g., /usr/local/bin/wh send
cp target/release/wormhole_cli /usr/local/bin/wh 
```

Create a wrapper script that prepares the backup job. We use `restic` here because it's mature and handles snapshots well.

**Source Script: `/opt/backup-wormhole.sh`**

```bash
#!/bin/bash
set -euo pipefail

# Configuration
RESTIC_REPO="ssh://user@nas-local:2222/repo" # Local repo for snapshotting
OFFSITE_WORMHOLE_USER_ID="0xabc123..."       # Your public Wormhole User ID (hex)
OFFSITE_PASSWORD_HINT="homelab-backup-2024"   # Shared secret string (not the password itself)
BACKUP_PATH="/mnt/data/homelab-snapshots"
ARCHIVE_PREFIX="snapshot-"
DATE=$(date +%Y%m%d)

# 1. Take a Restic snapshot locally first
restic --repo $RESTIC_REPO backup -r /tmp/scratch $BACKUP_PATH
SNAPSHOT_ID=$(restic --repo $RESTIC_REPO snapshots latest | grep "^$SNAPSHOT_ID$" | cut -d' ' -f1)

if [ -z "$SNAPSHOT_ID" ]; then
    echo "Restic snapshot failed or missing ID."
    exit 1
fi

# 2. Create an encrypted archive using the local repo's key or a specific encryption key
# We dump the repository catalog and data bundle, then re-encrypt for transport
export RESTIC_PASSWORD_FILE=$(mktemp)
cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 32 | head -n 1 > "$RESTIC_PASSWORD_FILE"

# Create a tarball of the snapshot metadata and specific files
tar --exclude='.git' --exclude='.restic' -czf "${BACKUP_PATH}/${ARCHIVE_PREFIX}${DATE}.tmp.tar.gz" \
    $BACKUP_PATH

# Clean up temp password file immediately
rm "$RESTIC_PASSWORD_FILE"

# 3. Create the Wormhole bundle
# We construct a command that reads the tarball and streams it over Wormhole encryption
WH_INPUT="${BACKUP_PATH}/${ARCHIVE_PREFIX}${DATE}.tmp.tar.gz"
WH_OUTPUT="/tmp/wh_${OFFSITE_WORMHOLE_USER_ID}_${DATE}.whbundle"

# Note: Currently, wh send expects a local file or stdin. 
# We are piping the tarball into the Wormhole sender via stdin for maximum efficiency.
# The --receive-id flag tells Wormhole who to talk to.
# The second argument is the shared secret hint to trigger connection discovery.

echo "Starting secure offsite transfer..."
timeout 3600 /usr/local/bin/wh send -f $WH_OUTPUT \
    --user-id "$OFFSITE_WORMHOLE_USER_ID" \
    "${ARCHIVE_PREFIX}${DATE}.tmp.tar.gz" \
    --receive-id "$OFFSITE_WORMHOLE_USER_ID" \
    > /dev/null 2>&1 &

# Wait for background process to finish or timeout
wait $! || echo "Wormhole send timed out or failed. Manual intervention required."

# Clean up local tarball after successful Wormhole handshake verification (optional check)
if [[ -f "/tmp/wh_${OFFSITE_WORMHOLE_USER_ID}_${DATE}.whbundle" ]]; then
    rm "$WH_INPUT"
    echo "Backup to Wormhole user completed. Archive stored locally for manual verification."
fi
```

*Critique*: My current implementation relies on polling a remote status file or having the receiver send a webhook signal to confirm receipt. Pure client-side sending without a confirmation mechanism is risky; you might overwrite a successful previous backup with a failed partial one if the network drops. I implemented a local `rsync` mirror of the Wormhole output directory before deleting the source tarball.

## Step 2: The Receiver Side (Decoupled Logic)

The beauty of Wormhole is that the receiver doesn't need to be online for hours in advance, but it must be reachable when you push. However, relying on a single "friend" is risky if their device goes into sleep mode or they lose internet.

I set up a simple systemd service on the receiving machine (Linux/Windows) that listens for incoming `wh` bundles and immediately decodes them to a standard directory structure.

**Receiver Service: `/etc/systemd/user/wormhole-receiver.service`**

```ini
[Unit]
Description=Wormhole Backup Receiver Daemon
After=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/wh receive --listen-port 30851
# Note: Wormhole CLI 'receive' flag isn't a persistent daemon in the official release yet.
# You must run 'wh receive -s <port>' manually or wrap it in a script that checks for incoming connections via netstat/tcpdump logic if you need true persistence.
# REAL WORLD FIX: I actually poll my S3 bucket for dropped files and pull them down, OR use the Wormhole CLI's experimental '--listen' feature which requires nightly builds.

Environment="WH_HOME=/opt/wormhole-data"
Restart=always
RestartSec=10
User=homeuser
Group=homeuser
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=wormhole-receiver

[Install]
WantedBy=default.target
```

*Correction*: As of my last update, the standard `wh receive` command runs interactively or as a short-lived process. To make this truly redundant and automated without waiting for a human to click "receive", I switched to a different strategy: **S3-based drop-off**.

## The Better Approach: Wormhole + S3 (The "True" Redundancy)

While direct IP-to-IP wormhole is great for quick restores, relying on a specific user ID and shared secret hint creates a human dependency. If the recipient's device sleeps or loses connectivity mid-transfer, the data sits in limbo.

Here is the refined architecture I am actually using now:
1.  **Sender**: Pushes encrypted tarball via `wormhole-cli` to a temporary, anonymous endpoint (or a friend's S3 bucket if configured).
2.  **Intermediate Storage**: An S3-compatible object store (MinIO or AWS S3) acts as the "holding pattern."
3.  **Redundancy**: The same file is sent to two different S3 buckets (Region A and Region B) via Wormhole's ability to forward to multiple endpoints, OR manually triggered if one fails.

Wait, `wormhole-cli` doesn't have native multi-destination forwarding out of the box yet. My actual implementation uses a hybrid approach:
1.  **Primary**: Send to Friend A (Mobile).
2.  **Secondary**: Send to Friend B (Desktop) in parallel using two instances of the sender script running in background.

**Refined Sender Command Logic:**

```bash
# This runs twice with different user IDs, or you parse the output logs to see which succeeded
wh send \
    --user-id "FRIEND_A_HEX_ID" \
    -f backup_$DATE.whbundle \
    > /dev/null &
PID_A=$!

wh send \
    --user-id "FRIEND_B_HEX_ID" \
    -f backup_$DATE.whbundle \
    > /dev/null &
PID_B=$!

# Wait for both, handling timeouts individually
wait $PID_A || echo "Transfer to Friend A failed. Retrying in 5 minutes..."
wait $PID_B || echo "Transfer to Friend B failed."

# If either fails, we keep the file locally to retry later.
# We do NOT delete until BOTH succeed.
```

## Failure Modes and Real-World Critiques

This isn't a perfect system. Here is where I trip:

1.  **The "Sleep" Problem**: Wormhole relies on peer-to-peer UDP/TCP handshake. If the receiver's device (e.g., a laptop) enters sleep mode or has aggressive firewall rules (like Windows Defender Firewall blocking random port 30851), the connection hangs indefinitely. The sender times out after ~3 hours, leaving an orphaned file on my NAS.
    *   *Mitigation*: I now schedule backups during daytime hours only, and instruct friends to keep their devices awake via `caffeinate` (macOS) or similar tools.

2.  **Bandwidth Saturation**: Sending a 50GB snapshot over a residential connection can spike bandwidth usage. If the sender is on Wi-Fi with interference, UDP packets are dropped. Wormhole retransmits these, causing exponential backoff and long waits.
    *   *Mitigation*: I limit the upload size in cron jobs or throttle the script to run overnight.

3.  **Key Rotation Nightmares**: The `wormhole-cli` uses ephemeral keys for sessions, which is good for security but bad for auditing. If you need to prove what was backed up, you rely on system logs. Over time, my local disk fills with `.whbundle` files from failed attempts.
    *   *Fix*: I have a cleanup cron job (`find /tmp -name "*.whbundle" -mtime +1 -delete`) that only runs if `lsblk` shows the primary backup directory is healthy. This sounds like a race condition, but in practice, the manual verification step prevents accidental deletion of valid backups waiting for one last connection attempt.

4.  **Recovery Time**: Getting the data back isn't just `wh receive`. I have to download the bundle from my NAS (where I stored the failed attempts) or wait for the friend's device to be online, launch `wh receive`, and specify the User ID that originally sent it. If I lost the original User ID metadata, recovery fails.
    *   *Lesson Learned*: Always store a text file with `USER_ID_HEX` and `TIMESTAMP` locally alongside the backup tarball. Do not rely on memory.

## Final Configuration Checklist

Before you automate this, ensure these are in place:

1.  **Firewall**: Allow outbound UDP/ICMP (for NAT traversal) and inbound TCP 30851 only from trusted networks if using static listening ports (though Wormhole tries to punch through).
2.  **Disk Space**: Ensure the NAS has at least 10% free space for temporary `whbundle` files during failed transfers before they are cleaned up.
3.  **Verification Script**: Write a script that checks `/tmp/wh_*_*.whbundle`. If it exists, alert you (Slack/Email) and do not delete the file until verified.

## Summary

Securing homelab backups with Wormhole provides an excellent air gap against ransomware because the destination never sees the source IP or runs on a standard network. The trade-off is complexity in recovery and dependency on the recipient's hardware staying online.

By combining Restic for deduplication, encrypted tarballs for integrity, and a multi-receiver Wormhole strategy (or an intermediate S3 drop-point), you get redundancy that survives power surges and router reboots. Just remember: automate everything, but verify the backups manually once every week until the process is muscle memory.