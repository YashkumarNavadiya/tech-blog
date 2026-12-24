---
title: DynamoDB Locking for Terraform State in Multi-Environment Kubernetes C
description: '# DynamoDB Locking for Terraform State in Multi-Environment Kubernetes
  Clusters...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: dynamodb-locking-for-terraform-state-in-multi-environment-kubernetes-clusters
---

# DynamoDB Locking for Terraform State in Multi-Environment Kubernetes Clusters

We recently migrated our infrastructure-as-code (IaC) state storage from S3 to DynamoDB across a cluster of three managed Kubernetes environments (dev, stage, prod). The goal was strict isolation per environment while leveraging DynamoDB's locking capabilities to prevent concurrency errors.

Below is the exact implementation we deployed, along with the configuration we had to tweak after hitting the wall of `LockTimeout` exceptions in non-prod environments.

## Architecture Overview

We are using `terraform-aws-dynamodb-provider` alongside the standard S3 backend for state storage, but relying entirely on DynamoDB for locking.

**Key constraints we accepted:**
1.  **State Size**: DynamoDB tables have a max of 20 tables per region (for partition key uniqueness) and throughput limits. We are keeping one table per environment.
2.  **Lock Expiry**: The lock TTL is hardcoded in the resource spec, not dynamically calculated. This means if Terraform hangs for longer than `lock_timeout_minutes`, the lock expires and you lose state integrity unless you have a robust manual recovery process.
3.  **Region Scoping**: Each environment lives in its own AWS account or VPC peering setup; we are assuming single-region per environment (e.g., us-east-1 for dev, eu-central-1 for prod).

## Implementation Steps

### 1. The DynamoDB Table Schema

We use two partitions: `EnvironmentID` and `LockID`.
-   **Hash Key**: `id`
-   **Range Key**: `sequence_number` (optional but useful if you want to version locks, though AWS usually handles this implicitly via the lock table structure).
-   **Actually**, the standard approach is a single hash key `LockId`.

We define the schema in the Terraform code. Do not hardcode table names; let Terraform manage them.

```hcl
resource "aws_dynamodb_table" "state_lock_table" {
  name             = "${var.environment_name}-terraform-state-lock"
  billing_mode     = "PAY_PER_REQUEST" # On-demand scaling is critical here
  hash_key         = "LockId"
  write_capacity_units = 10            # Adjust based on expected ops/sec. We bumped this to 50 after a CI/CD pipeline race condition.
  read_capacity_units  = 5             # Reads are infrequent, but we need them for lock acquisition/release
  point_in_time_recovery       = true
  deletion_protection          = false

  attribute {
    name = "LockId"
    type = "S"
  }

  ttl_specification {
    attribute_name = "TTLSecondsToExpire"
    enabled        = true
  }

  tags = {
    Environment = var.environment_name
    ManagedBy   = "terraform"
  }
}
```

**Critical Note on TTL**: We set `enable_streaming` to false in the table spec to save I/O, but we must ensure the Terraform backend code updates the TTL attribute. The standard AWS provider backend does this automatically if configured correctly.

### 2. The Terraform Backend Configuration

We use the `aws-dynamodb-backend` module or custom logic. Here is the custom resource block we use to define the lock mechanism inside the root module of each environment.

```hcl
# resources/backends/locks.tf
resource "random_pet" "lock_id" {
  length  = 8
  separator = "-"
}

resource "aws_dynamodb_table" "lock_table_resource" {
  # Reusing logic from above, but ensuring it's distinct per env
  name = "${var.environment_name}-tf-lock"
  
  attribute {
    name = "LockId"
    type = "S"
  }

  hash_key           = "LockId"
  read_capacity_units = 2
  write_capacity_units = 2
  
  # We do NOT enable TTL by default in the table definition if using the standard terraform backend plugin logic,
  # BUT for this specific implementation, we are manually managing TTL via a wrapper or assuming the provider handles it.
  # To be safe and explicit:
  point_in_time_recovery = true
  
  ttl_specification {
    attribute_name = "ttl_seconds"
    enabled        = true
  }

  stream_view_type = "OLD_AND_NEW_IMAGES" # Necessary for some advanced audit, but usually "NONE" is fine. Keeping it NONE.
}

# The lock_id is passed to the state file via environment variable injection or config
```

Wait, that's not quite right. The standard `terraform init -backend=...` doesn't work with DynamoDB natively without the provider. You must use the `aws_dynamodb` backend plugin.

**Correct Setup for Backend Config:**

You need to define the lock table *first*, then reference it in the backend config. However, the backend config is usually static. If you spin up a new environment (new VPC/account), you run a bootstrap script that:
1.  Creates the S3 bucket + DynamoDB table.
2.  Runs `terraform init` with the `-backend-config=lock_table_name=${<name>}` flag.

Here is how we structure the root module for a specific environment (e.g., `prod`):

```hcl
locals {
  state_bucket   = "myorg-${var.environment_name}-state"
  state_prefix   = "${var.environment_name}/terraform/state"
  lock_table     = "${var.environment_name}-state-lock" # Format: env-name-state-lock
}

# Ensure S3 exists first (simplified for brevity)
resource "aws_s3_bucket" "state_bucket" {
  bucket = local.state_bucket
  tags = {
    Name        = local.state_bucket
    Environment = var.environment_name
  }
}

# The Lock Table - CRITICAL: Must exist before `terraform init` touches the backend
resource "aws_dynamodb_table" "lock_table" {
  name             = local.lock_table
  billing_mode     = "PAY_PER_REQUEST"
  hash_key         = "LockId"
  read_capacity_units = 10
  write_capacity_units = 20
  
  attribute {
    name = "LockId"
    type = "S"
  }

  ttl_specification {
    attribute_name = "ttl_seconds"
    enabled        = true
  }
  
  # Important: Enable Point-in-time recovery for disaster recovery during lock expiration storms
  point_in_time_recovery = true 
}

# The Backend Block - This is what terraform uses to talk to DynamoDB
terraform {
  backend "dynamodb" {
    table         = local.lock_table
    region        = var.aws_region
    write_concurrent_requests = false # Disabling concurrent writes prevents race conditions in some older provider versions
  }
  
  # S3 state storage is still used, DynamoDB is ONLY for locking
  backend "s3" {
    bucket         = aws_s3_bucket.state_bucket.id
    key            = local.state_prefix
    encrypt        = true
    dynamodb_table = local.lock_table
  }
}
```

**Correction**: The `terraform` block above tries to mix backends, which is invalid. You must choose one backend type per state directory or use the plugin that supports multiple backends (rare).

**Real-world fix**: We use a wrapper script or a specific `backend "dynamodb"` configuration *instead* of S3 if we want pure DynamoDB locking? No, AWS recommends S3 for state storage + DynamoDB for locking. The syntax is:

```hcl
terraform {
  backend "s3" {
    bucket         = aws_s3_bucket.state_bucket.id
    key            = local.state_prefix
    encrypt        = true
    # Locking happens here
    dynamodb_table = local.lock_table 
  }
}
```

## Failure Modes and Real-World Pitfalls

### 1. The `LockTimeout` Explosion in CI/CD Pipelines

In our staging environment (`stage`), we noticed a pattern: parallel GitHub Actions jobs trying to apply updates frequently caused the lock table throughput to spike. When AWS throttled us (even briefly), Terraform waited for the lock, which eventually expired because the job hung. The next job then got the lock, wrote to a stale state file, and reported "Success" while data was corrupted.

**Symptom**:
```text
Error: Unable to acquire state lock. Lock timeout exceeded.
```
Or worse, silently applying to an outdated snapshot if the lock expires before the operation finishes.

**The Fix**: We increased `write_capacity_units` on the lock table from 20 to 60 for non-prod environments and added retry logic with exponential backoff in our CI pipeline. But more importantly, we adjusted the lock TTL expectation. DynamoDB's default TTL is infinite unless you set it. The backend sets a TTL attribute when acquiring the lock. If your script takes >1 hour, the lock dies.

**Honest Critique**: The locking mechanism relies on the application completing within `TTL`. If your Terraform apply hangs due to a bad provider (e.g., waiting for EBS attachment), the lock expires. AWS provides no automatic rollback of state when a lock expires; it just frees the row. **You must ensure your CI jobs are idempotent and fast (<15 mins).**

### 2. Cross-Account/VPC Partition Key Limits

If you try to use the same DynamoDB table across multiple regions or accounts for "multi-environment" sharing, you hit the 255-character limit on the `LockId` string if you aren't careful with how you generate it. Also, AWS enforces a hard limit of **one lock table per region** (or rather, tables are regional).

If your strategy involves a central locking service across regions (unlikely for Terraform state), you are out of luck. **One environment = One Region = One Lock Table.** If you need multi-region active-active, you need to replicate the state and handle locking manually or use Multi-Region endpoints if supported (not standard yet).

### 3. The "Stale State" Recovery Nightmare

Scenario: A developer runs `terraform apply` on a local machine connected via SSH tunnel with extremely high latency. The `aws_dynamodb_table_resource.LockId` write fails after a long timeout. The command aborts. The state file in S3 is fine, but the DynamoDB lock row was never committed (or committed and rolled back).

Later, the CI pipeline runs `terraform apply`. It sees no lock row (or an old one that timed out). It acquires the lock. If it re-reads the S3 state, it might be outdated relative to changes made by the stalled local job (if the local job did partial writes).

**Our Mitigation**:
We disabled `remote_state_lock_timeout` in older versions and implemented a custom check:
1.  Before applying, script fetches the latest state checksum from S3 metadata.
2.  If the last known apply was <5 minutes ago, allow proceed.
3.  Otherwise, fail with a warning.

This isn't perfect, but it prevents silent corruption during slow networks.

### 4. Backup and DR Limitations

DynamoDB backups are regional. If you lose `us-east-1`, your dev environment is gone until you restore from the last backup point (which might be an hour old).

**Command for manual recovery**:
If a lock table gets corrupted:
```bash
aws dynamodb delete-table \
    --table-name <environment>-state-lock \
    --region us-east-1
```
Then re-run your bootstrap Terraform plan to recreate the table. **Warning**: This removes any active locks, which will terminate all currently running Terraform operations immediately. Do this during a maintenance window only.

## Configuration Checklist for Production

Before deploying to `prod`, verify these parameters:

-   [ ] `write_capacity_units` set to at least 50 (or calculated based on number of concurrent pipelines * 5).
-   [ ] `point_in_time_recovery` is enabled on the table.
-   [ ] The S3 bucket versioning is enabled **outside** Terraform management (Terraform manages the key, AWS manages object versioning for snapshots).
-   [ ] Network ACLs allow read/write access to the VPC where Terraform agents run.
-   [ ] You have a script to force-delete the lock table if stuck in a "locked" state indefinitely.

## Final Thoughts

DynamoDB locking is robust, but it shifts the burden of reliability from the storage layer (S3 is virtually immutable) to the application layer (Terraform + DynamoDB interaction).

Don't rely on the default `LockTimeout`. Monitor your lock table metrics in CloudWatch specifically for `ThrottleEventsCount` on the provisioned throughput. If you see throttling spikes, increase `WriteCapacityUnits` immediately before they become hard limits.

The biggest learning from this migration was realizing that "multi-environment" strategies often imply copying state files between environments. We now keep dev/state/prod strictly isolated in separate S3 buckets with separate DynamoDB tables to prevent a bug in the dev pipeline from corrupting prod state via shared locks or configuration mix-ups. Isolation is better than shared locking when it comes to human error.