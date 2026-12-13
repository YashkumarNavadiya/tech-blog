---
title: 'Hardening Gitea Actions Runners in a Secure CI/CD Environment: Real-Wo'
description: '# Hardening Gitea Actions Runners in a Secure CI/CD Environment: Real-World
  Notes and Trade-offs...'
pubDate: '2026-12-13'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-gitea-actions-runners-in-a-secure-ci-cd-environment-real-world-notes-and-trade-offs
---

# Hardening Gitea Actions Runners in a Secure CI/CD Environment: Real-World Notes and Trade-offs

I recently migrated our legacy Bitbucket Pipelines setup to a self-hosted Gitea + Actions architecture. The initial goal was cost reduction (zero cloud runner fees), but the immediate reality check was security posture. We had zero-trust networks, strict egress filtering, and absolutely no tolerance for public GitHub Actions runners or default Docker images running unmodified code.

Here is exactly how we hardened our Gitea Actions Runner environment, the commands we ran to secure it, and where we messed up before fixing it.

## 1. The Architecture Decision: Isolation vs. Convenience

**The Default Setup:** Most documentation suggests installing the `actions/runner` binary and running it as a generic user (`$USER`) using Docker or systemd with standard permissions. This is bad practice for sensitive data repos.

**Our Implementation:** We adopted a hybrid approach:
1.  **Binary-only execution:** We dropped Docker entirely for the runner process to reduce attack surface (no shared kernel, no container escape vectors if a job escapes).
2.  **Dedicated Linux User:** The runner runs as `runner`, not root.
3.  **Network Chaining:** Runners reside on internal subnet-only hosts with no direct public IP. Egress is limited to Gitea's domain and specific package registries via a proxy cache (Squid/Nginx).

### Installation & Binary Hardening

We installed the latest `actions-runner` binary directly from the GitHub releases page using a verified checksum script. We did not use `apt` packages or tarballs from third-party mirrors.

```bash
# 1. Verify the signature and hash (Critical step often skipped)
curl -fsSL https://raw.githubusercontent.com/actions/runner/master/installer/windows/install.ps1 | bash 
# Or for Linux, downloading directly with checksum verification:
wget -qO actions-runner.tar.gz "https://github.com/actions/runner/releases/latest/download/linux-x64.tar.gz"
wget -qO sha256sum.txt "https://github.com/actions/runner/releases/latest/download/linux-x64-sha256sum.txt"

# 2. Verify integrity
sha256sum -c sha256sum.txt && tar -xzf actions-runner.tar.gz

# 3. Extract and isolate
mv runner /opt/runners/gitea-runner-$(uname -n)
chown -R runner:runner /opt/runners/
```

**Trade-off:** You lose the ability to easily swap out `actions/toolkit` versions via Docker image tags. Updates require managing binary dependencies manually or using a specific version pinning strategy in your YAML. I pinned our runners to `v3.x` until our internal audit approved the toolkit dependency graph.

## 2. Systemd Service Hardening

Do not use the default `actions.service` template if it implies running as root or listening on non-localhost ports without TLS termination. We customized `/etc/systemd/system/runner.service`.

### Key Security Modifications in the Unit File

*   **User:** Set to `runner` (created via `useradd -r -s /sbin/nologin runner`).
*   **Group:** Set to `runner`.
*   **Directory:** Changed working directory to `/opt/runners/gitea-runner-$(uname -n)` instead of `/home/runner/work/_temp`.
*   **ProtectSystem:** Enabled full protection.
*   **PrivateTmp:** Enabled to isolate runtime temp files.

```ini
[Unit]
Description=Gitea Actions Runner
After=network.target

[Service]
Type=simple
User=runner
Group=runner
WorkingDirectory=/opt/runners/gitea-runner-$(uname -n)
ExecStart=/opt/runners/bin/./run.sh /opt/runners/config
Restart=on-failure
RestartSec=5

# Mandatory for production hardening
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
NoNewPrivileges=true
MemoryDenyWriteExecute=true
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX

# Network restrictions
IPAddressAllow=10.0.0.0/8 172.16.0.0/12 192.168.0.0/16
IPAddressDeny=any
PrivateDevices=true

# Remove any inherited groups that might grant sudo access
RemoveInverse=false

[Install]
WantedBy=multi-user.target
```

**Failure Mode:** If you forget `NoNewPrivileges=true`, a compromised action script that tries to execute setuid binaries will fail (which is good), but sometimes legitimate CI steps relying on specific kernel capabilities fail. In our case, we relied entirely on `run.sh` requesting permissions via the Actions SDK or using `sudo` with NOPASSWD for specific commands like `apt-get`, which we then revoked immediately after job completion. *We now avoid installing packages inside runner containers.*

## 3. The Gitea Backend Configuration

Gitea's default configuration allows for a bit too much leniency regarding webhook listeners and database connections. We modified `/etc/gitea/app.ini`.

### Critical `app.ini` Tweaks

*   **Disable public SSH keys in repo cloning:** Prevents attackers from injecting malicious SSH keys into the runner's known_hosts file if the runner clones repos over SSH.
*   **Token Expiration:** Set a short expiration for internal service tokens.

```ini
[server]
HTTP_PORT = 3000
PROTOCOL = http ; Assuming internal reverse proxy handles HTTPS termination later
DOMAIN = ci.internal.corp
ROOT_PATH = /

[[settings]]
RUNNER_TOKEN = "gitea-runner-token-here"
WEBHOOK_SECRET = "super-secret-webhook-key-changed-frequently"

[database]
PATH = /var/lib/gitea/gitea.db
TYPE = sqlite3 ; Using SQLite for simplicity in this demo, but PostgreSQL is preferred for scale/security

[[security]]
INSTALL_LOCK = true
RUN_MODE = prod
```

**Critique of our DB Choice:** We chose SQLite to minimize dependencies and surface area. However, the failure mode here is clear: if the runner crashes, you lose the `gitea.db` lock mechanism state unless configured correctly with WAL mode (which Gitea enables by default in production). If we switch to PostgreSQL later, ensure the connection string uses `password_hash` and not plain text passwords.

## 4. Securing the Runner Communication Protocol

The runner connects back to Gitea via a secret token and a TLS certificate if configured.

**Don't use HTTP for the handshake.** Even on an internal network, MITM attacks exist (e.g., compromised jump hosts).

### Generating Self-Signed Certificates for Internal Use
If you don't have an enterprise CA:

```bash
openssl req -x509 -newkey rsa:4096 -nodes \
  -keyout /etc/ssl/certs/gitea-key.pem \
  -out /etc/ssl/certs/gitea-cert.pem \
  -days 365 -subj "/CN=ci.internal.corp"
```

Then configure Gitea to serve this cert and update the runner config (`config.toml`) to use `protocol: https` and point to the CA or self-signed cert.

**Trade-off:** Self-signed certs require adding the certificate to every runner's trusted store (or using a wildcard chain). If you miss one runner, that runner gets stuck in a "not authenticated" loop until you restart the systemd service with updated env vars. This is operational overhead; I recommend setting up a short-lived internal PKI (e.g., HashiCorp Vault PKI or Smallstep) instead if your team grows beyond 20 runners.

## 5. Runtime Security: The `.github/workflows` Hygiene

The biggest vector for compromise isn't the runner binary; it's what executes on the runner. We enforce a strict policy on workflow files pushed to the repo.

### Enforcing Trusted Sources
We implemented a pre-commit hook (using `gitleaks` and `semgrep`) in every repo under our management:
1.  **No `sudo` without comment:** Any workflow requiring elevated privileges must have a specific audit tag.
2.  **No `git clone https://...`:** Only allow cloning over SSH if the public key is restricted to this repo's owner.
3.  **Allow-listed Packages:** We use a custom container registry image that only pulls base layers from our internal Harbor instance (which itself has strict allow-lists).

### Cleaning Up After Jobs
By default, the runner cleans up `/tmp` and job folders. However, we observed issues where large datasets persisted in `./_temp`.

**Hardening Step:** Modify the runner's environment variable to force immediate cleanup on exit:
```bash
export ACTIONS_RUNNER_CLEANUP_INTERVAL=0
```
This forces cleanup immediately upon process termination, preventing disk space exhaustion (a common DoS vector against self-hosted runners) and ensuring no sensitive temp files are left behind for forensic analysis or replay attacks.

## 6. Failure Modes and Lessons Learned

### The "Stuck Runner" Anti-Pattern
**Scenario:** A runner goes offline, loses its heartbeat with Gitea.
**Result:** If not configured correctly, Gitea might eventually stop scheduling jobs there, but the local process keeps running, consuming CPU waiting for work that never comes.
**Fix:** Configure the systemd service with `KillMode=mixed` and ensure the `RestartSec` is tuned (we use 10s). More importantly, set up a monitoring alert on the `runner_status` metric exposed by the runner if you are using Docker metrics or a sidecar agent like Prometheus. If we detect a heartbeat > 30 seconds missing, we automatically kill and restart the process via a wrapper script.

### The Token Leak Risk
**Scenario:** A developer pushes a workflow that accidentally prints `runner.debug` or `secrets` logs to stdout.
**Result:** The token is harvested by an attacker hosting a webhook listener on a different machine in the same VPC.
**Mitigation:** We enforce `LOG_LEVEL=info` (not debug) and audit the CI logs daily for patterns like `token:`. We also rotated the runner registration tokens weekly regardless of suspicion because the risk of a token being exfiltrated via HTTP headers or proxy logs was too high.

### The Egress Proxy Bottleneck
**Scenario:** Runners need to download large binaries (Node.js, Go tools).
**Problem:** We initially allowed direct internet access to the runner subnet for speed.
**Result:** A compromised workflow started pulling crypto-mining scripts or scanning external IPs.
**Fix:** Redirected all runner traffic through our internal Squid proxy with strict ACLs blocking everything except package managers and CI tool registries (GitHub Packages, npm registry mirror). This slowed down initial builds by ~40% but eliminated the blast radius entirely.

## Final Thoughts on Maintenance

Hardening a Gitea Actions Runner environment isn't a one-time config; it's an operational discipline.
1.  **Rotate your runner token:** Every 30-60 days via Gitea UI or API. If you see unexpected builds, kill the runner immediately and rotate the token.
2.  **Monitor disk I/O:** Runners can fill `/var` quickly if temp files aren't cleaned aggressively. Set up cgroups limits on `Runner` memory and disk usage (e.g., `LimitMEMFreePercent=50`).
3.  **Audit webhook endpoints:** Ensure no external webhooks are registered pointing to your Gitea instance from untrusted sources.

This setup reduced our cloud spend by moving workloads to commodity hardware, but it increased the time spent on security hygiene. If you can afford a managed runner service (GitHub Actions), self-hosting saves money only if you have the bandwidth to maintain this level of rigor.