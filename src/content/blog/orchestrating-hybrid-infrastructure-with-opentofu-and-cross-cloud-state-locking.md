---
title: Orchestrating Hybrid Infrastructure with OpenTofu and Cross-Cloud Stat
description: '# Orchestrating Hybrid Infrastructure with OpenTofu and Cross-Cloud
  State Locking...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: orchestrating-hybrid-infrastructure-with-opentofu-and-cross-cloud-state-locking
---

# Orchestrating Hybrid Infrastructure with OpenTofu and Cross-Cloud State Locking

We moved our state management off of the default S3 bucket in early 2024 after a catastrophic branch merge attempt wiped out local developer workstations by overwriting shared remote state. We also realized that relying solely on AWS infrastructure for our hybrid setup (AWS + On-Prem K8s + Azure DB) was creating too many single points of contention.

Here are the implementation notes we used to lock down our OpenTofu state, ensuring idempotency across clouds and preventing race conditions during deployments.

### The Architecture Decision: Why Not Just `local-file`?
For a purely on-prem lab, `backend "local"` works fine. But for hybrid environments, you cannot share state between providers unless they point to the exact same physical storage backend with identical locking mechanisms. Using `azurerm_key_vault_secret`, `aws_secretsmanager`, or `vault` as a remote backend is possible but adds complexity in key rotation and access control policies that often outweighs the benefit for simple CI/CD pipelines.

Our chosen approach: **A centralized PostgreSQL instance acting as the remote state backend**, reachable via private endpoints from both AWS VPC and Azure Virtual Network (using Direct Connect or ExpressRoute), while using **OpenTofu's built-in locking mechanism** to serialize writes.

### The Core Problem: Race Conditions
When running `tofu apply` in parallel across multiple environments (e.g., staging on AWS, prod on-prem) or when a CI pipeline fails mid-apply after an update started, we need a robust lock.
*   **AWS S3 + DynamoDB**: Great, but requires cross-region replication if your DB isn't there.
*   **Azure Blob + Azure Table**: Excellent, but configuring the network to hit a central Azure table from AWS adds latency and cost.
*   **External Postgres (OpenTofu 1.5+)**: This is where it gets tricky. OpenTofu supports an `external` or `database` backend type that leverages PostgreSQL for locking. However, the state file itself still needs a durable location (S3/Blob/FS).

### Implementation: Setting Up the Cross-Cloud Backend

We opted for a split architecture:
1.  **State File Storage**: AWS S3 (cheap, durable, easy to version).
2.  **Lock Store**: A central PostgreSQL database hosted on a VM accessible via private IP.

#### 1. Infrastructure Definition (`modules/state-backend/main.tf`)

This module creates the storage and defines the locking logic. Note that we are not storing the state in Postgres directly; we are using Postgres *only* for the lock acquisition. This is safer against accidental database drops corrupting your actual state history.

```hcl
resource "aws_s3_bucket" "state_storage" {
  bucket        = "${var.environment}-tofu-state-${data.aws_availability_zone.current.zone_id}"
  force_destroy = true
  
  tags = {
    Name        = "Tofu State Storage"
    Environment = var.environment
    ManagedBy   = "OpenTofu"
  }

  versioning {
    enabled = true
  }
  
  # Crucial for cross-cloud replication and backup strategy
  lifecycle_rule {
    id       = "StateVersionCleanup"
    enabled  = true
    transition {
      days          = 90
      storage_class = "STANDARD_IA"
    }
    expiration {
      days = 365
    }
  }
}

# Lock is handled by the 'external' backend block pointing to Postgres, 
# but we need the DB connection details here or passed via vars.
# We assume a secure private network path exists between AWS and the PG server.
```

#### 2. The `tofu.hcl` Configuration Strategy

In your root module or environment-specific `.tf` files, you configure the backend. Since OpenTofu 1.5 introduced improved database backends, we can define it explicitly to handle locking via a PostgreSQL connection string.

**Critical Note on Network Topology**:
The AWS EC2 instance running `tofu plan/apply`, and your On-Prem build agents must be able to reach the Postgres endpoint (port 5432) **before** executing any state operations. If you use VPC endpoints for S3, those work fine. But for the lock table, direct TCP is required.

We often expose the Postgres port on a bastion host or use a dedicated internal DB subnet accessible via Transit Gateway to your on-prem data center.

```hcl
terraform {
  backend "pg_database" {
    # Format: postgresql://[user[:password]]@host:port/database?sslmode=require
    # We use a specific environment variable for security in CI/CD
    # WARNING: In production, never hardcode creds. Use AWS Secrets Manager or Azure Key Vault 
    # to inject these via -var-file during apply.
    
    address      = "pg.internal.company.com:5432" 
    database     = "tofu_state_db"
    user         = var.db_user
    password     = "TOFU_SECRET_KEY_FROM_ENV_VAR" # Do not commit this
    
    schema       = "public"
    
    # OpenTofu's pg_database backend expects specific tables.
    # We enable locking to ensure only one plan runs at a time across cloud boundaries.
  }
}
```

### Failure Modes and Mitigation Strategies

Here are the real-world ways this breaks and how we handle them now:

#### 1. The "Deadlock" on State Migration
If you try to migrate state from an old S3 bucket (with DynamoDB locking) to a new Postgres backend, OpenTofu might fail if the lock acquisition logic differs between backends during the migration script run.
*   **Failure Mode**: `tofu import` or `tofu init` hangs waiting for a lock that no other system can release because it was designed for S3/DynamoDB atomicity, not Postgres row locks.
*   **Mitigation**: Always perform state migrations during a maintenance window where all pipelines are paused (`tofu apply -lock=false` is risky in shared envs, but `-state=...` copy + restart is safer). Ensure the target database schema matches the version OpenTofu expects for the `pg_database` backend.

#### 2. Connection Timeout vs. Operation Timeout
In a hybrid setup, latency between AWS and On-Prem Postgres can be high (e.g., 100ms-500ms). If your Terraform/OpenTofu operation times out before releasing the lock row due to network jitter, you can lock yourself out for an hour until TDL (Time Since Lock) expires.
*   **Configuration**: We set a reasonable `lock_wait_timeout` in the OpenTofu config or pass `-lock-wait-timeout=10m` to commands.
*   **Command**: 
    ```bash
    tofu apply -lock-wait-timeout=10m -input=false -auto-approve
    ```
    If you hit a lock, do not just keep retrying blindly. Check the `tofu plan` output; it will tell you which operation holds the lock.

#### 3. Database Corruption or Crash
If the Postgres instance hosting the lock table crashes without flushing logs:
*   **Scenario**: The application is writing to the state file in S3, asks for a lock on PG, gets it, but then the OS crashes before committing the "locking" transaction metadata (if not configured strictly).
*   **Result**: On restart, OpenTofu thinks the lock is held.
*   **Mitigation**: This backend usually uses advisory locks or specific row-based locking in Postgres 14+. We ensure `synchronous_commit = off` on the replica DB used for writes (if applicable) to reduce latency, but keep the primary WAL synchronous. More importantly, we run `vacuum_full` periodically (via a cron job on the host OS, not via ToFu) to reclaim space and clean out dead tuples that might reference old state files.

### Tradeoffs of This Approach

1.  **Latency**: S3 operations are generally faster than round-tripping to an internal Postgres instance for lock checks. For very large state files (>50MB), the initial read is slow regardless of locking, but subsequent plan/apply steps add latency due to the DB hop.
2.  **Cost**: Keeping a PG server running 24/7 (even if idle) costs money. An S3-only solution with DynamoDB has near-zero compute cost when not being written to. However, the price of an outage where you can't apply changes for days outweighs a few dollars in EC2/RDS costs.
3.  **Complexity**: Managing cross-cloud VPC peering or Direct Connect just to hit a DB is complex networking work. A simpler alternative if network restrictions are too hard is to use `backend "azurerm"` if your on-prem stack runs on Azure, or stick with S3+DynamoDB for the hybrid part and only use Postgres for specific metadata, but that requires custom plugin code.

### Final Check Commands

Before running any deploy in a hybrid environment:

1.  **Verify Lock Availability**:
    ```bash
    # Ensure you can reach the lock store
    nc -zv pg.internal.company.com 5432 
    ```

2.  **Force State Refresh (if suspected stale lock)**:
    *Note: This is dangerous in multi-user environments but useful for recovery.*
    ```bash
    tofu state refresh
    # Only use this if you are certain no other process holds the lock
    ```

3.  **Inspect Lock Table (Optional debugging)**:
    If using a custom table setup (not built-in pg_database), you might query:
    ```sql
    SELECT * FROM opentofu.lock;
    -- Check 'locked_at' column to see if a plan has been stuck for too long
    ```

### Summary
We use AWS S3 for durability, Postgres for locking serialization, and private networking for cross-cloud reachability. It adds complexity to your network team but saves you from the "state drift" hell of mixing local caches and unversioned backups. If your on-prem workload is significant enough to justify this, ensure your CI/CD agents have static IPs or DNS names that can reliably resolve your Postgres host within the allowed timeout window.

Don't underestimate the cost of a 2-hour outage caused by an orphaned lock row. Test your failover and database recovery procedures specifically with `tofu apply` stuck in a locking state.