---
title: syntax=docker/dockerfile:1
description: 'We''ve moved past the days of `apt-get update && apt-get install -y
  package1 package2` inside our build pipelines. The cost of that old paradigm is
  high: every t...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: syntax-docker-dockerfile-1
---

We've moved past the days of `apt-get update && apt-get install -y package1 package2` inside our build pipelines. The cost of that old paradigm is high: every time you need a new library, your CI runs again, taking minutes instead of seconds. With Alpine Linux as the base image, we have to be disciplined. It's lean, but it's fragile if you treat it like Debian or Ubuntu.

Below are concrete implementation notes on achieving immutability with Alpine, specific commands used in our Jenkinsfile, and the failure modes we've hit during production rollouts.

### The Build Strategy: `Dockerfile` Best Practices for Alpine

The core tenet of immutable infrastructure is that the image tag never changes; only the pointer (the container ID/hash) changes when we redeploy. To make an Alpine image truly immutable, we must avoid runtime package management entirely.

Here is the exact pattern we use. Notice the lack of `apt-get` inside the main `Dockerfile`. All dependencies are frozen at build time.

```dockerfile
# syntax=docker/dockerfile:1
FROM alpine:3.21@sha256:a1b2c3d4... # Always pin version + digest

LABEL maintainer="infra-team@example.com"
LABEL stage="immutable-build"

# 1. Set minimal security baseline immediately
RUN apk add --no-cache \
    ca-certificates \
    bash \
    tini

# 2. Install application dependencies (frozen)
# We use a dedicated variable to manage deps so they don't bloat the image
ENV DEPS="openssl-libs libressl curl"
RUN for pkg in ${DEPS}; do \
        apk add --no-cache "$pkg"; \
    done

# 3. Create non-root user and group
# Critical for security compliance (CVE-2019-18634, etc.)
RUN addgroup -S appgroup && \
    adduser -D -S -G appgroup -u 1000 appuser

# 4. Copy application code into /app
COPY --from=builder /opt/app /app
WORKDIR /app

# 5. Set correct ownership and permissions
RUN chown -R appuser:appgroup /app && \
    chmod +x /app/*.sh

# 6. Health check that doesn't trigger apt-get update
HEALTHCHECK --interval=30s --timeout=3s \
    CMD curl -f http://localhost:8080/health || exit 1

USER appuser
ENTRYPOINT ["/sbin/tini", "--"]
CMD ["/app/main.sh"]
```

**Implementation Notes & Tradeoffs:**

*   **Pinning the Base Image:** Notice `FROM alpine:3.21@sha256:...`. Using the latest tag alone is dangerous for immutable infrastructure. If Alpine 3.22 drops a CVE fix via `apk` that we didn't apply in our build context, the image becomes inconsistent with other replicas built on different machines until they are rebuilt. We rebuild the pipeline job daily to ensure freshness without breaking immutability guarantees between deployments.
*   **`--no-cache` Flag:** This is non-negotiable. If we omit `--no-cache` in `apk add`, layers get cached incorrectly, and subsequent builds might pull older dependencies or fail silently due to cache pollution. It adds 2-3 seconds to the build time but guarantees determinism.
*   **Avoiding `apk update`:** In a classic Alpine image, you'd run `apk update && apk add...`. This introduces a non-deterministic layer because it updates the APK index database. The index file changes hash every day. By skipping this inside the image build, we ensure that `Image A` built at 10:00 AM has the exact same byte-for-byte content as `Image A` built at 2:00 PM, provided no internal source code changed.

### Failure Modes and How We Mitigate Them

#### The "Gentooization" Problem
**Symptom:** Developers start running `apk update` directly inside a running container or in a sidecar to install debug tools.
**Result:** The image hash changes. Rolling updates fail with the Kubernetes error: `ImagePullBackOff` because the old node tries to pull the old tag but the registry now points to a different content digest (or worse, a mismatch occurs during rollout).
**Mitigation:** We deploy an eBPF filter or audit rule that blocks any outbound connections to Alpine repositories from inside production workloads. More simply, we enforce a policy in our CI pipeline that rejects any PR touching `Dockerfile` that includes `apk update`.

#### The OpenSSL Transition Trap
**Symptom:** Moving from OpenSSL 3.x to a newer version or switching between LibreSSL/OpenSSL within the Alpine ecosystem often triggers ABI incompatibilities if binaries are cached incorrectly.
**Result:** Runtime panics in our Go/Rust services expecting specific library paths.
**Mitigation:** We freeze major runtime dependencies. If `libressl` is used, we never upgrade it unless we spin up a completely new major version of the application code. We treat minor updates to Alpine base packages as "rebuild triggers."

#### The Tini Entry Point Failure
**Symptom:** Our original images crashed on `SIGTERM` because the default alpine shell didn't handle signals gracefully, causing containers to stay in `Restarting` state indefinitely during a rolling update.
**Mitigation:** We always use `tini` as the entrypoint wrapper. It is the industry standard for handling SIGTERM/SIGINT propagation correctly in Alpine. Without it, you cannot do zero-downtime deployments reliably.

### The Immutable Orchestration Strategy

We do not rebuild images on every code commit. That slows down our CI. We use a "snapshot-based" approach combined with a GitOps workflow using ArgoCD or Flux.

**The Pipeline Logic:**
1.  **Developer:** Pushes code to `main`.
2.  **CI (Pre-commit):** Runs a test build. If the build passes, it tags the image in the registry as `app:v0.1.5-dev`. This tag is short-lived and points to a specific commit.
3.  **Promotion:** A human (or automated policy) approves the promotion of `dev` -> `stable`.
4.  **Registry Update:** We update the `latest` or semantic version tag to point to the *exact same digest* as the stable tag if we are doing a minor patch, OR we create a new tag with a new digest if dependencies changed.
5.  **CD (ArgoCD/Flux):** Watches the registry for the new digest. It does not care about tags; it cares about digests referenced in the manifest.

**Config Snippet (Helm Values / Kustomize):**
```yaml
# values.yaml excerpt
image:
  repository: registry.internal/app
  tag: "v2.4.0@sha256:e9c8d7f..." # Digest locked here
  pullPolicy: IfNotPresent
livenessProbe:
  initialDelaySeconds: 10
  periodSeconds: 10
readinessProbe:
  initialDelaySeconds: 5
  periodSeconds: 5
```

By using digests in our manifests, we break the implicit trust between "tag" and "content". Even if someone mistakenly pushes a new image with tag `v2.4.0`, our cluster ignores it until we explicitly update the manifest to reference the new digest. This is a hard boundary that prevents accidental upgrades.

### Post-Deployment Verification

Before declaring an immutable deployment successful, we run these verification steps in our CI post-deploy hook:

```bash
# Verify no apt-get or apk update happened since build
if docker inspect <IMAGE_ID> | grep -q "apt-get" || grep -q "apk update"; then
    echo "CRITICAL: Image contains mutable package manager traces."
    exit 1
fi

# Verify health endpoint is reachable immediately
kubectl rollout status deployment/my-app --timeout=60s
```

### Honest Critique of Our Design

**Why Alpine?**
The primary reason is disk size. Our EKS nodes are under pressure, and we need every kilobyte. Alpine keeps our static pods and ephemeral workloads small, allowing higher density. However, this comes at the cost of debugging complexity.

**Where we fell short:**
Initially, we tried to keep `apk cache` inside the image (`--cache` flag in older docker versions or manual retention) to save build time. This created massive images (50MB+) that were slow to pull and often caused issues with `zstd` compression limits in registries like ECR/Container Registry. We abandoned this quickly. The current pattern of rebuilding on dependency changes is slower but produces smaller, cleaner images (~45MB).

**The Hidden Cost:**
The biggest friction point is the lack of interactive shells for debugging. Developers used to run `bash` inside a container to debug. With immutable Alpine images, you cannot install `strace`, `lldb`, or `netcat` after deployment without rebuilding.
*   *Our workaround:* We provide ephemeral `debug` pods in our namespace that clone the production binary but include standard dev tools (gdb, strace) built separately. We document this pattern strictly. If you try to "fix" a production issue by adding a package to the live container, you are violating immutability. We block it via admission controllers.

### Final Thoughts

Immutable infrastructure with Alpine is not about setting up a perfect machine; it's about enforcing discipline. The moment you think you can `apk add` something on a running container, you break the contract of immutability.

The tradeoff is clear: You gain reliability and smaller footprints, but you lose flexibility for hot-fixes in the field. That "loss" is intentional. If you need to hot-fix a dependency bug, you write a new Dockerfile, run the pipeline, get a new digest, and wait 2 minutes instead of 10 minutes. It is faster than managing a monolithic, bloated stateful machine in the long run.

Stick to the `--no-cache` flag, pin your base images by digest, use `tini`, and never touch the package manager index after build time.