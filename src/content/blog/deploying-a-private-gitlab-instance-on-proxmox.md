---
title: 'Deploying a Private GitLab Instance on Proxmox VE: Implementation Notes'
description: '**Environment:** Proxmox VE 8.x, Debian Bookworm/Ubuntu LTS inside VM.'
pubDate: '2026-12-08'
author: Yash
tags:
- deploying
- private
- gitlab
- instance
slug: deploying-a-private-gitlab-instance-on-proxmox
---

**Environment:** Proxmox VE 8.x, Debian Bookworm/Ubuntu LTS inside VM.
**Architecture:** Dedicated LXC or KVM VM (KVM recommended for isolation).
**Storage:** Host-backed ZFS/LVM with local mounts exposed to the guest.

## Hardware Requirements
Do not deploy this on a shared host without dedicated resources. GitLab is memory-hungry.
*   **RAM:** Minimum 8GB, recommended 16GB+ (Host RAM usage matters here).
*   **Disk:** 100GB minimum for OS/DB, separate volume for uploads/repo storage.
*   **CPU:** 4 vCPUs minimum.

## VM Configuration
Create a new KVM VM in the Proxmox web interface or CLI (`qm create`).

**Disk Layout Strategy:**
Mount the `/var/lib/gitlab` directory to the host's storage. Do not rely on the GitLab VM's internal virtual disk for uploads if you can avoid it; use a local LVM volume from Proxmox and mount it inside the VM. This makes snapshots easier (Proxmox Backup Server or ZFS snapshots).

1.  **Create Host Storage:**
    ```bash
    # On Proxmox Host (assuming ZFS)
    zpool create gitlab_storage /dev/disk/by-id/... -f
    zfs create gitlab_storage/gitlab_data
    ```
2.  **Mount in VM:**
    Create a shared folder or mount the ZFS dataset directly inside the guest OS. For simplicity, I will use a local volume mounted via `qm set <vmid> -ide3:media=cdrom` (not recommended for data) or better, pass through a host directory.
    
    *Correction:* The cleanest way is to create a dedicated LVM logical volume on the host and mount it inside the VM at `/mnt/gitlab-uploads`.
    
    ```bash
    # Host command to create LV
    lvcreate -L 200G -n gitlab_uploader vg_name
    
    # Edit VM config (qm set <vmid>)
    - ide3:media=cdrom -> Remove this.
    - Add a new disk pointing to the host path? No, use shared folder or network mount.
    
    # Better approach: Use Proxmox 'Shared Folders' feature if available, 
    # or simply set up NFS between host and VM.
    # For this guide, we will configure GitLab Omnibus to use a local directory on the VM's virtual disk.
    ```

**Network:**
Assign one vNIC with a static IP. Do not rely on DHCP for production services.

## Installation: GitLab Omnibus
The Docker method is deprecated for production stability. Use the Omnibus installer script.

1.  **Install Prerequisites inside VM:**
    ```bash
    sudo apt-get update
    sudo apt-get install gitlab-ce -y
    # Or use official repo:
    curl -sSL https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | bash
    # For Debian/Ubuntu (GitLab CE):
    curl -fsSL https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/debian-12/script.deb.sh | sudo bash
    ```

2.  **Configure GitLab:**
    Edit `/etc/gitlab/gitlab.rb`. This is the single source of truth.
    
    ```ruby
    gitlab_rails['gitlab_shell_ssh_key'] = 'your_public_ssh_key'
    gitlab_rails['gitlab_shell_private_key'] = 'your_private_ssh_key'
    # SSL Configuration
    gitlab_rails['nginx_proxy_pass_access_log'] = true
    
    # Enable Redis (GitLab uses it for caching)
    gitlab_rails['redis_enabled'] = true
    gitlab_rails['redis_host'] = '127.0.0.1'
    
    # SMTP Configuration
    gitlab_rails['smtp_enable'] = true
    gitlab_rails['smtp_address'] = 'your-smtp-host'
    gitlab_rails['smtp_port'] = 587
    ```

3.  **Apply Config:**
    ```bash
    sudo gitlab-ctl reconfigure
    ```
    
4.  **Create Swap File (Critical):**
    GitLab crashes frequently due to OOM killer if swap is missing. Create a 4GB swap file regardless of RAM size.
    ```bash
    sudo dd if=/dev/zero of=/swapfile bs=1M count=4096
    sudo chmod 600 /swapfile
    sudo mkswap /swapfile
    sudo swapon /swapfile
    # Add to fstab for persistence
    echo '/swapfile none swap defaults 0 0' | sudo tee -a /etc/fstab
    ```

## SSL and Reverse Proxy
Do not terminate SSL inside the GitLab VM if you have a Proxmox host with a reverse proxy. However, for this guide, we assume direct access to `https://gitlab.example.com` via the VM.

1.  **Generate Certs:**
    Use Certbot directly in the VM.
    ```bash
    sudo apt-get install certbot python3-certbot-nginx
    sudo certbot --manual --webroot -w /var/www/html \
        -d gitlab.example.com -d *.gitlab.example.com
    ```
    
2.  **Update Nginx Config:**
    Edit `/etc/gitlab/nginx/nginx.conf` or use `gitlab-ctl reconfigure`. The Omnibus installer handles the SSL block automatically if you set it in `gitlab.rb`.

## Database and Redis Tuning
The default configuration is fine for small teams, but production requires tuning.

1.  **PostgreSQL:**
    Edit `/etc/gitlab/postgresql.conf` inside the VM (if using Omnibus, ensure settings are passed via `.rb`).
    
    ```conf
    shared_buffers = 256MB
    effective_cache_size = 2GB
    maintenance_work_mem = 128MB
    max_connections = 100
    ```

2.  **Redis:**
    Ensure `redis.conf` is set for persistence (AOF).
    ```conf
    appendonly yes
    save "3600" 1
    save "900" 1
    save "86400" 1
    maxmemory-policy allkeys-lru
    ```

## Backup Strategy
Relying solely on Proxmox VM snapshots is risky. If GitLab crashes during a snapshot, the database might be in an inconsistent state.

**Option A: Proxmox Backup Server (PBS)**
Install the Proxmox Backup Agent inside the GitLab VM.
```bash
# Inside VM
curl -fsSL https://proxmox.com/install/proxmox-backup-agent.sh | sudo bash
sudo systemctl enable proxmox-backup-agent
```

**Option B: Database Snapshots (Manual)**
If using ZFS on host, create a ZFS snapshot of the database volume before Proxmox snapshots.
```bash
# On Host
zfs snapshot gitlab_data/gitlab-db@before-update
# Restore from snapshot via Proxmox Backup UI or CLI
```

## Failure Modes and Troubleshooting

**1. The OOM Killer is Killing GitLab:**
If you see `gitlab-ctl restart` failing with "Process exited," check `/var/log/syslog`.
*   **Symptom:** `System has run out of memory` in logs.
*   **Fix:** Increase VM RAM or increase swap size (as shown above). Do not rely on ZFS cache for this; swap is mandatory.

**2. Redis Connection Errors:**
GitLab relies heavily on Redis for job queues and caching. If Redis dies, GitLab becomes unresponsive.
*   **Symptom:** `Redis::CannotConnectError` in Rails logs.
*   **Fix:** Check `/var/lib/gitlab/redis/data`. Ensure the VM doesn't hibernate.

**3. SSL Certificate Expiration:**
GitLab will stop accepting connections if the cert expires.
*   **Symptom:** Browser "NET::ERR_CERT_EXPIRED".
*   **Fix:** Set up a cron job to auto-renew:
    ```bash
    sudo certbot renew --dry-run
    # Add to crontab
    0 3 * * * /usr/bin/certbot renew --quiet
    ```

**4. Port Conflicts on Host:**
If you use the Proxmox Web UI for management, ensure your VM doesn't conflict with host ports.
*   **Risk:** GitLab tries to bind port 80/443. If Proxmox uses `iptables` or a host-level Nginx, conflicts occur.
*   **Fix:** Use Proxmox Firewall (`pveproxy`) to forward traffic to the VM IP, or configure the VM to use internal ports and proxy via host.

## Tradeoffs and Honest Critique

**Why not Docker?**
The Omnibus installer is heavier than a Docker container but offers better integration with the OS package manager. Docker containers for GitLab require managing volumes across restarts more manually. If you are on Proxmox KVM, use the VM + Omnibus combo. It isolates the process space better.

**Why not run on Host?**
Running GitLab directly on Proxmox VE (host OS) is a bad idea unless this machine is dedicated solely to GitLab. If you need to reboot the host for maintenance, GitLab goes down. Also, Proxmox's own services (ZFS ARC, LXC containers) compete for RAM.

**Storage Tradeoff:**
Using the VM's virtual disk for `/var` and uploads is simple but limits snapshot granularity. Mounting a ZFS dataset from the host into the VM allows you to take snapshots of just the data layer without affecting the OS. This is more complex to set up but safer for backups.

**Security Note:**
GitLab Omnibus includes `gitlab-ctl` commands that manage the internal services. Do not use `systemctl start gitlab-rails` directly; always use `gitlab-ctl restart`. Using native systemd units breaks the internal GitLab process management logic and can lead to stale processes or missing dependencies.

**Final Check:**
Before going live, run:
```bash
sudo gitlab-ctl status
# Ensure all services show 'running'
sudo gitlab-rake db:migrate RAILS_ENV=production
sudo gitlab-ctl reconfigure
```
Verify that `gitlab-shell` is generating SSH keys correctly. If you see `gitlab-shell` errors, check the `/var/log/gitlab/gitlab-shell/gitlab-shell.log`.
