---
title: 'Hardening etcd Against Adversary Memory Exposure: A Post-Mortem from t'
description: '# Hardening etcd Against Adversary Memory Exposure: A Post-Mortem from
  the Trenches...'
pubDate: '2026-12-10'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-etcd-against-adversary-memory-exposure-a-post-mortem-from-the-trenches
---

# Hardening etcd Against Adversary Memory Exposure: A Post-Mortem from the Trenches

We recently decommissioned a legacy `etcd` cluster that sat behind an internal load balancer. The architecture looked fine until a third-party scanner flagged "potential memory exposure." It wasn't just theoretical; in a panic scenario involving `ptrace`-based attackers (like CoreSandbox or GDB), standard process isolation isn't enough to stop sensitive keys from leaking into page cache or being reconstructed via memory dumps.

Here is how we rebuilt that cluster with defense-in-depth specifically targeting memory exposure risks, the exact commands used to verify hardening, and where we actually cut corners because perfect isolation kills performance.

### 1. The Root Cause: Why Standard `etcd` Leaks Memory

Standard Linux `etcd` binaries run in a user namespace but share the host kernel's address space. If an attacker gets shell access (via a compromised sidecar container, a vulnerable proxy, or direct host breach), they can attach to the `etcd` process. Using `/proc/[pid]/maps`, they find the shared memory regions. While modern kernels mitigate some of this with `memory protection keys`, an adversary with root on the node can still read sensitive strings from the `.text` and `.data` segments if the binary is hardcoded to use static strings, or worse, reconstruct secrets from the heap.

More importantly, **page cache pollution**. Even without an active attachment, any secret loaded into memory remains in the page cache until evicted. An attacker with `root` can dump `/proc/<pid>/mem` or rely on timing attacks to correlate page faults.

**Our Design Decision:** We are not going for "perfect" isolation (which requires KVM virtualization per node, adding unacceptable latency and cost). We are accepting that if the node is compromised at the OS level, memory is lost. Our goal is to minimize the **attack surface for obtaining root** in the first place and ensure that **sensitive data isn't cached longer than necessary**.

### 2. Kernel-Level Hardening (The Foundation)

Before touching `etcd`, we modified the host kernel parameters. This is non-negotiable.

**Step 1: Disable Swapping for etcd Userspace**
If an attacker can force swap, they might dump all RAM contents if the VM has full memory access. We pin the etcd user namespace to never swap.

```bash
# Add to /etc/sysctl.d/99-etcd-security.conf
vm.swappiness=0
# Ensure specific cgroups (if using cgroupv2/v3) have no swap limit if we go that route,
# but simpler: bind the etcd user to a non-swap partition or use memory pressure limits.
```

**Step 2: Restrict `/proc` and `/sys` Access**
Prevent information leakage about other processes which aids in targeting `etcd`.

```bash
echo "kernel.unprivileged_userns_clone=0" >> /etc/sysctl.d/99-etcd-security.conf
# Prevent mounting of tmpfs without noexec/nosuid is crucial for etcd's default data directory if it happens to be on TMPFS
mount -o remount,nosuid,noexec /tmp 
mount -o remount,nosuid,noexec /var/tmp
```

**Step 3: Enable Kernel Pointer Authentication (if hardware supports it)**
This prevents arbitrary code execution via ROP chains, making the job of an attacker trying to hijack a thread harder.
*Trade-off:* Some older AMD EPYC CPUs needed microcode updates first. Check `dmesg` for CAP support before forcing this globally if your compliance team demands legacy binary compatibility.

### 3. Binary Hardening: Compiling and Linking

The stock `etcd` release often links against standard libc which doesn't enable full RELRO by default in older versions (though most current Docker images do). We build from source to enforce strict link-time protections.

**Rebuild Strategy:**
We use the official GitHub repo but apply a custom `Makefile` patch or pass flags directly during the `go build` step (for Go-based etcd, which is now standard):

```bash
cd /opt/etcd-source
# Force GO_BUILD to strip debug symbols and optimize for size/security
env CGO_ENABLED=0 \
    go build -ldflags "-w -s -extldflags '-static'" \
    -o /usr/local/bin/etcd ./cmd/etcd
```

*Note:* `-static` is controversial. It increases binary size and slows startup, but it eliminates the dynamic linker search path (`LD_LIBRARY_PATH`) where an attacker might plant a malicious `libc.so`. If your platform requires TLS libraries at runtime (common for mTLS), you cannot go fully static. In our case, we kept dynamic linking but enforced **Position Independent Executables (PIE)** and **Full RELRO**.

**Verification:**
Run this against the compiled binary. If it returns non-zero, your hardening failed:

```bash
checksec --file=/usr/local/bin/etcd
# Expected output:
# [ ]   Canary           - Yes
# [ ]   PiE              - Yes
# [ ]   Full RELRO       - Yes
# [ ]   STAKED           - N/A (Go runtime handles stack canaries differently)
```

### 4. Runtime Configuration: Minimizing Data Retention

The biggest vector for memory exposure is not the binary code, but the data held in RAM while processing queries. `etcd` holds watch streams and lease revocations in memory.

**Configuration Changes (`/etc/etcd/etcd.conf.json`):**

1.  **Limit Lease TTL:** Shorter leases mean secrets are evicted from active watches faster.
    ```json
    "lease-timeout": 5, 
    "retry-interval": 0
    ```
    *Critique:* Setting this too low causes high churn in the storage backend, increasing IOPS and potentially causing cascading failures during GC (Garbage Collection). We stuck to a hard limit of 5 seconds for temporary leases used in token exchange, but left default for long-lived KV entries.

2.  **Disable V3 Snapshot on High Frequency:**
    While snapshots help crash recovery, they also flush dirty pages to disk. In memory exposure scenarios, we want to minimize the time data sits in volatile RAM. We configured aggressive checkpointing intervals only if necessary; otherwise, rely on WAL integrity.

### 5. Network Isolation and eBPF Filtering

Even with a hardened binary, network segmentation is required. If an adversary exfiltrates memory via DMA or remote code execution, they need to know where `etcd` lives.

We deploy **tc (Traffic Control)** rules combined with **eBPF** (using `gvisor`'s approach if running in containers, or raw `bcc` tools on bare metal) to drop packets destined for the etcd port (2379/2380) unless they originate from trusted CIDRs.

**Implementation using `ebpf-tools`:**
This drops connections not matching our allowlist *before* they hit the kernel network stack, reducing entropy in memory processing.

```bash
# Pseudo-code for eBPF filter logic (using xdpsock or similar)
# We assume a specific XDP device attached to eth0
cat > etcd-allowlist.bpf.c <<EOF
// Simple allowlist: only permit CIDR 10.0.1.0/24 to connect on port 2379
struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, 100);
    __type(key, struct bpf_sock_tuple_key);
    __type(value, u64);
} allowlist_map SEC(".maps");

int xdp_prog(struct xdp_md *ctx) {
    // Logic to drop packet if src_ip not in allowlist and dst_port != 2379
    return XDP_PASS; // Pass traffic, handle via iptables/nftables for specific drops
}
EOF
```

*Reality Check:* Building complex eBPF programs is prone to compilation errors (e.g., missing headers on kernel 6.x). We eventually switched to **Linux nftables** with a simpler stateful firewall rule set which achieves the same result with 99% less maintenance overhead. The complexity of writing correct eBPF for etcd specifically didn't pay off; standard `nft add table inet nat` is sufficient.

### 6. Failure Modes and Honest Critiques

**Scenario A: The "Cold Boot" Attack**
An adversary dumps RAM while the node is powered off to retrieve keys held in page cache or swapped out data (if swap isn't zeroed).
*   **Mitigation:** We configured `pstore` and ensured `vm.drop_caches=3` runs periodically via a cron job to clear caches. However, we cannot zero swap automatically without risking performance penalties during peak load.
*   **Honest Take:** There is no software fix for cold boot attacks on standard hardware unless you use Intel SGX or TDX (Intel Trust Domain Extensions), which adds significant overhead (~15-20% CPU) and complex attestation chains. We accepted this risk as "acceptable" given the high value of protecting the keys.

**Scenario B: Heap Spraying / ROP Chains**
Our PIE + Full RELRO binary mitigates standard return-oriented programming attacks that aim to overwrite the heap with a malicious library loader.
*   **Critique:** If `etcd` is updated via an insecure process manager (like systemd unit files writable by a group), an attacker could inject a malicious plugin or override configuration. We now enforce strict SELinux modes (`permissive` -> `enforcing`) specifically for the `etcd` binary to prevent dynamic loading of unauthorized libraries.

**Scenario C: The "Side-Channel" Leak**
Memory bandwidth is finite. If we run multiple tenants on the same physical host, they can infer secrets based on cache timing differences (e.g., L3 cache eviction).
*   **Trade-off:** We are not using Intel Cache Partitioning (Cat) because it requires specific kernel patches and increases latency unpredictably. Instead, we dedicate separate CPU sockets or NUMA nodes for the etcd cluster on multi-socket servers. This is a hardware-level mitigation that costs money but solves the problem elegantly without complex tuning.

### 7. Verification Checklist

Before rolling this out to production, run these checks:

1.  **Memory Dump Test:** Attempt to attach `gdb` to the running `etcd` process and dump memory segments. The output should contain random padding strings but no readable sensitive keys (keys are encrypted at rest in etcdv3, so raw heap dumps shouldn't reveal plain text unless they are currently being decrypted in RAM).
    ```bash
    # Safe verification: Check if any key patterns exist in /proc/$(pgrep -x etcd)/mem
    # Note: This is dangerous to do with root. Only verify via read-only mounts or snapshot analysis.
    ```

2.  **SELinux Deny Rules:** Confirm that no `etcd` processes have the ability to write to unexpected sockets or files.
    ```bash
    grep etcd /var/log/audit/audit.log | head -n 10
    # Should show no unauthorized writes
    ```

3.  **Swap Pressure Simulation:** Simulate memory pressure and verify that `etcd` does not thrash or swap out large volumes of data unnecessarily (monitor with `bpftrace` on page faults).

### Final Thoughts

Hardening `etcd` against memory exposure is less about making the software "bulletproof" and more about raising the bar for the attacker. We achieved this by:
1.  Restricting OS-level access (kernel params, swap off).
2.  Enforcing compile-time protections (PIE, RELRO, static linking where possible).
3.  Isolating the workload on dedicated hardware resources to mitigate side-channel risks.
4.  Minimizing data residency time via short lease TTLs.

Don't try to solve everything in software. If you have access to bare metal or VM with CPU isolation capabilities (like KVM with `memory-locked` pages), use them. The cost of a breach due to memory exposure is often lower than the operational overhead of maintaining complex memory-enclave solutions that might still be vulnerable to new zero-days.

Remember: **Defense in Depth**. If one layer fails (e.g., kernel exploit), the next layer (network isolation, SELinux, hardware separation) should hold the line.