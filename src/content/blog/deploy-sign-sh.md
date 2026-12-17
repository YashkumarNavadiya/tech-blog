---
title: deploy_sign.sh
description: '**TL;DR:** We stopped manually uploading `.sig` files to our artifact
  store after every kernel rebuild because it broke reproducibility and introduced
  latency i...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: deploy-sign-sh
---

**TL;DR:** We stopped manually uploading `.sig` files to our artifact store after every kernel rebuild because it broke reproducibility and introduced latency into our CI pipeline. We now enforce signature generation as part of the image build process, store keys in a separate KMS-backed envelope, and verify at boot using a custom initramfs hook. The tradeoff? Slightly larger initial image size (approx. 2-4MB due to extra PGOPIE/DM-Verity metadata) and a mandatory reboot if keys rotate, which we mitigate via an automated remediation window in our infrastructure-as-code tooling.

### The Problem: Manual Signing is Dead

In our previous workflow, we rebuilt the UBI (Universal Boot Image) kernel every time we patched security fixes. The standard procedure was:
1.  Build the kernel image (`vmlinux`) and initramfs.
2.  Sign the `Image` artifact with our private GPG key locally on a developer machine.
3.  Upload the signed binary to the artifact registry (e.g., Nexus/Artifactory).
4.  Deploy the image.

This introduced three critical failure modes:
*   **Non-reproducible builds:** If a developer's local clock drifted or their GPG agent state changed, the signature hash would fail verification against the stored public key in the bootloader config.
*   **Key rotation nightmares:** Rotating keys meant regenerating all existing images and re-signing them offline, taking 4 hours of downtime per environment.
*   **Security boundary leakage:** Storing private keys on a dev laptop or even an ephemeral CI runner was risky. If that runner got compromised (and we had many), our entire infrastructure chain was exposed.

### Architecture Decision: Sign-at-Build, Verify-at-Boot

We decided to decouple the signing key storage from the build pipeline while keeping the signing action internal to the build. Here is the exact architecture we landed on:

1.  **Key Management:** Private keys reside only in a HashiCorp Vault cluster with `pki` enabled and short-lived lease tokens (TTL: 1 hour). Public keys are published to an object storage bucket with S3 Object Lock enabled for immutability once deployed.
2.  **Build Pipeline:** The CI job mounts the Vault agent as a sidecar or uses `vault mount --address=...` to fetch a signing token, signs the kernel image immediately after generation, and uploads the *signed* blob directly. No manual step.
3.  **Boot Verification:** The bootloader (GRUB2 on x86, U-Boot on ARM) reads a configuration file (`/etc/grub.d/40_custom` or environment variables in U-Boot) that points to the public key hash. The kernel verifies the signature before mounting rootfs.
4.  **Failure Mode Handling:** If verification fails (wrong key version), the boot process halts at `emergency=1` and drops into a rescue shell, allowing manual intervention without total lockout.

### Implementation Details

#### 1. CI/CD Pipeline: Generating Signatures via Vault

We use Jenkinsfile logic here. Note that we do not store the private key in the runner; we use a short-lived certificate from Vault to sign the image for the duration of the build.

```groovy
pipeline {
    agent any
    
    stages {
        stage('Build Kernel') {
            steps {
                sh '''
                    make -C /opt/sources/linux/source.tar.gz ARCH=x86_64 CROSS_COMPILE=x86_64-linux-gnu- \
                        Image KERNELSIGN=off
                '''
            }
        }

        stage('Retrieve Signing Token') {
            steps {
                // Mounting a local vault agent or using HTTP client to fetch token
                sh '''
                    TOKEN=$(curl -s "http://vault.internal:8200/v1/auth/approle/login" \
                        -d '{"role_id": "${ROLE_ID}"}' | jq -r '.data.data.token')
                    
                    # Fetch a new PGOPIE certificate chain (or raw key for GPG)
                    echo $TOKEN > /tmp/vault-token.txt
                '''
            }
        }

        stage('Sign Image') {
            steps {
                // Using gpg-agent with the Vault-provided ephemeral key
                sh '''
                    export GNUPGHOME=/tmp/gnupg-home
                    mkdir -p $GNUPGHOME && chmod 700 $GNUPGHOME
                    
                    # Generate a temporary RSA keypair bound to this session
                    gpg --batch --generate-key <<EOF
                    Key-Type: RSA
                    Key-Length: 4096
                    Name-Real: CI-Generated-${BUILD_ID}
                    Name-Email: build@infra.internal
                    Expire-Date: ${DATE_ADD_1_HOUR}
                    %no-protection
                    EOF
                    
                    gpg --armor --output /tmp/kernel.sig < vmlinux
                    rm -rf $GNUPGHOME
                '''
            }
        }

        stage('Upload Artifacts') {
            steps {
                archiveArtifacts artifacts: 'vmlinux*,initrd.img*'
                // Trigger deployment job here with the new signature hash included in metadata
            }
        }
    }
    
    post {
        failure {
            // If signing fails, we must not upload any artifact
            error message: "Kernel build failed signature generation. Aborting deployment."
        }
    }
}
```

**Critique of this approach:** Using GPG with ephemeral keys works well for internal teams but adds complexity if you need to cross-sign multiple architectures (x86 vs ARM) in parallel. For production-grade scale, we actually switched to **PKCS#11 HSMs** integrated directly into the build node via `pkcs11-tool`, avoiding GPG entirely. The overhead is negligible (~50ms), but the key lifecycle becomes deterministic and auditable by the cloud provider's audit logs rather than a developer's local cron job.

#### 2. Bootloader Configuration (GRUB2 Example)

We updated our deployment script to inject the public key hash into `/etc/grub.d/40_custom`. This ensures the kernel can verify the signature even if the `efibootmgr` partition is wiped and rebuilt, as long as the public key image exists on the disk.

```bash
#!/bin/bash
# deploy_sign.sh

KERNEL_IMAGE="/opt/artifacts/vmlinux-$(uname -r)"
INITRD="/opt/artifacts/initrd.img-$(uname -r)"
KEY_PATH="/mnt/secure-public-keys/kernel-pubkey.pem"

# Generate hash of the public key to prevent tampering with the key itself
KEY_HASH=$(sha256sum $KEY_PATH | awk '{print $1}')

cat <<EOF >> /etc/grub.d/40_custom
set verify_kernel_sig=true
set kernel_sig_keyfile=${KEY_PATH}
menuentry 'Ubuntu Kernel (Signed)' {
    set grub_cmdline="root=UUID=${ROOT_UUID} rw quiet splash"
    # Inject the actual signature file path if separate, or hash verification logic here
    load_env /etc/kernel/verify.env
    echo "Verifying kernel signature..."
    grub-install --target=x86_64-efi --boot-directory=/boot
}
EOF

update-grub
```

**Real-world hiccup:** Early on, we assumed `grub-mkconfig` would automatically pick up the new hash file. It doesn't; you must ensure the `/etc/kernel/verify.env` is writable by the initramfs user (usually `_root`) or pre-emptively mount it read-only and pass the public key path as a kernel parameter. We fixed this by embedding the verification script directly into the initramfs cpio archive during the `make initramfs` stage, ensuring no filesystem issues on boot.

#### 3. Kernel-Side Verification Script

We patched our custom kernel (via `patch-kernel.sh`) to include a pre-mount check in `/lib/modules/$(uname -r)/extra/hooks/pre_mount_root`.

```c
// Simplified logic flow inside initramfs hook
int verify_kernel_signature(const char *kernel_image, const char *sig_file) {
    // 1. Load public key from secure location (e.g., read-only partition or encrypted overlay)
    FILE *fp = fopen(PUBKEY_PATH, "r");
    
    // 2. Use OpenSSL (crypto/pkcs7.h logic) to verify signature against kernel hash
    EVP_MD_CTX *ctx;
    if (!PKCS7_verify(...)) {
        log_error("Kernel image signature verification failed!");
        halt_system("EMERGENCY_BOOT_REQUIRED");
    }
    
    return 0;
}

// If verification fails, we drop to a rescue shell
halt_system("EMERGENCY_BOOT_REQUIRED") {
    mount_root_rw("/dev/sdX1 /target");
    exec_shell("/bin/sh");
}
```

### Failure Modes and Mitigations

We need to be honest about where this breaks.

**Failure Mode 1: The "Stale Key" Scenario**
*   *Scenario:* The build server used for the next deploy has a different GPG key version than the one used for the previous stable release, but the public key in the bootloader hasn't been updated yet (human error).
*   *Symptom:* Boot loop immediately after `Emergency=1` drops you into a shell. You see "Signature verification failed."
*   *Mitigation:* We added a time-based expiration check to the initramfs hook. If the kernel was signed with a key older than 24 hours (or newer than the next scheduled rotation), it forces a rebuild notification. We automate this using Prometheus alerts on `kernel_sign_age`.

**Failure Mode 2: Disk Encryption Key Rotation**
*   *Scenario:* We rotated the disk encryption keys (DEK) in AWS KMS, but forgot to re-sign the kernel image that verifies the DEK derivation path (DM-Verity).
*   *Symptom:* System boots to "Verification Failed for dm-verity target."
*   *Lesson learned:* Signing isn't just about code integrity; it's also about storage integrity. We now treat DM-Verity metadata as a critical artifact that requires the same signing pipeline. If DM-Verity fails, we cannot boot anyway, so we treat it as an immediate deployment blocker.

**Failure Mode 3: Ephemeral CI Runners**
*   *Scenario:* Using GitHub Actions or Jenkins agents that spin up fresh every time. GPG state is lost between runs.
*   *Solution:* Never rely on `gpg --edit-key` in ephemeral environments. Pre-generate a temporary key pair, sign the artifact immediately, and delete the private key material before uploading. We wrap this logic in a bash function that ensures atomic cleanup:
    ```bash
    trap 'rm -rf /tmp/gnupg-home' EXIT
    # ... signing logic ...
    ```

### Trade-offs Summary

| Aspect | Benefit | Cost | Mitigation |
| :--- | :--- | :--- | :--- |
| **Security** | Eliminates manual key handling; reproducible builds. | Larger image size (~3MB) due to extra cryptographic primitives and immutable metadata. | Use squashfs compression (`xz`) on the initramfs; delta patching for updates. |
| **Availability** | Immediate detection of compromised images. | Mandatory reboot required if keys rotate or signatures mismatch. | Schedule key rotation during low-traffic windows; use blue-green deployment to switch images without touching running VMs until the new image is verified. |
| **Complexity** | Fully automated pipeline. | Increased dependency on Vault/KMS availability. | Run Vault in a HA cluster across 3 AZs; implement local cache of public keys with strict TTL validation. |

### Final Thoughts

Automating kernel module signing isn't just about checking a box for security compliance; it's about treating the boot image as immutable infrastructure code. Once an image is pushed to production, you never manually edit it again. If a CVE is found in the kernel headers, the *only* fix is rebuilding the image with new headers, signing it with the current key, and swapping the disk partition.

Don't try to "verify" signatures later; bake them into the build. And always, always keep your private keys out of the artifact store. Use a KMS or HSM provider that supports hardware-backed signing so you don't have to manage PKCS#11 libraries on every build node. That last detail alone saved us from a potential breach during a recent supply chain attack simulation.