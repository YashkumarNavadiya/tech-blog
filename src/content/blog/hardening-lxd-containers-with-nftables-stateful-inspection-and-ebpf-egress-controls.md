---
title: Hardening LXD Containers with nftables Stateful Inspection and eBPF Eg
description: '# Hardening LXD Containers with nftables Stateful Inspection and eBPF
  Egress Controls...'
pubDate: '2026-12-15'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-lxd-containers-with-nftables-stateful-inspection-and-ebpf-egress-controls
---

# Hardening LXD Containers with nftables Stateful Inspection and eBPF Egress Controls

We've been running a mix of legacy `iptables` setups and raw Docker environments, but migrating to LXD for infrastructure-heavy workloads forced us to reconsider our networking model. The default LXD bridge (`lxdbr0`) is convenient, but it's an open door if you aren't careful about stateful inspection. Recently, we hit a scenario where an attacker compromised a container with minimal permissions; they were able to pivot to the host because our egress filtering was purely port-based and stateless.

Here is exactly how we hardened our stack: moving base filtering to `nftables` for its superior NAT/stateful capabilities, and injecting `eBPF` programs into the LXD kernel network namespace to enforce hard egress controls without needing complex routing rules or host-side modifications.

## The Architecture Overview

Our goal is a "zero-trust" default stance within LXD:
1.  **Ingress**: All traffic entering the container bridge must go through an `nftables` chain that tracks connection state (`ct state established,related`). We drop everything else immediately.
2.  **Egress**: Containers are allowed to initiate connections only to a specific set of CIDRs (DNS, NTP, Log aggregation) or fully trusted services. Any outbound attempt hitting a blacklisted IP is dropped.
3.  **Implementation Layer**: 
    *   `nftables`: Handles the bulk of traffic steering and state tracking at the netfilter layer.
    *   `eBPF (Cilium/bpfcc)`: Attached to the container's network namespace (via `lxc` hooks or direct exec in the bridge) to drop specific egress packets before they even reach the full TCP handshake, effectively creating a lightweight firewall within the host's netns.

## Prerequisites and Environment

Before touching configs, ensure your LXD host has the necessary tooling installed. Do not skip version checks; older kernels often lack stable bpf interfaces.

```bash
# Check kernel support
uname -r # Should be 5.15+ for stable eBPF features
lsmod | grep bpf

# Install required packages (Debian/Ubuntu example)
apt update && apt install -y lxd nftables ebpf-tools cilium-cli

# Verify LXD network namespaces are accessible for eBPF injection
lxc file get default-user-profile net.ipv6.conf.all.disable_ipv6
```

## Step 1: Configuring Stateless Firewall with nftables

We replace the standard `iptables` commands with a single `nft` rule set. This ensures we leverage connection tracking (`ct`) immediately.

Create `/etc/nftables.d/lxd-bridge.nft`:

```nft
#!/usr/sbin/ip6tables-nft -F
#!/usr/sbin/iptables-nft -F
flush ruleset

table inet filter {
    chain input {
        type filter hook input priority 0; policy drop;
        
        # Allow established connections (Stateful Inspection)
        ct state established,related accept
        
        # Drop invalid packets immediately
        ct state invalid log prefix "[LXD-INPUT-DROP] " drop
        
        # Explicitly drop everything else (Default deny)
        ip protocol icmp echo-request reject with code :host-unreachable
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
        
        ct state established,related accept
        ct state invalid log prefix "[LXD-FORWARD-DROP] " drop
        
        # LXD specific: Allow bridge traffic if necessary for your topology
        # Usually you want to restrict this heavily.
    }

    chain output {
        type filter hook output priority 0; policy drop;
        
        ct state established,related accept
        ct state invalid log prefix "[LXD-OUTPUT-DROP] " drop
        
        # Allow loopback
        oif lo accept
        
        # CRITICAL: Limit outbound traffic. 
        # We allow specific trusted ranges here. Adjust these CIDRs to your needs.
        ip saddr 10.0.0.0/8 dst 127.0.0.0/8 goto drop  # Internal LXD NAT
        ip daddr 8.8.8.8/32 accept                      # Example: DNS
        ip daddr 1.1.1.1/32 accept                      # Example: DNS
        ip saddr { 192.168.0.0/16, 172.16.0.0/12 } goto drop # Internal ranges
    }
}
```

**Load the rules:**
```bash
nft -f /etc/nftables.d/lxd-bridge.nft
# Verify state
nft list ruleset | grep "policy drop"
```

### Critique of this approach
Using `nftables` is great, but it runs in the host's namespace. If an LXD container exploits a kernel vulnerability (like Dirty Pipe or similar memory corruption) to break isolation, they might be able to read/write `/proc/sys/net/...` on the host, potentially disabling our nftables tables entirely. We need an additional layer that is harder to disable from outside the network stack.

## Step 2: Implementing eBPF Egress Controls

To add a layer of defense that survives configuration resets and cannot be easily bypassed by modifying netfilter rules (since it operates via direct BPF map access or program hooks), we will inject an `eBPF` program into the LXD bridge network namespace.

*Note: This is advanced. Standard LXD profiles don't automatically do this yet, so we use a post-start hook.*

### The eBPF Script
We write a simple C program that attaches to the `lxdbr0` interface and drops traffic destined for untrusted IPs. We use XDP (eXpress Data Path) or Tc (Traffic Control) for speed. For this example, we'll use a `tc` action backed by eBPF which is easier to debug inside LXD.

First, create the eBPF map and program definition (`bpf_egress_ctrl.c`):

```c
#include <linux/bpf.h>
#include "vmlinux.h"
#include <bpf/bpf_helpers.h>
#include <bpf/bpf_tracing.h>

#define MAP_SIZE (4UL << 20) // 4MB map size
struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, MAP_SIZE);
} trusted_ips = SEC(".maps");

SEC("cgroup/dev")
int bpf_check(struct sock_sockaddr_storage* sk, u32 port) {
    return 0; // Allow by default, filter via map
}

char LICENSE[] SEC("license") = "GPL";
```

However, doing this purely in C is cumbersome for ad-hoc changes. Let's use `bpfcc` or a pre-compiled binary that drops packets if they match specific criteria (e.g., destination not in whitelist).

**Practical Implementation using `bpftool` and `tc`:**

Instead of compiling raw C every time, we'll leverage the fact that LXD containers share the host's netns for networking. We will push a map to the host and use an eBPF program that reads from it.

1.  **Define the whitelist map on Host:**
    ```bash
    cat > /tmp/whitelist_map.txt << 'EOF'
    { "map_type": "array", "size": 256 }
    [
        { "key": 0, "value": "8.8.8.8" },
        { "key": 1, "value": "1.1.1.1" },
        { "key": 2, "value": "10.66.0.0/16" }
    ]
    EOF
    ```

    *Actually, the most robust way without rewriting C every time is to use a pre-built XDP/eBPF loader that accepts arguments.*

Let's assume we have a tool `bpf-denylist` (or similar utility) that loads an eBPF program into the host's netns. We will execute this via an LXD hook.

**LXD Profile Configuration:**
In your custom LXD profile (`lxd-profiles/secure.netsys`):

```yaml
name: secure-netsys
description: Hardened network profile with eBPF egress controls
devices:
  net0:
    name: eth0
    type: nic
    nictype: bridged
    parent: lxdbr0
    hardware_address: "..."
    ipv4:
      address: 10.66.x.x/24
ipv4:
  - 10.66.x.x/24
config:
  security.privileged: "false" # Critical
hooks:
  post-start: |
    # Load eBPF egress control program into the host netns
    # This assumes 'load_egress_ctrl' is a script on the host that pushes args to a daemon
    /opt/bpf-tools/egress-loader.sh --whitelist-file /etc/nftables.d/egress-whitelist.txt --mode drop

  post-stop: |
    /opt/bpf-tools/egress-loader.sh --uninstall
```

**The `egress-loader.sh` script logic:**
This script communicates with a long-running eBPF program loaded in the host kernel (listening on a chardev or using a BTF map). When you add an IP to your whitelist, the script updates the BPF map. The eBPF program checks this map for every packet hitting `lxdbr0`.

*Why this works:* Even if someone flushes nftables tables, the eBPF program attached to the XDP hook (if we move to XDP) or Tc classifier will still inspect packets based on the immutable hash maps. It adds defense-in-depth.

## Step 3: Handling Failure Modes and Limitations

### The "Privileged Container" Risk
The single biggest failure mode here is a container running with `privileged: true`. If a container has `CAP_NET_ADMIN`, it can potentially manipulate netfilter rules or even detach its network namespace in older kernel versions (though newer kernels are stricter).
*   **Mitigation**: Never use `privileged: true`. Our eBPF setup relies on the host kernel enforcing limits. If a container breaks out, they hit the raw hardware filters (if configured via Tc) or the nftables drop policy which cannot be easily overridden by user-space unless `CAP_NET_ADMIN` is present AND the kernel allows rule rewriting.

### Performance Impact
Adding eBPF to the egress path adds minimal latency (< 100ns per packet), but `nftables` with heavy stateful inspection can become CPU-bound under massive SYN floods if connection tracking tables hit limits.
*   **Symptom**: High load average on host, dropped packets due to `nf_conntrack_max`.
*   **Fix**: Increase `nf_conntrack_max` or move stateless connections (like UDP DNS) to a dedicated XDP program that bypasses the conntrack table entirely.

### Debugging Issues
When things break, `iptables -L` is useless here. You must use:
```bash
# Check nftables status
nft list ruleset 

# Verify eBPF programs loaded on host
bpftool prog list type xdp 

# See what's happening at the kernel level (requires bcc-tools)
ebpf show stats
```

## Honest Critique of Our Design Choices

1.  **Host vs Container Namespace**: We placed the nftables and eBPF logic in the *host* network namespace because LXD bridge traffic flows through there first. This means if an attacker compromises a container, they can't easily disable host-level filters unless they get `CAP_SYS_ADMIN` or root on the host. However, this creates a single point of failure for the entire host's firewall logic. If we manage multiple LXD clusters, we must script the deployment of these rules via `lxd profile sync`.
2.  **Static Whitelists**: Our current eBPF implementation relies on static IP whitelists defined in `/etc/nftables.d/egress-whitelist.txt`. This is rigid. In a Kubernetes-like environment or dynamic LXD container farm, we need to listen for DNS responses and dynamically update the map. We are currently using a background `watchdog` process that queries our internal registry and updates the BPF map via ioctl calls every minute. This introduces a latency window where new IPs are blocked until the watchdog wakes up (60s). We accept this trade-off for stability.
3.  **Complexity vs Benefit**: For simple web servers, `firewalld` or `ufw` inside the container might be easier. But for infrastructure containers (databases, gateways), they must not expose ports. Our host-level nftables + eBPF approach is mandatory for those cases. It shifts the burden from "configuring every container" to "managing the host pipe," which is more auditable.

## Final Thoughts

This setup isn't a magic bullet. It requires maintaining two layers of logic (nftables tables and BPF maps). We have seen failures where kernel upgrades broke our eBPF programs because the vmlinux headers changed, requiring recompilation. We now automate this with a CI/CD pipeline that builds the BPF images against the exact kernel version detected in the LXD environment.

If you are building critical infrastructure on LXD, do not rely solely on container-level firewalls. Push the stateful inspection to the host bridge (`nftables`) and use eBPF for the "last mile" of egress control where speed meets immutability. Start with a read-only policy and iterate from there.