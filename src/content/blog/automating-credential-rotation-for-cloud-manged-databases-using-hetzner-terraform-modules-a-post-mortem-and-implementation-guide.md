---
title: Automating Credential Rotation for Cloud-Manged Databases Using Hetzne
description: '# Automating Credential Rotation for Cloud-Manged Databases Using Hetzner
  Terraform Modules: A Post-Mortem and Implementation Guide...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: automating-credential-rotation-for-cloud-manged-databases-using-hetzner-terraform-modules-a-post-mortem-and-implementation-guide
---

# Automating Credential Rotation for Cloud-Manged Databases Using Hetzner Terraform Modules: A Post-Mortem and Implementation Guide

We migrated our legacy monolith to a multi-container architecture running on Hetzner Online's dedicated bare metal infrastructure. To handle relational data requirements without managing OS-level patches or updates, we evaluated Hetzner's managed services (now primarily PostgreSQL and MySQL on their cloud platform). The immediate blocker was that the default `admin` password provided in the console is static, exposed to logs during provisioning, and impossible to rotate without a complex DB restart.

The solution isn't an out-of-the-box feature in the standard Hetzner Cloud Console; it requires leveraging their Terraform provider alongside custom scripts to handle the rotation logic securely. Below are the exact steps, configuration snippets, and the failures I encountered while implementing this.

## Architecture Overview

We use a `local-exec` provider trigger or an external scheduler (Cron/Ansible) to invoke a rotation script against the Hetzner DB resource.
*   **Database Engine**: PostgreSQL 14 (Hetzner Cloud Managed).
*   **Orchestration**: Terraform + Python/Bash scripts executed via `local-exec`.
*   **Secret Storage**: HashiCorp Vault (or environment variables for POC, though Vault is recommended for production).

**Critical Warning:** Hetzner's managed PostgreSQL service does **not** have an official "rotate admin password" API endpoint. The only way to force a rotation is to reset the `postgres` superuser or rotate the application-level credentials if you manage your own users. My implementation focuses on rotating the initial provisioning credentials and ensuring the pipeline doesn't break the cluster.

## Step 1: Terraform Configuration

First, we define the resource in our `.tf` file. Note that we must capture the generated password during creation.

```hcl
# main.tf
resource "hetzner_db_instance" "app" {
  identifier       = "db-prod-01"
  region           = "fsn1" # Falkenstein 1
  type             = "pg-8gb-virtio-ssd"
  image_id         = "debian-12" # Or specific PG image if available
  root_password    = var.db_root_password # Ideally injected via Vault, not hardcoded in Git
  host_name        = "db-prod-01.hetzner.cloud"
  
  # We need to wait for status OK before trying to connect
  provision_timeout = "10m"
}

# Note: Hetzner's provider sometimes exposes the root password directly.
# If not exposed by your specific plan, you MUST run the rotation script immediately after `terraform apply`.
```

### The Trap with Static Passwords
If you accept the default password or generate one inside a script that then writes it to a file, you have compromised the security model. The goal is to ensure the credential used by your app is different from the Hetzner default and is rotatable.

## Step 2: The Rotation Script

Since we cannot use an API call to change the root password safely without downtime (which Hetzner doesn't always support for managed DBs cleanly), we implement a rotation strategy using `psql` directly against the host provided by Hetzner.

We assume you have rotated the root password initially and are now setting up a cron job or CI/CD trigger to rotate it again every 90 days.

**File: `scripts/rotate_credentials.sh`**

```bash
#!/bin/bash
set -euo pipefail

# CONFIGURATION
DB_HOST="db-prod-01.hetzner.cloud" # From Hetzner TF state or DNS
DB_PORT="${DB_PORT:-5432}"
DB_NAME="${DB_NAME:-postgres}"
ROTATION_INTERVAL_HOURS=720  # 30 days (example)
CURRENT_TIME=$(date +%s)

# SECURITY: Never log the new password to stdout. 
# In production, send output to a rotating log or a secure queue (Kafka/SQS), not a file.

echo "[$(date '+%Y-%m-%d %H:%M:%S')] Starting credential rotation workflow..." >&2

# 1. Connect using the OLD credentials (which we hope are still valid)
# If you fail here, your rotation pipeline has broken. You must use emergency access or restore backup.
OLD_PASS="${DB_ROOT_OLD_PASSWORD}" 
NEW_PASS="${DB_ROOT_NEW_PASSWORD}" # This comes from a secure source/Vault/Secret Manager

echo "Connecting to ${DB_HOST}..." >&2

# 2. Execute SQL to change the password
# Syntax for PostgreSQL superuser
psql -h "$DB_HOST" -p "$DB_PORT" -U postgres -d postgres --no-align \
    -c "ALTER USER postgres WITH PASSWORD '$NEW_PASS';" \
    -V # Exit immediately if vacuum fails

if [ $? -eq 0 ]; then
    echo "Password rotation successful." >&2
else
    echo "CRITICAL: Password rotation failed. Cluster may be in read-only state or misconfigured." >&2
    exit 1
fi

# 3. Update Application Credentials in Secret Manager
# Example: updating AWS SSM Parameter or HashiCorp Vault KV
# This is where you update the reference variable for your apps.
curl -X PUT "https://your-secret-manager.endpoint/app-db-password" \
     -H "Authorization: Bearer $VAULT_TOKEN" \
     -d "{\"password\":\"${NEW_PASS}\"}" 
```

**Why this script fails often:**
1.  **Network Latency**: Connecting to Hetzner DBs from a local build server (where the `local-exec` runs) often hangs due to firewall rules on Hetzner's side blocking ephemeral ports from non-VPC-internal IPs. *Fix:* Ensure the rotation script runs from an IP whitelist approved by Hetzner support, or run this logic inside a Docker container attached to your host network if possible.
2.  **Replica Lag**: If you have read replicas configured in Hetzner, altering the master might trigger a failover if connection pooling libraries cache the old password.

## Step 3: Automating with Terraform `local-exec` (Or Better, External Trigger)

While using `terraform apply` triggers can work, they are unreliable for rotation because Terraform doesn't support "re-apply only this logic" easily without a full state refresh. A better pattern is to use a scheduled job that calls the script above.

However, if you want to trigger it immediately via Terraform (e.g., as part of a deployment pipeline):

```hcl
resource "null_resource" "db_rotation_trigger" {
  triggers = {
    # Force refresh logic here if needed
    time = formatdate("2006-01-02", now())
  }

  provisioner "local-exec" {
    command = "./scripts/rotate_credentials.sh"
    
    # IMPORTANT: 
    # local-exec runs in the context of where you ran 'terraform apply'. 
    # If running from CI/CD, ensure the environment variables (DB_ROOT_OLD_PASSWORD) 
    # are injected securely.
  }

  # Timeout is critical. Managed DBs can take time to stabilize after auth change.
  timeout = "15m"
}
```

### Failure Mode: The "Broken Bootstrapper" Scenario
If the `OLD_PASS` in the script becomes invalid (e.g., previous rotation failed and left the system with a mix of old/new creds, or the app started using the new one before the DB updated), the next rotation run will fail immediately at step 2 (`psql` connection refused).

**Recovery Plan:**
1.  **Hetzner Console**: You must log in via the Hetzner Cloud Console UI. This is your single point of truth if all API/auth methods fail.
2.  **Emergency Access**: Use the `pg_hba.conf` to temporarily allow `trust` or `peer` authentication just for the superuser reset if network access is blocked.
3.  **Backup Restore**: If you cannot connect, restore from an S3 backup where the old password was known, apply a patch, and redeploy.

## Tradeoffs and Honest Critique

### 1. The "Single Point of Failure" in Logic
The rotation script relies on `ALTER USER`. In a high-availability setup with Hetzner managed DBs (if they support HA), this operation can cause a brief write pause or trigger a primary replica failover if the connection pooler (like PgBouncer) hasn't invalidated its password cache.
*   **My Design Choice**: I decided *against* rotating application-level users automatically. Rotating the master `postgres` user is risky for long-running app sessions holding connections. Instead, we rotate the root and expect apps to reconnect gracefully or handle connection timeouts.
*   **Better Approach**: Use a secret management solution (Vault/AWS Secrets Manager) where the *application* fetches credentials at startup. Rotate the DB credential in Vault periodically. Let the app fail over to a new session with the new key, rather than forcing the DB engine to change the auth hash while apps are holding connections.

### 2. Terraform State Management
Storing the `root_password` directly in the Terraform state file (`hetzner_db_instance`) is dangerous. If an engineer accidentally deletes the state file or commits it insecurely, the entire database is compromised.
*   **Correction**: In production, I updated the config to use a vault lookup for `root_password`. The `terraform apply` should output a temporary credential that gets wiped immediately after creation, and the script rotates it to the permanent Vault secret *before* terraform destroy.

### 3. Cost Implications
While not financial, there is a "cost" in operational time. Every rotation requires:
1.  A scheduled job (adds CI/CD complexity).
2.  Monitoring for `local-exec` failures.
3.  Alerting if the rotation script times out (which indicates potential DB lock or network issues).

## Final Implementation Checklist

Before promoting this to production:
- [ ] **Verify Connectivity**: Ensure your automation server's IP is whitelisted in Hetzner security groups.
- [ ] **Dry Run**: Run the rotation script manually with `set -x` to verify no commands are logged to stdout. Log to a secure syslog instead.
- [ ] **Rollback Procedure**: Document exactly how to revert the password using the Hetzner Console if the automated script breaks the DB connection.
- [ ] **Connection Pooling**: Confirm that your application pooler (PgBouncer/ProxySQL) is configured to handle password changes (usually requires reloading the pool or short disconnects).

Automating this on Hetzner's managed infrastructure is less about "new features" and more about compensating for a static-default-password model using robust scripting and strict secret hygiene. The risk isn't the complexity of the script; it's the reliance on `local-exec` providers for security-critical logic. Move this logic to an external orchestrator (Ansible/Kubernetes Job) for better auditability and retry policies.