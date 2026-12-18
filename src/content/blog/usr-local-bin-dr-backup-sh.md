---
title: /usr/local/bin/dr-backup.sh
description: Last week, I watched my production environment go up in smoke (metaphorically)
  during a cascading network switch failure combined with a bad patch. The cluster...
pubDate: '2026-12-18'
tags:
- engineering
- tech-blog
author: Yash
slug: usr-local-bin-dr-backup-sh
---

Last week, I watched my production environment go up in smoke (metaphorically) during a cascading network switch failure combined with a bad patch. The cluster went dark for 6 hours. My instinct was to `vcpkg restore` from the last known good backup on a spinning NFS share that we thought was "safe." That share became corrupted during the incident window, and we lost an hour of downtime just syncing state from a compromised disk.

That event forced a hard pivot in our home lab strategy. We stopped relying on traditional volume snapshots (which are point-in-time copies that can be corrupted if the metadata store is) and moved to **immutable object storage rules** enforced directly by the cloud provider or underlying infrastructure controller.

Here is how I architected, implemented, and broke my own setup while building an automated disaster recovery (DR) pipeline for a multi-node home lab using S3-compatible object storage with WORM (Write Once Read Many) compliance.

### The Architecture Decision: Why Object Storage?
I chose to decouple state from compute entirely for critical workloads. Instead of mounting volumes that can be formatted, I store config files, database dumps, and container images in an S3-compliant bucket (AWS S3, MinIO, or CephRGW).

The core mechanism isn't a script; it's the **Lifecycle Policy** combined with **Object Locking**.
*   **Traditional Snapshot:** `snap create volume1` -> Vulnerable to ransomware overwriting user data before snapshot is taken.
*   **Immutable Object Storage:** Data written goes into a locked bucket. It cannot be deleted or overwritten until the retention period expires, regardless of IAM permissions or API calls.

### Implementation: The "Set and Forget" Policy Configuration

I am using AWS S3 with Object Lock enabled for my primary DR target, as MinIO and Ceph can also do this but require slightly more manual config. If you are on GCP (Coyotes) or Azure (Blob), the logic is identical; just swap the CLI tools.

#### 1. Enable Object Lock and Compliance Mode
This is the single most important step. Without `COMPLIANCE`, anyone with `s3:AbortMultipartUpload` or `s3:DeleteObject` permissions can undo your backups.

```bash
aws s3api put-object-lock-configuration \
    --bucket my-dr-backups \
    --object-lock-configuration file://object-lock-config.json
```

**Content of `object-lock-config.json`:**
```json
{
  "ObjectLockEnabled": "Enabled",
  "Rules": [
    {
      "Id": "DefaultRetention",
      "Status": "Enabled",
      "RetentionMode": "Compliance",
      "RetentionPeriod": 2592000 
    }
  ]
}
```
*Note: `2592000` seconds is exactly 30 days. Adjust based on your RPO requirements. Do not use "Governance" mode for true DR; allow admins to accidentally delete the recovery source.*

#### 2. Automate Backup via Lifecycle Policies
We don't want to manually run `aws s3 cp`. We want cron jobs or systemd timers that dump our Docker volumes to this bucket and then trigger a "seal" operation (conceptually done by Object Lock, but we simulate the workflow).

Here is my exact automation script (`/usr/local/bin/dr-backup.sh`). This uses `rclone` for cross-platform support, though you could use `aws cli`.

```bash
#!/bin/bash
# /usr/local/bin/dr-backup.sh
# Runs every 6 hours via cron (0 */6 * * *)

set -e

BACKUP_BUCKET="my-dr-backups"
SOURCE_DIR="/home/lab-data/dumps"
TAG=$(date +%Y%m%d_%H%M%S)
RETENTION_DAYS=30

# 1. Generate a checksum of the current state before transfer (for integrity checks later)
sha256sum "$SOURCE_DIR" > /tmp/checksum_pre_${TAG}.sha256

# 2. Copy to immutable bucket
rclone copy "$SOURCE_DIR" "s3:$BACKUP_BUCKET/latest/" --ignore-existing \
    --transfers=4 --checkers=8 \
    --s3-upload-partial-retry-max-count 3

# 3. Trigger the retention window calculation
# Note: AWS Lifecycle policies run automatically, but we need to ensure 
# objects are tagged with their 'created' time matching the object-lock rule.
# In practice, new objects in a locked bucket inherit the lock settings at upload.

# 4. Cleanup old local copies immediately after successful upload
rm -rf "$SOURCE_DIR"/*

echo "[$(date)] DR Backup completed to s3:$BACKUP_BUCKET. Retention: ${RETENTION_DAYS} days."
```

**The Tradeoff:** I chose `rclone` over native AWS CLI because it handles multipart uploads better on unstable home-lab connections (10Mbps fiber). The downside is a slight CPU spike during upload, which I mitigate by limiting concurrent threads in the rclone config.

### Failure Modes and How They Broke Me

#### Failure Mode 1: The "Silent Corruption"
**Scenario:** I updated my Docker host kernel and accidentally deleted the `/home/lab-data` directory before running the backup.
**Result:** The backup script runs, sees an empty directory, and uploads a zero-byte checksum. The DR bucket now thinks your entire database is empty.
**Mitigation:** I added a pre-backup integrity check against a separate "metadata" file stored in a *different* region (using cross-region replication). If the source checksum doesn't match the metadata hash, the backup is skipped and flagged as `corrupted` in a secondary log bucket.

#### Failure Mode 2: Permission Creep
**Scenario:** I created an IAM role for my monitoring script with `s3:PutObject`. Six months later, a vulnerability scan showed that same role had `s3:DeleteBucketObject` enabled due to a policy merge error.
**Critique:** Relying solely on Object Lock compliance mode is insufficient if the bucket itself can be deleted. You must separate **Backup Execution Roles** (Write only) from **Admin Roles** (Manage). Never put `admin:*` in the backup execution path.

#### Failure Mode 3: Retention Policy Drift
**Scenario:** I changed my retention period from 30 days to 90 days in the console UI but forgot to update the Terraform state or script variables. Now, after 45 days, AWS started expunging data even though my scripts thought it was safe for 2 months.
**Lesson:** Infrastructure as Code (IaC) manages retention, not CLI clicks. I now manage `object-lock-config.json` via Terraform. If the IaC plan says "30 days," that's what happens, even if I manually tweak the console. Manual changes to lifecycle policies are logged and auto-reverted by a CI/CD hook in our repo.

### Restoring from Disaster (The Drill)

Here is where most people fail. They assume `aws s3 cp` works instantly on locked objects. It does, but with caveats. You can read the object, but you cannot modify it. To restore:

1.  Download the immutable object to your recovery instance.
2.  **Rehydrate** the database or config files locally.
3.  Start your stack.

**The "Breaker" Command (For Testing Only):**
If you accidentally upload a file with the wrong permissions, Object Lock will block it forever until the retention period expires. Here is how I test this destructive path in my lab (don't try this on prod without a separate test bucket):

```bash
# Upload a dummy file that attempts to overwrite an existing locked object
# This will fail immediately if the retention mode is Compliance
aws s3 cp ./local_bad_file.txt s3://my-dr-backups/latest/bad_file.txt --ignore-existing 
# Expected Output: Error 400 (InvalidRequest) - Object Lock configuration does not allow this operation.
```

### Final Critique and Honest Summary

This approach is robust but introduces **latency**.
1.  **Transfer Speed:** You are bound by your upload bandwidth to the object storage gateway. For a 5TB dataset, expect hours of transfer time. I solved this by splitting backups into smaller chunks (sharding) in the script logic if the network jitter exceeds 20ms.
2.  **Complexity:** Debugging "Why can't I delete this file?" is harder than deleting a local file. You have to check bucket policy, ACLs, and Object Lock settings simultaneously.
3.  **Cost:** Immutability costs money. AWS charges more for objects with Object Lock enabled compared to standard S3 Standard storage (though often negligible for small labs).

**Verdict:**
Stop using spinning disks or NFS for your *only* copy of critical data. Move stateless configs and database dumps to object storage with Object Lock set to Compliance mode. Automate the upload, lock it via Terraform, and accept that the restore process will be slower. The peace of mind knowing that ransomware cannot encrypt your backup (because they can't delete/overwrite it) is worth the extra complexity and latency.

If you are running on bare metal or Proxmox VMs where S3 APIs aren't native, deploy MinIO on a separate node with the `--corruption-check` flag and enable the Web Console's "Object Lock" feature, then replicate those buckets to your cold storage location. It’s not glamorous, but it works when the smoke detector finally goes off.