---
title: 'Building the Telemetry Stack in a Zero-Connectivity Zone: Grafana, Lok'
description: '# Building the Telemetry Stack in a Zero-Connectivity Zone: Grafana,
  Loki, and Promtail...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: building-the-telemetry-stack-in-a-zero-connectivity-zone-grafana-loki-and-promtail
---

# Building the Telemetry Stack in a Zero-Connectivity Zone: Grafana, Loki, and Promtail

We recently had to spin up an observability stack on a physically isolated cluster (air-gapped) following a network segmentation initiative. The requirement was strict: no internet access for image pulls or live config fetching. This isn't just about running `docker run`; it's about managing supply chains, state persistence, and ensuring that when the physical link is cut, the data pipeline doesn't simply stop breathing.

Here are the implementation notes, exact commands used during our deployment, and the reality of what breaks when you lose connectivity to the container registries and config servers.

## 1. The Image Supply Chain Strategy

In a connected environment, we usually leverage `docker pull` or Helm charts that fetch images from Docker Hub/GitLab Registry. In an air-gapped setup, the moment you try to reach `registry-1.docker.io`, you get `no route to host`.

**The Tradeoff:**
We chose to build all images locally on a "golden" bastion machine with internet access, then transfer them via NFS or USB to the target cluster. This introduces a significant storage overhead and manual verification step, but it's the only way to go.

### The Workflow
1.  **Build on Bastion:** We use `docker build` locally. Do not use multi-stage builds if possible unless you have enough disk space for intermediate layers; they can balloon easily.
2.  **Tag Consistently:** Tag images with your internal private registry prefix immediately after build (e.g., `registry.internal.io/telemetry/promtail:1.0.1-build`).
3.  **Transfer:** We used `rsync` over SSH to an NFS mount shared between bastion and worker nodes.

### Command Reference: Bulk Transfer Script
Run this on the bastion after building images:

```bash
#!/bin/bash
# Assumes target is accessible via NFS mount at /mnt/cluster-images

IMAGES=(
  "grafana/grafana:10.1.9"
  "grafana/loki:2.9.3"
  "grafana/promtail:v2.7.4"
)

for img in "${IMAGES[@]}"; do
  # Split registry, repo, tag
  IFS=':' read -r registry repo tag <<< "$img"
  
  echo "Processing $img..."
  
  # Pull local build (if built previously) or copy to output folder
  if [ -f "./output/${registry}/${repo}:${tag}.tar" ]; then
    cp "./output/${registry}/${repo}:${tag}.tar" /mnt/cluster-images/
    echo "Copied $img.tar to NFS"
  else
    # Fallback: if you pulled from internet, tag locally first
    docker pull "$img"
    docker tag "$img" "${registry}/${repo}:${tag}"
    docker save -o "/mnt/cluster-images/${registry}/${repo}:${tag}.tar" "${registry}/${repo}:${tag}"
  fi
  
  # Cleanup local temp tag if used
  docker rmi "${registry}/${repo}:${tag}" 2>/dev/null || true
done
```

**Critical Failure Mode:** If your NFS mount times out or the bastion loses connectivity to the network share during a `docker save`, you lose progress. Always verify checksums (MD5/SHA256) of the `.tar` files before shutting down the transfer job. We wrote a simple Python script that takes a list of expected tags and compares hashes against the transferred files.

## 2. Component-Specific Configuration Notes

### Grafana
Grafana is lightweight but memory-hungry on initial load if dashboards are large. In our air-gapped setup, we pre-loaded custom JSON dashboards to avoid relying on the default provisioning which might expect remote config endpoints.

**Config Snippet (`grafana.ini`):**
```ini
[security]
admin_user = admin
admin_password = your_secure_hashed_pw # Do not use plain text in production; generate a hash using `htpasswd` or `openssl`
cookie_secure = true
# Disable external auth providers if DNS resolution is unreliable

[server]
http_port = 3000
protocol = http
domain = monitor.internal.io
# Crucial for air-gapped: Ensure you point this to your internal load balancer
root_url = /%s/
```

**Provisioning:**
Do not expect Grafana to fetch dashboards from a GitHub repo. We use volume mounts.
`volumes:`
- `- ./dashboards:/var/lib/grafana/dashboards:ro`
- `- ./datasources.yaml:/etc/grafana/provisioning/datasources/datasource.yaml:ro`

### Loki
Loki is the elephant in the room. It has high ingestion rates and significant heap usage. Without internet, you cannot use `loki.build` to pull updates easily; you must bake the specific version you need.

**Important Architecture Note:**
We disabled remote write by default (`remote_read: false`, no external storage buckets). All data writes to local object storage (S3-compatible) or direct filesystem on a shared volume.
*   **Failure Mode:** If you try to point Loki at an S3 endpoint that requires internet for authentication tokens (STS), it will fail instantly. We configured IAM roles via mounted secret files or static credentials if AWS isn't available.

**Config Excerpt (`loki-config.yml`):**
```yaml
auth_enabled: false

server:
  http_listen_port: 3100
  grpc_listen_port: 9096

common:
  instance_addr: ${POD_IP}
  path_prefix: /var/lib/loki
  storage:
    filesystem:
      chunks_directory: /var/lib/loki/chunks
      rules_directory: /var/lib/loki/rules
  ingester:
    lifecycler:
      ring:
        kvstore:
          store: memberlist
        replication_factor: 1 # Single node or leader election setup required
    chunk_idle_period: 5m
    max_chunk_span: 12h

schema_config:
  configs:
    - from: 2020-10-24
      store: boltdb-blob
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h
```

*Note:* We switched `store` to `boltdb-blob`. In an air-gapped, single-node, or leader-follower cluster without heavy state replication requirements, this avoids the complexity of setting up consistent hashing rings for local disk storage, preventing data divergence issues if nodes restart at different times.

### Promtail
Promtail is a daemon set that ships logs to Loki. In our air-gapped network, we faced an immediate issue: **DNS Resolution**. Promtail often tries to resolve `localhost` or specific DNS names for the Loki target. If your kube-dns isn't fully configured before Promtail starts, it fails to start.

**Promtail Config (`promtail-config.yaml`):**
```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /var/lib/promtail/positions.yaml

client:
  # DO NOT use 'loki:3100' without verifying the service name resolves.
  # Using IP directly is more robust in air-gapped environments where DNS might be flaky.
  server_url: http://10.1.2.5:3100 

scrape_configs:
  - job_name: promtail
    static_configs:
      - targets:
          - localhost # Relies on container network alias if running in pod
        labels:
          namespace: '{{ .PodNamespace }}'
      - targets: [ "kube-system" ] # Example for host file collection
    relabel_configs:
      # Strip out metadata we don't need since we can't query external catalogs
      - source_labels: [__path__]
        regex: '.*\\.log$'
        action: drop
```

**The DNS Gotcha:**
Promtail tries to write position files. If the underlying filesystem is read-only or has permission issues (common in `securityContext` restricted pods), Promtail crashes repeatedly. Ensure your volume mount for `/var/lib/promtail/positions.yaml` is `ReadWriteOnce` and owned by root:root (UID 0).

## 3. Deployment via Helm (Offline Charts)

We attempted to use standard Helm charts with `--ignore-cluster-checks`, but the templating engine still tried to fetch dependency manifests from the internet, causing hangs. We had to manually generate a static package using `helm package` after modifying the `values.yaml` files locally on the bastion.

**Steps:**
1.  Modify `values.yaml` to remove all external dependencies.
2.  Run: `helm package . --destination /output/charts/`
3.  Install via: `helm install <name> ./charts/<chart-name> -f /path/to/values.yaml`

This ensures no hidden HTTP requests occur during the `helm install` command itself.

## 4. Critical Failure Modes and Honest Critiques

As a systems engineer, I need to be transparent about where this design will break down, not just how it works in ideal conditions.

### A. The "One-Size-Fits-All" Configuration Trap
We initially deployed using the same `loki-config.yml` for our test VM and the production cluster. On the VM (smaller RAM), we saw out-of-memory kills because Loki aggressively loaded all indices into memory. On the larger cluster, it was fine.
*   **Lesson:** Always tune `ingester_chunk_idle_period` and limit memory based on node specs. Don't assume a setting that works in a test environment works at scale without tuning GOMAXPROCS or heap size for Go binaries.

### B. Index Backfill Without Internet
If you roll out an update to Promtail today, the config schema might change. In a connected network, Loki ingests data and pushes it back to storage (backfilling). In an air-gapped cluster, if your Promtail version changes but the underlying object store format isn't understood correctly due to schema drift in the config file, you risk data loss during upgrades.
*   **Mitigation:** We implemented a manual rollback script that uses `rsync` to copy old configs and binaries back immediately upon detecting any error logs indicating ingestion failure.

### C. Log Storage Durability
We assumed local disk storage on every node was sufficient because it's "simple." However, if a node crashes or is evicted by the scheduler (even briefly), the uncommitted chunks in `/var/lib/loki/chunks` are lost unless `compaction_interval` triggers a flush before the crash.
*   **Reality Check:** In an air-gapped setup, we strongly recommend adding a second volume for WAL (Write-Ahead Log) data or replicating to a secondary node manually if reliability is critical. We skipped this initially and lost 15 minutes of logs on a reboot.

### D. Time Skew
Promtail relies heavily on the system clock to chunk logs. In isolated environments, NTP servers are often missing. If `systemd-timesync` isn't configured or using a hardcoded internal time server, logs will have timestamps in the future or far past relative to the query range, causing empty queries for users expecting recent data.
*   **Fix:** We injected an internal CA-signed cert and NTP config into every worker node via initContainers before mounting volumes.

## 5. Final Thoughts on Air-Gapped Observability

Deploying Grafana, Loki, and Promtail in an air-gapped network is less about the software features and more about supply chain management. The "easy path" of `docker run` or `kubectl apply` does not exist here. You must treat every binary and config file as a physical asset that needs shipping, verifying, and locking down.

The biggest surprise was how fragile DNS resolution became once we disconnected from the internet. Services named `loki-loki` started failing until we hardcoded IP addresses into Promtail's client config. It felt like stepping back two decades in terms of configuration complexity, but it gave us granular control over exactly what data hits which node.

If you are doing this, document every checksum, every volume mount ownership, and every NTP server address. When the internet is gone, your documentation is your only lifeline.