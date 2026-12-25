---
title: Install using go modules or binary distribution
description: I recently migrated our JAMStack build artifacts from S3 to an on-premise
  deployment after our ISP raised bandwidth throttling tiers during peak hours. The
  cost...
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: install-using-go-modules-or-binary-distribution
---

I recently migrated our JAMStack build artifacts from S3 to an on-premise deployment after our ISP raised bandwidth throttling tiers during peak hours. The cost savings were negligible compared to the latency spikes we saw pushing 200ms round-trips, which killed our Lighthouse performance score. Since then, I've spent three weeks testing various self-hosted S3-compatible implementations to replace it entirely without incurring AWS bill shock again.

Here are the hard lessons, exact config snippets, and the failure modes you won't find in the marketing brochures.

### The Landscape: MinIO vs. Ceph vs. SeaweedFS

The market splits into two categories: **Single-Node/Distributed POSIX-like stores** (MinIO) and **Specialized Write-First Stores** (SeaweedFS). There is also Ceph, but it is over-engineered for pure object storage unless you already have a Ceph cluster.

#### 1. MinIO
This is the industry standard for drop-in S3 replacement. It speaks the protocol well and has a mature Java SDK which many JAMStack static site generators (SSGs) rely on.

**The Implementation:**
I deployed MinIO in Erasure Coding mode with 3 nodes using `docker-compose`. This gives you immediate high availability without manual clustering scripts.

```yaml
version: '3.9'
services:
  minio1:
    image: minio/minio:latest
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      MINIO_ROOT_USER: "{{ .Values.minio.rootUser }}"
      MINIO_ROOT_PASSWORD: "{{ .Values.minio.rootPassword }}"
      MINIO_VOLUMES: "/data1,/data2,/data3:/var/lib/minio/data"
      MINIO_OPTS: "--console-address :9001"
    volumes:
      - /mnt/storage/replica1:/data1
      - /mnt/storage/replica2:/data2
      - /mnt/storage/replica3:/data3
    command: minio server /data --address :9000 --console-address :9001 --erasure-coding-vol-count 3
  mc-admin:
    image: minio/mc
    command: mc admin info local http://minio1:9000
```

**The Critical Failure Mode:**
Erasure coding assumes nodes die, not that the underlying filesystem fills up. I encountered a scenario where `df -h` showed 15% usage, but MinIO reported the bucket as full immediately after because it pre-allocates space for replicas before writing data. If your underlying LVM or ZFS pool is partitioned poorly, MinIO will reject writes even with free space remaining on individual disks if the *aggregate* reconstruction space isn't guaranteed.

**The Config Trap:**
By default, MinIO logs to `/dev/stdout` in containers. In production, you **must** redirect this to a local file (e.g., `/var/log/minio/minio-system.log`) and configure rotation with `logrotate`. Without this, the container restarts when stdout hits limits, potentially losing connectivity during write storms.

#### 2. SeaweedFS
If your JAMStack workload is heavy on small files (images, favicons, JSON assets) and you have strict write-latency requirements (<5ms), SeaweedFS is architecturally superior to MinIO. It separates metadata (LogDB) from data (VolumeServers).

**The Implementation:**
You need three services: LogDB, VolumeStore, and Filer. The Filer acts as the S3 API gateway.

```bash
# Install using go modules or binary distribution
weed volume -volume=64 -logpath=/var/log/weed/log.log &
weed filer -ip=0.0.0.0 -port=8081 -rootpath=/data/filer -volstore localhost:50051 -logpath=/var/log/weed/filer.log &
# For S3 protocol compatibility, you need a gateway proxy
weed gateway-s3 -port=8000 -filer http://localhost:8081 -volume 64
```

**The Trade-off:**
SeaweedFS does not support the full spectrum of S3 features out of the box. Specifically, **object lifecycle management (lifecycle rules)** and **S3 Select** queries are missing or require complex custom scripting in Go. If your JAMStack build process relies on `aws s3api put-object-tagging`, you will hit a wall here.

Furthermore, the data layout uses sharding based on file key hashes. If you rename files frequently (common in hot-deployment workflows), you can end up with "split-brain" volume servers where shards don't align cleanly, leading to temporary read errors until rebalancing occurs.

### The S3 Gateway Layer: AWS CLI & Java SDK
Regardless of the backend (MinIO or SeaweedFS), you almost certainly need an AWS-compatible client library because most JAMStack CI/CD pipelines use `aws cli` or the Java SDK v1/v2.

Both MinIO and SeaweedFS (via their gateway) expose the standard S3 port 443 (if TLS enabled). The critical configuration difference is the endpoint URL resolution.

In your build pipeline (e.g., GitHub Actions, Jenkins, or `package.json` scripts), you cannot hardcode `aws.amazon.com`. You must point to your internal IP or hostname.

**Critical Config Check:**
If using self-signed certificates for internal TLS (which I did to avoid managing Let's Encrypt rotation for an internal mesh), you must ensure the CLI does not enforce SSL verification by default if your environment is messy, OR better yet, generate a proper CA.

```bash
# Example: Configuring local credentials file to bypass AWS endpoint discovery
aws configure set s3.signature_version s3v4
aws configure set region us-east-1 # Doesn't matter, used for auth context
# Create access key/secret manually
aws s3api create-bucket --endpoint-url http://localhost:9000 --bucket jamstack-artifacts
```

### ZFS Integration and the "Fill-Up" Scenario
For S3-compatible storage to scale reliably, your underlying filesystem matters. I moved from ext4 to ZFS. Why? Because ZFS provides inline deduplication (if configured) and more importantly, native replication (`zsend`) if you ever need to offload backups to a cold tier without application downtime.

**The Failure Mode:**
MinIO expects its `/data` mounts to be independent. If you mount a single large LVM volume containing multiple directories pointing to `/var/lib/minio/data1`, `data2`, etc., MinIO will fail during initialization because it expects each mount point to act as a distinct node in the erasure group. You must have one physical disk or LVM logical volume per "disk" defined in your erasure coding topology.

**Verification Command:**
Before launching the cluster, verify the disk layout matches the configuration:
```bash
# Ensure each volume is independent
df -h /mnt/storage/replica* 
# Check minio logs for "DiskGroup error" or "Invalid volume count"
grep -i "error" /var/log/minio/*.log | tail -n 20
```

### Final Verdict and Design Critique

**Recommendation:** Stick with **MinIO** unless you have massive throughput demands (>5GB/s sustained) where SeaweedFS's architecture provides a tangible win. MinIO's ecosystem is better for "just working" with standard S3 tools.

**Honest Critique of My Own Choice:**
I initially thought using a single large ZFS pool for all MinIO data would simplify disk management. It was a mistake. When one node died and needed rebalancing, the I/O pressure on the shared ZFS backend caused severe latency spikes for the remaining nodes during the rebuild.

The correct pattern is:
1.  **One physical disk (or LVM LV) per MinIO node.**
2.  Mount that disk directly at `/data` inside the container or daemon.
3.  Do not share a pool across nodes if you intend to run Erasure Coding. If you must share hardware, use software-defined RAID (MinIO erasure coding handles it better than ZFS mirroring in this context), but keep I/O isolation strict.

**Maintenance Reality:**
You will need to handle TLS certificates yourself. For an internal network, a local CA (e.g., using `acme.sh` with `--directoryonly`) is often cleaner than relying on cloud CAs that require public DNS resolution. When rotating keys, ensure the S3 client retries are configured; otherwise, a 403 Forbidden will stop your CI/CD pipelines until you restart the gateway service.

Self-hosting object storage reduces costs but increases operational overhead regarding disk topology planning and certificate management. The moment you run out of space, MinIO doesn't complain gently; it rejects writes with a `Capacity Exceeded` error. Monitor inode usage and block utilization actively.