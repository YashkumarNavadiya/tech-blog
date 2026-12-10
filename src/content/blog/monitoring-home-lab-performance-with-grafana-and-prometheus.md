---
title: 'The Stack: Why Prometheus and Grafana?'
description: For a home lab, you don't need Thanos or Cortex for long-term storage
  unless you have specific compliance needs. You want low overhead and local control.
  T
pubDate: '2026-12-08'
author: Yash
tags:
- monitoring
- home
- lab
- performance
slug: monitoring-home-lab-performance-with-grafana-and-prometheus
---

For a home lab, you don't need Thanos or Cortex for long-term storage unless you have specific compliance needs. You want low overhead and local control. The standard trio is Prometheus (storage/query), Node Exporter (hardware metrics), and Grafana (visualization).

I run this on Docker Compose. Here is the baseline `docker-compose.yml`. It assumes a single host with Docker installed.

```yaml
version: '3'
services:
  prometheus:
    image: prom/prometheus:v2.47.0
    volumes:
      - ./prometheus:/etc/prometheus
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/usr/share/prometheus/console_libraries'
      - '--web.console.templates=/usr/share/prometheus/consoles'
    ports:
      - "9090:9090"
    networks:
      - prometheus-net

  grafana:
    image: grafana/grafana:10.1.6
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning
      - grafana_data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=your_secure_password_here
      - GF_SERVER_ROOT_URL=http://localhost:3000
    ports:
      - "3000:3000"
    networks:
      - prometheus-net

  node_exporter:
    image: prom/node-exporter:v1.6.1
    command:
      - '--path.rootfs=/host'
    volumes:
      - /:/host:ro,rslave
    ports:
      - "9100:9100"
    networks:
      - prometheus-net

volumes:
  prometheus_data:
  grafana_data:
```

**Network Setup:** I use a dedicated network (`prometheus-net`) so you can isolate the scrape targets from public access later. Do not expose port 9100 (Node Exporter) to `0.0.0.0` without restriction. In my home lab, I bind Node Exporter to the host's internal interface and only allow Grafana to reach it via localhost or a trusted subnet.

## Configuration: The PromQL and Scrape Configs

Prometheus scrapes by default using static targets defined in `prometheus.yml`. For a home lab where you might add more services later, I prefer dynamic discovery via DNS or labels, but for now, keep it simple.

Edit `/etc/prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    monitor: 'home-lab'

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node'
    static_configs:
      - targets: ['node_exporter:9100']
```

**Critique:** I used `localhost` targets here. If you run this on a VM or ESXi host, the Prometheus container needs to know how to reach the host metrics. In Docker, the network bridge often resolves `host.docker.internal` differently depending on your OS (macOS vs Linux). On Linux, use `/var/run/docker.sock` if you want to scrape containers directly from the host side, but for hardware metrics, ensure Node Exporter is running on the same network segment as Prometheus.

## Grafana Provisioning: Don't Use the UI

The UI is great for quick checks, but it makes your setup non-reproducible. If you reinstall Docker Compose, your dashboards vanish. I configure Grafana via provisioning files in the `./grafana/provisioning` volume.

Create `grafana/provisioning/datasources/prometheus.yml`:

```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
```

Create a directory structure for dashboards. I store them in `./grafana/provisioning/dashboards/`. You can use the JSON format or import via the UI once and then export to JSON. For reproducibility, edit the JSON files directly.

**Example Dashboard Panel (CPU Usage):**
Don't just graph `node_cpu_seconds_total`. That's raw counter data. Use rate calculations.

```promql
rate(node_cpu_seconds_total{mode!="idle", mode!="iowait"}[5m]) * 100
```

If you see high CPU but the panel is flat, check your scrape interval. If Prometheus takes longer than 15s to scrape (due to network latency or slow targets), the `rate()` function will return incorrect values because it assumes a uniform distribution of samples over time.

## Alerting: Avoiding Noise

Setting up alerts in a home lab is tricky. You don't want to get woken up at 3 AM for every minor blip unless it's critical.

In `prometheus.yml`:

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets: [] # Leave empty for now, or point to a local Alertmanager if needed
```

I recommend writing alerts to a file first, then hooking them into a Telegram bot or Discord webhook. Here is a critical disk space alert:

```yaml
groups:
  - name: disk_alerts
    rules:
      - alert: DiskSpaceLow
        expr: (node_filesystem_avail_bytes{fstype!=""} / node_filesystem_size_bytes{fstype!=""}) * 100 < 15
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Disk usage on {{ $labels.instance }} is above 85%."
```

**Failure Mode:** Prometheus alerts are stateful. If the target goes down, the alert fires immediately. If you don't configure `for: 5m`, you will get a flood of notifications every time a service restarts. Always add a `for` clause to transient errors.

## Security and Exposure

Even in a home lab, security isn't optional. Prometheus exposes metrics on port 9090. Grafana is on 3000. Node Exporter is on 9100.

**Critical Check:** Ensure your firewall (UFW, iptables, or router) does not expose port 9090 to the WAN. If you are running this on a VM behind NAT, ensure only localhost can reach Prometheus. I use `iptables` rules on my host:

```bash
sudo iptables -A INPUT -p tcp --dport 9090 -s 127.0.0.1/32 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 3000 -s 127.0.0.1/32 -j ACCEPT
```

If you need to access Grafana from another device on your LAN, allow that subnet: `-s 192.168.1.0/24`.

## Failure Modes and Debugging

Here is where things usually break in a home lab environment.

### 1. Scrape Timeout
If Prometheus logs `scrape_timeout exceeded`, it means the target is unreachable. This happens often when Docker restarts or network flapping occurs. Check your `prometheus.yml` timeout settings (default is 10s). If you have slow targets, increase this to avoid false positives.

### 2. Disk Space Filling
Prometheus stores metrics in a TSDB. By default, retention might be 15 days (`retention: 15d`). If your disk fills up, Prometheus will start dropping samples silently. Check the `retention_size` or configure object storage (S3/GCS) if you need longer history.

**Fix:** Add this to `prometheus.yml`:
```yaml
storage:
  tsdb:
    out_of_order_time_window: 5m # Prevents issues with slightly out-of-order samples
    retention: 15d
```

### 3. Memory Pressure
Prometheus is memory hungry. If you run it on a Raspberry Pi or low-spec VM, the TSDB might thrash RAM. I monitor `prometheus_tsdb_head_samples_in_memory`. If this grows too high, consider downsampling (write to S3 every hour) or reducing scrape intervals.

### 4. Label Cardinality Explosion
If you have a service with many unique labels (e.g., `pod_name` in Kubernetes), Prometheus memory usage will explode. For home labs, avoid scraping thousands of containers individually unless necessary. Use `node_exporter` for the host and aggregate container metrics via cgroup stats or a specific exporter like `cAdvisor`.

## Reproducibility Checklist

Before committing to production (even if it's just your home lab), verify:
1.  **Volumes:** Are all Docker volumes mounted correctly? If you delete `prometheus_data`, you lose history.
2.  **Provisioning:** Have you committed the JSON files for dashboards and datasources?
3.  **Network:** Can Prometheus reach Node Exporter? Run `curl http://localhost:9090/-/targets` to verify targets are UP.
4.  **Logs:** Check `docker logs prometheus`. Look for errors like "unable to scrape target".

## Final Thoughts on Architecture

I used to run everything in a single Docker Compose file. Now I split it into separate files (`prometheus.yml`, `grafana/provisioning/`). It makes version control easier. If you need to share your dashboard with a colleague, commit the JSON files to Git.

Don't over-engineer. If you don't need high availability, stick to a single Prometheus instance. Don't try to implement Thanos or Cortex unless you have a specific requirement for querying data older than 15 days. The simplicity of native retention is worth the trade-off in complexity.
