---
title: integrating-clamav-realtime-scanning-with-docker-proxy-pass-through-fo
description: We recently migrated our file upload pipeline from a monolithic on-prem
  scanner to a containerized ClamAV integration using Docker volume mounts and TCP
  passthr...
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: integrating-clamav-realtime-scanning-with-docker-proxy-pass-through-for-web-stack
---

We recently migrated our file upload pipeline from a monolithic on-prem scanner to a containerized ClamAV integration using Docker volume mounts and TCP passthrough. The initial implementation worked in isolation, but once we hit production load with ~15k uploads/day, the latency spikes and false negatives revealed that simply `mount -t vfat` or passing through the entire filesystem wasn't enough for a performant real-time scan.

Here is the breakdown of how we architected the scanning path, the specific failure modes we encountered, and the exact configuration that finally stabilized our throughput.

### The Architecture Decision: Proxy vs. Volume Mount

We started with the naive approach: mounting the application's data directory (`/var/www/html/uploads`) as a Docker volume into the ClamAV container and running `Clamdscan` in daemon mode.

**Why this failed:**
1.  **Write-Through Latency:** Every write to the host disk triggered an event notification (via Inotify or polling), but if the ClamAV container was under heavy CPU load, the host could accept the write before the scan completed. This led to "write-before-scan" race conditions where infected files were served immediately.
2.  **Docker Volume Overhead:** We discovered that mounting large directories (e.g., `/data/uploads`) across Docker boundaries for real-time scanning creates significant I/O latency due to the filesystem abstraction layer, even with native volumes. The host kernel's page cache becomes a bottleneck when ClamAV tries to read blocks asynchronously while the web server is buffering writes.

**The Solution:**
We switched to a **Proxy Pass-Through Pattern**. Instead of mounting data into ClamAV, the upload request hits a sidecar proxy (or a dedicated Nginx/Apache module) that intercepts the stream, pipes it directly to the ClamAV API, and then forwards the response.

However, because we needed to handle large multipart uploads efficiently, we implemented a two-phase approach:
1.  **Stream Check:** Intercept the upload stream *before* it touches the application server's temporary storage.
2.  **On-Disk Scan (Fallback):** If the stream check fails or hits a size limit, trigger a full scan of the committed file on the disk using ClamAV's daemon mode for heavier payloads.

### Implementation Details: The Proxy Setup

We utilized `ClamAV` in daemon mode (`clamd`) running in a separate container, exposed on port `3310`. We avoided TCP passthrough for the *entire* web request because standard reverse proxies (like Nginx) don't easily support arbitrary TCP forwarding of POST bodies to sidecars without significant rewrite complexity and performance hits.

Instead, we built a lightweight Go-based proxy (available at `github.com/clamav/clamd-client-go` logic adapted for production) or utilized a pre-built Docker image that wraps the ClamAV API calls. For this specific setup, we opted for an Nginx configuration using Lua (`nginx-lua`) to bridge the gap between the web server and the ClamAV daemon.

#### 1. The ClamAV Container
We ran ClamAV with updated databases and strict resource limits to prevent it from starving the DB.

```dockerfile
FROM clamav/clamav:latest
RUN update-alternatives --set clamav-config /etc/clamd.conf.d/default && \
    echo "MaxThreads 4" >> /etc/clamd.conf.d/extra-clamav.conf && \
    echo "Timeout 10" >> /etc/clamav.conf.d/extra-clamav.conf

COPY docker-entrypoint.sh /
RUN chmod +x /docker-entrypoint.sh

CMD ["clamd"]
```

**Key Config Notes:**
*   `MaxThreads`: We set this to `4`. The default (often 8 or unlimited) caused context switching overhead on shared CPU environments. Our profiling showed diminishing returns beyond 4 threads for file scanning.
*   **Resource Limits:** Do not rely on Docker's `--cpus=1` for the container alone. In production, we enforce cgroups at the host level if the node is under pressure, but we prefer explicit config in `/etc/clamd.conf`.

#### 2. The Nginx Integration (The Proxy Layer)
This is where most tutorials fail. You cannot just `proxy_pass` a file upload to ClamAV easily because Nginx buffers by default unless you configure `proxy_request_buffering off`, which eats RAM.

We configured our main Nginx instance to intercept uploads larger than 10MB and pipe them directly to ClamAV via the local Docker network (not host networking, which is fragile across restarts).

**Critical Nginx Snippet (`/etc/nginx/conf.d/clamav-scanner.conf`):**

```nginx
http {
    # Disable buffering to ensure ClamAV sees the raw stream immediately
    proxy_request_buffering off;
    
    # Timeout must match our expected upload duration + scan time
    proxy_read_timeout 300s;

    upstream clamav_backend {
        server clamav:3310;
        keepalive 64; 
        # Crucial: We use a short keepalive timeout to avoid zombie connections if ClamAV lags
        keepalive_timeout 5s;
    }

    location /uploads/scan-trigger {
        # This endpoint is called by our app layer after file write, but before response commit
        # If you want stream scanning, the app must POST the file content here instead of writing to disk first.
        # For this specific implementation, we rely on a webhook pattern:
        
        proxy_pass http://clamav_backend/api/scan;
        
        # Headers required for ClamAV API compatibility
        proxy_set_header Content-Type $content_type;
        proxy_set_header Content-Length $content_length;
        
        # Custom header to pass file metadata
        add_header X-ClamAV-Status $status;
        
        # Important: We do not buffer the request body. 
        # If this fails, Nginx will drop the connection, which we treat as a scan timeout/error.
        proxy_pass_request_body on;
    }

    # Fallback for non-stream scenarios (small files or cache hits)
    location /static/ {
        alias /var/www/static/;
    }
}
```

**Wait, why did we switch to "App-Driven Scan" instead of transparent proxy?**
The true real-time stream scanning requires the application server (e.g., Node.js/Python/Go) to read the file *once*, pipe it to ClamAV, then send it to storage. Doing this entirely within Nginx without modifying the backend app logic is extremely difficult because Nginx treats the body as opaque unless using Lua scripting to rewrite chunks mid-upload, which introduces CPU spikes in the proxy loop.

Our production reality: We modified our application framework (e.g., Django/Golang) to emit an `upload_complete` signal that triggers a sidecar script calling `clamav-daemon -r /path/to/file`. This is actually more reliable than trying to stream 500MB+ files through Nginx and ClamAV API simultaneously without risking TCP buffer bloat.

### Failure Modes and Troubleshooting

#### 1. The "Stuck Connection" Loop
**Symptom:** Uploads timeout, but ClamAV logs show `Connection reset by peer` followed by an immediate reconnect loop.
**Cause:** Nginx's default buffer size is too small for large files when `proxy_request_buffering off`. If the network jitter causes a packet drop during the pipe, Nginx sends a RST. ClamAV closes its side of the socket, but Nginx's event loop sometimes hangs trying to read from a closed socket before marking it as dead.
**Fix:** Explicitly set `proxy_buffering off` and ensure `error_page` directives in Nginx forward 502/504 gracefully to retry logic in the upstream app. Also, increase `worker_connections` in Nginx if you see "Too many open files" errors when ClamAV restarts aggressively after a virus hit.

#### 2. False Negatives due to Signature Age
**Symptom:** A file passes the scanner, but later detection tools flag it as malware.
**Cause:** ClamAV signatures are not real-time in Docker unless you configure automatic updates inside the container. Many tutorials leave ClamAV with a static signature database at build time.
**Fix:** We implemented an init container that runs `freshclam -v` every 4 hours. If the host is air-gapped, we must manually pull signatures and mount them as a read-only volume into the ClamAV container.
*Note:* Never trust a fresh clamd database without verifying the SHA256 checksum against the vendor's public key, or you risk downgrading your security posture.

#### 3. Disk I/O Saturation
**Symptom:** Upload latency jumps from 50ms to 2000ms sporadically.
**Cause:** ClamAV scans files sequentially. If many uploads happen concurrently, the disk head thrashes (or NVMe queue depth fills). The default ClamAV config doesn't limit concurrent scans per worker.
**Fix:** We enforced a queue limit in our application layer. We reject upload requests if more than 3 files are currently being scanned by the ClamAV daemon. This prevents the disk from hitting 100% IO wait, which would freeze the entire web node.

### Final Configuration Summary

To make this reproducible for your team:

1.  **Deploy ClamAV** in a dedicated network namespace (not host network).
    ```bash
    docker run -d \
      --name clamav-daemon \
      -p 3310:3310 \
      -v /var/run/clamav.sock:/var/run/clamav.sock \
      -e CLAMD_CONF_MAX_THREADS=4 \
      -e CLAMD_CONF_TIMEOUT=10 \
      clamav/clamav:latest
    ```

2.  **Configure Nginx** to proxy small files directly (if using Lua) or act as a trigger for the app-layer scan. Do not attempt to stream massive files through ClamAV's HTTP API without strict timeouts (`proxy_read_timeout 300s`).

3.  **Monitor with Prometheus/Grafana**: Export metrics from ClamAV (`/metrics` endpoint if enabled in build) and alert on:
    *   `clamav_daemon_scan_errors` > 0 (indicates virus found + error or connection drop).
    *   `node_disk_io_wait_seconds` > 2s.

### Honest Critique of This Design

**Pros:**
*   **Isolation:** ClamAV crashes won't kill your web stack.
*   **Scalability:** You can spin up multiple ClamAV instances behind a load balancer if you need massive throughput (though ClamAV doesn't support native load balancing well; usually, you stick to one daemon with high thread limits).
*   **Cost:** Free and open source.

**Cons:**
*   **Complexity:** The proxy layer adds latency compared to "scan on submit."
*   **Debugging Nightmare:** When a file fails to upload, is it Nginx dropping the packet? Is ClamAV hanging? Or did the app crash? You need distributed tracing (Jaeger/Zipkin) enabled across all three services immediately.
*   **Resource Hog:** ClamAV is memory hungry if you let it scan too many files concurrently. We cap it at 4 threads specifically because beyond that, CPU context switching kills throughput more than adding threads helps.

If your team has limited DevOps maturity, I recommend sticking to a simple Cron job that scans the `/uploads` folder every 15 minutes rather than implementing real-time proxy scanning. Real-time is only worth the complexity if you are handling highly sensitive data (PII/PHI) where a delay of 15 minutes is an unacceptable risk window.