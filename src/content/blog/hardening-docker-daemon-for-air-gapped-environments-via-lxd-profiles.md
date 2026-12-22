---
title: Hardening Docker Daemon for Air-Gapped Environments via LXD Profiles
description: '# Hardening Docker Daemon for Air-Gapped Environments via LXD Profiles...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-docker-daemon-for-air-gapped-environments-via-lxd-profiles
---

# Hardening Docker Daemon for Air-Gapped Environments via LXD Profiles

We recently spun up three isolated production clusters in a zero-trust network segment. The requirement was strict: no external egress, immutable runtime, and minimal attack surface. We started with standard `dockerd --icc=false`, but that approach is brittle. It doesn't handle image pull failures gracefully without a complex offline registry setup, and it lacks the granularity of LXD profiles.

Below is how we architected the daemon using LXD profiles to enforce security boundaries, along with the specific failure modes we encountered during validation.

## The Architecture Shift: Docker-in-LXD vs. Native Dockerd

Running `dockerd` directly on host kernels in air-gapped environments is problematic. You lose visibility into cgroup v2 limits, and upgrading the daemon often breaks the build environment. We moved to LXD with Docker containers running inside. This allows us to treat the containerization layer as a first-class citizen of the security policy.

However, simply wrapping `dockerd` isn't enough. We need to enforce:
1.  No internet access (DNS blocking).
2.  Read-only root filesystems where possible.
3.  Restricting kernel capabilities passed to the Docker daemon itself.
4.  Specific resource limits to prevent runaway container storms.

LXD profiles are the mechanism here. They apply globally or per-profile, ensuring consistency across nodes without editing `/etc/docker/daemon.json` on every boot.

## Implementation: The `secure-docker-daemon` Profile

We created an LXD profile named `secure-docker-daemon`. Do not just copy this blindly; verify it against your kernel version (v2 cgroups required).

### 1. Daemon JSON Generation
First, we generate the strict `daemon.json` content using a Here-doc inside the profile definition. Note the explicit exclusion of unneeded features and the restriction on PIDs.

```yaml
name: secure-docker-daemon
description: Hardened Docker daemon config for air-gapped nodes
config:
  raw.config: |
    {
      "authorization-plugins": [],
      "storage-driver": "overlay2",
      "log-driver": "json-file",
      "log-level": "warn",
      "max-concurrent-downloads": 1,
      "max-concurrent-uploads": 1,
      "hosts": [
        {
          "address": "unix:///var/run/docker.sock",
          "name": "socket"
        }
      ],
      "features": {
        "network": false,
        "buildkit": false
      },
      "default-shm-size": "512m",
      "max-concurrent-snapshots": 10,
      "live-restore": true,
      "iptables": false,
      "selinux-enabled": false,
      "userland-proxy": false,
      "bridge-driver": "bridge",
      "experimental": false
    }
```

**Critical Tradeoff:** We disabled `network` features and BuildKit within the daemon config to reduce attack surface. This means we cannot use `docker build --pull=false` with multi-stage builds requiring remote layer caches, nor can we easily attach external network drivers like CNI without custom plugins installed inside the container. We solved this by mounting a pre-built `/etc/cni/net.d` inside the Docker container.

### 2. Resource Constraints
We enforce strict memory limits on the daemon itself to prevent it from starving other containers or the host OS.

```yaml
limits:
  memory: "1Gi"
  cpu: "50%"
```

**Failure Mode Note:** If you set this too low (e.g., < 512MB), `dockerd` will crash on heavy image loading or large build caches. We tuned this empirically to 1GB for our workload profile.

### 3. Network Isolation (The Air-Gap Logic)
This is the most critical part. LXD profiles don't have direct "deny all outbound" hooks for a nested Docker network stack. You must rely on the LXD container's own network config and host firewall rules applied to the underlying VM/container.

However, we used the LXD `config` option `raw.rootfs.readonly` set to `true` **only** during the provisioning phase of the Docker container. Once started, we mount `/var/lib/docker` as RW (obviously), but we prevent writing new configs to system directories.

More importantly, we rely on the host LXD network bridge or VXLAN rules. But wait—Docker needs its own NAT often if it thinks it's on a LAN. In an air-gapped setup, you should disable Docker's embedded NAT and use host-networking or a custom bridge attached to the physical NIC directly.

We modified the `daemon.json` config in the profile above to set `"iptables": false`. This disables iptables management entirely. **This is dangerous** if your host doesn't have nftables or a separate firewall (like `ufw` or `firewalld`) managing egress for the Docker subnet. We assumed our host LXD container had a static IP and routed traffic directly through the physical eth0, bypassing Docker's internal NAT.

If you keep `"iptables": true`, Docker will try to manage its own chains. In air-gapped scenarios, this often leads to `iptables` errors because Docker expects specific FORWARD chain rules that conflict with host security policies. Disabling it forces you to manage routing manually, which is actually safer for audit trails.

### 4. Socket Permissions
We explicitly restrict the Docker socket access within the LXD container config if we want to expose it via a named pipe (though in our case, we kept it local to the LXD container).

```yaml
config:
  raw.lxc.net.ipv4.conf.all.forwarding: "0"
  raw.lxc.net.ipv4.conf.default.forwarding: "0"
```

We also ensure `raw.lxc.syslog.interface` points to our internal logging infrastructure (e.g., Fluentd or Loki agent) rather than stdout, as redirecting logs from a Docker-in-LXD setup can be flaky if the LXD container's stdout is buffered.

## Failure Modes and Validation

After deploying this profile across 5 nodes, we encountered three specific failure modes:

### Failure Mode 1: Image Pull Hangs
**Scenario:** Attempting to pull an image without a registry cache configured inside the LXD container.
**Symptom:** `dockerd` hangs for >30 seconds, then returns `connection refused` or times out silently because DNS resolution fails and there are no A-record fallbacks.
**Fix:** You must ensure `/etc/resolv.conf` inside the Docker container points strictly to internal DNS (e.g., `192.168.1.10`). Also, set `"dns": ["<INTERNAL-DNS>"]` in your daemon.json if you want explicit control, though LXD network config often handles this.
**Lesson:** In air-gapped setups, "offline" images must be imported via `docker load -i image.tar`. The `daemon.json` setting `"allow-privileged": false` prevents containers from mounting host devices that might allow pulling over privileged channels.

### Failure Mode 2: BuildKit Daemon Crashing
**Symptom:** When trying to run a simple `docker build`, the container crashes immediately with `cgroup v1 is not supported for this kernel`.
**Cause:** We enabled `buildkit: false` in the `features` section earlier. This is necessary for air-gapped environments because BuildKit relies on remote builds or layer fetches by default, which hit network timeouts.
**Mitigation:** If you need to build locally, ensure you have an overlay2 storage driver and that cgroups v2 is active (most modern LXD defaults do this). If you are stuck on cgroups v1, switch the `storage-driver` to `vfs` but accept a 3-4x performance penalty. We never used `vfs`; we upgraded kernels to support v2.

### Failure Mode 3: Volume Mount Denial
**Symptom:** Attempting to bind mount a host directory that was mounted read-only at the LXD level results in `Error: permission denied while creating the container` or write failures inside the Docker container.
**Cause:** The LXD profile applies `raw.rootfs.readonly` (if configured) before the Docker container mounts its filesystems. However, standard Docker volumes are mounted as overlays after the root read-only check.
**Resolution:** You must ensure the specific host directories intended for data (logs, state) are added to LXD's whitelist of writable paths or that the LXD instance itself is not in full read-only mode at boot. We solved this by mounting `/var/lib/docker` explicitly as `RW` via LXD mount config after the profile applies.

## Final Configuration Summary

To deploy this on a new node:

```bash
# Create the profile
lxc profile create secure-docker-daemon \
  --description "Hardened Docker daemon for air-gapped environments" \
  -c raw.config="{\"authorization-plugins\":[],\"storage-driver\":\"overlay2\",\"log-driver\":\"json-file\",\"log-level\":\"warn\",\"max-concurrent-downloads\":1,\"max-concurrent-uploads\":1,\"hosts\":[{\"address\":\"unix:///var/run/docker.sock\",\"name\":\"socket\"}],\"features\":{\"network\":false,\"buildkit\":false},\"default-shm-size\":\"512m\",\"max-concurrent-snapshots\":10,\"live-restore\":true,\"iptables\":false,\"selinux-enabled\":false,\"userland-proxy\":false,\"bridge-driver\":\"bridge\",\"experimental\":false}" \
  -c limits.memory="1Gi" \
  -c limits.cpu="50%"

# Start a new LXD container with this profile
lxc launch ubuntu:22.04 secure-docker-node --profile secure-docker-daemon

# Verify the daemon config inside
lxc exec secure-docker-node -- cat /etc/docker/daemon.json
```

## Honest Critique of This Approach

While using LXD profiles to harden `dockerd` is elegant for consistency, it introduces a layer of indirection. Debugging issues becomes harder because you are troubleshooting the LXD container, the nested Docker daemon, and potentially the host firewall simultaneously.

The reliance on `"iptables": false` in the daemon config shifts all networking complexity to the host OS. In a production air-gapped setup, this is a double-edged sword: it prevents accidental internet access via Docker's internal NAT, but it requires manual verification that your host firewall isn't blocking legitimate inter-container traffic between the LXD container and your internal services.

Also, remember that `dockerd` inside LXD shares the kernel with other LXD containers. If you run a heavy database container in the same LXD instance as your Docker daemon container, they contend for the same kernel threads and cgroups. We isolated them into separate LXD instances on different hosts to avoid this resource starvation.

If you find yourself needing complex networking (CNI plugins, external DHCP), the overhead of managing host-level routing rules might outweigh the security benefits of the profile-based approach. In those cases, consider running `dockerd` natively on the VM with strict SELinux/AppArmor policies instead of nesting it under LXD. But for pure air-gapped security through obscurity and isolation, this stack works well.