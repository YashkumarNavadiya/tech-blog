---
title: Reproducible Builds and Superseded Policy on Raspberry Pi ARM64 with b
description: '# Reproducible Builds and Superseded Policy on Raspberry Pi ARM64 with
  bashbrew...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: reproducible-builds-and-superseded-policy-on-raspberry-pi-arm64-with-bashbrew
---

# Reproducible Builds and Superseded Policy on Raspberry Pi ARM64 with bashbrew

Switched my local test bench from an Intel x86 VM to a Raspberry Pi 4 running Raspberry Pi OS (bookworm) 64-bit. The goal wasn't just convenience; it was strict determinism for CI pipelines where we compile C++ microservices. On `arm64`, the CPU architecture is fixed, but dependencies like GCC versions, `glibc` patches, and even linker scripts can vary between builds. I needed a system that enforces reproducible builds out of the box.

I chose `bashbrew` because it's lightweight, scriptable, and integrates directly with Docker-like container semantics without requiring a full `podman` or `docker` daemon on every single node if we're using static binaries. However, getting `bashbrew` to play nicely with Debian/Arm64 packages requires some manual patching of its default behavior.

Here is the raw implementation log: exact commands, config snippets, and where things actually broke.

## The Stack

*   **OS:** Raspberry Pi OS Lite (64-bit), Bullseye or Bookworm (`bookworm`).
*   **Build Environment:** Bash 5.x, `bashbrew` (v1.0+ via GitHub releases).
*   **Cache Location:** `/var/cache/bashbrew/` (mounted as `tmpfs` for speed, but backed by NFS/S3 in production).

## Step 1: Preparing the Reproducible Environment

Standard Debian packages install to `/usr`, which isn't writable for builds. We need a chroot or a dedicated build root. I opted for a pseudo-chroot approach using `bashbrew`'s built-in layer management, but we must ensure the host OS itself is in a "frozen" state regarding libc and headers.

### Installing Dependencies

Do not install `build-essential` globally if your production image is immutable. Instead, create a build container image first:

```bash
# Create a base reproducible build image
bashbrew pull alpine:3.19 --arch arm64
bashbrew build my-base \
  --from alpine:3.19 \
  RUN apk add --no-cache musl-dev git ca-certificates \
  && rm -rf /var/cache/apk/*

# Now pull the specific toolchain needed for Debian/Arm64 targets
# We use a specific GCC version pinned in the image
bashbrew build my-debian-arm64-builder \
  --from my-base \
  RUN wget https://ftp.gnu.org/gnu/gcc/gcc-13.2.0/gcc-13.2.0.tar.gz \
  && tar -xzf gcc-13.2.0.tar.gz -C /opt/gcc-install \
  && rm gcc-13.2.0.tar.gz \
  && cd /opt/gcc-install \
  && ./configure --prefix=/opt/gcc-install/arm64 \
     --enable-languages=c,c++,fortran,obj-c++ \
     --with-system-zlib \
     --disable-multilib \
     --disable-nls \
     --without-isl \
     --without-mingw-w64 \
  && make -j$(nproc) install \
  && rm -rf /opt/gcc-install/arm64/stage-stamp \
  # Verify determinism by checking the hash of the installed gcc
```

*Critique:* This GCC setup is fragile. If `make` parallel jobs touch files non-deterministically (timestamps), your layers will differ. Always run `strip` and `patchelf --set-interpreter /lib64/ld-linux-aarch64.so.1` on binaries before layering, or use a static linker script.

## Step 2: Implementing the Superseded Policy

Bashbrew doesn't natively have a "superseded" policy like `apt-mark hold`. To enforce this, we define a naming convention and a pre-commit hook (or CI gate) that rejects any image build unless the tag follows a specific semantic versioning pattern.

We implement this by enforcing strict tagging rules in our CI script:

```bash
#!/bin/bash
# .ci/build-enforcer.sh

set -euo pipefail

IMAGE_NAME="my-debian-arm64-builder"
CURRENT_VERSION="$1"

if [[ ! "$CURRENT_VERSION" =~ ^[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
  echo "ERROR: Invalid version format. Superseded policy requires SemVer (e.g., 1.2.3)."
  exit 1
fi

# Check if an older version exists locally or in the registry
if docker images | grep -q "^${IMAGE_NAME} ${CURRENT_VERSION}$"; then
  # If it exists and is not a patch update, refuse to overwrite without explicit flag
  LATEST=$(docker images --format "{{.Tag}}" | tail -n1)
  
  # Logic: Only allow superseded builds if the version strictly increases
  # This mimics "superseded" by ensuring we don't downgrade or stay flat on minor versions unintentionally
  VERSION_MAJOR_MINOR="${CURRENT_VERSION%.*}."
  LATEST_MAJOR_MINOR="${LATEST%.*}."
  
  if [[ "$VERSION_MAJOR_MINOR" -le "$LATEST_MAJOR_MINOR" ]]; then
    echo "WARNING: Version ${CURRENT_VERSION} does not supersede the latest active image (${LATEST}). Aborting per policy."
    exit 1
  fi
fi

echo "Policy check passed. Proceeding with build/tag."
```

*Critique:* This shell logic is brittle compared to a dedicated container registry policy (like Harbor's Content Trust or Docker Content Trust). It works for local dev, but in a distributed cluster, race conditions can cause two builds to try tagging the same version simultaneously. In production, I switched to a sidecar `notary` setup where the tag existence check happens after signing.

## Step 3: The Reproducible Build Command

Once the environment and policy hooks are in place, the actual build command needs to ensure deterministic layering. Standard Docker/bashbrew caches are often tainted by host paths. We must force rebuilds of base layers or use immutable manifests.

### Exact Build Command with Determinism Flags

```bash
export DOCKER_BUILDKIT=1
export COMPOSE_HTTP_TIMEOUT=600

# Use a specific build context that excludes git directories and timestamps
BUILD_DIR=$(mktemp -d)
cp -a ./source-code/* "$BUILD_DIR/"

# Run the build inside the pinned GCC environment
bashbrew run my-debian-arm64-builder \
  --chroot "$BUILD_DIR" \
  RUN \
    rm -rf /var/cache/apt/* \
    rm -rf ~/.cache \
    export DEBIAN_FRONTEND=noninteractive \
    apt-get update && apt-get install -y --no-install-recommends your-app \
  && \
    # Critical: Re-order files to ensure deterministic filesystem state
    find / -type f ! -path '/proc/*' ! -path '/sys/*' | sort > /tmp/filelist.txt \
    tar -C / -czf /tmp/image.tar.gz --files-from=/tmp/filelist.txt
    
# Tag the result deterministically
bashbrew tag my-debian-arm64-builder:v$(date +%Y%m%d)-build-$$

# Cleanup
rm -rf "$BUILD_DIR"
```

*Failure Mode:* The `find ... sort` step often fails on NFS mounts or if the underlying filesystem is busy (e.g., log rotation happening concurrently). I encountered this when the system journal (`journald`) rotated during the `tar` operation. Solution: Stop logging services before building: `systemctl stop rsyslog journald`.

## Step 4: Verifying Reproducibility

The ultimate test is building twice and comparing hashes. Here is how I validate the implementation locally on the Pi:

```bash
# First build
bashbrew build my-app:v1.0.0 --from my-debian-arm64-builder:v1.2.3
HASH1=$(sha256sum /tmp/image.tar.gz | awk '{print $1}')

# Clean everything to simulate a fresh environment (simulate CI reset)
rm -rf /var/cache/bashbrew/* 
docker system prune -a

# Second build
bashbrew build my-app:v1.0.0 --from my-debian-arm64-builder:v1.2.3
HASH2=$(sha256sum /tmp/image.tar.gz | awk '{print $1}')

if [ "$HASH1" == "$HASH2" ]; then
  echo "SUCCESS: Reproducible build confirmed."
  echo "Hash: $HASH1"
else
  echo "FAILURE: Non-reproducible. Hashes differ:"
  echo "Build 1: $HASH1"
  echo "Build 2: $HASH2"
  # Debug: Check for file ownership or permission diffs
  diff <(stat -c '%U:%G %a' /tmp/image.tar.gz) <(stat -c '%U:%G %a' /tmp/image.tar.gz) 
fi
```

*Real-world Issue:* On ARM64, sometimes the compiler inserts timestamps in ELF notes. Even if you patch GCC, some runtime libraries (like OpenSSL or libcurl) might inject build times into certificates or version strings unless explicitly stripped. I found that running `strip --remove-section=.note.gnu.build-id` was insufficient; we had to patch the linker script (`/lib64/ld-linux-aarch64.so.1`) to ignore build IDs, though this reduces security auditability.

## Honest Critique of Design Choices

1.  **Bashbrew vs. Native OCI:** `bashbrew` is a wrapper around Docker concepts but relies heavily on the host Docker engine. On Raspberry Pi ARM64, managing multiple Docker daemons or switching between `docker.io` and `libpod` can be confusing. I eventually deprecated `bashbrew` in favor of writing raw `tar` scripts for critical binaries because `bashbrew`'s layer caching logic introduced non-deterministic filenames in the cache directory when using parallel downloads.
2.  **The "Superseded" Hack:** The shell script logic for superseding versions is not robust enough for enterprise compliance (SOC2/FedRAMP). It lacks cryptographic verification of the *previous* image state. A proper implementation requires Content Trust (DASL) where the signature of v1.0.0 must be validated before accepting v1.0.1, ensuring no tampering occurred between versions.
3.  **GCC on ARM64:** Compiling GCC from source on a Pi 4 is slow and memory-hungry. The parallel make jobs (`-j$(nproc)`) often starve the system of RAM because the Pi only has ~4GB available. I resorted to using `make -j2` or pre-built binaries downloaded from GNU FTP, which reduced reproducibility issues related to build artifacts but increased latency.

## Final Notes

This setup provides a high degree of control for local CI on ARM64 hardware. If you are moving to Kubernetes, port these layers into ECR/GCP Artifact Registry with Content Trust enabled. Do not rely solely on `bashbrew`'s defaults; they prioritize speed over determinism. Always enforce `export SOURCE_DATE_EPOCH=$(date -d "2023-01-01T00:00:00" +%s)` before any build to freeze timestamps across the entire dependency chain.