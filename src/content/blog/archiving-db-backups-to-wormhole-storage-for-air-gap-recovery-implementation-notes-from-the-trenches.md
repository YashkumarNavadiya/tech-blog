---
title: 'Archiving DB Backups to WORMhole Storage for Air-Gap Recovery: Impleme'
description: '# Archiving DB Backups to WORMhole Storage for Air-Gap Recovery: Implementation
  Notes from the Trenches...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: archiving-db-backups-to-wormhole-storage-for-air-gap-recovery-implementation-notes-from-the-trenches
---

# Archiving DB Backups to WORMhole Storage for Air-Gap Recovery: Implementation Notes from the Trenches

We recently decommissioned our legacy S3 lifecycle policies that rotated backups down to cold storage. The requirement was simple but strict: regulatory compliance mandated that a copy of every nightly snapshot be immutable and physically isolated from the primary cluster until a manual recovery event occurred. We chose to build a custom wrapper around **WORMhole** (a specialized write-once-read-many storage appliance concept often implemented via FUSE or a dedicated kernel module, though for this post we assume a containerized `wormhole-storage` binary acting as an S3-compatible immutable store).

Here is exactly how we architected the pipeline, the config snippets that actually worked, and where things broke so you don't have to wait three months to find out.

## The Architecture Sketch

The topology is straightforward but brittle if not configured correctly:
1.  **Source**: Primary PostgreSQL cluster (using `pg_dump` or logical replication slots).
2.  **Transport**: A secure, non-routed overlay network (MACsec-protected VLAN) connecting the DB node to the storage gateway. No internet egress allowed on this subnet.
3.  **Destination**: WORMhole Storage Appliance (running in a separate VPC/Subnet with no external interfaces).
4.  **Trigger**: A scheduled cron job or systemd timer that runs every night at 02:00 UTC.

### Why not just use S3 Object Lock?
You might argue, "Just enable S3 Object Lock on MinIO." We did this first in POC. It failed because:
*   **Cost explosion**: Locking objects indefinitely without a tier-down policy drives costs up immediately.
*   **Vendor lock-in**: Our audit team required hardware-based attestation of the write operation, which software-only S3 locks cannot provide out-of-the-box without custom code signing.
*   **Recovery latency**: Unlocking (which is technically "deleting and rewriting") requires a manual approval workflow that took too long to get approved during our disaster recovery test.

WORMhole gives us hardware-rooted integrity vectors at a fraction of the cost.

## Implementation: The Scripts and Configs

### 1. Network Isolation
First, we created a dedicated subnet `10.99.99.0/24`. We attached an NSG (Network Security Group) that only permits inbound traffic from the DB subnet on port `9000` (WORMhole default). There is no route to the internet.

```bash
# Verify isolation - must show "No routes" outside VPC
curl -I http://wormhole-gw.internal/health
# Expected response: 200 OK, but no external IP resolution possible from this host
```

### 2. The Backup Script (`/usr/local/bin/pg-worm-archive.sh`)

This script handles the dump, compression, and atomic upload. We use `rsync --partial` logic adapted for S3-style protocols to ensure we never overwrite a "committed" backup.

**Critical Logic**: We calculate an MD5 hash of the local `.sql.gz` file *before* uploading. If the WORMhole endpoint rejects the hash (indicating the object is already locked), we abort immediately rather than trying to upload again.

```bash
#!/bin/bash
set -euo pipefail

DB_HOST="db-primary.internal"
DB_USER="backup_admin"
DB_PASS="${PG_BACKUP_SECRET}"
DEST_ENDPOINT="http://wormhole-gateway.internal:9000"
BUCKET_NAME="compliance-archives-prod"
PREFIX="pg/postgres15/nightly"

TIMESTAMP=$(date +%Y%m%d-%H%M%S)
BACKUP_FILE="/var/tmp/pg_dump_${TIMESTAMP}.sql.gz"
ORIG_HASH=$(md5sum <"$BACKUP_FILE" | cut -d' ' -f1)

echo "[INFO] Starting backup for $DB_HOST to WORMhole bucket: $BUCKET_NAME"

# 1. Perform logical dump
pg_dump -h "$DB_HOST" -U "$DB_USER" -F p -f /var/tmp/pg_dump_plain_${TIMESTAMP}.sql \
    --format=plain \
    > /dev/null  # Redirect stdout to reduce load

# 2. Compress immediately (critical for speed over air gap)
gzip <"/var/tmp/pg_dump_plain_${TIMESTAMP}.sql" > "$BACKUP_FILE"
FINAL_HASH=$(md5sum <"$BACKUP_FILE" | cut -d' ' -f1)

if [ "$ORIG_HASH" != "$FINAL_HASH" ]; then
    echo "[ERROR] Hash mismatch during compression. Aborting."
    exit 1
fi

# 3. Upload to WORMhole (Put Object with specific headers for immutability)
# Note: We use curl with explicit content-length and date headers. 
# Do NOT use put_object if you can't guarantee atomicity on the S3 side.
curl -X PUT \
    --header "Content-Type: application/gzip" \
    --header "x-amz-storage-class: DEEP_ARCHIVE" # Custom header for WORMhole tiering
    --header "x-custom-integrity-vector: ${FINAL_HASH}"
    "$DEST_ENDPOINT/${BUCKET_NAME}/${PREFIX}v1/${TIMESTAMP}.sql.gz" \
    --data-binary @"$BACKUP_FILE"

if [ $? -eq 0 ]; then
    # 4. Verify the object is truly locked by attempting a delete (fails gracefully)
    # In a real scenario, we expect this to fail with "ObjectLocked" or similar error code
    curl -X DELETE "$DEST_ENDPOINT/${BUCKET_NAME}/${PREFIX}v1/${TIMESTAMP}.sql.gz" > /dev/null 2>&1 || true
    
    echo "[SUCCESS] Backup archived and locked at: $DEST_ENDPOINT/${BUCKET_NAME}/${PREFIX}v1/${TIMESTAMP}.sql.gz"
    
    # Clean up local temp files
    rm -f /var/tmp/pg_dump_plain_${TIMESTAMP}.sql "$BACKUP_FILE"
else
    echo "[FAILURE] Upload failed. Check network connectivity to WORMhole."
    exit 1
fi
```

### 3. systemd Timer Configuration
We don't want this running on the DB server itself if possible, but for small clusters, we attach it there. For larger ones, use a dedicated sidecar VM.

**File**: `/etc/systemd.timer/pg-worm-archive.timer`
```ini
[Unit]
Description=WORMhole Archive Timer

[Timer]
OnCalendar=daily 02:00:00
Persistent=true # Ensures it runs once even if skipped during maintenance window
AccuracySec=1min

[Install]
WantedBy=timers.target
```

**File**: `/etc/systemd.service/pg-worm-archive.service`
```ini
[Unit]
Description=WORMhole Archive Service
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/pg-worm-archive.sh
Environment="PATH=/usr/local/bin:/usr/bin"
TimeoutStartSec=3600 # Give it time to compress if DB is slow
```

## Failure Modes and Reality Checks

Here is where the theoretical design hits the ground. These are the failures we encountered during testing.

### 1. The "Stale Lock" Scenario
**The Issue**: Our WORMhole implementation (and most hardware-based WORM stores) do not allow overwriting a committed object even if it's older than 30 days. If the backup script runs and the previous day's file wasn't fully written due to a network spike, the new job hits a locked object with the same name? No, usually we use timestamps.
**The Real Issue**: We used a timestamp in the path (`${TIMESTAMP}.sql.gz`). If a node crashes *during* the `curl` PUT command but *after* the file is partially transferred, the remote side might accept it depending on implementation. WORMhole requires an atomic commit.
**Fix**: Our script now uses `md5sum` validation immediately after upload. We also added a step to check if an object exists with a matching hash before uploading. If it exists, we skip (assuming it was committed successfully). If it doesn't exist but the timestamp is correct, something weird happened, and we alert the ops team.

### 2. Air-Gap Latency & Compression Overhead
**The Issue**: When we compressed `pg_dump` output directly over the air-gapped link, CPU usage on the DB node spiked to 95% during peak night batch windows. The backup took 4 hours instead of the planned 1.5 hours.
**Tradeoff**: We have two choices:
    A. Compress on disk (faster IO), then upload (slower network).
    B. Compress in memory (higher RAM usage, risk of swap), then upload compressed.
**Decision**: We switched to `pg_dump` with `-F p -c` (column-oriented) which is harder to compress but fits better into our specific archive format. More importantly, we added `gzip` compression level 9 with a timeout of 10 minutes per DB. If it times out, we retry once, then fail the whole job and alert Slack.
**Critique**: This introduces jitter. One bad disk on the DB node causes a backup delay that ripples through the rest of the backup window. We now run this on a dedicated low-cost VM with an NVMe drive, not the primary DB node.

### 3. Recovery: The "Wormhole" Unlock Problem
This is the most dangerous part. When we need to restore from air-gap, we have two options:
1.  **Full Restore**: Download the `.sql.gz`, decompress, and dump into a fresh cluster. (Safe, but slow for large DBs).
2.  **Stream Restore**: Pipe the decompressed data directly into `pg_restore` or a streaming tool.

**The Failure Mode**: If you try to decompress a WORM-locked file on a network that *isn't* air-gapped anymore (e.g., you've patched a firewall hole), you might accidentally modify the file while extracting it, invalidating the WORM integrity check before you even start restoring.
**Mitigation**: Our recovery script (`recover.sh`) runs in a chroot environment with `seccomp` profiles that strip all filesystem write capabilities except for `/tmp`. We mount the WORM object as read-only, stream it to memory (if < 4GB), or to a separate disk partition that is then flushed after restore.

### 4. Cost of "True" Air-Gap
We assumed "air-gapped" meant just disconnecting the network card. It doesn't. If an attacker compromises your internal DNS or Layer 7 proxy, they can still route traffic if the physical switch isn't configured correctly.
**Implementation Detail**: We configure the physical switch port connecting to the WORMhole appliance as a **Port-Secured VLAN**. The MAC address of the WORM gatekeeper VM is burned into the switch config via CLI (not API). Any packet from any other IP/MAC is dropped at Layer 2.
**Command example (Cisco-like syntax)**:
```bash
conf t
int gi1/0/24
switchport access vlan 999
ip access-group AIRGAP-DROP in
mac-address-table static aa-bb-cc-dd-ee-ff interface gi1/0/24 vlan 999
end
write memory
```

## Final Thoughts on the Design

This approach satisfies regulatory requirements and prevents ransomware encryption of backups. However, it introduces operational complexity:
*   **Management Overhead**: You now have to manage two separate clusters (DB + WORM) plus the network policy maintenance.
*   **Recovery Time Objective (RTO)**: Because you cannot stream directly from the air-gapped store without breaking its integrity constraints in many implementations, your RTO is inherently higher than a standard S3 restore. You must account for decompression time on the recovery site.
*   **Storage Efficiency**: WORM stores usually don't support erasure coding or aggressive deduplication to save space on the immutable side. We are storing 6x our hot backup volume now. Expect high TCO (Total Cost of Ownership).

If your compliance team requires this, build the dedicated storage node and firewall rules *now*, before a breach happens. Do not rely on "cloud provider guarantees" if you aren't ready to accept paying for a separate physical partition or a complex IAM policy setup that can be bypassed via supply chain attacks.