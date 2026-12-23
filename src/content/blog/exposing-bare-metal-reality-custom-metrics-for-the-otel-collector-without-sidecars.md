---
title: 'Exposing Bare-Metal Reality: Custom Metrics for the OTEL Collector Wit'
description: '# Exposing Bare-Metal Reality: Custom Metrics for the OTEL Collector
  Without Sidecars...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: exposing-bare-metal-reality-custom-metrics-for-the-otel-collector-without-sidecars
---

# Exposing Bare-Metal Reality: Custom Metrics for the OTEL Collector Without Sidecars

Bare-metal infrastructure runs on hardware that the cloud provider doesn't see. You have no Kubernetes node metadata, no managed metrics agent injected by a platform team, and often no standard Prometheus Node Exporter because we can't install it without root or kernel modules.

My setup relies on the OpenTelemetry Collector (OTel Col) running as a standalone binary on every node, scraping custom hardware metrics and shipping them to our central backend. Below is the exact implementation I use for x86_64 Linux nodes, including the configs that actually work in production and the failure modes that keep me up at night.

## The Architecture Tradeoff

**The Decision:** Why not sidecars?
In a VPC/AWS scenario, a DaemonSet is trivial. On bare metal (VMs or physical servers where we control `yum`/`apt`), adding a sidecar container introduces network overhead and complexity in managing containers on non-K8s environments.

**The Approach:**
1.  **Binary Deployment:** We download the `otelcol-contrib` binary and run it as a long-lived systemd service.
2.  **Receiver Stack:** We combine the `prometheus_receiver` (for scraping /metrics endpoints), `hostmetricsreceiver` (for CPU, memory, disk via system metrics libraries), and `filelogreceiver` (for journal logs).
3.  **Exporter Pipeline:** All telemetry hits the `otlphttpexporter` (if sending to a remote collector) or `prometheusremotewriteexporter`. For this demo, we will assume the collector is exposing the data locally for a central Prometheus server to scrape, or exporting directly to Loki/Tempo via OTLP HTTP.

## Hardware Constraints & Kernel Modules

Before running the collector, ensure the kernel can expose system metrics. The `hostmetricsreceiver` relies on reading `/sys/fs/cgroup` and specific CPU topology files.

*   **Critical Check:** If you are on a very old kernel (< 3.10) or a restricted embedded Linux distribution, `hostmetricsreceiver` might fail to detect logical CPUs correctly.
*   **Cgroups v2 vs v1:** Modern OTel versions prefer Cgroups v2. Verify `/sys/fs/cgroup/cpu/current/cpu.stat` exists. If it doesn't, the CPU metrics will be zero or null.

## Installation and Configuration

### 1. The Binary Download

I don't use `go install` in production because I want a fixed version pinned to `/opt/otel`.

```bash
VERSION="0.116.0" # Check releases.otel.io for your stable version
ARCH="amd64"
OS="linux"

# Fetch the binary. I include --strip to reduce filesystem footprint on disk-heavy nodes.
wget -q "https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v${VERSION}/otelcol-contrib_${OS}_${ARCH}.zip" \
  -O "/tmp/otelcol.zip"

unzip -o /tmp/otelcol.zip -d /opt/otel
chmod +x /opt/otel/otelcol-contrib
rm /tmp/otelcol.zip
```

### 2. The Collector Configuration (`/etc/otel-collector/config.yaml`)

This is the meat of the setup. Note the specific receivers used here.

```yaml
receivers:
  # Native prometheus scrape for custom app metrics if present
  prometheus:
    config:
      scrape_configs:
        - job_name: 'custom-app'
          static_configs:
            - targets: ['localhost:9090'] # Adjust to your agent/exporter port

  # System level metrics (CPU, Memory, Disk, Network)
  hostmetrics:
    collection_interval: 10s
    scrapers:
      cpu:
        metrics:
          system.cpu.time: true
      memory:
        metrics:
          system.memory.usage: true
          system.memory.utilization: true
      disk:
        filesystems:
          exclude_filesystem_types:
            - cgroup
            - tmpfs # Often noisy and not useful for capacity planning
          mount_points:
            - "/"
            - "/home"
      network:
        interfaces:
          include_interfaces:
            - "eth0"
            - "bond0"
          exclude_ifaces_with_ip6: true # Only count IPv4 usually, reduces noise
    mappings:
      - pattern: system.cpu.time.*
        translate:
          - match: key == "system.cpu.time.user"
            transform: cpu_usage_user
          - match: key == "system.cpu.time.idle"
            transform: cpu_usage_idle

  # Optional: File log receiver for journalctl forwarding
  # filelog:
    # include_file_patterns: ["/var/log/syslog", "/var/log/messages"]
    # include_dirs: ["/var/log"]

exporters:
  prometheusremotewrite:
    endpoint: "http://prometheus-server-ip:9090/api/v1/write" # Example endpoint
    headers:
      Authorization: "Bearer ${PROMETHEUS_TOKEN}"
  
  # Or if exporting to OTLP endpoint:
  # otlphttp:
    # endpoint: "https://your-collector.io:4318"

service:
  pipelines:
    metrics:
      receivers: [prometheus, hostmetrics]
      exporters: [prometheusremotewrite]
      processors: [batch] # Essential to prevent flooding the exporter with single metric points
      batch:
        timeout: 1s
        send_batch_size: 512

# Health checks are mandatory for cloud-native tooling
extensions:
  health_check:
    endpoint: /metrics/health
  pprof:
    endpoint: /debug/pprof/heap
```

### 3. Systemd Service (`/etc/systemd/system/otel-collector.service`)

Do not run this as root with unrestricted permissions on bare metal. Run it as a dedicated user or ensure the binary only reads what it needs.

```ini
[Unit]
Description=OpenTelemetry Collector for Bare Metal
After=network.target nss-lookup.target
Wants=prometheus-server.socket # Ensure dependencies are ready if local

[Service]
Type=simple
User=otel-user # Create this user specifically
Group=otel-group
# WorkingDirectory=/opt/otel
ExecStart=/opt/otel/otelcol-contrib \
  --config /etc/otel-collector/config.yaml \
  --feature-gates=prometheusremotewrite.enable=true
  
Restart=on-failure
RestartSec=5s

# Security: Drop privileges early if running as root, restrict mounts
NoNewPrivileges=true
ReadWritePaths=/var/log/otel /opt/otel

[Install]
WantedBy=multi-user.target
```

## Failure Modes and Debugging

Here is where the "perfect" config fails in reality.

### 1. The `/proc` Filesystem Mount Issue
The `hostmetricsreceiver` heavily relies on reading `/proc/meminfo`, `/proc/cpuinfo`, and cgroup files. If your kernel or init system has restricted access to `/proc`, you will get a flood of error logs like:
> `error scraping metrics: failed to read /proc/meminfo: permission denied`

**Fix:** Ensure the user running the collector can read `/proc`. Often, simply mounting `--proc=auto` in container environments is easy; on bare metal systemd services, ensure no SELinux or AppArmor policies block the specific paths. If using a minimal container image (like `otel/opentelemetry-collector-contrib:latest`), be aware that if the entrypoint script runs as root and drops to a non-root user without passing along the `/proc` context correctly via Docker mounts (in hybrid setups), metrics vanish.

### 2. The Scraping Timeout Storm
If you set `collection_interval: 10s` but your network interface goes flaky, the exporter might try to push a massive batch of accumulated data all at once. This causes TCP window overflows or connection resets from the central receiver.

**Fix:** Always use the `batch` processor with a `timeout` (default is 2s usually) and a sensible `send_batch_size`. In my config above, I set it to 512 items max per batch. If you see high latency in your metrics, increase the batch timeout or reduce the hostmetrics collection interval.

### 3. Disk Usage Spikes
The collector itself is lightweight, but if you are using the `hostmetrics` receiver with a very large number of logical CPUs (e.g., >64 cores) and Cgroups v2 hierarchy is deep, reading `/sys/fs/cgroup/*/memory.stat` for every scrape can spike CPU usage momentarily.

**Mitigation:** Filter out noisy scrapers. In the config above, I exclude `tmpfs` and specific filesystem types. Do not scrape network interfaces you don't care about (e.g., docker0, veth containers). If you see 100% CPU on the collector node itself due to scraping:
*   Increase `collection_interval` from 10s to 20s.
*   Double-check that `exclude_interfaces` is working as intended.

## Verifying the Implementation

Don't just guess if it's working. Here is how I validate without a GUI.

**1. Check for Metric Types:**
Run this against the collector endpoint (assuming it exposes metrics locally via internal receiver or if you added a local `host`:
```bash
curl -s http://localhost:8888/metrics | grep "system_cpu_time_total"
```
*Note: If exporting directly to Prometheus Remote Write, query your main Prometheus instance.*

**2. Check the Logs:**
Bare metal logs need to be aggregatable. Tail the collector journal log specifically for errors related to cgroup or proc reading:
```bash
journalctl -u otel-collector.service -f --no-pager
```
Look for lines starting with `error`. If you see `failed to read /sys/...`, your kernel modules or permissions are wrong.

**3. Restart Strategy:**
If the collector crashes (common when a new Linux update changes `/proc` layout), ensure the systemd restart loop isn't consuming disk space because it's restarting too fast. Check `systemd-analyze blame`. If `otel-collector.service` has a lower timestamp than others despite frequent restarts, increase `RestartSec` or investigate why it exits immediately (check `journalctl -u otel-collector.service -n 50`).

## Final Thoughts on Reliability

Running the OTel Collector as a standalone binary is robust, but it requires manual OS patch management. When you update your base OS kernel, there is a small window where `/proc` or `/sys` layout changes might break the host metrics receiver temporarily until the collector restarts.

The key to success is **observability of the observer**. If your collector goes down and you don't know until Prometheus stops getting data from that node, you have lost visibility into your bare metal. Always ensure the exporter has a secondary health check endpoint or that your monitoring system alerts on the absence of expected metrics (e.g., `system_memory_available_bytes`) for older than 2 minutes.

This approach gives you full control without the bloat of sidecars, but it demands discipline in configuration and permission management.