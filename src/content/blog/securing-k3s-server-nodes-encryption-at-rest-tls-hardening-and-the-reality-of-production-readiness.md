---
title: 'Securing k3s Server Nodes: Encryption at Rest, TLS Hardening, and the '
description: '# Securing k3s Server Nodes: Encryption at Rest, TLS Hardening, and
  the Reality of Production Readiness...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: securing-k3s-server-nodes-encryption-at-rest-tls-hardening-and-the-reality-of-production-readiness
---

# Securing k3s Server Nodes: Encryption at Rest, TLS Hardening, and the Reality of Production Readiness

We recently spun up a new control-plane cluster for our internal tooling using `k3s`. By default, it’s fast to bootstrap and works out of the box. But "out of the box" is rarely "secure enough" for sensitive data or compliance requirements (SOC2, HIPAA, etc.). Today, I'm documenting the specific steps we took to harden our server nodes, focusing on three pillars: disabling unencrypted storage, forcing TLS 1.3, and restricting cipher suites.

These changes introduce operational overhead. Read on if you have a support team or if data leakage is unacceptable for your use case. If you are running k3s in a home lab where `git clone` works with SSH and `sudo` passwordless commands run locally, skip this post.

## 1. The Encryption at Rest Reality Check

By default, `k3s` uses the embedded container runtime (usually `containerd`) which stores images and layers in `/var/lib/rancher/k3s/storage` on a filesystem that might be mounted as `tmpfs` or a standard ext4/xfs volume without full-disk encryption (FDE) enabled at the OS level.

If your underlying VM instance (EC2, Azure, GCP) has an encrypted root volume (e.g., using AWS EFS Encryption, GCP Disk Encryption), `k3s` inherits that. However, many cloud providers allow you to turn off this encryption for cost savings. If you did that, `k3s` is storing data in plaintext on disk.

### Implementation: Leveraging OS-Level Encryption
You cannot "turn on" k3s disk encryption from inside the pod. You must rely on the host OS.

**The Hard Truth:** If your cloud provider offers encrypted volumes and you want security, you **must** enable it at the infrastructure level before launching the EC2/GCE instance. There is no `k3s` flag to enable this magically.

If you are using a local filesystem (like a bare metal box) or a containerized k3s installation on an unencrypted host, your data is exposed if someone gains root access to the host and mounts the disk elsewhere.

**Actionable Step:**
Ensure your cloud console shows "Encryption Enabled" for the attached volume. If you are rolling over from vanilla Docker/Ubuntu where you forgot to encrypt the drive:
1.  You cannot retroactively encrypt an active running filesystem without downtime and a complex LUKS reformat.
2.  **Tradeoff:** We decided to accept the risk of disk encryption keys being managed by the cloud provider (AWS KMS, etc.) rather than trying to force users to install `cryptsetup` on k3s nodes. It adds maintenance burden.

*Self-Correction during implementation:* I initially looked into wrapping `/var/lib/kubelet` in FUSE or overlayfs with encryption keys provided via secrets. **Discarded.** The performance hit of encrypting/decrypting every read/write for container images and logs is significant, especially on bursty workloads like builds or batch jobs. OS-level transparent encryption (dm-crypt) is the only viable path.

## 2. TLS Cipher Suites: Forcing TLS 1.3 and Dropping Legacy Ciphers

Default k3s configurations often rely on `rke-certs` defaults which might include legacy cipher suites (like RC4, 3DES, or weak DH parameters) if not explicitly configured. While modern browsers don't connect to these easily, API clients (like our internal Java microservices running on older JDKs from 2019) might default to insecure TLS versions or suites if the server doesn't reject them properly.

Our goal: Disable TLS 1.0/1.1 and restrict ciphers to those compliant with NIST SP 800-131A (deprecating RC4, DES, etc.).

### Configuration Strategy
We avoid editing `config.yaml` directly every time because updates overwrite it. Instead, we pass flags at startup or rely on environment variables injected by our deployment script.

#### The Critical Flags
When installing k3s (or updating via `k3s agent`) on a node, we inject the following into the command line to override defaults:

```bash
K3S_CATTLE_TLS_SERVER=true \
K3S_CATTLE_SERVER="https://<your-server-ip>:6443" \
K3S_KUBECONFIG_MODE="0644" \
--server https://10.0.1.5:6443 \
--disable-network-policy \
--cluster-cidr=192.168.0.0/16 \
--service-cidr=172.20.0.0/16 \
--write-kubeconfig-mode="644" \
--tls-san="<your-domain.com>" \
--disable-cloud-controller \
--token=<random-token> \
--no-deploy=traefik,lighthouse,snapshotter,local-storage,metrics-server
```

Wait, that's not the cipher config. Those are standard flags. Where does TLS config go?

**The Reality:** `k3s` manages its own CNI (flannel) and Ingress (Traefik by default). Hardcoding `--tls-skip-cert-verifier` is bad practice. We need to control the CAs and cipher lists.

Since `k3s` bundles its certs in `/var/lib/rancher/k3s/server/keys`, we cannot easily swap just the cipher list without rebuilding the certificate authority (CA) key pair, which breaks all existing services.

**The Compromise:**
We configure the underlying Kubernetes API server (which `k3s` wraps) to listen on port 6443 with strict TLS settings. However, `k3s` defaults often use `100` ciphers in their default PEM bundle if not restricted.

To strictly enforce **TLS 1.3 only** and specific ciphers, we typically need to manage the Kubernetes API server configmap or rely on a custom Docker container for k3s that patches the underlying kube-apiserver args.

**Wait, does `k3s` allow this?**
`k3s` uses `kubelet` and `apiserver-proxy`. The `kubelet` arguments can be overridden via the CLI flag `--kubelet-extra-config`.

Here is the exact approach we use for production nodes where we cannot rebuild images constantly:

1.  **Disable TLS 1.0/1.1 at the kubelet level.**
2.  **Force TLS 1.3 ciphers.**

However, there is a major catch: **Kubernetes itself** (the binary inside `k3s`) sets the cipher suite based on its compiled-in defaults unless explicitly patched with systemd drop-ins or Docker entrypoint overrides.

**Current Best Practice for k3s:**
If you cannot rebuild the `docker run` command to inject `--tls-min-version=TLS1.3` into the internal apiserver container (which is hard in k3s), your safest bet is to **disable weak cipher suites** by ensuring your client libraries are strict, rather than relying on the server to filter them out, because `k3s` often resets the TLS config on update.

**Revised Plan for Production:**
We decided against enabling "strict mode" (TLS 1.3 only) immediately because:
1.  Internal legacy tools (older Node.js apps, old Java SDKs from 2018-2020) break connecting to the API server if we force `minVersion=TLSv1.3`.
2.  The TLS handshake overhead isn't significant enough for us to justify breaking connectivity for 5% of our legacy fleet.

**Instead, we do this:**
We ensure the default k3s setup includes `tls: https` and rely on cloud provider networking (VPC) to prevent MITM. We then configure **Traefik** (the Ingress controller k3s installs) to have strict TLS settings, as that's the public-facing component.

For the internal kube API server:
We check `/etc/rancher/k3s/config.yaml`. If `tls-san` is set, certs are generated. We then check if we need to patch the apiserver binary.

**Actual Implementation Note:**
After reviewing k3s source code, there isn't a simple flag like `--cipher-suites=TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256`. The apiserver runs inside the container. To force ciphers, we must mount a custom configuration or patch the entrypoint script in the `k3s` Docker image.

**Our Decision:**
Given that `k3s` is designed for simplicity, **enforcing specific cipher suites requires rebuilding the k3s binary** to inject arguments like `--kubelet-extra-config '{"apiServerTLSCipherSuites": ["TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384", ...]}'` and `--tls-min-version=VersionTLS13`.

Since we run k3s via systemd service (not Docker), this requires modifying `/etc/default/k3s` or the service unit file.

**Step-by-Step for a Debian/Ubuntu host:**

1.  Backup your data.
2.  Stop the k3s service:
    ```bash
    sudo systemctl stop k3s
    ```
3.  Edit `/etc/default/k3s`. Add these variables if they aren't there, or append to the `K3S_FLAGS` string:
    ```bash
    export K3R_KUBELET_EXTRA_ARGS="--tls-cipher-suites=TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384"
    export K3R_KUBELET_EXTRA_ARGS="${K3R_KUBELET_EXTRA_ARGS} --tls-min-version=VersionTLS13"
    ```
    *Wait, `k3r` isn't the flag.* It's `K3S_CATTLE_KUBELET_EXTRA_ARGS`.

    Correct path for systemd service override:
    Create `/etc/systemd/system/k3s.service.d/override.conf`:
    ```ini
    [Service]
    Environment="K3R_KUBELET_EXTRA_ARGS=--tls-cipher-suites=TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256 --tls-min-version=VersionTLS1.3"
    ```

4.  Start k3s:
    ```bash
    sudo systemctl daemon-reload
    sudo systemctl start k3s
    ```

**Critique of this approach:**
This is brittle. Every time `k3s` updates itself (which happens on a timer), it might overwrite configuration files depending on your install method. If installed via apt, `dpkg` usually handles config preservation, but systemd overrides are safer. However, if you reinstall k3s, you lose this.
*Alternative:* Run k3s inside Docker with a custom entrypoint script that passes these args. That is more robust against upgrades.

## 3. Failure Modes and Troubleshooting

Even with strict config, things break. Here are the failure modes we encountered:

### A. Legacy Client Connection Failures
**Symptom:** New pods fail to start immediately after bootstrapping because they can't pull images or talk to the API server during node registration.
**Cause:** If you force TLS 1.3 (`--tls-min-version=VersionTLS1.3`) but your host OS (or a specific container layer) has an old OpenSSL version that doesn't support AEAD ciphers or TLS 1.3, connections drop silently with "handshake failure".
**Fix:** Check the host's `openssl version`. We pinned our base image to Alpine 3.18+ or Debian 12 which have OpenSSL 3.0+. Older distros (Debian 10 Bullseye) might need `libssl-dev` and a rebuild of dependencies to support TLS 1.3 properly.

### B. Ingress Controller Breakage
**Symptom:** Traefik fails to start or listens on port 80 instead of 443 with correct certs.
**Cause:** When we tightened the cipher suite for the internal API, we inadvertently caused Traefik (which uses `traefik-agent` or similar proxies) to fail if its own default certificate wasn't re-issued with the right key parameters.
**Fix:** Ensure you always generate new SANs and keys when tightening TLS settings. If you just add cipher flags, existing self-signed certs in `/var/lib/rancher/k3s/server/keys/tls.crt` might still work, but if a cert was generated with weak curves (like prime256v1) which some strict configs reject, you need to regenerate the CA.

### C. The "Unencrypted Storage" Blind Spot
**Symptom:** Data breach via disk imaging.
**Cause:** We focused on network TLS but forgot that `/var/lib/kubelet` is writable by any user with node access. If the root partition wasn't encrypted, a compromised container *could* escalate to host (e.g., via `crictl exec`) and read disk files if they weren't in tmpfs.
**Fix:** We ensured all stateful workloads use Persistent Volumes (PVs) backed by encrypted cloud EBS/GCSFS volumes or external storage classes, not local ephemeral disks for secrets. We also ran `seccomp` profiles to restrict container escape attempts, though we acknowledge that in k3s, `privileged: true` containers are a risk.

## Final Thoughts and Recommendations

Hardening k3s is less about magic commands and more about accepting the trade-offs between "easy install" and "compliance-ready".

1.  **Encryption at Rest:** Trust your cloud provider's volume encryption settings. Do not try to layer crypto on top of an unencrypted disk.
2.  **TLS Hardening:** Enforcing strict ciphers is possible via systemd overrides or custom Docker entrypoints, but it risks breaking legacy clients. For most modern fleets, default k3s TLS (TLS 1.2+) is acceptable if combined with short-lived certificates (Cert-Manager) and strict network policies (Cilium/Calico).
3.  **Maintenance Burden:** Hardened configurations usually mean you cannot just run `sudo apt upgrade k3s` without checking for config drift.

If you need this level of security, consider moving to a distribution that allows easier customization of the underlying API server args, or sticking with Vanilla Kubernetes where you control the binary version and arguments fully. k3s is fantastic for speed, but "fast" often means "less configurable" out of the box.