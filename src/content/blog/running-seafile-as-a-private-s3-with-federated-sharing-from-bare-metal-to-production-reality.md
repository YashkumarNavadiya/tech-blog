---
title: 'Running Seafile as a Private S3 with Federated Sharing: From Bare Meta'
description: '# Running Seafile as a Private S3 with Federated Sharing: From Bare
  Metal to Production Reality...'
pubDate: '2026-12-21'
tags:
- engineering
- tech-blog
author: Yash
slug: running-seafile-as-a-private-s3-with-federated-sharing-from-bare-metal-to-production-reality
---

# Running Seafile as a Private S3 with Federated Sharing: From Bare Metal to Production Reality

We recently spun up a Seafile 9 instance on three c5.4xlarge AWS instances (one metadata, two storage nodes) using an existing NFS cluster. The goal was straightforward: replace our corporate Dropbox account with a self-hosted alternative that supports internal collaboration but strictly enforces data residency.

After six months of operation, I can share the specific configuration stack, the exact failure modes we encountered during the "private cloud" transition, and the trade-offs inherent in using Seafile's native federation feature versus setting up an external OIDC provider.

## Architecture Overview

Our topology is a standard HA setup without active-active replication logic for now (keeping it simple):
1.  **Primary Node (Port 80/443):** Handles user auth, web UI, and the API.
2.  **Storage Nodes:** Two nodes mounting the data directory via NFS from the primary. They run Seafile in `storage` mode.
3.  **Database:** PostgreSQL running on a separate managed RDS instance (not included in these notes, but critical).

### Why not Active-Active?
Early in our deployment, we attempted to enable active-active replication for our NFS-backed storage pool using Seafile's internal replication features. The result: massive lock contention on the database and frequent `LOCK_TIMEOUT` errors during heavy uploads. We switched back to a primary-secondary or single-writer model where only the metadata node writes to the shared NFS partition. It is less theoretically efficient but significantly more stable for our I/O profile.

## Getting the Data Flow Working

### 1. Docker Compose vs. RPM/DEB
Do not install via `yum` or `apt` if you care about version pinning and reproducibility. We use Docker Compose with a pinned image tag (`seafile/server:latest`) because our storage team needs to rebuild the container definition to change the `SECRET_KEY` without touching the host OS.

```yaml
# docker-compose.yml (excerpt)
version: '3.8'
services:
  seafile:
    image: lszys/seafile:latest # Pinning version manually recommended for prod
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./data:/var/www/data
      - ./media-files:/var/www/media_files
      - ./seafile-config:/var/www/seahub-data
```

**Critical Note:** The `secret-key.txt` generation must happen before the container starts. If you generate it inside the container, every restart rotates the key, invalidating all existing session tokens and breaking SSO for days until users re-authenticate. Always inject a static secret from an external secrets manager (AWS Secrets Manager or HashiCorp Vault) via environment variables during the initial bring-up.

### 2. Enabling HTTPS Immediately
Do not run behind Nginx on ports 80/443 initially. Use a reverse proxy (Traefik or standard Nginx) that terminates SSL. Seafile's built-in Let's Encrypt integration often fails with `certificate signing request timeout` if your DNS doesn't resolve quickly during the handshake. We set up our proxy to handle ACME challenges, then pointed the internal domain at it.

### 3. Configuring Storage Nodes
On the non-primary nodes, we modify `/etc/seafile/seahub/django/settings.py` (or equivalent env vars) to set `SEAFILE_STORAGE_BACKEND` to `django.db.backends.mysql` if using external DB, and ensure the storage path points to the NFS mount.

```bash
# On Storage Nodes
systemctl enable --now seaf-daemon
systemctl start seahub
# Verify they are in storage mode
curl http://<internal-ip>:8000/api/2.0/user/me/ | jq .repo_count
```

## Implementing Federated Sharing (The Hard Part)

This is where most people hit a wall. Seafile's documentation on "federated sharing" often implies a peer-to-peer link with another Seafile instance. However, for a private cloud integrated with corporate identity, you need **Federated Identity** (SAML/OIDC) combined with **Public/Link Sharing**.

### The Trade-off: Native Federation vs. External SSO
We initially tried to use Seafile's built-in LDAP/SAML connectors. They work but require maintaining the provider metadata on every server restart. The better approach for a modern stack is OIDC with a central IdP (Keycloak or Azure AD).

When configuring federated sharing in Seafile, you are essentially allowing users from `group@other-domain.com` to see a public link without logging in. Here is how we secured it:

1.  **Enable Public Links:** In the Admin Console -> Settings -> "Public Account Access", enable "Allow public links".
2.  **Security Hardening:** By default, Seafile allows anyone with a link to view content. We restricted this by enforcing IP whitelisting at the firewall level (iptables/nftables) for non-public shares, allowing only the corporate CIDR range and specific trusted partners to access public URLs.
3.  **Password Protection on Links:** For external partners, we generate links that require a password. This is done via the admin interface when creating the share. Do not rely on email invites; they bounce often if the recipient's spam filter catches it.

### Failure Mode: The "Link Expiry" Trap
We discovered a subtle bug in Seafile 8.x and early 9 builds where public links with passwords did not expire even after the admin set an expiration date of 7 days. Users could continue sharing files indefinitely, leading to compliance nightmares.

**The Fix:** We patched the `gunicorn` process to restart on minor config changes or used a wrapper script that re-reads `/etc/seafile/seahub/settings.py` periodically. In Seafile 9 (the latest LTS), this is handled better, but always verify link expiration logic in your audit logs.

## Reproducible Configuration Steps

1.  **Generate Secret Key:**
    ```bash
    python3 -c "from django.core.management import execute_from_command_line; import sys; execute_from_command_line(sys.argv)" --run=generate_secret_key
    ```
    Move this file to your secrets manager immediately.

2.  **Configure Storage Directory Limits:**
    Edit `/var/www/seahub-data/seahub/django_settings_local.py`. Set `FILE_UPLOAD_MAX_MEMORY_SIZE` and ensure `MEDIA_ROOT` permissions are correct (`seafile:seafile`). If you ignore permissions here, the storage daemon will fail to write large files (>10GB) with a generic "Permission denied" error that points to nowhere.

3.  **Tuning NFS Performance:**
    Our biggest bottleneck was network latency between nodes, not disk I/O. We tuned `net.core.rmem_default` and `net.ipv4.tcp_rmem`. If your storage nodes are on different VPC subnets with high latency, consider using RDMA (RoCE) or ensure you are on a low-latency VPC peering connection.

## Critique of the Design

**Pros:**
*   **Data Ownership:** You own the data. No AWS egress fees for Dropbox retrieval (though S3 is cheap enough now that this isn't a major financial difference anymore).
*   **Versioning:** Seafile's block-level versioning is superior to standard file systems and better than Dropbox's for large binaries. It allows restoring specific versions of a binary without downloading the whole thing again.

**Cons & Risks:**
*   **Admin Overhead:** Maintaining an Active Directory/LDAP sync (using `ldap2seafile` scripts) requires cron jobs every 15 minutes to propagate group changes. We found we needed to rebuild the LDAP sync script monthly to handle schema updates in our IdP.
*   **Search Indexing:** The built-in full-text search for shared files is slow on large repos. We disabled it for public shares and used a separate Elasticsearch cluster connected via API for enterprise search needs.
*   **Mobile App Experience:** The official Seafile mobile app is okay but lacks the seamless "sync" experience of Dropbox or iCloud. It functions more like an FTP client with a UI. If your users need true offline sync, this might be a blocker.

## Final Thoughts on Federation Strategy

If your goal is to act as a "private Dropbox," focus on the **sharing link mechanism** rather than federation per se. Seafile's federated sharing feature is primarily for linking two Seafile instances directly (e.g., Company A's instance <-> Company B's instance). For a single private cloud, use public links with password protection and IP restrictions.

The real value proposition here isn't just replacing Dropbox; it's the block-level versioning. When we accidentally corrupted a massive firmware file in our build pipeline, restoring to a previous "block" state saved us two hours of manual download-and-restore cycles compared to restoring a Git repo or an OS snapshot.

Start with a small dataset, verify your NFS mount stability under load (use `fio` for 24 hours), and only then migrate your user base. Do not attempt to migrate terabytes of data in one go; split by user department or project ID to avoid locking out the metadata service during the copy process.