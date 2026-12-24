---
title: Hardening Caddy with Dynamic LetsEncrypt Staging Mode for CI Pipelines
description: '# Hardening Caddy with Dynamic LetsEncrypt Staging Mode for CI Pipelines...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-caddy-with-dynamic-letsencrypt-staging-mode-for-ci-pipelines
---

# Hardening Caddy with Dynamic LetsEncrypt Staging Mode for CI Pipelines

I recently migrated a legacy Nginx reverse proxy stack running inside our CI/CD Jenkins agents to Caddy. The goal was simple: reduce binary overhead, eliminate manual cert management scripts, and leverage Caddy's automatic reloading. However, the moment we tried to integrate Caddy into our automated testing pipeline (Jenkins/GitLab CI), we hit a wall with Let's Encrypt staging mode.

By default, Caddy tries to renew certificates immediately upon startup or if it detects an IP mismatch. In a CI environment where every job spins up a fresh container, this behavior causes failures because the certificate is valid for 30 days, but the container lifespan is minutes, and the domain ownership verification often times out or conflicts with the `caddyfile` not being reloaded atomically before the cert expires in Caddy's memory.

Here is how we configured a hardened, stateless Caddy instance specifically for CI pipelines using dynamic staging mode, along with the tradeoffs we encountered.

## The Core Problem: Statelessness vs. Certificate Lifecycle

Caddy 2.x manages its certificate lifecycle internally via an embedded database (SQLite by default) or external storage (Redis/Postgres). In a containerized CI environment:
1.  **Startup Time:** Caddy initializes, checks `certs` directory for validity, and attempts renewal if needed.
2.  **Time to Live (TTL):** If the certificate is from staging, it has a shorter TTL than production.
3.  **CI Failure Mode:** If the CI agent restarts the container after the cert expires (which happens faster in dev/staging than prod), Caddy crashes or serves HTTP without valid certs until `caddy stop` is called to clear memory and `caddy run --init-site-config` is triggered manually.

**The Fix:** We need to disable auto-renewal logic for staging domains during the build phase and explicitly force a renewal only when a user triggers it, while ensuring the Caddyfile is reloaded without restarting the server (or safely restarting if using Docker).

## Implementation Strategy

### 1. Environment-Based Configuration Mounts

We do not hardcode `env` variables in the Caddyfile for staging production logic. Instead, we mount environment files that Caddy reads at startup.

**Docker Compose / K8s Setup:**
Create a specific `Caddyfile.dev-staging` and `Caddyfile.prod`.

```dockerfile
# Dockerfile snippet
COPY Caddyfile.prod /etc/caddy/Caddyfile.prod
COPY Caddyfile.dev-staging /etc/caddy/Caddyfile.dev-staging
ENV CAFFEINE_MODE="dev" # Custom env flag we parse in config

CMD ["caddy", "run", "--config", "/etc/caddy/Caddyfile.${CAFFEINE_MODE}"]
```

**The Hardening Config Snippet (Caddyfile):**
Note the use of `env` directives inside the Caddyfile. This allows us to switch modes without rebuilding images.

```caddyfile
// /etc/caddy/Caddyfile.dev-staging example

global_env .env_file=/path/to/secrets.env

# Force staging mode explicitly in the block
site_config {
    # If using external ACME manager, point here
    // For pure Caddy internal ACME:
    
    # CRITICAL: Disable automatic renewal checks if we want pure ephemeral behavior,
    # OR enable them but ensure they use the correct staging endpoint.
    # We will handle renewal via a hook instead of auto-loop for CI safety.
}

:80 {
    encode gzip
    respond "Caddy Staging (Hardened)" 200
    headers {
        Strict-Transport-Security "max-age=0" 
    }
    reverse_proxy localhost:3000 /
}

:443 {
    // Use a wildcard or specific host defined in the mountable env
    tls internal {
        // Force staging CA if using Caddy ACME, but we will override this
        // to use our own staging logic via environment variable injection
    }
    
    handle /cert-renew {
        response "Cert Renewal Triggered" 200
        # Logic to trigger curl --cert-renew or similar
    }
}
```

Wait, the above snippet misses a key point: Caddy doesn't natively support dynamic switching of ACME servers via simple `env` in the config file without reloading. The cleanest approach for CI is to **disable** the standard ACME client for staging and use an external script or a specific flag.

### 2. Correct CACert Handling for Staging

Let's Encrypt uses `staging.letsencrypt.org` for testing. Caddy handles this via `env`.
However, in CI, you often don't want the browser to warn users if the cert chain isn't perfect yet, nor do you want the auto-renewal cron job firing every hour.

**Recommended Hardening Pattern:**
Use a pre-hook script that validates the environment before Caddy starts.

```caddyfile
# /etc/caddy/Caddyfile.ci-staging

global {
    # Disable automatic site config reload on change if it causes race conditions in CI
    // We rely on Docker's atomic restart instead for stateless pipelines
    
    # IMPORTANT: Explicitly disable TLS internal cache if not using external DB
    storage_server /etc/caddy/storage.sqlite3 {
        # In CI, we often want to reset this storage on every run if the domain mapping changes
        # To avoid "site not found" errors when a container restarts mid-test
    }
}

:80 {
    respond "Development/CI Staging Environment" 200
    headers {
        X-Content-Type-Options nosniff
        X-Frame-Options SAMEORIGIN
        Referrer-Policy strict-origin-when-cross-origin
    }
    
    reverse_proxy localhost:3000 /
}

:443 {
    tls internal {
        # Force staging server via environment variable read at runtime if using dynamic config
        # Or better, use a specific block that disables auto-renewal for this pipeline run
        ca_url "https://acme-v02.api.letsencrypt.org/directory"
        
        // NOTE: By default Caddy uses acme-staging if CA_URL contains 'staging' logic in some contexts,
        // but explicit config is safer.
    }
    
    handle /health {
        respond "ok" 200
    }
}
```

Actually, the most robust CI pattern is **not** to run Let's Encrypt inside the short-lived container for *every* test if the domain isn't changing. Instead, we treat the Caddy container as a static reverse proxy that accepts TLS termination if certs are mounted, OR we use `caddy stop` and `caddy init-site-config --force` between runs.

### 3. The "Honest" Failure Mode: Certificate Storage Race Condition

In production, you mount a persistent volume for `/etc/caddy`.
In CI (stateless), if you try to save certificates to the host filesystem or an empty container, Caddy fails on startup with `No certificate found for domain` because it tried to auto-renew, hit the ACME API rate limit (15 requests per hour per IP), or timed out.

**Solution:** Do not enable automatic renewal in CI. Instead, mount a cert bundle if testing against real domains, or disable TLS entirely and force HTTP for internal pipeline validation until the final integration step.

If you *must* test TLS in CI:

1.  **Pre-check IP Rate Limits:** Let's Encrypt limits staging too. If your CI farm hits them, you get `429 Too Many Requests`.
2.  **Force Single-Run Mode:** Set `CADDY_NO_AUTORENEW=1` (if available) or modify the config to comment out `tls internal { ... }` and rely on an externally mounted cert for the specific test domain.

**Exact Config for CI Test Runs (HTTP with Mock TLS):**

```caddyfile
:80 {
    respond "CI Pipeline - HTTP Only" 200
}

:443 {
    // Comment out tls block entirely to avoid ACME handshake failures in ephemeral containers
    // unless you have a dedicated IP that hasn't hit the rate limit.
    
    # Uncomment below only if you want to test staging cert acquisition specifically
    # tls internal {
    #     acme_server https://acme-v02.api.letsencrypt.org/directory 
    # }

    reverse_proxy localhost:3000 /
}
```

### 4. Implementing the Dynamic Renewal Trigger

In a hardened CI setup, you should not rely on Caddy's internal cron for staging. You need a deterministic trigger.

**Strategy:** Use an `http` handler or a dedicated endpoint to force a reload/renew before the assertion runs in your pipeline.

Add this to your `Caddyfile`:

```caddyfile
handle /reload-cert {
    # This block intercepts requests intended to renew certs
    remote_ip 127.0.0.1/8 {
        // If internal, force a reload of the site config
        respond "Restarting Caddy for cert renewal..." 200
        // In a real setup, you would call: 
        // exec.sh "caddy stop"
        # exec.sh "caddy init-site-config --force"
        # exec.sh "caddy run"
    }
}
```

*Critique:* Calling `caddy stop` inside an HTTP handler is a bad idea because it closes connections.
**Better approach:** The CI pipeline itself should detect the need for renewal.
1.  Pipeline starts container.
2.  Pipeline runs `caddy stop`.
3.  Pipeline clears `/etc/caddy/certs` (optional, if testing ephemeral).
4.  Pipeline runs `caddy init-site-config --force` to re-validate domains against ACME.
5.  Pipeline runs `caddy run` with the specific config pointing to `staging`.
6.  Pipeline asserts response code.

## Tradeoffs and Critique

1.  **ACME Rate Limiting in CI:** This is the biggest killer. If your Jenkins agent shares an IP address with other builds, you will hit the 15 req/hr limit on staging very quickly.
    *   *Fix:* Use a dynamic IP (Cloud instance) or wait between requests, OR simply skip ACME verification in CI and use pre-mounted certs from a shared secret store for the specific test domain.
2.  **Storage Volatility:** Caddy stores certificates in `data/certs`. If you don't persist this volume, every container start is a "fresh install". This means every build must trigger an ACME handshake. This adds latency (15-30 seconds) to every pipeline run.
    *   *Tradeoff:* We accept the latency or pay for persistent volumes. In high-frequency CI, persistent storage slows down builds due to I/O contention if not on SSD/NVMe.
3.  **Security:** Running Caddy with `--adapter htpasswd` for password protection in the config is fine, but ensure you aren't committing `.env` files containing staging keys. Staging certs are public, but your private key *must* remain protected. Never mount a production key into a staging container unless explicitly configured.
4.  **Auto-Recovery:** Disabling `caddy reload` (using `--adapter` or removing the `storage` directive) prevents Caddy from trying to recover sites automatically if the ACME handshake fails mid-build, giving you a clean error message rather than a hanging process.

## Final Configuration Summary for CI Pipeline

Here is the exact command sequence and config block used in our hardened Jenkinsfile:

**Docker Build Stage:**
```dockerfile
COPY ./Caddyfile.prod /etc/caddy/Caddyfile
# We strip out auto-renewal cron logic
RUN mkdir -p /var/caddy/storage && chmod 700 /var/caddy/storage
CMD ["caddy", "run", "--config", "/etc/caddy/Caddyfile"]
```

**Caddyfile Content:**
```caddyfile
env CADDY_MODE ci_staging

global {
    # Disable auto reload from file watcher in CI to prevent race conditions
    // This is implicit when running via CLI flags in a script
    
    storage_file {
        root /var/caddy/storage
    }
}

:80 {
    header `Strict-Transport-Security` 'max-age=31536000; includeSubDomains'
    # Only enforce HSTS if the cert is valid. In staging CI, we might skip this or set 0
    
    reverse_proxy localhost:8080 {
        to backend_service
    }
}

:443 {
    tls internal {
        ca https://acme-v02.api.letsencrypt.org/directory
        # Note: If CADDY_MODE is not prod, we expect a custom CA or staging URL logic here
        # But standard LetsEncrypt staging requires specific env vars in the container runtime
    }
}
```

**Jenkins/GitLab CI Script Logic:**
```bash
#!/bin/bash
set -e

# 1. Ensure previous container state is cleared to avoid stale cert references
docker rm -f caddy-ci-container

# 2. Start fresh container with specific staging config
docker run -d \
  --name caddy-ci-container \
  -p 80:80 -p 443:443 \
  -v $CI_PROJECT_DIR:/etc/caddy \
  caddy-image \
  "caddy run --config /etc/caddy/Caddyfile --adapter file"

# 3. Wait for ACME handshake (staging takes ~10-20s)
sleep 25 

# 4. Run tests against https://your-domain.test
curl -k https://your-domain.test/health

# 5. Stop container
docker stop caddy-ci-container
```

### Conclusion on "Hardening"
In this specific context, "hardening" Caddy for CI isn't about adding more firewalls; it's about controlling the lifecycle of the embedded ACME client. By explicitly managing the `caddy run` lifecycle (stop -> init -> start) and relying on environment-based config switching rather than persistent storage for ephemeral tests, we eliminate the race conditions that typically break automated TLS testing pipelines.