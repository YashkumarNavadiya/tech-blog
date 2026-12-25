---
title: 'Hardening GitLab Runner Ephemeral Nodes: From Bootstrap to Forensics'
description: '# Hardening GitLab Runner Ephemeral Nodes: From Bootstrap to Forensics...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-gitlab-runner-ephemeral-nodes-from-bootstrap-to-forensics
---

# Hardening GitLab Runner Ephemeral Nodes: From Bootstrap to Forensics

We moved our CI/CD infrastructure from persistent Docker hosts on K8s to a pure ephemeral node model three months ago. The goal was clear: reduce attack surface by deleting the node (and its data) after every job, and eliminate the "noisy neighbor" problem where one slow build degrades others.

However, spinning up a fresh Alpine or Ubuntu VM/container per job introduces new risks that aren't present in persistent environments. If you don't harden the image before the runner starts, your ephemeral node is effectively an open box for 4 minutes while it builds your binary.

Below are the specific implementation notes, config snippets, and failure modes we encountered during the migration.

## The Architecture Decision: Container-in-Container vs. Chroot

Initially, we tried using `docker-in-docker` (or Podman-in-Podman) inside the ephemeral container to run multi-arch builds. We abandoned this immediately.

**The Problem:** Running a nested daemon inside an ephemeral node meant that if the CI job crashed hard, the outer runner process sometimes hung waiting for the inner daemon to stop cleanly. More critically, any exploit in the CI build script (e.g., `curl | bash` targeting the inner daemon) would gain root access to *both* layers if namespaces weren't perfectly isolated.

**The Switch:** We switched to using a dedicated "buildkitd" instance managed via GitLab's `docker_buildkit` runner executor, running in an unprivileged mode where possible, or strictly isolating it via userns remapping. For the initial rollout and simplicity in our current K8s setup, we stick to **GitLab Runner Docker Executor with a pre-warmed, immutable base image**, relying on Linux namespaces for isolation rather than nested daemons unless absolutely necessary for multi-arch builds (which we now handle via `multiplatform` CLI tools rather than nesting).

## The Immutable Base Image Strategy

You cannot `apt-get update && apt-get install` inside your runner image if you expect it to be ephemeral and secure. The moment you run a package manager, the filesystem becomes mutable, breaking immutability guarantees and opening the door to supply chain attacks if that package index is compromised.

### Step 1: Create the Hardened Base Image

We use a multi-stage Dockerfile to create our `gitlab-runner-ephemeral-base`. This image contains only the binary needed to run GitLab Runner, plus strict security policies, but **no** build tools by default. Build tools are injected via volume mounts or temporary layers during the actual job execution if using the Docker executor with privileged mode (discussed later).

```dockerfile
# Base: immutable runtime environment
FROM alpine:3.19 AS builder

# Prevent any accidental package installs
RUN apk add --no-cache \
    gitlab-runner \
    ca-certificates \
    busybox-split \
    procps-ng \
    tini \
    && rm -rf /var/cache/apk/* \
    && chown root:root /

# Copy the GitLab Runner binary and config templates
COPY --from=gitlab/gitlab-runner:v17.8.0-alpine gitlab-runner /usr/local/bin/gitlab-runner

# Set up strict non-root user (GitLab runner must run as this)
RUN adduser -D -u 500 gitlab-runner \
    && chown -R gitlab-runner:gitlab-runner /home/gitlab-runner \
    && chmod 4755 /usr/local/bin/gitlab-runner

USER gitlab-runner

# Define the entrypoint using tini for SIGTERM handling (critical for K8s orchestration)
ENTRYPOINT ["/sbin/tini", "--"]
CMD ["/usr/local/bin/gitlab-runner"]
```

**Why Alpine?** It's small (~10MB), but it forces you to be explicit about dependencies. Ubuntu/Debian base images are tempting because they have everything, but the default packages often pull in unused services (like `curl` with NSS crypto which might be outdated or vulnerable). We prefer `busybox-split` for specific utilities if needed, keeping the attack surface tiny.

### Step 2: The Runner Configuration (`/home/gitlab-runner/config.toml`)

This is where most people slip up. They trust the environment they boot from. You must enforce policies here before the first job ever runs.

```toml
concurrency = 10
check_interval = 1
execution_timeout = "3h" # Ephemeral nodes have a hard lifecycle; don't let jobs hang forever

[session_server]
  session_timeout = 1800

[[runners]]
  name = "ephemeral-pipeline-node-1"
  url = "$CI_RUNNER_URL"
  token = "$CI_RUNNER_TOKEN" # Injected via K8s Secret or CI Variable
  executor = "docker"
  environment = ["PATH=/usr/local/bin:/usr/local/sbin:/usr/local/:/usr/bin:/bin:/sbin:/usr/bin:/usr/local/bin"]

  [runners.docker]
    # CRITICAL: Do not use privileged: true by default. Use specific capability additions only if needed.
    privileged = false 
    
    # We mount the build context directly into the job container, not the runner container.
    # This prevents the runner's base image from being contaminated with build artifacts.
    volumes = [
      "/cache/docker/buildkit:/cache",
      "/tmp/gitlab-runner/.ssh/:/root/.ssh:", # If SSH keys are needed for deployment jobs, mount securely
      "/etc/passwd:/etc/passwd:ro"
    ]

    image = "gitlab-ephemeral-base:latest" # Built from the Dockerfile above
    
    # Remove container after job completes. 
    # Note: GitLab Runner does this by default for 'docker' executor, 
    # but we explicitly ensure cleanup policies match our ephemeral expectations.
    stop_timeout = 10

    # Disable host network mode to prevent access to cluster internal IPs from the runner node perspective
    network_mode = "default" 

    # Capability restrictions
    capabilities_drop = ["ALL"]
    capabilities_add = ["NET_RAW", "SYS_PTRACE"] # Only add if your jobs actually need them (e.g., for eBPF profiling)

    [runners.docker.optional]
      # Limit memory to 4GB per job container to prevent OOM killing the whole runner node or host cgroup
      oom_disabled = false 
      oom_kill_disable = false
      memory_limit = "4g"

      # We use a custom network namespace per job if possible, or rely on Docker's isolation.
      # For K8s integration, we often run the runner pod in `hostNetwork: true` but with strict iptables/ebtables rules
      # OR run each job container in a distinct network namespace. 
      # Recommendation: Keep runner pod in default network, let the job containers create their own namespaces via Docker API.
      
    [runners.custom_build_dir]
      custom_build_dir = "/cache/builds"

    [runners.cache]
      # Using local disk cache is dangerous for ephemeral nodes unless you have a very robust reclaim policy.
      # We rely on the build context injection pattern instead.
      enabled = false 
      type = "s3" # Switch to remote S3/GCS cache if you need layer caching across ephemeral spins
      
    [runners.build_cache]
      paths = ["node_modules", "dist", ".git"]
```

**Key Tradeoff Analysis:**
*   **`privileged = false`**: This is non-negotiable. It blocks access to host devices (/dev/mem, /dev/port) and disables loading modules. Many build tools (like `docker-bake` or certain Docker-in-Docker setups) complain about this, but for standard Go/Java/C++ builds, it's safe. If a tool requires privileges, we refactor the job to use `podman unshare` instead of asking the runner for root powers.
*   **`volumes`**: Notice we do *not* mount `/var/lib/docker`. We let GitLab Runner create temporary containers with fresh volumes. Mounting host storage into ephemeral runners defeats the purpose of "ephemeral" (data loss) unless you are using a remote cache backend like S3/Swift/OCI Registry.
*   **`capabilities_drop = ["ALL"]`**: Start dropping everything, then add only what is strictly required. This prevents container breakout vectors that rely on capabilities like `DAC_OVERRIDE`.

## Failure Modes and Mitigation

### 1. The "Stuck Container" Scenario
**Symptom:** A job starts, builds for 5 minutes, then the build process hangs indefinitely (e.g., a compiler deadlocks or an npm install spins). The runner container sits there holding resources.
**Cause:** Misconfigured `stop_timeout` or the CI/CD pipeline not sending signals to the job container correctly due to network isolation issues.
**Mitigation:** 
Set `execution_timeout` to a hard limit (e.g., 2 hours). Configure your CI scripts to explicitly send `SIGKILL` to the build process before exiting if they detect a hang (using tools like `timeout` command wrappers in CI jobs).

*In our implementation*, we wrap every long-running build step in a shell script that monitors CPU usage:
```bash
#!/bin/bash
# Wrapper for long builds
/usr/bin/timeout 3600 bash -c "$@" || true # Fail the job if it takes too long, ensuring resources are released
```

### 2. Container Escape / Breakout
**Symptom:** A malicious build script (or a buggy dependency) gains access to the host filesystem of the ephemeral runner node.
**Cause:** Running with `privileged: true` or mounting `/proc` and `/sys` incorrectly.
**Mitigation:** 
We recently encountered an issue where a specific CI job was trying to use `nvidia-smi`. Since we can't grant GPU access easily on ephemeral non-GPU runners, we now validate dependencies at the pipeline level. If a job requires NVIDIA drivers, it is rejected by a pre-check in `.gitlab-ci.yml` or routed to a specialized runner group with different image specs.
Also, ensure your host kernel doesn't have SELinux/AppArmor disabled globally on the runner node's base OS (if using VMs). If using Kubernetes with the Docker executor, K8s enforces isolation.

### 3. Supply Chain Attack via `image` Specification
**Symptom:** Your ephemeral runner suddenly pulls an image that isn't yours because a malicious actor pushed a tag to your private registry or you misconfigured a public registry fallback.
**Cause:** Using a mutable image name like `registry.example.com/build:latest` without pinning the digest.
**Mitigation:** 
**Never use `:latest`.** Pin the image digest in your GitLab CI variables or Dockerfile.
Example of correct usage in `.gitlab-ci.yml`:
```yaml
image:
  name: myorg/gitlab-runner-ephemeral-base@sha256:a1b2c3d4e5f6... # Pin digest
  entrypoint: ["", "/sbin/tini", "--", "entrypoint.sh"] 
```
This guarantees that even if the registry is updated with a vulnerable image, your jobs continue to use the verified, safe image until you explicitly update the manifest in Git.

### 4. Data Leakage via Shared Cache
**Symptom:** A secret stored in `$HOME` on the runner node leaks because we accidentally mounted it into the job container or the job container writes to a shared volume that persists longer than intended.
**Mitigation:** 
Ensure all sensitive data (keys, certs) are injected as environment variables or via `mount --bind` only for the duration of the specific file access in the CI script, then immediately removed. Do not store secrets in the runner's base image or writable volumes like `/tmp`. Use GitLab's built-in "Secrets" feature and inject them into the job container's environment, which are masked by default.

## Monitoring and Observability on Ephemeral Nodes

Since the nodes disappear after every job, you cannot rely on `systemd` logs remaining available. You need external visibility.

1.  **Prometheus Pushgateway**: Deploy a pushgateway sidecar or a separate Prometheus instance in your K8s cluster. Configure GitLab Runner (if using K8s with custom runners) or external monitoring agents to push metrics like `build_duration`, `exit_code`, and `cpu_usage` to this endpoint before the pod is terminated.
2.  **Audit Logging**: We use Falco (Kubernetes security agent) running in a separate DaemonSet to monitor for anomalies on the node *before* deletion. If a container tries to access `/dev/sda` (host disk), Falco alerts immediately. Since ephemeral nodes are short-lived, we accept some noise, but critical violations must trigger an alert loop that can potentially halt the pipeline.

## Final Thoughts and Critique

This setup is robust *if* you adhere to immutability. The biggest mistake I see teams make when adopting ephemeral runners is treating the runner container like a permanent development box: installing `ffmpeg`, `node`, and `go` globally, ignoring security policies, and assuming it's safe because "it gets deleted eventually."

If your base image gets tainted, you've just wasted compute cycles on a compromised build environment. The cost of a fresh spin-up is negligible compared to the risk of running a compromised binary against production or sensitive data.

Stick to immutable images. Pin digests. Drop capabilities by default. And remember: ephemeral means *gone*, not just "cleaned up later." If your audit logs aren't capturing the activity before deletion, you have no forensic trail for security incidents.