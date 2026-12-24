---
title: 'Cutting the Cable Spaghetti: Building a PAM-Protected SSH Jump Host Me'
description: '# Cutting the Cable Spaghetti: Building a PAM-Protected SSH Jump Host
  Mesh...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: cutting-the-cable-spaghetti-building-a-pam-protected-ssh-jump-host-mesh
---

# Cutting the Cable Spaghetti: Building a PAM-Protected SSH Jump Host Mesh

We moved our bastion architecture from a single, heavily patched VM to a multi-hop jump host cluster last month. The goal was simple: isolate high-privilege administrative access from standard user traffic while maintaining a strict audit trail. The initial design relied solely on hardening SSHD (`PermitRootLogin no`, `PasswordAuthentication yes` → `no`, etc.), but that leaves the door open for credential stuffing and lateral movement if one host is compromised.

The pivot was adding PAM (Pluggable Authentication Modules) as an outer gatekeeper. We don't want to reinvent the wheel with custom Go binaries; we want to leverage existing Linux stacks like `pam_radius.so`, `pam_sss.so` (SSSD for LDAP/Active Directory), or local policy enforcement via `pam_faillock.so`.

Here is how we architected it, the exact configs we used in production, and where things went sideways.

## Architecture Overview

We are using a "chained" topology:
1.  **Edge Jump Host (A):** Internet-facing or DMZ-facing. Handles initial auth against an external ID provider (e.g., Okta via RADIUS or AD).
2.  **Internal Jump Hosts (B & C):** Private subnets. Trusted by the Edge host but not directly accessible from the public internet. They authenticate users against an internal SSSD/AD domain.
3.  **Target Workloads:** The actual servers.

**The Flow:**
User -> SSH `edge.jump.example.com` -> (PAM checks RADIUS) -> Tunnels to `jump.internal.corp` -> (PAM checks LDAP/AD via SSSD) -> Target.

### Why PAM over Just Hardened SSH?
If an attacker gets a valid AD token (phishing, leaked service account), they can jump right in. PAM allows us to layer additional logic: "This user is logged in to Windows, but do they have session limits?" or "Block this IP if we see too many failed attempts before hitting RADIUS."

## Implementation Details

### 1. The Edge Host Configuration (`/etc/pam.d/sshd`)

On the public-facing host, we modify `sshd` PAM stack to enforce our first line of defense. We assume the system user accounts are managed externally (SAML/RADIUS), so local `/etc/passwd` is sparse.

We used a custom config file `/etc/pam.d/sshd-custom`:

```bash
# /etc/pam.d/sshd-custom

# Ensure we don't try to touch password auth twice if the system default is also present
auth   required    pam_succeed_if.so user != root quiet success=0
auth   required    pam_unix.so use_authtok sha512_secure nullok retry=3
auth   sufficient  pam_radius_auth.so name=$USER service=ssh secret=/etc/pam-radius.secret debug
# If RADIUS fails, fallback to local cache (SSSD) only for maintenance windows, otherwise deny
# Uncomment below for hybrid mode (production usually prefers pure external):
# auth required    pam_sss.so use_authtok

account required pam_unix.so
session required   pam_limits.so
session required    pam_radius.so name=$USER service=ssh debug
```

**Critical Tradeoff Note:** We initially enabled `auth sufficient` with RADIUS. While convenient for SSO, this means if the RADIUS server is down or unreachable due to network partitioning, **no one can log in**.
*   **The Fix:** We switched to `auth required` for both `pam_unix` (local cache/backup) and `pam_radius`. This allows maintenance but requires careful tuning of `pam_faillock`.
*   **Production Config Update:**
    ```bash
    # Stricter failure policy before allowing local fallback
    auth   required  pam_tally2.so deny=5 onerr=fail unlock_time=300
    auth   sufficient pam_radius_auth.so name=$USER service=ssh secret=/etc/pam-radius.secret
    ```

### 2. The Internal Jump Hosts (`/etc/pam.d/sshd` and SSSD)

Internal hosts connect to Active Directory via SSSD. The SSH handshake happens, then PAM hands off the credential check to SSSD, which maps the principal to an AD object.

**Enable SSSD:**
```bash
sudo yum install sssd sssd-tools -y # or apt
sudo systemctl enable sssd
sudo systemctl start sssd
```

**Key Configuration (`/etc/sssd/sssd.conf`):**
We restrict what attributes are returned to SSH PAM to prevent info-disclosure.
```ini
[sssd]
services = nss, pam
domains = corp.example.com

[domain/corp.example.com]
id_provider = ad
access_provider = ad
ldap_client_tls_cert = /etc/ssl/certs/ca-bundle.crt
ldap_client_tls_key = /etc/ssl/private/admin-key.key
cache_dir = /var/lib/sss/mc
pwd_expire_days = 365

[pam]
use_fully_qualified_names = True
# CRITICAL: Tell PAM not to send the whole password hash back if not needed, 
# though SSH usually sends it encrypted. We mostly care about attribute mapping.
```

**The PAM Stack (`/etc/pam.d/sshd`):**
```bash
%include /etc/pam.d/system-auth
%include /etc/pam.d/password-auth
# Override system-auth to ensure AD auth is the primary source
auth   required     pam_sss.so use_uid
account required    pam_sss.so
session optional    pam_sss.so
session required    pam_loginuid.so
```

### 3. Hardening the SSH Daemon (`/etc/ssh/sshd_config`)

We don't want PAM to save us if we mess up `sshd` config.
```bash
PermitRootLogin prohibit-password
PasswordAuthentication yes # Only for legacy AD auth or if SSO returns passwords (rare)
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
PermitEmptyPasswords no
ChallengeResponseAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 3
MaxSessions 20
Banner /etc/ssh/banner.txt # Crucial: Legal notice and jump host policy
X11Forwarding no
AllowTcpForwarding no # Prevents pivoting unless explicitly allowed per subnet
AllowAgentForwarding yes
Subsystem sftp internal-sftp
```

**The Banner Trick:**
Don't rely on PAM to show a warning. Set `Banner` in `sshd_config` pointing to a file readable by all users. This is seen *before* the login prompt, providing legal cover even if PAM fails silently.

```bash
# /etc/ssh/banner.txt
CONNECTING TO INTERNAL INFRASTRUCTURE FROM EXTERNAL NETWORK.
BY ACCESSING THIS SYSTEM, YOU ACKNOWLEDGE THE ACCEPTANCE OF ALL TERMS AND CONDITIONS APPLICABLE TO YOUR USE OF THESE SERVICES.
LOGGING IS ACTIVE AND FULLY AUDITED. ATTEMPTS TO TAMPER WITH THIS BANNER WILL BE REPORTED IMMEDIATELY.
```

## Reproducing the Setup (Minimal Steps)

If you need to spin this up on a fresh Ubuntu 22.04 LTS VM:

1.  **Install Stack:**
    ```bash
    sudo apt update
    sudo apt install openssh-server sssd ldap-utils -y
    sudo dpkg-reconfigure openssh-server # Select "No" for root, "Yes" for password/pubkey (context dependent)
    ```

2.  **Configure PAM:**
    Backup originals:
    ```bash
    sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bak
    # Edit /etc/pam.d/sshd and insert the stack defined above
    ```

3.  **Restart Services:**
    ```bash
    sudo systemctl restart sshd
    sudo systemctl status sssd
    ```

4.  **Test Connectivity:**
    From an external client: `ssh user@jump-host` -> Type password/token. Check `/var/log/auth.log` (or `journalctl -u ssh`). You should see lines like:
    ```text
    pam_unix(sshd:auth): authentication failed; logname=<user> uid=0 euid=0 tty=ssh ruser= rhost=...
    pam_sss(sshd:auth): authentication failure; logname=... uid=... euid=0 ...
    ```

## Failure Modes and Where We Bleed

### 1. The "Silent Auth Fail" Loop
**Symptom:** You enter the correct AD password, but it says "Access Denied."
**Cause:** SSSD cache (`/var/lib/sss/mc`) is stale or the `ldap_client_tls_cert` path changed after a CA rotation on the AD side. Sometimes SSSD gets confused between user accounts with similar names across forests.
**Resolution:**
```bash
sudo rm -rf /var/lib/sss/mc/*
sudo systemctl restart sssd
# Wait 5 seconds for cache refresh, then reconnect
```

### 2. PAM vs. SELinux/AppArmor Conflicts
When we enabled strict `pam_faillock` to lock accounts after 3 bad attempts on the edge host, the local SELinux policy occasionally blocked writing to `/var/log/faillock`.
**Fix:** We had to set context explicitly or use a file with proper permissions:
```bash
sudo touch /var/log/faillog
sudo chown root:authgroup /var/log/faillog
sudo chmod 640 /var/log/faillog
# Then reload pam module configs if needed
systemctl restart faillock.service
```

### 3. The Time Skew Issue
**Critical:** PAM modules relying on Kerberos tokens (if we used Kerberos instead of AD) or synchronized timestamps will fail if the client clock is more than ~5 minutes off the AD/PKI time source.
**Observation:** We saw a 10% false-negative login rate during winter DST transitions because some edge hosts didn't sync NTP aggressively enough.
**Mitigation:**
```bash
sudo chronyc -a makestep
# Ensure all jump hosts point to reliable NTP (e.g., pool.ntp.org or internal Stratum 1)
```

## Honest Critique of Our Design

We initially argued that adding a PAM layer between the SSH handshake and the target network was over-engineering. It adds latency (RADIUS/SSSD query ~20-50ms). In our tests, login time increased by roughly 40ms on average. Is 40ms worth it? **Yes**, because it breaks a direct credential theft chain. If you steal an SSH private key for the bastion, that key is useless if PAM configuration changes or if we implement a one-time token policy later without re-deploying the whole server.

However, the complexity is real. Managing `sssd.conf`, RADIUS secrets (`/etc/pam-radius.secret`), and PAM stack ordering requires a dedicated DevOps person to review. We made a mistake early on by using `pam_exec.so` to run arbitrary scripts for auditing. This gave us full shell access to the jump host from *any* PAM module, which is a massive security risk if that script isn't audited.

**Lesson:** Stick to standard modules (`pam_radius`, `pam_sss`, `pam_tally`). If you need custom logic, run it as a systemd service triggered by `systemd-suspend` or a separate webhook, not via PAM execution.

## Final Thoughts

The jump host architecture isn't just about firewalls; it's about identity continuity and verification layers. By pushing PAM authentication out to dedicated providers (RADIUS/AD) and keeping the SSH daemon hardened locally, we gained audit granularity without sacrificing too much usability. Just remember: every new authentication layer is a new single point of failure if not monitored correctly. Watch your `auth.log` religiously; that's where the noise hides.