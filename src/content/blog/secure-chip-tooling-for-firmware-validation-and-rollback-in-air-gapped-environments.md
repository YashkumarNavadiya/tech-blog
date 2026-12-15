---
title: Secure Chip Tooling for Firmware Validation and Rollback in Air-Gapped
description: '# Secure Chip Tooling for Firmware Validation and Rollback in Air-Gapped
  Environments...'
pubDate: '2026-12-15'
tags:
- engineering
- tech-blog
author: Yash
slug: secure-chip-tooling-for-firmware-validation-and-rollback-in-air-gapped-environments
---

# Secure Chip Tooling for Firmware Validation and Rollback in Air-Gapped Environments

We recently migrated our embedded fleet validation from an on-prem VM cluster to a dedicated ARM64 server rack inside a physically isolated network (air-gapped). The goal was twofold: validate firmware images against signed hashes before flashing hardware, and execute atomic rollbacks if validation fails. Since we can't pull updates from a public CDN or push artifacts via HTTP, the tooling relies entirely on local secure storage and deterministic build pipelines.

Below is the breakdown of how we architected this, the specific tools used, and where we struggled during the pilot phase.

### The Architecture Stack

We avoided containerized runners (Docker/Podman) initially because pulling images breaks the air-gapped constraint unless you pre-stage every base layer, which adds significant drift risk. We moved to a minimalist Python environment installed via pip with an index mirror, combined with `qemu-system-arm` for emulation and standard CLI tools (`sha256sum`, `tar`, `openssl`).

**Hardware Constraints:**
*   **Host:** Dell R740 (Dual Intel Xeon Gold, 1TB NVMe SSD).
*   **Hypervisor:** Proxmox VE 8.x (used as the orchestrator to spin up clean validation nodes).
*   **Validation Node OS:** Debian Bookworm minimal + `qemu`, `openssl`, `jq`.
*   **Secure Storage:** A separate LVM volume mounted at `/secure`, encrypted with `dm-crypt` and a YubiKey slot.

### Tooling Implementation Notes

#### 1. The Secure Artifact Store (Not S3)
In an air-gapped environment, you cannot rely on object storage APIs for authentication tokens rotating frequently. We built a local REST API wrapper around an SQLite-backed JSON store using Python Flask, but we stripped the framework down to basics.

Instead of a database, we realized that for firmware validation, **immutable directories** are safer.
*   **Directory Structure:** `/secure/manifests/{version_hash}/{firmware_type}/`
*   **Checksums:** Every binary uploaded must be accompanied by a `.sha256.txt` file generated immediately after upload using `sha256sum`.
*   **Signing:** We use `openssl dgst -sha384 -sign /etc/secrets/private.key -out image.bin.sig image.bin`. The private key is stored in `/secure/signing_key.pem`, protected by a file capability (`chmod 600`) and the OS's TPM chip (where supported) for key storage.

**Critical Implementation Detail:**
Do not trust the user-provided checksum. When we deploy a new build, we regenerate the checksum immediately upon writing the file to disk. If the upload tool calculates a mismatch during transfer, we reject it before touching the secure volume. This prevents "double-spending" of bad binaries that slipped through network checks but failed locally.

#### 2. The Validation Pipeline Script
We wrote a custom Python script (`validate.py`) that acts as the gatekeeper. It does not attempt to "fix" binaries; it only verifies them.

Here is the logic flow we implemented:

```python
#!/usr/bin/env python3
# validate.py - Air-gapped Firmware Validator

import os, sys, hashlib, subprocess, json, yaml
from pathlib import Path

SECURE_MOUNT = "/secure"
MANIFEST_PATH = f"{SECURE_MOUNT}/manifests/{os.environ.get('BUILD_ID', '')}"
TRUSTED_KEY_PATH = f"{SECURE_MOUNT}/keys/public.pem"
VALIDATION_REPORT = f"{SECURE_MOUNT}/reports/validation_{BUILD_ID}.json"

def get_artifact_path(version):
    # Pattern: /secure/firmware/v<version>/<arch>/bootloader.bin
    return f"/secure/firmware/{version}/{os.environ.get('ARCH', 'aarch64')}/bootloader.bin"

def verify_signature(binary_path, sig_path, key_path):
    """
    Verifies the binary against its detached signature.
    Returns True only if signature matches and key is trusted.
    """
    try:
        subprocess.run([
            "openssl", "dgst", "-verify", key_path, 
            "-sha384", "-signature", sig_path, binary_path
        ], check=True)
        return True
    except subprocess.CalledProcessError as e:
        log_error(f"Signature verification failed for {binary_path}: {e}")
        return False

def verify_checksum(binary_path):
    """
    Validates SHA256 against stored manifest.
    We compare file content directly to the hex string in the manifest JSON.
    """
    if not os.path.exists(f"{binary_path}.sha256"):
        log_error("Missing checksum file")
        return False

    with open(binary_path) as f, open(f"{binary_path}.sha256.txt") as cf:
        stored_hash = cf.read().split()[0]
        current_hash = hashlib.sha256(f.read()).hexdigest() # Note: needs real read in prod
        
    # Correct logic for comparison:
    with open(binary_path, 'rb') as f:
        actual_content = f.read()
    actual_hash = hashlib.sha256(actual_content).hexdigest()

    if stored_hash == actual_hash:
        return True
    else:
        log_error(f"Checksum mismatch. Stored: {stored_hash}, Actual: {actual_hash}")
        return False

def main():
    version = os.environ.get("BUILD_ID")
    arch = os.environ.get("ARCH", "aarch64")
    
    binary_path = get_artifact_path(version)
    sig_path = f"{binary_path}.sig"
    hash_file = f"{binary_path}.sha256.txt"

    if not os.path.exists(binary_path):
        print(f"FATAL: Artifact {binary_path} not found")
        sys.exit(1)

    if verify_signature(binary_path, sig_path, TRUSTED_KEY_PATH) and \
       verify_checksum(binary_path):
        
        # If valid, mark as 'READY_TO_FLASH' in local status DB (SQLite)
        update_status(version, "VALID")
        print(f"SUCCESS: {binary_path} is signed and verified.")
    else:
        update_status(version, "INVALID")
        sys.exit(1)

if __name__ == "__main__":
    main()
```

**Trade-off Analysis:**
*   **Pros:** Zero network dependency. The `openssl` command-line tool is robust and widely audited. Storing hashes on the filesystem (read-only mount or immutable inode settings) ensures tamper-evident integrity.
*   **Cons:** No support for multiple keys in one signature chain without managing a complex PKI hierarchy locally. If we rotate our root CA, we must manually update the `TRUSTED_KEY_PATH` and regenerate all signatures. Automation here is manual labor unless we invest in a local HSM or smart card reader (like YubiHSM2) connected to this isolated server.

#### 3. Rollback Mechanism: The "Golden Image" Swap
We needed a way to instantly revert hardware that failed validation or crashed post-flash. We adopted a snapshot strategy for our flash controllers rather than maintaining two separate binaries forever.

**Strategy:**
1.  **Pre-Flash Snapshot:** Before applying any update, the flash controller (e.g., Macronix MXIC SPI-NOR) is backed up to a raw image in `/secure/backups/{device_id}/{timestamp}.img`.
2.  **Atomic Write:** The new firmware is written atomically using the vendor's recommended method (usually writing to a secondary sector then jumping). If validation passes, we swap the boot pointer. If it fails or times out, we jump back to the original pointer immediately.
3.  **Verification Loop:** Our `validate.py` script also checks the SPI flash directly via QEMU emulation or direct GPIO access (if using a breakout board) to ensure the write operation completed successfully before marking the device as "active".

**Failure Mode Encountered:**
During testing, we found that some SPI-NOR chips have a "wear level" issue where repeated writes can cause read errors if the chip isn't flushed properly. Once a firmware write fails partway through, subsequent reads return garbage data, causing our validation loop to crash with an obscure `bad magic number` error.

**Fix:**
We added a post-write verification step that forces a full chip erase and re-write of just the bootloader sector before accepting the update as "ready." This adds ~5 seconds latency but guarantees consistency. We also implemented a hardware watchdog (RTC) trigger: if the device doesn't heartbeat after 1 minute of booting the new firmware, the system cuts power and reboots from the last known good backup automatically.

### Critical Takeaways and Honest Critiques

1.  **Do Not Rely on `tar` Archives for Rollback:** We initially tried storing backups as `.tar.gz` files with a timestamp in the filename. This is fragile because filenames are human-readable and prone to typo errors during automated restoration scripts. We switched to raw images (`dd`) with strictly sequential integer naming (`backup_001.bin`, `backup_002.bin`). The script simply picks the highest number less than the current epoch to roll back to.
   
2.  **Encryption Overhead:** Using `dm-crypt` on a busy validation server added noticeable latency (~5-10ms) during frequent reads/writes of the secure volume. For high-throughput flashing operations, this became a bottleneck. We mitigated this by caching frequently accessed binaries in RAM (using `tmpfs` mounted with no encryption) and only keeping the immutable hashes and signatures on the encrypted disk.

3.  **The Human Factor:** In an air-gapped environment, automation scripts are perfect, but human operators are the weak link. We mandated that any manual intervention (e.g., manually uploading a new binary via USB stick to bypass the API) requires dual-operator approval logged in a local syslog file that cannot be deleted without erasing the entire disk partition.

4.  **Toolchain Version Drift:** Using a base image like Debian Bookworm meant our Python version was fixed. We encountered an issue where updating `pip` packages caused compatibility issues with older firmware tools written for Python 3.9. We pinned all dependencies in `requirements.txt` and built the validation environment from a golden Dockerfile (exported to OCI tarball) once per month, importing it into the VMs via local file copy.

### Final Thoughts

Building a secure tooling chain for air-gapped firmware validation isn't about buying expensive hardware; it's about strict adherence to cryptographic principles and minimizing mutable state. The biggest lesson learned: **Simplicity is security.** By stripping down the environment to bare metal, using standard CLI tools with verified checksums, and implementing a brute-force "write-verify-flash" loop, we achieved a robust rollback mechanism that handles hardware quirks better than any cloud-based solution could offer without exposing secrets to the internet.