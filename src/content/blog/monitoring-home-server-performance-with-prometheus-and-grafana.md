---
title: Monitoring Home Server Performance With Prometheus And Grafana
description: For a home server, you want low overhead and high visibility without
  paying per-host fees. Zabbix is heavy on CPU and requires more management of agents.
  D
pubDate: '2026-12-09'
author: Yash
tags:
- monitoring
- home
- server
- performance
slug: monitoring-home-server-performance-with-prometheus-and-grafana
---

### Architecture Decision: Why Prometheus Over Zabbix or Datadog?

For a home server, you want low overhead and high visibility without paying per-host fees. Zabbix is heavy on CPU and requires more management of agents. Datadog is too expensive for a single instance unless you are comfortable with the free tier limits (which often restrict retention). Prometheus is pull-based, meaning it doesn't need agents installed on every target if you use exporters directly exposed on the host or container network. It stores time-series data in an efficient way and integrates natively with Grafana.

The tradeoff is complexity. You manage the storage lifecycle yourself. If your disk fills up, Prometheus keeps writing until it crashes.

### Deployment Strategy: Docker Compose

I prefer Docker Compose for homelabs because it version-locks dependencies and restarts cleanly.

**Directory Structure:**
```text
/home/monitoring/
├── docker-compose.yml
├── prometheus/
│   └── prometheus.yml
└── grafana/
    ├── provisioning/
    │   ├── datasources/datasources.yaml
    │   └── dashboards/dashboards.yaml
```

**docker-compose.yml:**
This spins up Prometheus, Grafana, Alertmanager, and Node Exporter. I use `bitnami` for Grafana because it manages the database well, but standard official images work too if you handle persistence manually.

```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:v2.50.0
    container_name: prometheus
    volumes:
      - ./prometheus:/etc/prometheus
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.enable-lifecycle'
      - '--storage.tsdb.retention.time=15d'
      - '--storage.tsdb.retention.size=50GB'
    ports:
      - '9090:9090'
    restart: unless-stopped

  grafana:
    image: grafana/grafana:10.2.3
    container_name: grafana
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=your_secure_password_here
      - GF_SERVER_ROOT_URL=http://localhost:3000
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning
      - grafana_data:/var/lib/grafana
    ports:
      - '3000:3000'
    depends_on:
      - prometheus
    restart: unless-stopped

  alertmanager:
    image: prom/alertmanager:v0.25.0
    container_name: alertmanager
    volumes:
      - ./alertmanager:/etc/alertmanager
    command:
      - '--config.file=/etc/alertmanager/alertmanager.yml'
      - '--storage.path=/alertmanager'
    ports:
      - '9093:9093'
    restart: unless-stopped

  node_exporter:
    image: prom/node-exporter:v1.7.0
    container_name: node_exporter
    command:
      - '--path.rootfs=/host'
    volumes:
      - '/:/host:ro,rslave'
    ports:
      - '9100:9100'
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
```

**Critical Config Note:** The `--path.rootfs=/host` in node_exporter is vital if you want to see host-level metrics (CPU, RAM) rather than just container metrics. If your Docker daemon isn't running on root, this might fail. Check `/proc/mounts`.

### Prometheus Configuration (`prometheus.yml`)

Do not scrape everything by default. This increases network traffic and CPU load on targets.

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node'
    static_configs:
      - targets: ['host.docker.internal:9100'] # Adjust if running in Docker-in-Docker or direct host mount
    metrics_path: /metrics

  - job_name: 'blackbox-exporter'
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - https://www.google.com/
          - http://localhost:3000/
```

**Tradeoff:** Setting `scrape_interval` to 5s is tempting for real-time monitoring but generates too much data and fills the TSDB quickly. I recommend 15s-30s for home servers. If you need faster granularity, use a separate high-frequency job with a shorter retention window.

### Grafana Provisioning and Persistence

Grafana UI changes are lost on restart unless you configure provisioning. Create `grafana/provisioning/datasources/datasources.yaml` to lock in Prometheus:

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

For dashboards, use JSON provisioning in `grafana/provisioning/dashboards/dashboards.yaml`. This ensures you don't have to re-import panels every time you restart the stack.

**Security Warning:** The default Docker Compose setup exposes Grafana on port 3000 without authentication. For a home server accessible via LAN, this is usually fine, but if you expose it to WAN (e.g., for remote access), you must enable `GF_AUTH_ENABLED` and configure basic auth or OAuth. I recommend setting up a reverse proxy (Traefik or Nginx) with TLS termination before Grafana.

### Alertmanager Configuration (`alertmanager.yml`)

Alert fatigue kills monitoring systems. Configure routing to filter noise.

```yaml
global:
  resolve_timeout: 5m

route:
  receiver: 'null'
  group_by: ['job', 'instance']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: 'null' # Disable by default to avoid spamming during setup
```

**Failure Mode:** If you set `repeat_interval` too low (e.g., 1 minute), your email or Discord webhook will flood. For hardware issues like disk full, a 4-hour repeat interval is usually sufficient to catch the problem before it becomes critical.

### Specific Exporters and Metrics

Don't rely solely on Node Exporter. You need application-specific exporters.

1.  **Docker Container Health:** Use `cAdvisor` or the Prometheus Docker plugin.
    ```yaml
    # Add to docker-compose.yml for cadvisor
    - image: gcr.io/cadvisor
      ports: ['8080:8080']
    ```
2.  **Network Interface:** Node Exporter provides `node_network_receive_bytes_total`. This is useful for WAN bandwidth checks.
3.  **Custom App:** If you run a Nextcloud server, install the Prometheus exporter plugin provided by the Nextcloud repo and expose it on port 9101.

### Storage Retention and Disk Management

Prometheus stores data in an immutable TSDB. It compacts data every hour. If your disk fills up, Prometheus will stop accepting new samples (error: `storage not available`).

**Mitigation:**
*   Set `--storage.tsdb.retention.size=50GB` in the Docker command.
*   Monitor disk usage on Grafana using a panel that alerts when `/dev/sda1` exceeds 80%.
*   **Critical:** Prometheus does not delete old data automatically if you don't set retention. If you change your retention policy, old data might persist until compaction runs.

**Failure Mode:** If the disk is full and you restart Prometheus, it might fail to start because the WAL (Write-Ahead Log) cannot be flushed. Always have a cron job or systemd timer to clean up `prometheus_data` if retention policies aren't working as expected.

### Troubleshooting Common Issues

1.  **Scrape Timeout:** If targets go offline, Prometheus marks them as down. Check network connectivity between the Prometheus container and the Node Exporter container. If they are on different Docker networks, add a DNS entry or use `host.docker.internal` (Docker Desktop) or explicit IP addresses.
2.  **Memory Leaks:** Prometheus can consume significant memory if you scrape too many targets or have high cardinality (e.g., metrics tagged with unique user IDs). Keep tag counts low. If Prometheus OOMs, check the container memory limits in `docker-compose.yml`.
3.  **Grafana Auth Issues:** If you lose access to Grafana admin, reset the password via the Docker volume or use a script to generate a new token. The default `GF_SECURITY_ADMIN_PASSWORD` is stored in the environment variable but persists in the volume if not managed carefully.

### Honest Critique of This Setup

This stack works well for a homelab, but it is not "set and forget."
*   **Maintenance:** You must manage Prometheus retention manually or via cron. If you stop the container, data isn't deleted; it just stops recording.
*   **Complexity:** Debugging why a metric isn't showing up often involves checking `scrape_configs`, network namespaces, and whether the target is actually listening on 0.0.0.0 vs localhost.
*   **Resource Usage:** Running Prometheus + Grafana + Alertmanager eats about 300MB-500MB of RAM idle. On a Raspberry Pi 4 or N1, this is significant. Consider running Prometheus and Grafana as systemd services on the host OS instead of Docker if you need to reduce container overhead.

### Final Thoughts on Implementation

For most home users, a lightweight agent like Netdata might be easier than setting up a full TSDB stack. However, for those who want deep visibility into application metrics (like Go runtime stats or HTTP request latency), Prometheus is unmatched. The key is to configure retention policies strictly and to provision dashboards via YAML so you don't lose your work when the container restarts.
