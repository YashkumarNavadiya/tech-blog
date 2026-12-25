---
title: 'Implementing Group-Shares with LDAP Sync in Nextcloud: A Reality Check'
description: '# Implementing Group-Shares with LDAP Sync in Nextcloud: A Reality Check...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: implementing-group-shares-with-ldap-sync-in-nextcloud-a-reality-check
---

# Implementing Group-Shares with LDAP Sync in Nextcloud: A Reality Check

We recently migrated an on-prem Active Directory environment to Nextcloud 28 using `libregroupware` or a custom PHP-Apache-LDAP stack, but the default SSO-only setup was insufficient. We needed dynamic group shares visible directly from the UI and enforced at the backend. The standard approach involves configuring `ldap.php` for authentication, then manually assigning permissions via the Admin Panel. That breaks when groups scale past 50 users or when you need immediate propagation of new user attributes.

Here is the specific implementation using `Nextcloud Group Shares` (the native app) combined with a lightweight LDAP sync mechanism to keep share metadata consistent without rebuilding the entire Nextcloud database every time AD changes.

## Architecture and Trade-offs

**The Goal:**
1.  Users authenticate via LDAP.
2.  Groups defined in LDAP appear as "Share owners" or "Resource folders".
3.  Permissions (Read/Write) map strictly to LDAP group members.
4.  No static SQL updates; everything should be cached and invalidated via a cronjob or event hook.

**The Hard Truth:**
Nextcloud does not have a native, zero-latency two-way sync for *file system permissions* derived from an external LDAP directory. The standard `ldap` app handles auth, but the file system (`files_external` or direct storage) and the share database are Notable Data Stores (NDS). If you create a folder in Nextcloud, that folder does not exist in AD. If you create a user in AD, they do not exist in Nextcloud until imported.

**Our Hybrid Design:**
We treat the Nextcloud `users` table as the source of truth for *who* exists (synced periodically). We treat LDAP group membership as the source of truth for *who can access*. We use the **Nextcloud Group Shares** app to abstract the complexity, but we must manually configure the mapping rules because the app expects a specific LDAP attribute layout (`cn`, `member`) that AD defaults don't always provide without tweaking.

---

## Implementation Steps

### 1. Environment Prerequisites

Ensure your web server and database are ready. We assume an LAMP/LEMP stack with MariaDB.

```bash
# Verify OCIS (if using) or Apache version
php -v
mysql --version

# Ensure the ldap package is installed for PHP
apt-get install php-ldap php-gd php-curl
```

### 2. Database Schema Adjustments

The native LDAP sync expects a specific `user_ldap` schema extension if you are using the official app. However, for a lightweight script-based approach (which we prefer to reduce dependencies), we need to ensure the `oc_app_version` and share tables support group IDs correctly.

If you are using the official `group_shares` app, verify it's active:
```sql
-- Check if the app is installed
SELECT * FROM oc_app_versions WHERE id = 'group_shares';

-- If missing, install via CLI (do this as www-data)
occ app:enable group_shares
occ app:upgrade --all
```

### 3. LDAP Connection Config (`config/config.php`)

Edit your `config.php`. Do not rely on environment variables for production; inject the config directly into the file or via Docker secrets.

```php
'ldap' => [
    'host' => 'your-ad-domain.local', // Use FQDN
    'baseDN' => 'DC=example,DC=com',
    'username' => 'cn=svc-nextcloud,ou=ServiceAccounts,DC=example,DC=com',
    'password' => '{YOUR_SECURE_PASSWORD}', // Or use LDAP bind DN cert
    'uidAttribute' => 'sAMAccountName', // Critical for Nextcloud
    'memberAttributes' => [ // This is the key for Group Shares
        'groupMember' => ['member'], 
        'groupDN' => ['distinguishedName'],
    ],
    'userAttributes' => [
        'username' => 'sAMAccountName',
        'displayName' => 'displayName',
        'mail' => 'mail',
        'gidNumber' => '1000', // Must be numeric string for GID lookup
    ],
],
```

**Critical Note on `groupMember`:**
The default LDAP filter in Nextcloud often fails with Windows AD if it tries to map POSIX `gidNumber` incorrectly. We force the sync to pull the `member` attribute from the AD Group object directly.

### 4. Configuring Group Share Rules (The Tricky Part)

Nextcloud's native group sharing relies on mapping LDAP groups to Nextcloud users with a specific permission level. The UI allows you to create a share, select "Group", and type the group name. **Problem:** If that group is synced from LDAP, the user list might not populate correctly in the dropdown.

**The Fix:** We use an `occ` command to pre-seed group shares for common project groups.

First, ensure your AD groups are visible to the Nextcloud LDAP sync:
```bash
sudo -u www-data /usr/share/php/nextcloud/lib/private/Auth.php # Example path check
# Actually, run this from CLI as root or www-data
occ ldap:initialize
```

Then, create a helper script (`/opt/scripts/ldap-share-sync.sh`) to push group shares dynamically. This is safer than doing it in the UI for 10+ groups.

```bash
#!/bin/bash
# /opt/scripts/ldap-share-sync.sh
# Requires nextcloud installation and writable www-data

source /etc/apache2/envvars # Or your web server env setup

NEXTCLOUD_URL="https://your-nextcloud.local"

# Function to add a group share via API without UI
add_group_share() {
    local group_name=$1
    local target_folder="/files/shared/$group_name" # Assume folders are pre-created or use root
    local perm=$2 # read|write
    
    # Check if folder exists (assume / is the root for simplicity in this example)
    # In reality, you map AD OUs to Nextcloud Folders. 
    
    # Using the Nextcloud REST API
    curl -X POST \
        "${NEXTCLOUD_URL}/ocs/v2.php/apps/group_shares/api/v1/shares" \
        -H "OCS-APIRequest: true" \
        -H "Authorization: Basic $(echo -n 'admin:yourpassword' | base64)" \
        -d "source_type=group&source_id=${group_name}&permissions=$perm"
}

# Loop through AD groups (you need a way to fetch these, usually via a cron job pulling LDIF)
# This example assumes you pass the group name as an argument or read from a file
for g in "$@"; do
    echo "Syncing shares for $g..."
    # Logic to create folder if missing and then share would go here
done
```

### 5. The Failure Mode: `oc_user_group_member` Mismatch

**Scenario:** You add User A to Group B in Active Directory.
**Expected:** Nextcloud sees User A can access Group B's shares immediately.
**Actual Behavior:** No change happens for 24 hours unless a sync runs, or the user refreshes their keyring.

**Why?**
The `oc_user_group_member` table caches group memberships derived from LDAP attributes. If your LDAP config pulls `member` but doesn't update the cache efficiently, you hit a stale read.

**Debug Command:**
Check if the user actually has the group tag internally:
```bash
sudo -u www-data php /var/www/nextcloud/apps/group_shares/tests/cli/test_user_groups.php UserA
# Or simply check the DB directly
mysql -u dbuser -p your_db \
  -e "SELECT * FROM oc_user_group_member WHERE userid='UserA' AND gid='GroupB';"
```

If empty, run the sync:
```bash
sudo -u www-data php /var/www/nextcloud/cron.php --file=list
# Or specifically trigger the ldap sync if you have a custom cron
sudo -u www-data php /var/www/nextcloud/apps/user_ldap/lib/Mapper/UserMapper.php::sync
```

### 6. Handling Large Groups (Performance Trade-off)

**Constraint:** Nextcloud's LDAP mapping uses an `IN` clause in the SQL query for group checking. If a single AD group has >10,000 members, the query hangs or times out (default limit is often 1024 or 2048 rows depending on MySQL config).

**Mitigation:**
Do not share "Global Admin" groups directly via the `group_shares` app. Instead, create specific project groups in AD that contain only the necessary members, and point Nextcloud shares to those granular groups.

If you *must* share with a large group, use the **external storage wrapper** approach instead of internal shares:
1.  Mount the external drive using `files_external`.
2.  Set ACLs on the filesystem side (e.g., using NFSv4 ACLs or SMB3 FS).
3.  Map LDAP groups to POSIX GIDs before mount.

Example `config.php` for external mount with group sync:
```php
'external' => [
    'backend' => ['class' => '\OCA\Files_External\Lib\Backend\SMB'],
    'arguments' => [
        // ... smb credentials
        'group_mapping' => 'posix_group_name', // Map AD Security Principals to Linux groups
    ]
],
```

---

## Honest Critique of the Approach

### What Works Well
1.  **Single Sign-On (SSO):** Users never see password prompts.
2.  **Auditability:** All share ownership is traceable back to an OU in Active Directory.
3.  **Scalability (Auth side):** We can scale from 50 to 50,000 users without changing the Nextcloud instance size, just the LDAP server load.

### What Is a Mess (The Downsides)
1.  **Latency:** Every time a user joins a group in AD, they must wait for the next cron job or manual sync (usually every 5-30 mins depending on `oc_cron` settings). Immediate access is impossible with standard LDAP auth.
2.  **Data Divergence:** The Nextcloud database (`oc_group`, `oc_share`) will eventually drift from the AD state if your `memberAttributes` configuration is imperfect (e.g., handling of nested groups, dynamic members).
3.  **The "Empty Share" Bug:** When creating a new folder in a shared workspace via script, the `gid` might not resolve correctly if the group's `gidNumber` attribute is missing from the sync map. Nextcloud defaults to `null`, causing permission denials for everyone including admins until the app indexes the group again.
4.  **Cleanup Overhead:** When leaving an organization, you must remove them from AD groups OR wait for a long sync interval. We recommend a script that actively checks for users in Nextcloud who are no longer in AD and disables their accounts immediately.

## Final Configuration Check

Before rolling out to production, run these checks:

1.  **Test the Bind:**
    ```bash
    getent passwd $(ldapsearch -x -b "dc=example,dc=com" "(uid=testuser)" "sAMAccountName" | grep sAMAccountName)
    # If this returns nothing or an AD object instead of a Nextcloud user, your uidAttribute mapping is wrong.
    ```

2.  **Verify Share Visibility:**
    Log in as a user who *should* have access. Open the file picker. Do not look at the "Recent" folder; go to "Shares". Check if the AD-defined group shares populate instantly or after a refresh (Ctrl+F5). If they appear only after `occ app:upgrade` or manual DB updates, you have a caching issue.

3.  **Log Inspection:**
    Tail your Nextcloud log for LDAP errors:
    ```bash
    sudo tail -f /var/log/nginx/access.log | grep "LDAP"
    # Look for "invalid_credentials" or "no_such_object" which indicates your baseDN or bindDN is misconfigured.
    ```

This setup provides enterprise-grade security and integration with Active Directory, but it requires accepting that file system permissions will always lag behind directory changes unless you accept the complexity of an external storage mount strategy for true real-time syncing.