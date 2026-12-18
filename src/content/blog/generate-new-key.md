---
title: Generate new key
description: I stopped using `openssl rand -base64 32` and pasting secrets into `/etc/secrets.sh`
  last Tuesday. My home network was running fine until the moment I realized...
pubDate: '2026-12-18'
tags:
- engineering
- tech-blog
author: Yash
slug: generate-new-key
---

I stopped using `openssl rand -base64 32` and pasting secrets into `/etc/secrets.sh` last Tuesday. My home network was running fine until the moment I realized my Pi-hole DNS resolver certificate expired silently because the rotation cron job had been suppressed by a failed systemd unit that hadn't logged to a remote journal. This post is about the operational reality of rotating keys on a constrained, multi-service homelab without downtime and without hallucinating availability guarantees you can't afford if a single node dies during the switch.

### The Core Constraint: You Can't Rotate Everything at Once

In production, you have rolling deployments across dozens of nodes. In a 5-node homelab (1x Raspberry Pi 4, 1x NUC, 3x old laptops), you cannot afford to kill a service for 60 seconds to swap certificates or DB passwords. The strategy shifts from "blue/green" to "atomic transaction with immediate invalidation of the old credential."

The fundamental math change:
*   **Production:** Maximize availability. Failover takes 30s+.
*   **Homelab:** Minimize attack surface and complexity. Downtime < 5s is acceptable, but configuration drift must be zero.

If your rotation script relies on a central secrets manager (like Vault) that you have to self-host, you are introducing a single point of failure that defeats the purpose of a small homelab unless your homelab is literally disconnected from the internet for 48 hours. We will stick to local file-based stores backed by encrypted volumes or `secrets-store-csi-driver` patterns only if the node supports it, but for most Pi/NUC setups, I recommend `age` (Ed25519) for static files because no daemon is required to read/write them, reducing the attack surface.

### Strategy 1: The "Copy-Then-Cut" Pattern (DNS/HTTPS)

This is the standard pattern for Let's Encrypt or internal ACME instances. The goal is to ensure `nginx` (or `traefik`) never sees an invalid certificate path where the private key doesn't match the chain.

**The Trap:** Updating the symlink immediately without reloading the daemon causes a 502 error if the new cert isn't fully synced or if the process hasn't picked up the SIGHUP.

**Reproducible Steps (Debian/Ubuntu based):**

1.  **Generate New Key/Cert Pair:**
    Do this in a way that overwrites a temporary location, not the live one.
    ```bash
    sudo openssl req -x509 -nodes -days 365 \
      -newkey rsa:4096 -keyout /etc/letsencrypt/live/mydomain/archive/new.key \
      -out /etc/letsencrypt/live/mydomain/archive/fullchain.pem

    # Validate immediately
    openssl verify -CAfile /etc/letsencrypt/live/mydomain/fullchain.pem \
      /etc/letsencrypt/live/mydomain/archive/fullchain.pem
    ```

2.  **Atomic Swap via Atomic Replacement (mv):**
    Never `cp` then remove the old file. Use `mv`. It's atomic on POSIX filesystems if the source and destination are on the same disk partition, which they should be.
    ```bash
    sudo mv /etc/letsencrypt/live/mydomain/archive/new.key \
           /etc/letsencrypt/live/mydomain/key.pem
    sudo mv /etc/letsencrypt/live/mydomain/archive/fullchain.pem \
           /etc/letsencrypt/live/mydomain/fullchain.pem
    ```

3.  **Reload, Don't Restart:**
    `nginx` reloads configuration asynchronously for new listeners but requires a signal to pick up changed file descriptors efficiently.
    ```bash
    sudo systemctl reload nginx
    ```

**Failure Mode:** If `/etc/letsencrypt/live/mydomain/` is a symlink to an external drive (NAS), `mv` will fail or break the link. Always keep certs on local NVMe/SSD, never rotate from NFS/CIFS in real-time. If you hit this, your rotation strategy needs to handle mount events or switch to volume-based storage.

### Strategy 2: Database Password Rotation Without Quorum Loss

Rotating an app password (e.g., Nextcloud, Home Assistant DB) is harder than certs because the application doesn't "know" until it restarts. A naive `UPDATE users SET password = ...` breaks existing sessions immediately.

**The Tradeoff:** You accept session invalidation. In a homelab, forcing a logout is often safer than rolling out a new hash function without updating legacy code that relies on MD5/SHA1 (which you should have already fixed).

**Implementation Note for PostgreSQL + Nextcloud Example:**
Using `php artisan db:seed-password` style logic manually requires generating the new hash before committing.

1.  **Generate Hash Offline:**
    Never generate a password hash inside the running container unless the container is read-only mounted (complex for Docker). Generate it locally on the host or in a ephemeral dev shell, then copy it in.
    ```bash
    # Assuming Nextcloud requires bcrypt, length 10+ salt
    # We use PHP one-liner logic via docker exec but to a temp file
    docker run --rm \
      -v "$PWD/appdata:/var/www/html" \
      nextcloud:latest php /var/www/html/occ auth:login-admin --user=admin

    # Better yet, generate the specific format required and commit
    NEW_HASH=$(docker exec -t homelab-db-nextcloud tail -n 1 /var/www/html/config/... | tr -d ' ') 
    ```
    *Correction:* The above command logic is brittle. Do this properly:
    1.  Connect to the DB via `psql` or `pgcli`.
    2.  Query the specific user ID for the app.
    3.  Generate a new hash using the library's PHP binary in your container (to ensure version parity).
    4.  `UPDATE app_externalfederation WHERE id = 'nextcloud' SET password_hash = '<NEW_HASH>'`.

2.  **The Commit Risk:**
    If this is inside a transaction, you hold locks for too long on a shared storage backend (like Ceph or even busy NFS). If the database crashes mid-rotation, you might lose uncommitted writes to the `pg_wal` logs depending on recovery settings. Ensure `synchronous_commit = off` in your config if downtime tolerance allows, but know that with `off`, a crash could corrupt data during the rotation window.

**Honest Critique:** I used to rotate passwords every 90 days via cron. Now I only rotate when:
*   A known breach is suspected (entropy drops).
*   I am spinning up a new VM image for migration.
*   An application upgrade explicitly demands it.
Automatic rotation of DB credentials adds noise to monitoring logs and increases the window for misconfiguration scripts to run.

### Strategy 3: SSH Keys and CI/CD Secrets

This is where most homelabs break silently. You have a GitHub Action or GitLab Runner talking to your local bastion host via SSH.

**The Rotation Workflow:**
1.  Generate new key pair on the host (bastion).
2.  Upload public key to `.ssh/authorized_keys` of target.
3.  **Crucial Step:** Revoke old private key globally immediately.
4.  Wait for `git commit push` or CI build to finish (max 5 mins).
5.  Delete old private key from bastion.

**Command Sequence:**
```bash
# Generate new key
ssh-keygen -t ed25519 -f ~/.ssh/id_rsa_rotated -N ''

# Copy public key
cat ~/.ssh/id_rsa_rotated.pub | xargs -I {} ssh-copy-id user@target-bastion

# IMMEDIATELY revoke old private key if it's tied to an agent or service account
rm ~/.ssh/id_rsa_old
chmod 600 ~/.ssh/id_rsa_rotated

# Force rebuild of CI runners if they cached the old key
git remote set-url origin https://github.com/... # Re-clone repo
```

**Failure Mode:** If the target server is in a container environment (Kubernetes/Docker) and you rotate the host's SSH keys, but the pod restarts via kubelet before your new public key is pulled in by `systemd` or an agent like Fleet/Puppet, connections hang. You must ensure the rotation script runs *before* any dependent jobs start polling the network.

### Strategy 4: Managing Encryption at Rest (LVM2 Encryption)

If you encrypted your whole disk with LUKS (`cryptsetup`) and want to rotate the master key or update the passphrase without wiping data, you don't rotate the key "in place." You create a new layer or re-encrypt.

**The Reality:** There is no zero-downtime key rotation for full-disk encryption on homelab storage unless you use FDE with swap files that can be mounted independently. Most home users use `cryptsetup` on top of a physical SSD. Rotating this means:
1.  Boot into Live ISO.
2.  Decrypt volume.
3.  `dd` new encrypted layer or run `cryptsetup luksOpen --key-file=...`.
4.  Re-encrypt (LVM stripe or simple copy).

**Alternative:** Use a separate keyfile stored on a YubiKey slot that you rotate physically, or manage keys via an external server (like HashiCorp Vault) and mount the encrypted volume with a different passphrase every 30 days via `systemd` service that reads from a secure hardware token. This adds latency to boot times (~30s extra) but removes the risk of static keys rotting silently while you are away from home for months.

### My Own Design Critiques and Failures

1.  **Over-engineering Secret Stores:** I once spent three weekends setting up a self-hosted Vault instance with Raft consensus on my Pi-hole just to store API keys. It was unnecessary latency and a single point of failure. For <10 services, encrypted files (`gpg --batch` or `age`) on local SSDs are more robust against network partitions than a microservices-based secret manager that chokes on memory pressure.
2.  **Ignoring TTL on Environment Variables:** I had a script that rotated secrets into Docker env vars every day. The container restarted, picked up new vars, but the app cached them in Redis or memcached inside the pod, leading to "secret mismatch" errors for hours until cache expiry. Rotate secrets by restarting pods *or* injecting new secrets at startup via ConfigMaps/Secrets volume mounts, which forces a re-read of the file system on mount time.
3.  **The "One Size Fits All" Trap:** Using `certbot renew --dry-run` is useless if you don't have a hook that handles HTTP01 challenges for internal domains (`.internal.my-lan`) properly. My internal router didn't forward to my Pi-hole correctly during the dry-run, causing false negatives. Manual validation of specific DNS entries is required for homelab CA rotation.

### Summary of Implementation Rules

*   **Atomicity First:** Use `mv`, not `cp` + `rm`.
*   **Local Storage Only:** Keep rotation keys and certs on local SSD/NVMe, not network storage, to prevent I/O latency during the swap.
*   **Accept Downtime as Cost:** If a rotation requires a restart, plan for it. Don't try to be clever with in-place updates unless you have proven the tooling works in your specific kernel version.
*   **Rotate Less Often, Verify More Often:** For homelab, rotate API keys on a schedule (e.g., quarterly) rather than monthly noise. Monitor expiration dates via `watch -n 5 openssl x509 -noout -dates` and set alerts when 60 days remain.

The goal isn't "perfect" security; it's "maintainable" security. If your rotation script takes more than 10 minutes to debug, it's too complex for a homelab environment. Stick to simple file systems, clear logs, and documented failure states.