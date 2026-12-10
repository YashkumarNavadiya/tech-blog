---
title: Hardening Docker Containers For Self Hosted Applications
description: The default Docker installation on a self-hosted server is too permissive
  for anything beyond ephemeral development. By default, containers share the host
pubDate: '2026-12-09'
author: Yash
tags:
- hardening
- docker
- containers
- for
slug: hardening-docker-containers-for-self-hosted-applications
---

The default Docker installation on a self-hosted server is too permissive for anything beyond ephemeral development. By default, containers share the host kernel namespace, run as root by default (unless configured otherwise), and have access to the entire filesystem. If you are running a production stack or sensitive data, you need to tighten the perimeter immediately.

Here is how I harden my own infrastructure, along with the tradeoffs and failure modes you will encounter when applying these changes.

### Daemon Configuration (`daemon.json`)

The first layer of defense is the Docker daemon configuration. On Ubuntu/Debian, this lives at `/etc/docker/daemon.json`. Do not run `docker-compose` or `docker run` without a validated daemon config on the host.

Create or update your `/etc/docker/daemon.json` with the following baseline:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "default-shm-size": "256M",
  "storage-driver": "overlay2",
  "live-restore": true,
  "userns-remap": "default",
  "iptables": true,
  "bridge-np-mode": "host"
}
```

**Key Changes & Tradeoffs:**
*   **`userns-remap`:** This is critical. It maps container user IDs to a restricted range on the host (e.g., `100000:65536`). If you use this, your containers will not run as root UID 0 on the host filesystem.
    *   *Tradeoff:* You cannot bind mount host volumes owned by root into containers without changing permissions first. Legacy apps expecting `/var/run/docker.sock` inside the container will break because the socket won't be accessible to non-root users.
    *   *Failure Mode:* If you forget to set this, a compromised container can access all files on the host with root privileges. If you set it and your app fails to start due to permission errors, check `/var/lib/docker/overlay2` for ownership issues.
*   **`iptables`:** Enabling iptables ensures network isolation is enforced by the kernel, not just Docker's internal logic.
*   **`log-opts`:** Limiting log size prevents a single container from filling your disk with logs and crashing the daemon.

### Image Hardening: Scanning and Selection

Never trust an image pulled directly from `docker.io` without verification. The default base images (like `ubuntu:latest`) often contain outdated packages and unnecessary tools like `curl`, `git`, or `python`.

**1. Scanning Pipeline**
Integrate a scanner into your build pipeline. If you are self-hosting, use Trivy locally before pushing to a registry.

```bash
trivy image --severity CRITICAL,HIGH <image_name>
```

If the scan fails with critical vulnerabilities (Log4j, Heartbleed), do not deploy. You must patch the base image or rebuild using a patched base.

**2. Distroless Images**
For stateless services, switch to distroless images (e.g., `gcr.io/distroless/static`). They contain only the application and its dependencies.
*   *Command:* `FROM gcr.io/distroless/static-debian11`
*   *Tradeoff:* Debugging is harder because you don't have standard tools (`grep`, `ls`) inside the container to inspect errors. You must rely on logs or external debugging agents (like `kubectl exec` if using K8s, or SSH into the host).

### Runtime Security: The `docker run` Flags

Even with a hardened daemon, individual containers need runtime constraints. This is where most misconfigurations happen.

**1. Drop Privileges and Capabilities**
Never run a container as root unless absolutely necessary (and even then, be careful). Use the `--user` flag to drop privileges.

```bash
docker run --rm -it --user 1000:1000 \
  --cap-drop=ALL \
  --security-opt seccomp=unconfined \
  <image>
```

*   **`--cap-drop=ALL`:** This removes all Linux capabilities. You must then add only what is strictly needed (e.g., `NET_BIND_SERVICE`, `SYS_PTRACE`).
    *   *Failure Mode:* Some applications (like PostgreSQL or certain Java apps) require specific capabilities to bind to ports below 1024 or access hardware devices. If you drop `ALL` and the app fails to start, you must audit the capability requirements in the application docs.
*   **`--security-opt seccomp=unconfined`:** I generally recommend keeping this default (restricted) unless you have a specific syscall requirement. Do not set it to `unconfined` for production.

**2. Read-Only Root Filesystem**
Mount the root filesystem as read-only and use tmpfs for writable paths like `/tmp`, `/var/run`.

```bash
docker run --read-only \
  -v /tmp:/tmp:rw \
  -v /var/run:/var/run:rw \
  <image>
```

*   *Tradeoff:* If your application tries to write logs to `/app/logs` inside the container, it will fail. You must mount a specific volume for logs or configure the app to use stdout/stderr exclusively.
*   *Failure Mode:* Many legacy apps (e.g., older versions of Node.js) try to cache modules in `node_modules` during installation. If you mount `/` as read-only, `npm install` will fail immediately. You must allow write access only to specific directories.

### Network Policies and Isolation

By default, Docker networks are flat. A container can talk to every other container on the host's bridge network. This violates the principle of least privilege.

**1. Default Network**
Do not use `--network=host` unless you have a specific reason (like running a DNS server that needs to bind to 0.0.0.0). It breaks isolation completely.

**2. User-Defined Networks**
Create isolated networks for each service tier.

```bash
docker network create app-tier
docker run --network=app-tier <image>
```

**3. Egress Filtering**
If you are running a self-hosted stack, you likely don't need outbound access to the public internet for internal services. You can restrict this using `iptables` on the host or tools like `firejail`/`seccomp`. For standard Docker, you generally rely on firewall rules (like UFW or firewalld) on the host to block egress traffic from container IPs (which are usually NATed).

*   *Tradeoff:* If your app needs to fetch updates from a package manager (e.g., `apt-get update` inside a container), blocking egress will break it. Ensure your application is immutable and does not require network calls during runtime.

### Secret Management

Hardening includes managing secrets. Never store secrets in environment variables or mount them as files in the container root.

**1. Externalize Secrets**
Use a dedicated secret manager (HashiCorp Vault, AWS Secrets Manager) or Docker Swarm secrets if applicable. For self-hosted single-node setups, use a mounted volume with restricted permissions.

```bash
# Example: Mounting a secret file with 600 permissions
-v /run/secrets/db_password:/run/secrets/db_password:ro
```

**2. Avoid `.env` in Git**
Do not commit `.env` files to your repository. Use `.gitignore`. If you use Docker Compose, ensure secrets are injected at runtime, not baked into the image.

### Logging and Monitoring

Security is useless without observability. However, logging inside containers can be dangerous if logs contain sensitive data (API keys, PII).

**1. Centralized Logging**
Configure your containers to stream logs to a central agent (e.g., Fluentd, Filebeat) rather than storing them locally.

```bash
docker run -d \
  --log-driver=fluentd \
  -e FLUENTD_HOST=your-fluentd-ip \
  <image>
```

**2. Audit Logs**
Enable Docker audit logging on the host to track container lifecycle events (creation, deletion, privilege escalation).

```bash
# Add to daemon.json
"audit-log": {
  "enabled": true,
  "path": "/var/log/docker/audit.log",
  "max-size": "50m"
}
```

### Failure Modes and Reality Checks

*   **Legacy Application Incompatibility:** Many older applications expect to run as root. If you enforce `userns-remap` or non-root execution, these apps will fail to start. You must either patch the application to run as a specific user (e.g., uid 1000) or use a wrapper script that changes ownership of the host volumes before starting the container.
*   **Performance Overhead:** Dropping capabilities and using read-only filesystems can cause slight latency in I/O operations if the application tries to write frequently.
*   **Debugging Complexity:** If a container crashes, you cannot simply run `docker exec -it <container> /bin/bash` to investigate. You must rely on logs or attach to the process via `nsenter`. This slows down troubleshooting significantly.

### Final Thoughts

Hardening Docker is not about making it impenetrable; it's about raising the bar for attackers and reducing blast radius. Start with the daemon configuration, enforce non-root execution, and scan images before deployment.

The biggest mistake I see engineers make is assuming that "Docker security features" are enough. They aren't. You must also secure the host OS, ensure your firewall rules align with your container network policies, and regularly audit your running containers for privilege escalation risks. If you find yourself constantly tweaking permissions to get an app to run, the application design or the base image is likely compromised.
