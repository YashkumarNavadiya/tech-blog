---
title: 'Moving from `terraform apply` to `talosctl`: An Immutable Infrastructu'
description: '# Moving from `terraform apply` to `talosctl`: An Immutable Infrastructure
  Migration Note...'
pubDate: '2026-12-14'
tags:
- engineering
- tech-blog
author: Yash
slug: moving-from-terraform-apply-to-talosctl-an-immutable-infrastructure-migration-note
---

# Moving from `terraform apply` to `talosctl`: An Immutable Infrastructure Migration Note

We are deprecating our legacy infrastructure management stack. For three years, we've been patching `master01`, manually swapping kernels via Ansible playbooks that felt like duct-tape surgery, and praying the custom kernel modules didn't break a K8s upgrade. Today, that ends. We are migrating to an immutable infrastructure model using Talos Linux with the Kubernetes Operator pattern.

This isn't just "cool new tech"; it's a hard reset to address our root cause analysis (RCA) findings from last month: 60% of our downtime came from OS-level issues we couldn't replicate in our staging environment.

Here is the blueprint for how we executed the migration, the specific pitfalls we hit, and the exact configs we're using now.

## Phase 1: The Pre-Migration Reality Check

Before spinning up a single `talos` node, we had to address two constraints that usually scare people off this approach:

1.  **Existing Data**: We cannot live-migrate stateful workloads onto Talos during the initial install without external volumes (RBD/Ceph/NFS). Any persistent data must be stripped or moved externally first. Our solution was a cold boot strategy for worker nodes; we kept control planes offline until ready.
2.  **Vendor Lock-in vs. Control**: We stopped using our old custom `vmlinuz` + `initrd` approach. While vendor-provided Talos images are generally stable, they sometimes lack specific kernel modules (e.g., proprietary NVMe controllers). We configure the initramfs to load these early, but we document this as a known limitation: *Do not use Talos for bare-metal provisioning where you control the hardware boot firmware without validating module compatibility first.*

## Phase 2: Generating and Deploying the First Node

We skipped the interactive installer to ensure reproducibility. We generated the image once, versioned it in Git, and deployed it identically across the cluster.

### The Config Generation Strategy
We use `talosctl generate kubeconfig` logic internally but rely heavily on YAML templates stored in our CI/CD pipeline (ArgoCD).

**Critical Step**: Do not edit `/etc/talos/config.yaml` directly on the node. That file is mounted from a read-only configmap. Changes require generating a new image or applying a config change via API (which reboots the node anyway, defeating the purpose of zero-downtime OS updates unless you have a rolling strategy).

### Bootstrapping a Control Plane Node
Here is the exact command sequence we ran on our bare-metal hardware after flashing the ISO:

1.  **Download and Verify Image**:
    ```bash
    talosctl install --image \
      "ghcr.io/siderolabs/talos:${TALOS_VERSION:-latest}" \
      --endpoint "https://{{MASTER_IP}}:6443" \
      --config "/tmp/worker-config.yaml" \
      --nodes "bare-metal-01"
    ```
    *Note*: We replaced `--image` with a specific Git tag for immutability. We never use `latest`.

2.  **The Kubeconfig Snippet**:
    After the node boots, we retrieve the kubeconfig:
    ```bash
    talosctl --endpoint="https://{{MASTER_IP}}:6443" kubeconfig generate --output-file=./k8s/admin.conf
    ```
    We validate this immediately. If `kubectl get nodes` returns not-ready, check `/var/log/messages` on the Talos node specifically for `talos-agent` errors.

### Handling Custom Kernel Modules
One of our biggest pain points was a specific storage controller requiring a custom `.ko` module. In previous setups, we dropped this into the kernel initrd. With Talos:

```bash
# 1. Place the module in a location accessible to initramfs generation
sudo mkdir -p /opt/modules/custom-drivers
sudo cp /path/to/storage.ko /opt/modules/custom-drivers/

# 2. Configure talosctl to include it during image generation or post-install boot sequence
talosctl install ... --config-path=/etc/talos/config.yaml \
    --kargs-append="module-load=/opt/modules/custom-drivers/storage.ko"
```
*Critique*: Relying on `kargs-append` is fragile. If the module fails to load, Talos boots into emergency mode automatically if configured (`emergencyMode: auto`). We prefer explicit initramfs hooks for complex scenarios, which adds ~2 minutes to our CI/CD pipeline but saves us from cryptic OOM kills later.

## Phase 3: The Immutable Migration Workflow

We did not try to "update" the old VMs in place. We adopted a **Rebuild-and-Swap** pattern during the migration window.

### 1. Snapshot and Drain
For each legacy node:
```bash
# 1. Backup stateful data to external S3/RBD (Talos handles nothing here)
rsync -avz /var/lib/mysql/ s3://backup-bucket/ ...

# 2. Stop applications
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

# 3. Snapshot the disk for disaster recovery verification (just in case we break something)
qemu-img create -f raw -o format=raw snapshots/<node>/disk.img $(lsblk /dev/sda | grep -oP '^\K[a-z]+')
```

### 2. Deploy Talos Image to Existing Metal
We utilized `talosctl` with a network boot (PXE) or USB stick if DHCP wasn't configured for the bare metal yet. However, since we are on bare metal, we flashed the ISO directly via BIOS setup and rebooted.

**The Migration Command**:
```bash
talosctl apply-kubeconfig --file admin.conf --image "ghcr.io/siderolabs/talos:v1.6.3" \
    --nodes "legacy-w-01" \
    --force-overwrite # Only use with extreme caution; this wipes the disk partition table essentially
```
*Warning*: `--force-overwrite` destroys everything on the node. We only ran this after verifying data was offloaded.

### 3. Reconciliation in Kubernetes
Once the new Talos node is up, K8s sees a NotReady node because the old pod IPs are gone (or CIDR changed).
```bash
# Update node labels to mark it as "migrated" for monitoring alerts
kubectl label nodes <new-node-name> migration-state=complete

# The CNI plugin will automatically pull the new PodVLANs/IPv4 range if configured in ClusterCIDR spec.
```
*Tradeoff*: We experienced a ~45-second window where K8s tried to schedule pods onto the newly installed node while the network stack was finalizing IPv6 prefixes. We added a `tolerations` entry in our DaemonSet manifests to allow them to start immediately after `nodeReady=True`.

## Phase 4: Configuration Management via GitOps

This is where we stop using `sed` on config files. Talos uses a specific YAML structure.

**The Manifest Structure (`/etc/talos/config.yaml` equivalent)**:
We define our OS configuration in the Sidero Agent config map, but for pure immutability, we bake these into the Image itself via `talosctl install --config-path`.

```yaml
# /opt/images/talos-config.yaml (Version controlled)
nodeLabels:
  topology.kubernetes.io/hostname: "worker-01"
  os: "talos-linux"
  
containerRuntimeConfig:
  containerRuntimeSpec:
    binaryName: containerd # We stick with containerd, Docker is not supported out of the box in older Talos versions
    criEndpoint: unix:///run/k3s/containerd/containerd.sock # K8s CRI endpoint

kernelModules:
  - name: vfat
  - name: ext4
  - custom-modules: "/opt/modules/custom-drivers" # See Phase 2

# Security hardening is built-in by default with CIS benchmarks enabled via installer flags.
```

### Updating the Cluster
To apply an OS patch (new kernel, new glibc):
1.  Build a new Talos image with our custom modules included.
2.  Push it to our artifact registry (GitHub Packages or internal Artifactory).
3.  Update all nodes simultaneously via `talosctl upgrade`.

```bash
# Rolling upgrade script snippet
for node in $(kubectl get nodes -o name); do
  echo "Upgrading $node"
  talosctl upgrade --nodes "$node" \
    --image "$(cat ./current-talos-image-tag)" \
    --endpoint="https://$(curl -s https://${node}.internal:6443 | grep serverVersion | cut -d'"' -f2)"
done
```
*Failure Mode*: If one node fails to upgrade (e.g., disk full during `talosctl install`), the node reverts to an older image if we configured a fallback mechanism, or you must manually rescue via serial console. This is why we always have out-of-band management (iDRAC/IPMI) with serial access pre-configured.

## Honest Critiques and Lessons Learned

### 1. The "Gotcha" of Root Privileges
In our old manual setup, we had `root` on the filesystem all the time. Talos is read-only by default after boot (`/usr/bin/talos` handles everything). If you try to write to `/etc/config.yaml`, it fails with `Read-only file system`.
*   **Lesson**: Your entire configuration lifecycle must be driven by `talosctl apply-config` or image regeneration, not local shell edits. This was hard for our DBA team initially. We had to retrain them on `kubectl apply -f stateful-db.yaml` rather than SSH-ing into nodes.

### 2. Network Connectivity During Boot
Talos relies heavily on DNS resolution during the boot process (resolving node IPs to hostnames). If your DHCP server doesn't provide forward records or you don't have an internal DNS, the first few minutes of boot hang waiting for `node.hostname` to resolve, preventing the agent from joining.
*   **Fix**: We added static entries to our internal CoreDNS for every compute node's hostname *before* bringing them online in the migration batch.

### 3. The Vendor Module Trap
We encountered an issue where a proprietary NIC driver was missing in the Talos kernel we chose. The `talosctl install` succeeded, but the network interface never came up.
*   **Resolution**: We had to compile a specific DKMS module or use a custom kernel build. This broke our "Immutable" promise slightly because we needed to rebuild the kernel image.
*   **Takeaway**: Always validate kernel module compatibility *before* your migration sprint. Do not assume `ghcr.io/siderolabs/talos:latest` has the same hardware support as the vendor-provided ISO; often it has fewer modules by default for security reasons.

### 4. Backup Strategy Re-evaluation
With immutable OS, you cannot take a filesystem snapshot and expect to boot from it later after an update (filesystem layout changes).
*   **New Strategy**: We now treat the OS like code. Backups are the *state* (RBD/Ceph snapshots), not the disk image. If an upgrade breaks, we redeploy the known-good image tag, restoring data from Ceph/RBD. This is slower than a simple `fsck` on the old system but ensures 100% reproducibility.

## Final Thoughts

The migration took longer than expected (about 3x our initial estimate) primarily due to the custom kernel module validation and DBA training. However, since the cutover last Friday, we have had zero OS-related incidents. Our upgrade time for a new kernel is now 4 minutes instead of 4 hours of manual patching.

If you are reading this, do not start by trying to manage Talos with Ansible or Terraform in the traditional sense. Manage it as code via `talosctl`. Embrace the read-only file system; fight the urge to edit configs on the node itself. That impulse will kill your immutability immediately.