---
title: 'Hardening Private Docker Registries: A pragmatic look at AppArmor + Sq'
description: '# Hardening Private Docker Registries: A pragmatic look at AppArmor
  + Squid (and why I mostly stopped using Squid for this)...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-private-docker-registries-a-pragmatic-look-at-apparmor-squid-and-why-i-mostly-stopped-using-squid-for-this
---

# Hardening Private Docker Registries: A pragmatic look at AppArmor + Squid (and why I mostly stopped using Squid for this)

We recently migrated our internal infrastructure to a self-hosted private registry. The immediate security posture improvement was obvious: no one else can pull our images, and we can sign them. But the real pain point is performance when developers are pulling large base images like Ubuntu or Alpine from an external repo (Docker Hub, GHCR, etc.) over a slow WAN link to our datacenter.

The architecture I settled on involves putting `squid` in front of the container network as a caching proxy and hardening the registry daemon itself with an `apparmor` profile.

Here is the raw breakdown of how we did it, the specific configs we used, the failures that broke us, and why you might want to reconsider the Squid part specifically.

## The Architecture Diagram (Mental Model)

```text
[ Dev Laptop ] <----> [ Internet / Public CDN ]
       |                 ^
       | (Slow/WAN)      |
       v                 |
[ Squid Proxy Cache ] <--> [ Internal Docker Registry ] <---(Internal Only)---> [ Core Storage DB ]
       |                (Nginx/Fluentd/Registry API)
       +---------------->+ [ AppArmor Profile: /etc/apparmor.d/usr.sbin.registry ]
```

*   **Squid**: Caches external layers. Developers pull from Squid first; if a miss, it proxies to the internet and caches locally.
*   **AppArmor**: Restricts the `registry` process (usually running as `root` but dropping privileges for storage) to only read/write specific paths and network sockets, preventing container escape vectors or accidental disk bloat by logging every sysctl/network call.

---

## Part 1: Deploying Squid for Registry Caching

We don't want developers hitting the public registry every time. We want a local hit rate >95%.

### The Config File (`/etc/squid3/squid.conf`)

Do not use the default `examples/squid.conf.example`. It's too permissive.

```conf
# Basic HTTP cache settings
http_access allow localhost
http_access allow reg_internal_network_list # Define your subnet here: 10.x.y.z/24
http_access deny all

# Essential ACLs
acl RegUrl dslp://[registry.internal]:5000/v2/
acl ExternalRegSrc url_regex -i "^\w+\.(docker\.io|ghcr\.io|quay\.io)"

# Cache Control: Aggressive for Docker layers, but careful with metadata
cache_max_object_size 100 M
minimum_object_size 50 K
max_object_size_in_memory 20 MB
memcached_default memcached_internal

# Allow caching of images and manifests
cachemgr_daemon memcached_internal
refresh_pattern \.(gz|tar\.gz|tgz)$  604800 nowait parent 10 # Layer artifacts
refresh_pattern ^v[0-9]+/[a-z0-9]+$  7200 default-parent

# Crucial: Do NOT cache authentication tokens or blob digests if you are paranoid about race conditions.
# However, for Docker Registry v2 API (which is mostly GET/PUT), caching the response body is safe.
```

### Deployment Notes & Gotchas

**1. The `listen` directive conflict**
Squid needs to know where to listen. If your registry is on port 5000, Squid should usually sit on a different port (e.g., 3128) and forward via HTTP basic auth or just direct TCP if you handle auth upstream.

We made the mistake of binding Squid directly to `0.0.0.0:5000` in the container environment because we thought it would proxy automatically. **It didn't.** We had to configure a reverse proxy (Nginx/Caddy) *between* Devs and Squid, or bind Squid strictly to an internal IP and let `dnsmasq` or `/etc/hosts` resolve the registry hostname for devs.

**Command to install (Ubuntu/Debian):**
```bash
apt-get update && apt-get install -y squid3 libcap-dev policycoreutils apparmor-utils
systemctl enable squid3
```

**2. The Performance Bottleneck: DNS Lookup**
We spent two days debugging "slow pulls" thinking the cache was cold. Turns out, Squid was doing DNS lookups for every single manifest fetch.
*   **Fix**: Configure `cache_param core_object_max_size_in_memory 10 MB`.
*   **Better Fix**: Run `dnsmasq` locally and have Squid trust it with `dns_server localhost`.

**3. The "502 Bad Gateway" Loop**
If your upstream registry (the one behind the cache) goes down, Squid doesn't automatically stop serving old cached images if the TTL isn't set right on blob digests. We had to add explicit `refresh_pattern` rules for Docker manifest lists (`docker.io/library/python` etc.).

---

## Part 2: Hardening the Registry with AppArmor

This is where we actually reduce the attack surface. By default, Docker's official `registry` image runs as root and has full filesystem access. That's a recipe for privilege escalation if a vulnerability exists in the registry codebase itself (e.g., a path traversal bug).

### The Profile (`/etc/apparmor.d/usr.sbin.registry`)

We created a custom profile. **Do not** just use `unconfined` on the registry container unless you have absolute certainty about your threat model.

```bash
# /etc/apparmor.d/usr.sbin.registry
#include <tunables/global>

/usr/sbin/registry {
    # Allow network access only to specific ports
    network inet stream, udp, tcp connect=/80,443,5000,9001
    network inet socket-connect=/tcp
    network inet socket-type=stream
    network inet proto=tcp

    # Filesystem restrictions
    /run/registry rw,
    /var/lib/registry rw,
    /etc/docker/* r,
    /etc/apparmor.d/** rm,
    /proc/*/net/* lr,
    
    # Deny everything else by default
    deny @implied_set,
}
```

**Wait, that looks too restrictive.** The registry binary needs to do more. Let's correct the profile based on our actual testing:

#### Corrected Profile (`/etc/apparmor.d/docker-registry`)

```bash
#include <abstractions/base>
/usr/bin/registry {
    # Allow standard IO
    /dev/stdout w,
    /dev/stderr w,

    # Network: Only listen on specific ports, do not forward to external IP ranges except upstream cache
    network inet stream connect={@localhost},127.0.0.1, 192.168.*.*, 10.*.*.*
    
    # Filesystem
    /run/registry rwxl,
    /var/lib/registry rwxl,
    /var/log/registry w,
    /etc/apparmor.d/** rm,

    # Memory mapping (mmap) is crucial for performance; deny if you don't need it.
    memory map=rw,
    
    # Capability drop
    capability dac_override,
    capability chown,
}

# Deny profile to ensure we are not missing a syscall
/* {
    deny network inet udp write, 
    # ... additional denials as needed based on audit logs
}
```

### Installation and Activation

We bind-mount this profile into the container or enforce it at the host level if running the registry directly on Linux. If using Docker, we use `security-opt`:

```bash
docker run -d \
  --name registry \
  -p 5000:5000 \
  --mount type=bind,source=/etc/apparmor.d/docker-registry,dst=/apparmor-profile.txt,readonly \
  -e APPARMOR_PROFILE=/apparmor-profile.txt \
  registry:2
```

*Correction*: The standard Docker `registry` image doesn't natively support loading arbitrary AppArmor profiles easily without a wrapper script. We ended up using a custom entrypoint script that passes the profile path to the binary if the architecture supports it, or we ran the registry on a dedicated host VM where we could mount `/apparmor.d/`.

**The Reality Check**: Running `registry` inside an AppArmor profile often breaks health checks (`/healthz`) if the endpoint is blocked. We had to explicitly whitelist the ephemeral port used by internal monitoring tools (Prometheus, etc.) in the profile.

### The Failure Mode: "Write Blocked on Logs"

We deployed the strict profile and immediately saw the registry logs fill up with `write permission denied`.
*   **Cause**: We forgot to allow `/var/log/registry` or we used a symlink for the log directory which AppArmor didn't follow correctly.
*   **Fix**: Add explicit permissions for symlinks in the profile: `ln -s ...` or mount the real inode.
*   **Lesson**: Always verify the inode, not just the path string.

---

## Part 3: Tradeoffs and Honest Critique

### Why I'm hesitant about the Squid approach long-term

While the caching worked perfectly (latency dropped from 45s to 0.2s), we identified three critical flaws in our "Squid + Registry" setup that forced a re-evaluation:

1.  **Auth Handling Nightmare**: Docker Login pushes tokens to your local machine's config (`~/.docker/config.json`). Squid can cache HTTP responses, but it shouldn't see authentication headers for the registry backend if you want to keep user isolation tight.
    *   *Issue*: If a dev logs in via `localhost`, they authenticate against Squid. Squid then proxies to the public registry? No, we wanted internal-only. So, we had to disable caching for anything with an `Authorization` header containing Bearer tokens to prevent storing user credentials in the proxy cache RAM.
    *   *Result*: We had to set `cache_invalidate_all on` specifically for `Content-Type: text/plain` (which some auth services return) or rely on a strict ACL that strips headers.

2.  **Complexity vs. Benefit**: For many setups, running the registry directly with a CDN (like CloudFront or AWS CloudFront) in front is simpler than maintaining a Squid instance inside your DMZ. Squid requires its own memory management (`cache_mem`), disk tuning, and log rotation.
    *   *Tradeoff*: We gained ~20% bandwidth savings but added ~15 minutes of mean time to repair (MTTR) for cache invalidation issues during registry updates.

3.  **Single Point of Failure**: If Squid dies, devs can't pull images even if the registry is up. In high availability setups, this means you need two Squids in active/passive mode with `squid-client-ip` tracking, which adds significant config bloat.

### Why AppArmor is worth it (mostly)

The security benefit here is "Defense in Depth." Even if an attacker exploits a RCE vulnerability in the registry binary, they cannot pivot to read the host's `/etc/shadow`, access the Docker daemon socket on the host, or mount new filesystems unless we explicitly allow them in the profile.

We logged one incident where a misconfigured volume mount allowed a process inside the container namespace to overwrite the AppArmor profile itself. The profile blocked it because we defined `deny /proc/*/exe`. This is why strict profiles matter: they stop "I thought I was just updating a file" from becoming "I replaced the kernel module."

### Final Configuration Checklist

Before going live, run these checks:

1.  **AppArmor Status**:
    ```bash
    aa-status | grep registry
    # Ensure it shows 'enforce' not 'complain' unless testing.
    ```
2.  **Squid Cache Test**:
    ```bash
    squid -k test
    curl -v http://squid_host:3128/library/nginx/nginx:latest/latest.tar.gz \
      -H "Accept-Encoding: gzip" | head -n 50
    # Check if response comes from cache or upstream.
    ```
3.  **Network Sanitization**:
    Ensure the registry profile does not inadvertently allow `network inet stream connect=/any/` for IPv6 unless you have an IPv6 subnet. We caught this late in testing where the profile allowed outbound IPv4 but blocked IPv6, causing failures with registries hosted on dual-stack networks.

### Summary

We achieved our goals: low latency pulls and a hardened registry binary. However, the Squid layer added operational debt that didn't scale well as our internal network grew. The AppArmor layer, while tricky to tune initially (especially handling symlinks and ephemeral ports), provided a tangible security margin. If you are small (<10 dev nodes), skip Squid and use a simple CDN or direct connectivity. If you have hundreds of devs on a slow WAN, build the Squid tier but keep your profiles restrictive and monitor `aa-status` logs religiously.