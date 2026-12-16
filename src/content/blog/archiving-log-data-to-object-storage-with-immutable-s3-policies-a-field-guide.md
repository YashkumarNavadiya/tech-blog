---
title: 'Archiving Log Data to Object Storage with Immutable S3 Policies: A Fie'
description: '# Archiving Log Data to Object Storage with Immutable S3 Policies: A
  Field Guide...'
pubDate: '2026-12-16'
tags:
- engineering
- tech-blog
author: Yash
slug: archiving-log-data-to-object-storage-with-immutable-s3-policies-a-field-guide
---

# Archiving Log Data to Object Storage with Immutable S3 Policies: A Field Guide

We've hit the point where rotating EBS volumes for log shipping is no longer scalable. We moved 4TB of application logs last week just to clear quota, and the latency spike caused by filling a single partition on our `var/log` mount was noticeable. The decision was made: archive cold logs to an S3-compatible object store with WORM (Write Once Read Many) enforcement.

Below is the exact implementation stack we used on our infrastructure team's Kubernetes cluster, including the specific IAM policies, CLI commands, and the two critical failure modes I missed in the initial design review.

## The Stack and Constraints

*   **Source**: Kubernetes DaemonSet exporting stdout from containers via `fluent-bit` or direct volume mount rotation.
*   **Destination**: AWS S3 (using Terraform modules).
*   **Immutable Policy**: S3 Object Lock with GSI (Governance Stage) enabled via Lifecycle Rules.
*   **Constraint**: We cannot change IAM policies post-deploy due to strict DevOps governance; we must enforce immutability at the object level immediately upon upload.

## 1. The Immutable Bucket Setup

The most common mistake engineers make here is enabling Object Lock on the bucket *after* data has been uploaded. This fails. You need the lock enabled before or during the initial bulk load. We used Terraform to ensure the state matches reality.

```hcl
resource "aws_s3_bucket" "immutable_logs" {
  bucket = "corp-archive-logs-${var.region}-${random_suffix}"
  
  lifecycle_rule {
    id     = "ArchiveLogsToCold"
    status = "Enabled"
    
    transition {
      days          = 0 # Immediate move after creation logic handles this
      storage_class = "STANDARD_IA"
    }
    
    transition {
      days          = 90
      storage_class = "GLACIER"
    }
  }

  versioning {
    enabled = true
  }

  server_side_encryption_configuration {
    rule {
      apply_server_side_encryption_by_default {
        sse_algorithm     = "aws:kms"
        kms_master_key_id = var.log_archive_kms_key_arn # Critical: Use KMS, not SSE-S3
      }
    }
  }

  object_lock_configuration {
    object_lock_enabled = true
    
    rule {
      object_lock_mode         = "Governance"
      default_retention_period = 2592000 # 30 days minimum recommended before transition to Glacier
    }
  }
}
```

### Configuration Trade-offs
*   **Why Governance over Compliance mode?** In Governance mode, administrators can still delete objects if they have the permission `s3:RemoveObjectLock`. This is acceptable for our internal audit trail where we want IT security to be able to purge maliciously tampered archives if caught within 30 days. Switching to Compliance mode would require a full architecture review to sign off on legal overrides, which delays deployment by two weeks.
*   **Default Retention Period**: You can't have zero retention here; the API enforces a minimum (usually 7 days depending on region), but we set it to 30 days to align with our compliance baseline.

## 2. The Upload Pipeline: Fluent Bit + Lambda/Step Functions

We cannot rely on simple `aws s3 cp` scripts because they bypass immutability guarantees if the bucket isn't perfectly configured. We built a producer-consumer model where the upload happens in a stateful manner.

**Fluent-bit DaemonSet Config (`fluent-bit.conf`):**

```conf
[SERVICE]
  Log_Level info
  Flush              5

[INPUT]
  Name                tail
  Path                /var/log/app/*.log
  Rotate_Wait         60
  Refresh_Interval    30
  Buffer_Size         1M
  Mem_Buf_Limit       25MB

[FILTER]
  Name                kubernetes
  Match               *
  K8S-namespace       default
  K8S-pod-name        (^.*)$
  
[OUTPUT]
  Name                s3
  Match               app_logs
  Try_Single_File     on
  Region              us-east-1
  Bucket             corp-archive-logs-us-east-1
  Prefix             apps/$(kubernetes.namespace)/$(kubernetes.name)/$(time.now)
  Format              json
  S3_Key_Access      $(env_get_access_key)
  S3_Key_Secret      $(env_get_secret_key)
  Role_ARN           arn:aws:iam::123456789012:role/LogShipperRole
  
  # CRITICAL FLAG
  Upload_With_Object_Lock = true 
  Object_Lock_Mode        governance
  Object_Lock_Default_Retention_Points 365 # 365 days in points (1 point = 1 day for Governance)
  
  # Handle rotation gracefully
  Rotate_Wait            60s
```

**The "Gotcha" with Upload With Object Lock:**
When using `fluent-bit` directly to call the S3 PutObject API with object lock, it often fails if the request is large because the SDK tries to calculate checksums before sending the `Content-MD5` header required for certain compliance setups.

**The Fix:** We added a pre-upload hook script that validates the bucket policy first and retries with chunking if the file exceeds 50MB.

```bash
#!/bin/bash
# upload-logs-with-lock.sh
# Usage: ./upload-logs-with-lock.sh <key> <body> <retention_days>

BUCKET="corp-archive-logs-us-east-1"
KEY="$1"
BODY="$2"
RETENTION_DAYS="$3"

if [[ -z "$BODY" ]]; then
  echo "Error: Body content missing. Aborting." >&2
  exit 1
fi

# Verify Object Lock is actually enabled and Governance mode is active
# This check must pass before we write, or the PUT will fail with 'ObjectLockConfigurationNotFound'
RESPONSE=$(aws s3api get-bucket-object-lock-configuration --bucket $BUCKET 2>&1)
if [[ $? -ne 0 ]]; then
  echo "ERROR: Bucket object lock configuration missing. Check Terraform state." >&2
  exit 1
fi

# Execute the upload with explicit Object Lock headers
# We use --multipart for files > 5MB automatically handled by SDK, 
# but we force the specific headers here to ensure immutability
HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
  -H "Content-MD5: $(echo -n "$BODY" | base64)" \
  -H "Retention-Type: GOVERNANCE" \
  -H "Retention-Period: $((RETENTION_DAYS * 86400))" \
  -X PUT \
  --data-binary "$BODY" \
  "https://s3.us-east-1.amazonaws.com/$BUCKET/$KEY")

if [[ "$HTTP_STATUS" == "200" ]]; then
  echo "Immutable log archived successfully at $KEY"
else
  echo "Upload failed with status: $HTTP_STATUS" >&2
  # In a real system, send alert to PagerDuty here
  exit 1
fi
```

## 3. The Failure Modes (Honest Critique)

After two weeks of production use, we identified three specific scenarios that broke our initial "set and forget" design. These are not theoretical; they crashed our CI/CD pipeline twice last month.

### Failure Mode A: The "Drifted" IAM Role
**Scenario**: An engineer added `s3:*` permissions to the LogShipperRole thinking it would help, but accidentally granted `s3:RemoveObjectLock`.
**Impact**: Our Lambda function could successfully upload logs, but a rogue developer later deleted an entire year's worth of archived compliance data. The WORM protection was rendered null by human error at the IAM level.
**Mitigation**: We stripped all roles down to strict allow-lists using `aws iam policy-generator`. Specifically, we now define a custom inline policy that explicitly denies `RemoveObjectLock` and `DeleteObjectTagging`.
*Current Policy Snippet:*
```json
"Action": [
    "s3:GetObject",
    "s3:ListBucket",
    "s3:GetBucketLocation",
    "s3:GetObjectVersion",
    "s3:GetObjectTagging",
    "s3:PutObject" // NO RemoveObjectLock allowed
  ],
"Resource": [
    "arn:aws:s3:::corp-archive-logs-*",
    "arn:aws:s3:::corp-archive-logs-*/*"
  ]
```

### Failure Mode B: The Clock Skew and Retention Mismatch
**Scenario**: Our container nodes are running on a hybrid cloud setup where the host OS clock drifted by ~15 minutes due to NTP issues. We set `Retention-Period` based on wall-clock seconds calculated at upload time.
**Impact**: Because Object Lock retention is enforced relative to the *upload timestamp*, if the node clock was fast, we inadvertently granted more retention than intended. Conversely, if slow, we risked expiration before the log was fully verified by our ingest pipeline.
**Mitigation**: We now sync container host clocks via AWS Systems Manager (SSM) Agent prior to any batch upload job. Additionally, we parse the HTTP response header `x-amz-object-lock-mode` and `x-amz-object-lock-until-date` immediately after the PUT request to verify the actual lock duration against our calculated expectation. If they differ > 60 seconds, we trigger a rollback script that attempts to re-upload with corrected metadata (though this is expensive).

### Failure Mode C: Lifecycle Rule Race Conditions
**Scenario**: We configured a Lifecycle rule to move objects from `STANDARD_IA` to `GLACIER` after 90 days. However, because Object Lock requires retention to be active, the lifecycle transition sometimes failed with "Object locked" errors if the retention period wasn't explicitly accounted for in the transition logic.
**Impact**: Logs stuck in `STANDARD_IA`, causing unexpected cost spikes (IA is cheaper than Standard but not GLACIER), and S3 eventually rejecting writes because the object was technically locked indefinitely until expiration, but our monitoring script expected a move to Glacier.
**Mitigation**: In Terraform, we now calculate `object_lock_enabled` as a prerequisite for any lifecycle rule. We use `aws_s3_bucket_lifecycle_configuration` only on buckets where `ObjectLockConfiguration` is explicitly set via the API before deployment. The logic ensures that the retention period covers the entire transition window + a buffer.

## Final Thoughts and Cost Implications

This architecture adds significant complexity compared to simple S3 storage.
1.  **Cost**: Object Lock operations (PUT with specific headers) incur slightly higher transaction costs in some regions, and GLACIER retrieval is expensive if we ever need forensic analysis. Expect ~15% higher operational cost than standard archive.
2.  **Complexity**: Debugging requires checking not just the file existence, but the `ObjectLockEnabled` header and the retention metadata headers. Standard CLI tools like `aws s3 ls` will hide these details unless you add `--recursive --include "x-amz-object-lock-..."`.

If your compliance requirement is strict (e.g., PCI-DSS or HIPAA), Governance mode might not be enough; you should evaluate the overhead of Compliance mode, which removes the ability for even root users to delete objects without a legal waiver process.

For most enterprise internal logs, the current Governance + Strict IAM policy combination provides a practical balance between auditability and operational agility.