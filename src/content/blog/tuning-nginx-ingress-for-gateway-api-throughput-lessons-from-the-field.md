---
title: 'Tuning Nginx Ingress for Gateway API Throughput: Lessons from the Fiel'
description: '# Tuning Nginx Ingress for Gateway API Throughput: Lessons from the
  Field...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: tuning-nginx-ingress-for-gateway-api-throughput-lessons-from-the-field
---

# Tuning Nginx Ingress for Gateway API Throughput: Lessons from the Field

We recently migrated our internal microservices mesh from standard K8s `Ingress` resources to the `Gateway API`. While the Gateway API offers better semantic modeling and control plane flexibility, it exposed a few hard limits in the default Nginx Ingress Controller (NGINX IC) configuration. We were seeing latency spikes during burst traffic, primarily due to connection exhaustion and inefficient caching of route configurations.

Below are the specific tuning knobs we turned, the exact configs used, and where this setup still breaks down.

## 1. The Route Configuration Bottleneck

The biggest performance hit in a vanilla NGINX IC deployment is the frequency at which routes are reloaded. Every time an Ingress resource changes (or if you use `GatewayClass` controllers that sync frequently), NGINX rebuilds its internal configuration map. This happens asynchronously, but under high load, frequent updates cause TCP connections to drop momentarily while the upstream config reloads.

### The Fix: Increase `sync-timeout` and Batch Updates
We increased the grace period for config reloading and enforced stricter batching on our operator (we use a custom loop-controller or Kubernetes Ingress NGINX operator).

In our `values.yaml` (Helm) or direct ConfigMap, we set:

```yaml
ingressClass: nginx
# Increase reload timeout to prevent drops during heavy updates
sync-timeout: 30s
enable-ssl-verification: false # Disable unless you have a specific need; impacts performance slightly
```

**Trade-off:** If your operator pushes too many changes in one second (e.g., blue-green deployment with simultaneous route updates), the reload timeout can trigger. We monitor `nginx_ingress_controller_config_load_duration_seconds` metrics. If this exceeds 5s, we throttle our deployment strategy or split large batch updates.

### Configuration Reload Strategy
We switched from relying solely on the standard SIGHUP mechanism to a more controlled reload pattern using external probes if running in a managed environment (EKS/GKE), but for self-hosted:

```bash
# Check current config status before scaling
kubectl get pods -n <namespace> -l app=ingress-nginx
# Inside the pod, verify the reload hook is healthy
exec -it <pod-name> -- sh -c "cat /tmp/nginx-health-check"
```

## 2. Connection Limit Handling (The `worker_connections` Reality Check)

By default, NGINX sets `worker_connections` to `1024`. If you are running this on a single node and expect high throughput from many small services (like metrics dashboards or health checks), this fills up instantly.

### Exact Config Adjustment
Edit the `nginx-config.yaml` (or equivalent in your Helm values) for the worker limits:

```nginx
# /etc/nginx/nginx.conf
worker_connections 4096;
# Increase the number of worker processes if you have many cores
# Note: On some container runtimes, this is capped by ulimit. Check:
ulimit -n # Should be > your total desired connections
# In systemd or Docker config:
# DefaultLimitNOFILE=65535
```

**Critical Failure Mode:** If `worker_connections` hits the limit, NGINX returns `421 Too Many Requests`. This often looks like a 503 to the client but is actually a connection table exhaustion. We now scale the NGINX pods horizontally rather than just increasing connections on one pod, as we hit OOM kills when both CPU and FD limits are stressed simultaneously.

## 3. Caching: `proxy_cache` for Upstream Responses

One of the most aggressive optimizations we implemented is caching responses from internal services (e.g., `/api/status`, `/healthz`, or static assets) to reduce upstream load.

### Implementation Details
We define a shared memory zone and attach it to specific locations:

```nginx
# /etc/nginx/conf.d/upstream-cache.conf
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=app_cache:50m max_size=10g inactive=60m use_temp_path=off;

location /api/status {
    proxy_cache app_cache;
    proxy_cache_valid 200 302 10m;
    proxy_cache_key "$scheme$host$request_uri"; # Ensure we don't cache across different tenants unless intended
    
    # Prevent caching on auth endpoints accidentally
    if ($http_x_real_ip ~ "internal-dev") {
        proxy_cache_ignore_headers; 
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    proxy_pass http://upstream-pod-selector;
    proxy_read_timeout 30s;
}
```

**Why we do this:** Our internal gateway pod was getting throttled by the sum of all requests to `/health`. Caching that response reduced upstream CPU usage by ~40% during peak.

**Risk:** If an upstream service changes a dynamic value in the body (e.g., `Content-Security-Policy` headers or JSON payload structure), and we haven't updated the cache key (`$upstream_status`), stale data persists. We now strictly avoid caching POST/PUT responses and ensure GET requests have stable bodies.

## 4. Handling Large Header Sizes and Proxy Pass Efficiency

NGINX truncates headers larger than `10K`. This is a known limitation that causes silent failures when upstream services (like Spring Boot or Go servers) send massive request IDs in headers.

### Fix
```nginx
http {
    # Increase the limit to handle large trace headers if needed
    # Warning: Increases memory usage significantly for the proxy table
    proxy_max_temp_file_size 134217728; 
    
    # Ensure we don't hit the default buffer limits on large responses
    client_body_buffer_size 128k;
    proxy_buffer_size 64k;
    proxy_buffers 4 256k; 
    # Important: Adjust keepalive to prevent too many idle connections eating up slots
    keepalive_timeout 30s;
    keepalive_requests 100;
}
```

**Failure Mode Observed:** We saw a scenario where `proxy_buffer_size` was too small for specific gRPC responses, causing "413 Request Entity Too Large" even though the payload size didn't change. Increasing `proxy_buffer_size` and `proxy_buffers` resolved this but increased RAM usage per pod by ~2GB.

## 5. Using the OpenResty Module (Lua) for Advanced Logic

The standard NGINX Ingress Controller doesn't allow Lua scripting. For high-throughput systems needing dynamic header manipulation or request routing logic that can't be done via `location` blocks, we switched to a variant using OpenResty (OpenResty is essentially Nginx + LuaJIT).

### Setup
1. Replace the official NGINX IC image with one based on OpenResty.
2. Install `lua-resty-http` and related modules via package manager in the container.

```nginx
location /dynamic-route {
    lua_package_path "/usr/local/lua-resty-http/lib/?.lua;/usr/local/share/lua/5.1/?";
    
    # Dynamic header injection based on request attributes
    local ctx = ngx.ctx;
    ctx.header_set["X-Cluster-ID"] = ngx.var.cluster_id;
    
    proxy_pass http://backend-pool;
}
```

**Critique:** This adds complexity to the deployment pipeline. The build step for the image must include Lua dependencies, which increases pull time and image size. We also had to debug a stack overflow issue when using recursive calls in Lua scripts (Nginx has a default stack depth of ~32 frames). Stick to `ngx.timer` or non-blocking I/O patterns if you need async logic.

## Summary of Trade-offs

| Optimization | Benefit | Cost/Risk |
|--------------|---------|-----------|
| `worker_connections = 4096` | Handles bursts without FD limits | Higher memory usage; OOM risk if not tuned with `ulimit` |
| Proxy Caching | Reduces upstream CPU load by 40%+ | Stale data risk; requires strict cache key management |
| OpenResty + Lua | Enables dynamic routing and header logic | Increased image size, harder debugging, potential stack overflows |
| Longer `sync-timeout` | Prevents reload failures during heavy updates | Slightly slower config propagation; higher memory for internal maps |

## Deployment Checklist

If you are rolling this out to production:

1. **Update ConfigMap:** Apply the new `nginx-config.yaml` containing cache and buffer settings.
2. **Verify FD Limits:** Run `ulimit -n` on the pod. If < 65535, update the container resource limits in your K8s manifest or runtime config.
3. **Restart:** Execute a rolling restart of the NGINX ingress pods:
   ```bash
   kubectl rollout restart deployment/ingress-nginx-controller -n ingress-system
   ```
4. **Monitor Metrics:** Watch for `http_requests_total{status=~5..}` and specifically `nginx_ingress_controller_upstream_status` to catch connection drops.

The main takeaway is that NGINX Ingress Controller isn't "one-size-fits-all." Without tuning buffers, caches, and file descriptor limits, it will choke under the exact load patterns typical of modern high-throughput APIs.