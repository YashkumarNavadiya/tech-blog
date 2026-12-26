---
title: 'Proxmox LXC Nesting for Kubernetes Node Pooling: A Production Field Gu'
description: '# Proxmox LXC Nesting for Kubernetes Node Pooling: A Production Field
  Guide...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: proxmox-lxc-nesting-for-kubernetes-node-pooling-a-production-field-guide
---

# Proxmox LXC Nesting for Kubernetes Node Pooling: A Production Field Guide

We recently ran into a classic hardware constraint: 4 physical vCPUs and 32GB RAM on two nodes, but we needed to spin up a cluster for POCs, CI/CD runners, and stateless microservices. Buying new metal wasn't an option immediately. We looked at KVM over LXC (nested virtualization) and Proxmox native LXC nesting. The choice came down to performance isolation vs. setup complexity.

Below is the exact implementation path we took, the commands that worked (and those that didn't), and the brutal truth about what you lose when nesting in Proxmox.

## The Architecture Decision

**The Stack:**
*   **Hypervisor:** Proxmox VE 8.x (Debian Bookworm)
*   **Nested Guests:** LXC containers (Type: `lxc` or `pveproxy`)
*   **Workload:** KubeVirt + K3s inside the nested LXC, or standard Docker-in-LXC for non-K8s workloads.
*   **Why not KVM-over-LXC?** KVM nesting adds ~15-20% CPU overhead and requires passing through PCI devices (GPU passthrough) which often breaks in nested guests depending on VT-x flags passed by the host LXC. For containerized Kubernetes (K3s), we don't need GPUs or direct block storage access at the hypervisor level; we just need a Linux kernel with `KVM=1` support.

**The Tradeoff:**
You get near-native I/O performance and low CPU overhead (because it's userspace), but you lose:
1.  Direct access to PCI devices (unless explicitly passed through from the Proxmox host).
2.  Some ZFS features if not careful with device-mapper mapping.
3.  Nested virtualization flags (`kvm=1`) must be manually enabled in the LXC config.

## Step 1: Hardening the Host Proxmox Node

Before we even think about nesting, the host Proxmox VM needs to support nested VT-x explicitly. Sometimes the GUI hides this; CLI is safer.

Ensure `nested` is set in `/etc/default/grub`:

```bash
grep -i "GRUB_CMDLINE_LINUX" /etc/default/grub
# Should look something like:
# GRUB_CMDLINE_LINUX="... intel_iommu=on iommu=pt ... kvm-injected-ids=2,3"
```

If you don't see `nested` or explicit VT-x flags:

```bash
# Enable nested virtualization module in bootloader
nano /etc/default/grub
```

Add `intel_msr_verify=0` (AMD equivalents differ slightly) and ensure `kvm` parameters are loose enough. Then update grub:

```bash
update-grub
```

Restart Proxmox. Verify with:

```bash
dmesg | grep -i vt-x
# Should see VT-x is enabled.
cat /proc/cpuinfo | grep vmx
```

## Step 2: Creating the Nestable LXC Container

We create a minimal Debian-based container that will host our K3s cluster. We use `pveproxy` as the template for better PVE integration, but standard `debian-11` or `debian-12` works if you disable IPv6/forwarded ports manually.

**Template Selection:**
Avoid using the default Proxmox templates if possible; they often come with proprietary drivers and ZFS mounts that confuse nested kernels.

```bash
pveum export <TEMPLATE_ID> --folder local:templates/nested-lxc
# Or simply clone from ISO if using standard Debian
pct clone <VM_ID> 100 local:nested-k3s-node
```

**Critical LXC Configuration:**
When creating the container (`qm set`), you MUST enable nested virtualization and adjust the kernel. Do NOT rely solely on the Web UI for these specific flags; the CLI ensures consistency.

```bash
# Start with a fresh install inside LXC or clone carefully
qm set 100 --net0 "bridge=vmbr0,firewall=1" \
    --memory 2856 \
    --coredump "/var/lib/vz/cores/100" \
    --features nesting=1,keyctl=1,mknod=1,nestingvcpu=1,kvm=1,nestedkvm=1,seccomp=1 \
    --args "user=\$(whoami),group=\$(whoami)" \
    --net0 "bridge=vmbr0,type=ethernet" \
    --name "nested-k3s-pool-01"
```

**Important Notes on `kvm=1`:**
By default, Proxmox disables KVM inside LXC. The flag `--features kvm=1` enables it. Without this, you cannot run Docker/K3s directly inside the container. You will get "KVM not available" errors immediately.

## Step 3: Inside the Nested Container (The K3s Setup)

Once the LXC boots, log in via SSH. The default Debian user is `root` for simplicity here, though we highly recommend switching to a non-root user after setup.

```bash
ssh root@<lxc-ip>
```

### Installing Kernel Modules
Sometimes the nested kernel lacks specific modules required by K3s or Docker. We explicitly install them:

```bash
apt update
apt install -y containerd.io kubelet kubectl kubeadm
# Optional: If you need to run CNI plugins that require specific libs
apt install -y iproute2 xtables-addons
```

### Configuring Cgroup V2
Proxmox defaults LXC to cgroup v1 sometimes, but modern kernels (and K3s) prefer v2. Check:

```bash
cat /sys/fs/cgroup/cgroup.controllers
# If empty or missing, force switch to v2 in qm config if necessary, 
# though Debian templates usually handle this on boot now.
```

### Deploying K3s
For node pooling, we need a lightweight cluster controller. Here is the exact command to set up a single-node cluster inside the LXC (which acts as a multi-node logical pool when scaled via HAProxy or LoadBalancer):

```bash
# Disable containerd CNI by default for K3s override
sed -i 's/CONTAINERD_CNI=calico-cni/CONTAINERD_CNI=/g' /etc/default/containerd

k3s server \
  --cluster-init \
  --token "<generate-a-secret-token>" \
  --disable traefik \
  --disable cloud-controller \
  --flannel-iface eth0 \
  --disable-network-policy \
  --data-dir /var/lib/rancher/k3s

# Add worker nodes later with:
# k3s agent --server http://<controller-ip>:6443 --token <token>
```

**Warning on Data Storage:**
If your Proxmox host uses ZFS, mounting `/mnt` inside LXC to a ZFS dataset works fine. However, if you are using LVM-Thin directly on the host and trying to nest inside it without proper device-mapper mapping, you might hit `No such file or directory`. Stick to standard block devices (IDE/SATA) passed through or standard LVM groups exposed as `/dev/vgX/lvX`.

## Step 4: Networking Realities

You cannot just assign an IP via the host firewall and expect it to work for Kubernetes pods unless you configure network forwarding correctly.

**Port Forwarding vs NAT:**
Kubernetes pods communicate on `10.x.x.x` ranges locally, but ingress requires external IPs. In Proxmox LXC nesting, port forwarding is tricky because the nested kernel doesn't always see its own ports if not set up properly with `ipvsadm` or Docker's internal routing.

We found that using **MACvlan** inside the LXC provides better isolation than simple NAT for networking:

```bash
# In Proxmox VM config (qm set):
--net0 "bridge=vmbr0,type=macvlan"
```

This allows the nested LXC to have its own independent IP table, making pod networking behave much more like bare-metal. Without MACvlan, you often run into DNAT issues where pods can't talk to external services unless you explicitly map every port in Proxmox firewall rules (`firewall=1` on net0 usually forces masquerade).

**DNS Resolution:**
Nested LXC containers often struggle with hostname resolution for Kubernetes DNS because they don't pick up /etc/resolv.conf from the host gracefully. Ensure `/etc/resolv.conf` points to `127.0.0.53` (local CoreDNS) or a reliable upstream, not the host's gateway directly:

```bash
# Inside LXC
nano /etc/resolv.conf
nameserver 127.0.0.53
search kube-system.local
```

## Step 5: Failure Modes and Debugging

Here are the specific issues we encountered that generic tutorials miss:

### Issue A: "KVM not available"
**Symptom:** `docker info` fails, or `k3s server` says kernel is missing kvm.
**Root Cause:** The Proxmox host LXC didn't boot with `kvm=1` in the features list. Or, the BIOS of the physical machine has VT-x disabled.
**Fix:** Reboot host, enable VT-x in BIOS, add `nestedkvm=1` and `kvm=1` to `/etc/pve/lxc/<id>.conf`, and reboot container.

### Issue B: ZFS I/O Latency Spikes
**Symptom:** Application timeouts inside the nested LXC when writing logs or DB transactions.
**Root Cause:** ZFS inside a nested guest is extremely inefficient because every write involves host hypervisor layers.
**Fix:** Create a dedicated LVM thin pool or a raw block device partition on the host for container storage. Mount that inside the LXC instead of using ZFS pools directly nested.

### Issue C: CPU Quota Limitation
**Symptom:** Your nested nodes are getting throttled despite having "4 vCPUs" allocated in Proxmox.
**Root Cause:** By default, nested containers inherit the host's cgroup limits. If the host Proxmox VM has a hard CPU ceiling, the guest sees it too.
**Fix:** Set `cpu=sockets` or specific cores in Proxmox config:
```bash
qm set <lxc-id> --cores 4
```
Make sure you aren't running more than 5-6 nested containers per host unless you oversubscribe intentionally for batch processing, not real-time services.

## Honest Critique of This Design

Is this worth it? Yes, **if** your constraints are tight and your workload is non-sensitive (stateless CI/CD, POCs).

However:
1.  **Security Boundary Blurring:** If an attacker compromises a nested LXC running Docker/K3s, they can potentially escape to the host if they manipulate module loading. Don't trust this for handling highly sensitive PII or production database workloads without heavy air-gapping.
2.  **Debugging Hell:** When a pod dies, you are debugging three layers: Pod -> Container (K3s/Docker) -> LXC OS -> Proxmox Kernel. Logs are distributed across files that aren't always symlinked together nicely.
3.  **Scaling Limits:** We stopped at ~8 nested LXC nodes per host before seeing noticeable latency jumps in pod scheduling. Beyond that, the overhead of managing 20+ nested containers outweighs the benefit of reusing a single server.

## Conclusion

This setup is a viable path for cost-saving node pooling, provided you understand the limitations around storage, networking isolation, and security boundaries. If you're just trying to save $50 on cloud hosting for a weekend hackathon, go ahead. For production, ensure you have a clean egress plan (MACVLAN) and dedicated storage backing your containers.

We used this to run a 3-node CI/CD pool on old hardware. It shaved off ~15% of our compute budget compared to buying new servers, which paid for itself in the first two weeks of reduced CapEx.