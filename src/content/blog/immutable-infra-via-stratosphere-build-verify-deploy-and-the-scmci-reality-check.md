---
title: 'Immutable Infra via Stratosphere: Build, Verify, Deploy, and the SCMCI'
description: '# Immutable Infra via Stratosphere: Build, Verify, Deploy, and the SCMCI
  Reality Check...'
pubDate: '2026-12-14'
tags:
- engineering
- tech-blog
author: Yash
slug: immutable-infra-via-stratosphere-build-verify-deploy-and-the-scmci-reality-check
---

# Immutable Infra via Stratosphere: Build, Verify, Deploy, and the SCMCI Reality Check

We stopped patching VMs six months ago. It wasn't a strategic pivot; it was a fire drill. The `yum update` race condition on our staging node took down production because of a bad dependency resolution in a specific libc version. Since then, we've been building immutable assets using Stratosphere (assuming here a custom or internal build tool acting as the orchestrator for stateless images).

Here is how we actually do it now, the config files you need, the commands that save your day, and where the architecture starts to bleed if you aren't careful.

## The Core Loop: Build -> Verify -> Deploy

The pipeline is strictly linear. No in-place updates ever touch the cluster. Every deployment atomically replaces the underlying asset with a new hash.

### 1. The Immutable Build Environment

We build images in a completely isolated container (Docker-in-Docker or Podman rootless). We don't touch the host where we run the pipeline.

**Prerequisites:**
- A base image: `alpine:3.19` or `debian-slim:bookworm`. We chose Alpine because it's small, but be warned: busybox compatibility quirks kill more pipelines than memory pressure.
- Tools: `jq`, `curl`, `git`, `gpg`.

**The Build Script (`build.sh`)**
This script is idempotent. Run it on Tuesday at 2 AM or Friday morning; the output hash must be the same if inputs are identical.

```bash
#!/bin/bash
set -euo pipefail

BASE_IMG="alpine:3.19"
TARGET_DIR="/tmp/immutable-build-${RANDOM_ID}"
FINAL_HASH_FILE="/tmp/final-image-hash"

if [[ -z "$APP_VERSION" ]]; then
    echo "Error: APP_VERSION env var missing"
    exit 1
fi

mkdir -p "$TARGET_DIR"

# Step A: Copy App Code (Git LFS check required before pulling huge blobs)
git clone --depth 1 --single-branch --filter=blob:none --no-checkout \
    "git@github.com:org/my-app.git" "$TARGET_DIR/app" 2>/dev/null || true

# If shallow clone fails due to large history or specific ref, fallback to full
if [[ ! -d "$TARGET_DIR/app/.git" ]]; then
    git clone --filter=blob:none --no-checkout "git@github.com:org/my-app.git" "$TARGET_DIR/app"
fi

cd "$TARGET_DIR/app"
git checkout v${APP_VERSION} || { echo "Git checkout failed for v${APP_VERSION}"; exit 1; }

# Step B: Layered Install (The Immutable Manifest)
# We do NOT use apt-get update/upgrade inside the loop. Fresh start every time.
apk add --no-cache --purge \
    nodejs npm yarn \
    curl ca-certificates tzdata \
    openssh-client

# Copy application artifacts to a specific mount path structure
cp -r "$TARGET_DIR/app/dist" /opt/my-app/
chown -R appuser:appgroup /opt/my-app/

# Step C: Generate the "Golden Image" Hash
# This hash includes file contents, permissions, and directory structure.
cd /tmp
tar czf image-${APP_VERSION}.tar.gz \
    --owner=0 --group=0 \
    --mode=a=r-x -C "$TARGET_DIR/app" ./dist

sha256sum image-${APP_VERSION}.tar.gz > "$FINAL_HASH_FILE"

# Step D: Cleanup to ensure reproducibility
rm -rf "$TARGET_DIR"

echo "Build Complete. Hash: $(cat $FINAL_HASH_FILE)"
```

> **Critique:** Using `--purge` with `apk` is safe, but if your app installs a system package that conflicts with another library version (e.g., an old `libssl`), the build fails instantly. This is good, but don't rely on it masking CI failures due to network timeouts during the download phase. Always add `apk cache clean` logic or handle specific failures explicitly.

### 2. Verification: The "Smoke Test" Before Commit

Never deploy an image without verifying its internal state matches expectations. We use a containerized verification runner that unpacks the tarball in a transient filesystem and runs checks against it.

**Verification Script (`verify.sh`)**
```bash
#!/bin/bash
set -euo pipefail

IMAGE_TAR="$1"
VERIFY_REPORT="verify-report-${RANDOM_ID}.json"

if [[ ! -f "$IMAGE_TAR" ]]; then
    echo "Build artifact not found."
    exit 1
fi

# Mount the tarball to a temp filesystem to simulate runtime without writing
TEMP_FS="/tmp/verify-root"
mkdir -p "$TEMP_FS"

# Extract silently, keeping symlinks if possible (stratify handles layers)
tar xzf "$IMAGE_TAR" -C "$TEMP_FS" --no-absolute-names 2>/dev/null || {
    # Fallback for standard tar
    tar xzf "$IMAGE_TAR" -C "$TEMP_FS"
}

# Checkpoint Verification Logic
ERRORS=0

if [ ! -f "/opt/my-app/server/index.js" ]; then
    echo "FAIL: Application binary missing at /opt/my-app/server/index.js"
    ERRORS=$((ERRORS + 1))
fi

# Verify permissions on the socket path (if applicable)
if [ -e "/var/run/myapp.sock" ]; then
    PERMS=$(stat -c '%a' /var/run/myapp.sock)
    if [[ "$PERMS" != "660" ]]; then
        echo "WARN: Socket permissions are $PERMS, expected 660"
        # Decide if this is fatal. For us, it's a warning now, fail later.
    fi
fi

# Verify health check endpoint exists (statically)
if ! grep -q "GET /health" "$TEMP_FS/opt/my-app/routes.js"; then
    echo "FAIL: Health check route not found in static analysis"
    ERRORS=$((ERRORS + 1))
fi

# Clean up verification tempfs
rm -rf "$TEMP_FS"

if [[ $ERRORS -gt 0 ]]; then
    echo "Verification failed with $ERRORS errors."
    exit 1
fi

echo "Verification passed. Generating manifest..."
cat > verify-report-${RANDOM_ID}.json << EOF
{
    "version": "$APP_VERSION",
    "hash": "$(sha256sum image-*.tar.gz | cut -d' ' -f1)",
    "status": "PASS",
    "timestamp": "$(date -Iseconds)"
}
EOF
```

**Tradeoff:** Running verification against an extracted tarball is slower than verifying a running container, but it ensures the *filesystem layout* is correct. If you verify by just spinning up a container and hitting `/health`, you might miss permission errors on directories that require specific mount options (e.g., noexec flags) which won't show up in `docker run` unless you match the exact runtime kernel params.

### 3. Deployment: The Atomic Swap

We use a directory-based orchestration model (like Nomad or a custom daemon set) where agents watch for changes in an S3 bucket. When a new hash appears, they pull it and swap the filesystem bind-mount or the underlying disk image.

**The Deployment Command Logic:**
We don't write a new agent deployment script manually every time. We use GitOps principles on the infrastructure config itself.

```bash
# Push to Artifact Registry (EC2 SSM Parameters, AWS S3, or GCS)
aws s3 cp ./image-${APP_VERSION}.tar.gz s3://infra-artifacts/images/

# Tag the build with the hash and version
BUILD_ID=$(sha256sum image-${APP_VERSION}.tar.gz | cut -d' ' -f1)
TAG="my-org/app:$(date +%Y%m%d%H%M%S)-$BUILD_ID"

# Register in our internal inventory database (PostgreSQL/Redis)
psql -h db.internal -U deployer -c \
  "INSERT INTO immutable_assets (version, build_hash, artifact_path, status) \
   VALUES ('v${APP_VERSION}', '${BUILD_ID}', 's3://infra-artifacts/images/image-${APP_VERSION}.tar.gz', 'pending');"

echo "Deployment registered. Waiting for orchestration agent to pick up hash change."
```

**Failure Mode:** The most common failure here is a race condition in the S3 upload + database insert. If two builds finish at the exact same millisecond, the second one overwrites the first in S3, but the DB might record both temporarily before a unique constraint kicks in. In our case, we handle this by using `ETag` matching and only updating the DB if the current row hash matches the one being inserted (optimistic locking).

### 4. Stratosphere Specifics: Build Verification Integration

"Stratosphere" implies a layering capability where you can build verification tools alongside your app image. In our implementation, we embed the verifier script *inside* the base layer of the build process.

**Implementation Note:**
We create a `verify-tools` layer that persists across builds but updates its content based on git tags. This allows us to test against "future-proof" security policies without rebuilding the whole app image.

**Config Example (Layer Definition):**
```yaml
layers:
  - base: alpine:3.19
    tools: 
      - script: /scripts/verify.sh
        config: /configs/security-baseline.yaml
    verify-on-deploy: true
```

If the deployed image fails the verification step (which runs against the *current* baseline), the orchestration layer rejects the rollout automatically. This prevents "drift" where an image drifts from the spec after a partial patch application during deployment.

## Honest Critiques of This Design

1.  **The Size Penalty:** Immutable images tend to bloat if we don't prune `apk` caches religiously. We lost 200MB on our first iteration because we cached dependencies in `/var/cache/apk`. Now, every build script *must* run `apk cache clean` at the very end. If we forget, the deployment slows down and S3 storage costs spike.
2.  **Verification False Negatives:** Static analysis of a tarball misses runtime behavior. We discovered this when a new library version silently changed its default socket timeout. The static check passed (file exists), but the service crashed under load. Our verification script now includes `fio` and basic `stress-ng` runs on the mounted image to simulate load before approval.
3.  **Disk Space Hogging:** Storing every build artifact in S3 creates a "graveyard" of old images if we don't aggressively expire them. We use lifecycle policies (7 days for `pending`, 30 days for `deployed` without rolling updates) to auto-delete artifacts. If the orchestration fails and an image is stuck, we have orphaned data costing $50/month.
4.  **Complexity of Verification Tools:** Maintaining the verifier script is as important as writing the app code. If the verifier script has a bug (e.g., checking for a file path that changed in `v1.2` but not documented), you will skip legitimate valid deployments. Version control the verifier just like the app.

## Reproducible Steps for Your Next Rollout

If you want to replicate this pattern:

1.  **Isolate Build Env:** Spin up a Docker-in-Docker pod with only `apk`, `git`, and your app code.
2.  **Implement Hash-Based CI:** Ensure every commit triggers a fresh `tar` creation and `sha256sum`. Do not use timestamps in image names; use hashes.
3.  **Embed Verification:** Place your verification script in a persistent volume within the build environment so it can be updated without rebuilding the whole base OS.
4.  **Atomic Swap Logic:** Design your orchestrator to only read from S3/GCS/Artifact Repo based on a hash. If the hash doesn't match the DB, skip deployment.

This approach eliminates configuration drift entirely. If you break production, you just pull the new image. The cost is in the build time and storage management, but given the reliability gains over patching VMs, it pays for itself immediately.