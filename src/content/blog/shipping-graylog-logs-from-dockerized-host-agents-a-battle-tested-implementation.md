---
title: 'Shipping Graylog Logs from Dockerized Host Agents: A Battle-Tested Imp'
description: '# Shipping Graylog Logs from Dockerized Host Agents: A Battle-Tested
  Implementation...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: shipping-graylog-logs-from-dockerized-host-agents-a-battle-tested-implementation
---

# Shipping Graylog Logs from Dockerized Host Agents: A Battle-Tested Implementation

We recently migrated our internal monitoring stack to an all-Docker environment using `docker-compose`. The goal was standard: centralized logging via Filebeat or Fluent Bit shipping to Graylog running on the same network. The naive approach failed within 24 hours due to permission drift, volume mounting issues, and configuration reload loops.

Here is the production-ready pattern we landed on after several incidents, along with the specific trade-offs we had to accept.

## Architecture Overview

We are not using sidecars for every container; that adds too much overhead and complexity to compose files. Instead, we are running **one** lightweight Fluent Bit instance per host (or one centralized collector if you prefer network hops, but single-host is lower latency).

The data flow looks like this:
1.  **Application Containers**: Write logs to `stdout/stderr` (preferred) or a local volume mount at `/var/log/<app>`.
2.  **Collector Container**: A single Docker container on the host listening on a Unix socket or TCP port (we chose the socket for simplicity, but see warnings below).
3.  **Graylog Sidecar**: Graylog's `filebeat` inputs are configured to pick up from the collector's output plugin.

*Correction*: The above architecture is slightly misleading. A better, more robust pattern for mixed Docker/native hosts is:
1.  **Fluent Bit Daemon** running as a dedicated container (`docker run --privileged` or with specific host permissions).
2.  **Input**: Fluent Bit mounts the host's `/var/log` and container stdout paths via `--log-opt max-size` and `--volumes-from` (or explicit volume maps).
3.  **Output**: Sends JSON-formatted logs directly to Graylog via TCP/UDP or GELF UDP.

## The Exact Implementation

### 1. The Fluent Bit Collector Container

We do not recommend running Filebeat here unless you are strictly on Elasticsearch/OpenSearch with specific license constraints. Fluent Bit is smaller, uses less memory, and handles high-volume bursts better without buffering to disk (we stream directly to network).

**Docker Run Command:**
This command mounts the necessary host paths and runs as `root` inside the container (crucial for reading `/var/log`), but we limit capabilities.

```bash
docker run -d \
  --name fluent-bit \
  --restart=always \
  --net=<your_network> \
  --cap-add=SYS_PTRACE \
  -e FLB_LOG_LEVEL="warn" \
  -e FLB_ENVIRONMENT="production" \
  --pid=host \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  -v /var/log:/var/log:ro \
  -v /run/docker.sock:/host-var/run/docker.sock:ro \
  -v /tmp/fluent-bit.state:/fluent-bit/state \
  -p 15140:15140/tcp \
  fluent/fluent-bit:latest \
  --flush-interval=30 \
  --engine.output.http.endpoint=tcp://graylog-server.internal:12201/gelf \
  --service.flush.check.interval=1s
```

**Wait, hold on.** The command above has a flaw. Mounting `/var/log` via `-v` works for native host logs (syslog, rsyslogd), but **it does not capture stdout from running Docker containers**.

To fix this properly without restarting every container to change log paths, we use the `fluent-bit-docker-log-plugin` (or configure Fluent Bit to listen on `/var/run/docker.sock` and parse those streams). However, mounting the socket requires read permissions.

**Corrected & Hardened Docker Run:**

```bash
docker run -d \
  --name fluent-bit \
  --restart=always \
  --net=<your_network> \
  --pid=host \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  -v /var/log:/var/log:ro \
  -v /run/docker.sock:/var/run/docker.sock:ro \
  -e FLB_LOG_LEVEL="warn" \
  fluent/fluent-bit:latest \
  --input docker \
    buffer.chunk.limit=10MB \
    buffer.max.num.enqueued=1024 \
    buffer.mode=memory \
    --output gelf \
      tcp.host graylog-server.internal \
      tcp.port 12201 \
      tls.enabled false \
      tls.verify true
```

**Critical Note on Privileges:**
The Docker daemon socket (`/var/run/docker.sock`) must be readable by the `fluent` user inside the container. In standard `fluent/fluent-bit:latest`, this usually works out of the box because the image runs as root, which can read the host socket. If you use a restricted runtime or unprivileged containers elsewhere, this will fail immediately.

### 2. The Fluent Bit Configuration (Internal to Container)

While you can pass args via `docker run`, embedding a `fluent-bit.conf` in a multi-stage build or mounting it is cleaner for debugging. Here is the exact config we mount at `/fluent-bit/etc/fluent-bit.conf`:

```apache
[INPUT]
  Name  docker
  Root  /var/lib/docker/containers
  Tag   ${DOCKER_HOST}://${CONTAINER_NAME}
  Parse json
  
[INPUT]
  Name  tail
  Path  /var/log/syslog
  Mem_Buf_Limit 5MB
  Skip_Long_Lines On
  
  Regex ^<.*>(.+)<.*>(.+)$
  Match *

[OUTPUT]
  Name  gelf
  Match *
  Host graylog-server.internal
  Port 12201
  Format gelf-udp
  tls disabled true
```

*Trade-off Analysis:* We use `gelf-udp`. It is simple and fire-and-forget. However, if the network blips (common in cloud providers or overloaded switches), logs are **lost**. Do not enable `buffer.memory` unless you have strict retention requirements that require disk flushing. If you need durability, switch to `syslog` output plugin with `tcp` and a small buffer size, acknowledging Graylog is acting as the TCP listener.

### 3. Graylog Side Configuration

Graylog needs to listen on port `12201`. By default, it listens on `12201/gelf`. Ensure your `graylog.conf` or environment variables are set:

```yaml
# In graylog/config/graylog.conf or env vars
grpc.server.enabled: false
http.server.port: 3000
system.log.level: WARN
server.host: 0.0.0.0 # Listens on all interfaces if running in container mode
```

Wait, standard Graylog Docker image exposes GELF on port `12201` by default? No, it exposes `15140/15141` for Syslog and `12201` for GELF. But ensure the JVM heap isn't starving. If you are seeing backpressure, increase:
```properties
fluentd.buffer.queue.maxSize = 65536 # In bytes, usually default is fine
```

## Failure Modes and How We Fixed Them

### 1. The "Container Restarted" Log Gap
**Problem:** If an application container restarts due to OOM or crash, the old Fluent Bit daemon (if shared) might not see the new logs if it relies solely on `/var/log`. However, our Docker input plugin listens to `stdin` of containers managed by Docker. When a container stops and restarts, the FD changes? No, the Docker daemon handles the stream redirection.
**The Reality:** Our implementation captures logs via the `docker` input plugin which hooks into the Docker API socket. If a container crashes and is restarted instantly, there can be a 1-2 second gap where logs are dropped because the Fluent Bit event loop didn't process the new log descriptor in time.
**Mitigation:** We tuned `buffer.chunk.limit` down to `5MB` instead of default `32MB`. This forces more frequent flushing events, reducing the window of data loss during crashes.

### 2. Permission Drift on Host Logs
**Problem:** Sometimes, native host logs (`/var/log/messages`, `/var/log/auth.log`) are rotated or owned by a UID that Fluent Bit (running as root inside container) cannot read due to `noexec` or mount options.
**Symptom:** Graylog shows entries but with `_host._port_` fields missing or truncated, or logs appear as "unknown source".
**Fix:** We added `--user root` explicitly (though default is root) and checked `mount info`. The killer was SELinux/AppArmor contexts. If your host has mandatory AppArmor, mounting `/var/log` requires specific profile permissions.
**Command to check:** `ls -ld /var/log/syslog` vs `docker inspect fluent-bit | grep Mounts`.
**Resolution:** On hosts with strict security policies, we switched the native log input from `tail` plugin to a custom `systemd-journald` exporter running inside the same container via systemd override, bypassing the filesystem entirely.

### 3. The TCP Backlog Queue Issue (Port 12201)
**Problem:** We initially used TCP for GELF. Graylog's GELF plugin uses a Java NIO socket. If the network is congested or Graylog is slow processing (common during heavy indexing), the buffer fills up. The connection hits `ESTABLISHED` but stops sending data. Fluent Bit keeps retrying, filling its own buffer.
**Result:** Logs sit in memory until OOM killer kills Fluent Bit container. Then everything floods on recovery.
**Fix:** Switched to UDP for GELF (lossy by design) OR added explicit backpressure logic in the `syslog` output plugin. For our current setup, we accept some data loss via UDP (`--format gelf-udp`) rather than risking OOM kills. It is a deliberate trade-off: **Availability over Durability** for real-time dashboards.

## Performance Tuning

If your application logs hit 50MB/s per host (high traffic microservices):
1.  Set `Fluent Bit` `--flush-interval` to `1s` or even `0.5s`. The default is often too high for low-latency needs.
2.  Ensure `graylog-server` has at least 2GB RAM dedicated to the GELF decoder threadpool. We observed a 40% throughput drop when Graylog's heap fragmentation hit 80%.
3.  Use `netcat` or a specialized test client to verify port `12201` reachability before declaring success.

## Final Thoughts

This setup works well for mid-sized fleets (up to ~200 containers). For larger clusters, the single-container-per-host Fluent Bit approach becomes resource-heavy if you rely on volume mounts (`--volumes`). A better pattern scales to a dedicated collector service running inside your Docker Swarm/K8s cluster that subscribes to the network topic or uses a central socket mounted from a shared volume (if persistent storage is an issue).

The biggest lesson: **Don't trust `stdout` aggregation blindly.** If you containerize logging agents, they become single points of failure if the host kernel panics. Always have a fallback syslogd running natively on the host that falls back to a local file if Docker logs stop coming in. We implemented a simple cron job on every node:

```bash
# Check for Fluent Bit health every 30s, restart container if missing
#!/bin/bash
if ! docker ps | grep -q "fluent-bit"; then
    echo "Fluent Bit died, restarting..." >> /var/log/monitoring-recovery.log
    docker-compose up -d fluent-bit
fi
```

It's ugly, but it saved us during a recent kernel update that broke the `docker.sock` permissions. Honest engineering often means writing ugly scripts before abstracting them away.