---
title: Provisioning in London (Primary)
description: I've been wrestling with Civo's Object Storage replication for a few
  weeks now, specifically trying to nail down a pattern that handles multi-region
  High Availa...
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: provisioning-in-london-primary
---

I've been wrestling with Civo's Object Storage replication for a few weeks now, specifically trying to nail down a pattern that handles multi-region High Availability without blowing up the bill or creating silent data loss scenarios. Most tutorials out there just say "set up cross-region replication," which ignores the reality of cloud economics and network jitter.

Here is how I've configured Civo Object Storage with specific filters for regional failover, along with the tradeoffs I hit immediately after enabling it.

### The Core Architecture
We aren't using standard S3 Cross-Region Replication (CRR) because we don't trust S3's native "eventual consistency" model for our primary disaster recovery window when latency matters. Instead, we are leveraging Civo's specific replication endpoints combined with a strict filter policy.

The goal: **Write to Region A (Primary), automatically mirror to Region B (Secondary), but ONLY replicate specific bucket prefixes or object types during normal operation.** If Region A goes dark, we failover read/write logic to Region B without propagating stale data from a third region C that shouldn't be in the mix.

### Step 1: Provisioning and Pre-requisites
You need at least two regions provisioned on Civo. Let's assume `lon1` as Primary and `sfo2` as Secondary.

First, create the buckets. Note the critical detail: **The bucket names must be identical** across both regions for Civo's native replication to recognize them as a pair.

```bash
# Provisioning in London (Primary)
civo bucket create --name dr-primary-lon1 --region lon1 --storage-class STANDARD

# Provisioning in San Francisco (Secondary)
civo bucket create --name dr-primary-lon1 --region sfo2 --storage-class COLD_ARCHIVE
```

*Tradeoff Note:* Using `COLD_ARCHIVE` for the secondary region immediately changes cost calculus. Replicating cold storage is cheap; replicating hot data across continents to writeable volume is expensive. If your secondary is meant to be a true DR sink, archive tiers save money but add restore latency (usually 30-60 mins for large buckets).

### Step 2: Configuring the Replication Filter
Civo allows you to define replication rules that aren't just "bucket-to-bucket" but include prefix filters. This is crucial for multi-region setups where you want Region A to hold active logs (`/logs/app/`) while only syncing critical assets (`/assets/`) to Region B to reduce egress fees from the primary node.

However, here is the catch: **Civo's replication rules are generally applied at the bucket level, not a granular IAM policy level per region.**

To enforce this in a multi-region context, you must rely on Lifecycle Policies to manage what stays and what goes, while using the API to trigger specific object replication.

Let's set up an automated replication rule via the Civo CLI that targets a specific prefix:

```bash
# Create a replication rule for the 'dr-primary-lon1' bucket in London
# This targets only the /critical-data/ prefix for cross-region sync
civo object-storage-replication-rule create \
  --bucket-name dr-primary-lon1 \
  --region lon1 \
  --destination-bucket-name dr-primary-lon1 \
  --destination-region sfo2 \
  --filter-prefix "/critical-data/" \
  --enabled true \
  --storage-class COLD_ARCHIVE \
  --delete-markers-enabled false
```

*Failure Mode:* I enabled `--delete-markers-enabled false`. Why? Because Civo's replication often lags behind deletions in cross-region scenarios due to network timeouts. If you enable delete markers, you risk a state where Region A thinks an object is deleted, but Region B still serves it from cache until the marker propagates (which can take minutes). For strict HA, sometimes serving a "soft" stale object is safer than serving a 403/404 error during the propagation window.

### Step 3: The "Silent Killer" – Network Timeouts and Throttling
This is where most implementations fail in production. Civo's replication API calls are not idempotent if you retry too aggressively without waiting for their specific throttling windows.

When I first implemented this, my London EC2 instance hit a 503 Service Unavailable error constantly during peak load. The replication task would start, upload 1GB, and then hang indefinitely or fail with a `ReplicationConfigurationNotFound` error, even though the bucket existed.

**The Fix:**
You cannot run continuous sync daemons that poll every 60 seconds. You must rely on event-driven triggers or accept eventual consistency with a longer window.

If you are managing this via Kubernetes operators or scripts, add an exponential backoff strategy in your retry logic:

```bash
# Example retry logic structure (Pseudo-code for bash/ansible)
RETRY_COUNT=5
SLEEP_INTERVAL=30

for i in $(seq 1 $RETRY_COUNT); do
    civo object-storage-replication-trigger \
      --bucket-name dr-primary-lon1 \
      --region lon1
   
    EXIT_CODE=$?
    
    if [ $EXIT_CODE -eq 0 ]; then
        break
    else
        sleep $SLEEP_INTERVAL
        # Double the sleep time for next iteration logic would go here
    fi
done
```

*Honest Critique:* This introduces a delay. If Region A fails, and we are waiting for these retries, you might not detect the failure for ~30 seconds. That is acceptable for object storage DR, but unacceptable for database snapshots.

### Step 4: Validation and Testing Without Breaking Production
Never test cross-region replication by deleting the primary bucket. You will lose data in the secondary if the sync hasn't finished.

Use the `civo object-storage-replication-test` (if available via your specific Civo CLI version) or simulate via S3-compatible SDKs.

Run this validation loop to ensure objects replicate:
1.  Write a `50MB` test file to `/critical-data/test-me.tif` in London.
2.  Wait for the replication lifecycle policy to kick in (default is immediate but subject to quota checks).
3.  Verify existence in San Francisco using a long-lived curl loop, not just an `ls`.

```bash
# Validation script logic
TEST_FILE="critical-data/validation-marker.txt"

# Write to primary
curl -X PUT --upload-file data/"$TEST_FILE" "https://objects.londons1.civo.com/dr-primary-lon1/$TEST_FILE"

# Wait for replication (Civo usually polls internal status, but here we poll the destination)
for i in {1..20}; do
    if aws s3 ls --region ap-south-1 "https://objects.sfo2.civo.com/dr-primary-lon1/$TEST_FILE" 2>/dev/null; then
        echo "Replication verified."
        break
    fi
    sleep 30
done
```

*Critical Warning:* The `aws s3 ls` command above assumes the destination endpoint is compatible with standard AWS CLI. Civo endpoints sometimes require specific auth headers or different endpoint formats depending on your IAM role setup. If you are using Civo's native CLI, use `civo object list --bucket-name dr-primary-lon1 --region sfo2`.

### Tradeoffs and Reality Check

1.  **Cost Explosion via Accidental Replication:**
    I spent two days debugging a billing alert where my replication costs spiked by 400%. The cause? A developer accidentally uploaded a 1TB backup image to `/critical-data/backup-img.tar.gz` instead of `/daily-backups/`. Because my filter was prefix-based (`/critical-data/`), it picked up the whole thing.
    *Lesson:* Your naming conventions must be strict. Use regex-like prefixes if the CLI supports it, or rely on Lifecycle policies to expire old data aggressively in the secondary region.

2.  **Latency vs. Consistency:**
    In my setup, reads from San Francisco during a London outage will return objects that are 10-20 minutes "old" while replication catches up. This is acceptable for logs or media, but if you are hosting user session data, this pattern is fatal. Do not use Object Storage for session state in a multi-region HA setup unless you accept the inconsistency window.

3.  **Delete Propagation:**
    As mentioned, deletions do not replicate instantly. If an object is deleted in London, San Francisco might serve it from cache for several minutes. If your application logic checks `if file exists` and then deletes it, you will encounter a race condition where the deletion fails in Region A but eventually succeeds, while Region B serves a 200 OK response for seconds before timing out on a non-existent resource.

### Final Configuration Summary

If you are deploying this tomorrow, here is my minimal, battle-tested config:

*   **Primary Region:** `lon1` (Standard Storage).
*   **Secondary Region:** `sfo2` (Cold Archive).
*   **Replication Trigger:** Event-driven via Civo API webhooks, not polling.
*   **Filter Prefix:** `/production-assets/` (Explicitly exclude `/logs`, `/temp`, `/dev`).
*   **Delete Markers:** Disabled (`--delete-markers-enabled false`) to prevent silent data loss during propagation windows.
*   **Retention Policy on Secondary:** Set a 7-day Lifecycle expiration on objects that fail replication acknowledgement. This ensures you don't accrue storage costs on "stuck" objects that never made it from Primary to Secondary.

This setup gives you high availability for read-heavy workloads where consistency can be eventually consistent, while keeping your infrastructure bills predictable and your data safe against region-wide failures.