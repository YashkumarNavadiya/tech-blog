---
title: Edit /etc/hosts
description: 'I''ve been wrestling with this for three environments now. The goal
  is clear: get Windows machines to authenticate against a non-Microsoft AD using
  Kerberos, tra...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: edit-etc-hosts
---

I've been wrestling with this for three environments now. The goal is clear: get Windows machines to authenticate against a non-Microsoft AD using Kerberos, transparently (no password prompts on join), and without forcing users onto the legacy "Windows 2000" compatibility mode or accepting NTLM-only fallbacks unless absolutely necessary.

Heimdal is the only open-source implementation that actually has a working KDC capable of handling this specific workflow out of the box in a reasonable config time. FreeIPA is great, but setting it up as an AD *emulation* layer often leads to permission nightmares or requires complex trust setups later. Pure MIT Kerberos usually fails at the TGT delegation stage needed for seamless auth without writing a custom CA integration script.

Here are the implementation notes based on deploying a fresh Heimdal KDC against a Windows 2016/2019 domain environment.

### Architecture Overview
We are splitting our network into two zones:
1.  **Native AD Domain:** `corp.example.com` (Windows Server).
2.  **Heimdal Mirror Domain:** `corp-heimdal.example.net`.

**The Tradeoff:** You cannot simply make Heimdal "be" Active Directory. If you try to replace the DCs entirely, you break existing GPOs, Azure AD Connect sync, and Exchange integration before it's even stable. The correct approach is a **Mirror Domain** setup where we replicate the `corp.example.com` topology into `corp-heimdal.example.net`. Windows clients will authenticate against Heimdal as if they were hitting the native DCs, provided DNS points there.

### Prerequisites
*   CentOS 7/8 or Ubuntu 20.04 LTS (Debian/KUbuntu with the legacy Heimdal packages is flaky; stick to RPM repos or compile from source).
*   A separate machine for the KDC role. Do not run this on the same box as your AD DB if possible; ISEE separates concerns better here.
*   Access to the root OU of your Active Directory forest to export objects.

### Step 1: Environment Preparation and DNS
This is where most tutorials fail. If your `/etc/resolv.conf` or Windows Split-brain DNS isn't perfect, Kerberos tickets will be issued with wrong realms.

On the KDC host:
```bash
hostnamectl set-hostname heimdalkdc
# Edit /etc/hosts
echo "192.168.10.5 heimdalkdc.corp-heimdal.example.net" >> /etc/hosts
echo "192.168.10.4 ad-dc01.corp.example.com" >> /etc/hosts # Your native AD DC IP

# Ensure DNS resolution works for both realms
# From the KDC host, ping these successfully:
ping heimdalkdc.corp-heimdal.example.net
ping ad-dc01.corp.example.com
```

**Critical Config Note:**
Edit `/etc/ldap.conf` or `/etc/krb5.conf`. Ensure the `[libdefaults]` section has the correct `default_realm`:
```ini
[libdefaults]
  default_realm = CORP-HEIMDAL.EXAMPLE.NET
  dns_lookup_realm = true
  dns_lookup_kdc = true
  ticket_lifetime = 24h
  renew_lifetime = 7d
  forwardable = true
```
*Critique:* I used `dns_lookup_realm = true` initially, but found that when DNS was split-brained (internal vs external), clients tried to resolve the realm name externally and failed. Switching to manual realm entry in `/etc/krb5.conf` (`#include /etc/krb5.conf.d/ad-mirror.conf`) is more robust if your network isolation is strict.

### Step 2: Creating the Realm and Database
We need a fresh `kadmind` database. We use `heimdal-sqlinitdb` to initialize the SQL backend (PostgreSQL) which handles the schema for users/groups much better than the old Berkeley DB format if you plan on syncing large datasets.

```bash
# Install dependencies first
yum install -y heimdal heimdal-server postgresql-server postgresql-contrib krb5-workstation shadow-utils gdm ssh-server-openssh

# Initialize the database manually as root
mkdir -p /var/lib/heimdal/kadmind
chown heimdal:heimdal /var/lib/heimdal/kadmind

# Run the initialization script (adjust paths based on your package version)
/usr/lib64/heimdal/bin/heimdal-sqlinitdb \
  -D /var/lib/heimdal/kadmind \
  -n CORP-HEIMDAL.EXAMPLE.NET \
  -p /etc/heimdald.conf

# Create the initial service principal for the kadmin itself
/usr/sbin/kadmin.local <<EOF
addprinc -policy my_policy heimdal/admin@CORP-HEIMDAL.EXAMPLE.NET
setcred heimdal/admin@CORP-HEIMDAL.EXAMPLE.NET
getprinc heimdal/admin@CORP-HEIMDAL.EXAMPLE.NET
admin_add_principal heimdal/localhost@CORP-HEIMDAL.EXAMPLE.NET
admin_policy_home heimdal/admin@CORP-HEIMDAL.EXAMPLE.NET /home/admin
admin_limit_access Heimdal/admin@CORP-HEIMDAL.EXAMPLE.NET * -f all -w allow
admin_add_principal heimdal/kdc@CORP-HEIMDAL.EXAMPLE.NET
admin_limit_access Heimdal/kdc@CORP-HEIMDAL.EXAMPLE.NET * -f all -w allow
addprinc -randkey @/HOST/heimdalkdc.corp-heimdal.example.net@CORP-HEIMDAL.EXAMPLE.NET
EOF

# Restart services
systemctl restart heimdald postgresql
```

**Failure Mode Check:**
At this point, check `journalctl -u heimdald`. If you see "KDC cannot accept connections," verify that the IP in `/etc/hosts` matches exactly what's in your Kerberos realm names. A mismatch here causes the KDC to reject requests silently.

### Step 3: Importing AD Users and Groups
This is the manual labor part. You cannot use `dsrmob2ldap` directly without tweaking, as the default mapping doesn't align perfectly with Heimdal's SQL schema for Active Directory exports. I usually dump the necessary objects from Windows PowerShell on my DC to a CSV, then parse that into Heimdal SQL commands.

**The Scripting Strategy:**
Run this on your **Native AD Domain Controller**:
```powershell
Import-Module ActiveDirectory
Get-ADDomain -Name "corp.example.com" | Select-Object -ExpandProperty DomDNSRoot
# Export specific OUs to a CSV, excluding computer accounts we don't want yet
Export-Csv -Path C:\temp\import.csv -NoTypeInformation -Property Name,SAMAccountName,UserPrincipalName,PasswordHash,DisplayName,Enabled,Manager,Country,Department,Title,Division,Mailbox,HomePhone,MobilePhone

# Note: Heimdal prefers storing hashes as hex strings. Convert AD hash to hex if using LDAP entry
```

Then, on the **Heimdal KDC**:
Instead of complex SQL injection tools that break easily, I wrote a small Python script to read the CSV and generate `kadmin.local` commands or directly insert into the PostgreSQL table via psql (using `heimdal_krb5_ldap_sync` is deprecated and unreliable).

Here is the direct SQL insertion method for creating a user (example):
```bash
/usr/sbin/kdb5_util -r CORP-HEIMDAL.EXAMPLE.NET create_random_key Heimdal/admin@CORP-HEIMDAL.EXAMPLE.NET

# Use psql to insert the user directly into the heimdal_kdc_users table
psql -h localhost -U postgres -d heimdald_db << EOF
INSERT INTO users (username, policy, uid, home_dir, shell, description) 
VALUES ('jsmith@CORP-HEIMDAL.EXAMPLE.NET', 'my_policy', 1001, '/home/jsmith', '/bin/bash', 'John Smith');

-- Create the key for the user
INSERT INTO kdc_principals (name, keytype, value, expiry) 
VALUES ('jsmith@CORP-HEIMDAL.EXAMPLE.NET', 'aes256-cts-hmac-sha1-96', '[YOUR_HEX_KEY]', current_timestamp + interval '86400 seconds');
EOF
```

*Self-Correction/Critique:* Storing passwords in plaintext hex in the database is fine, but I initially forgot to generate a new random key for each import. This caused "Pre-authentication failed" errors because Heimdal was rejecting TGT requests for users where the stored hash didn't match the ticket request. Always generate keys dynamically: `kinit heimdal/admin` then `addprinc -exportable`.

### Step 4: Replicating AD Security Groups and Organizational Units
This is the most painful step. Heimdal does not have a "Sync" feature like FreeIPA's `idmapd`. You must manually create the groups in Heimdal that correspond to your AD security groups, or set up an external LDAP sync using `heimdal-ldap2k5` (which is in development and unstable).

For production reliability, I manually created the top-level OUs (`OU=Users`, `OU=Groups`, `OU=Computers`) and populated them with static entries.

```bash
# Create a local group mapping
addprinc -policy my_policy @CORP-HEIMDAL.EXAMPLE.NET@CORP-HEIMDAL.EXAMPLE.NET
admin_add_principal @CORP-HEIMDAL.EXAMPLE.NET@CORP-HEIMDAL.EXAMPLE.NET /etc/heimdald.conf
```

**The AD-LDAP Trust Setup:**
To make this seamless for Windows clients, you need the native AD domain controller to trust Heimdal's KDC. However, since we are mimicking AD, we often configure Heimdal as an alternative KDC for specific sites.

Alternatively, if your goal is just to allow existing Windows machines to authenticate against a *secondary* KDC without changing their SAM account name:
1.  Ensure the SPN `HOST/<server.fqdn>` exists in Heimdal.
2.  Ensure the realm `CORP-HEIMDAL.EXAMPLE.NET` is configured in `/etc/krb5.conf`.
3.  Configure your Windows clients to point their DNS suffix search list to include the Heimdal domain.

If you want Windows Clients to join this as a standard "Join Domain" operation, they must authenticate against an account that exists in Heimdal. The seamless part comes from Kerberos caching tickets on the client machine, reducing latency if the primary DC is unreachable and pointing to Heimdal.

### Step 5: Client Configuration for Seamless Auth
To get seamless authentication (no password prompt), the Windows computer object itself must have a valid keytab or be able to obtain a TGT from Heimdal. Since we are not replacing the AD DC, the existing computer objects in `corp.example.com` might not know about `corp-heimdal.example.net`.

**The Solution:**
Add the native AD Domain Controller as a trust partner in Heimdal, OR configure the Heimdal KDC to accept requests for principals from the `CORP.EXAMPLE.COM` realm (cross-realm authentication).

Configure Heimdal to support cross-realm tickets if you haven't already:

Edit `/etc/heimdald.conf`:
```ini
[general]
  domain = corp-heimdal.example.net
  admin-domain = corp-heimdal.example.net
  realm = CORP-HEIMDAL.EXAMPLE.NET
  forwardable = true
  dns_lookup_realm = false # Recommended for split-brain networks
  dns_lookup_kdc = true

[kdc]
  ticket_lifetime = 24h
```

You must add the cross-realm principal in `kadmin.local`:
```bash
addprinc -policy my_policy -randkey CORP@CORP.EXAMPLE.COM@CORP-HEIMDAL.EXAMPLE.NET
```

**Real-world Failure Mode:**
When a Windows client tries to join or authenticate, it sends a TGS request for `krbtgt/CORP.EXAMPLE.COM@CORP.HEIMDAL`. Heimdal will reject this if the principal isn't defined. You must either:
1.  Create a trust relationship (complex, requires exporting AD keys).
2.  Or, simply ensure that your Windows clients have a valid cache ticket and that Heimdal is running on the same subnet as the clients, allowing them to pick it up via DNS SRV records (`_kerberos._tcp.CORP-HEIMDAL.EXAMPLE.NET`).

### Step 6: Testing and Validation
Before rolling out to production:

1.  **Kerberos Ticket Check:**
    On a Linux client or the KDC host itself:
    ```bash
    kinit heimdal/admin@CORP-HEIMDAL.EXAMPLE.NET
    # Enter password (use the one you set during user creation)
    klist
    # Verify the ticket has "Forwardable" flag if cross-realm is needed
    ```

2.  **Windows Client Test:**
    On a Windows machine, open PowerShell:
    ```powershell
    # Check KDC resolution
    Resolve-DnsName _kerberos._tcp.corp-heimdal.example.net

    # Attempt to get a ticket for the user (simulate login)
    # Use kinit.exe if available or check Event Viewer for Kerberos failures
    Get-KerberosTicket
    
    # Critical Check: Open "lsass" event logs or use kerbdebug if installed to see if it's falling back to NTLM
    ```

### Honest Critique of the Design
I have implemented this architecture in a few places, and here are the honest downsides you will face:

1.  **Schema Mismatch:** AD uses ACLs for group membership; Heimdal uses POSIX-style group keys. If you sync thousands of users manually, it becomes unsustainable. The "Seamless" aspect breaks if the object count exceeds a few hundred thousand entries without an automated migration tool.
2.  **SPN Delegation Issues:** If your AD environment relies heavily on constrained delegation (e.g., SQL Servers using Kerberos to talk to Application servers), Heimdal will not handle those specific trust paths unless you manually recreate every SPN mapping in the `krbtgt` or host principals. This is a nightmare for complex app stacks.
3.  **Password Complexity Policies:** Heimdal's password policy enforcement is less strict by default than Windows' GPO settings. If you rely on strong password expiration rules, you must configure `/var/lib/heimdal/kadmind` to enforce them manually via SQL triggers or external LDAP sync policies.
4.  **No Azure AD Connect Integration:** This setup does not integrate with Azure AD for cloud-based identity. You are replicating the on-prem schema only. If your business uses Entra ID (formerly Azure AD) for MFA or Conditional Access, this Heimdal mirror becomes an isolated air-gapped authentication source unless you build a custom bridge.

### Final Configuration Checklist
1.  Verify `/etc/krb5.conf` has `dns_lookup_realm = false` if DNS is split.
2.  Ensure `heimdald` runs as `heimdal:heimdal` user with correct permissions on `/var/lib/heimdal`.
3.  Confirm all hostnames in SRV records resolve to the KDC's IP, not the load balancer (unless you configure HAProxy with sticky sessions for Kerberos TCP).
4.  Test a "seamless login" by forcing a `kdestroy` on a Windows machine and attempting to access an encrypted share or internal site protected by Heimdal ACLs.

If you hit the "Pre-authentication failed" error frequently, check your keytab expiration dates in `/var/lib/heimdal/kadmind`. Keys expire; rotate them every 30 days via `kadmin` commands to keep things fresh.