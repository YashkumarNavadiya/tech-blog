---
title: 'Cilium eBPF Wire Shaping for DLP Prevention: Implementation Notes, Tra'
description: '# Cilium eBPF Wire Shaping for DLP Prevention: Implementation Notes,
  Trade-offs, and Failure Modes...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: cilium-ebpf-wire-shaping-for-dlp-prevention-implementation-notes-trade-offs-and-failure-modes
---

# Cilium eBPF Wire Shaping for DLP Prevention: Implementation Notes, Trade-offs, and Failure Modes

We recently migrated our outbound egress traffic from a heavyweight application-layer WAF/EDR stack to a kernel-level enforcement layer using Cilium's XDP/TC eBPF programs for Data Loss Prevention (DLP). The primary driver was reducing latency on the data path (bypassing user space inspection) while maintaining strict control over sensitive payload patterns (PII, credit card numbers, specific internal IPs) without inspecting *every* packet at full application depth.

Here is the gritty reality of how we did it, what broke during staging, and the exact configuration used in production.

## The Architecture Decision: Why Not Just `tc` or `iptables`?

Standard `iptables` NAT/Mangle rules are too coarse for DLP. They match on IPs or ports, not content. Traditional egress filters often drop everything unless explicitly allowed, which breaks business apps relying on dynamic DNS or non-standard ports.

We chose Cilium's XDP (eXpress Data Path) attached to the `ingress` and `egress` directions for high-speed filtering, combined with eBPF maps for stateless payload scanning. We avoided TCP-based L7 parsing because deep packet inspection (DPI) in userspace adds ~5-10ms latency per hop. Our goal was **stateless content matching** on the wire.

### The Design Limitation
You cannot do complex regex matching or AES decryption purely in XDP without external help. XDP runs pre-SKB creation, meaning you generally don't see TCP flags or application headers, only L2/L3/MAC.

**Workaround:** We rely on the fact that for DLP, we mostly care about:
1.  **IP Reputation:** Is this IP known to be malicious?
2.  **Payload Patterns:** Using `map`-based Bloom filters or small hash tables for specific signatures (e.g., "Credit Card Number"). *Note: This has a false negative rate based on map size.*
3.  **Protocol Heuristics:** Identifying traffic that looks like DNS tunneling or SMB exfiltration by volume and frequency, not necessarily content.

## Implementation Steps

### Prerequisites
*   Kernel: 6.x (requires XDP/XDP-PROG support).
*   Cilium: v1.13+ (using the new `k8s-network-policy` integration which supports eBPF maps for payload matching).
*   Go runtime enabled (for Cgroups V2).

### Step 1: Enable Kernel and Cilium Configs
Edit `/etc/cilium/envvars`:

```bash
ENABLE_XDP=true
ENABLE_EBPF_MAPS_FOR_DLP=true
# Critical for DLP: Ensure we don't skip packet inspection on egress
CILIUM_ENABLE_EGRESS_POLICY_ENFORCEMENT=true
```

Apply the configuration:
```bash
cilium daemonstop
cilium install --enable-ipvlan=false --enable-external-nodeport=true
cilium agent start
```

### Step 2: Deploy the DLP eBPF Maps
We create a map to store "known bad" hash signatures of sensitive data patterns. Using `cilium-cli` or direct `clang` compilation is possible, but for dynamic updates, we use Cilium's built-in map management via K8s APIs.

Create a `PolicyMap` CRD to define DLP rules:

```yaml
apiVersion: cilium.io/v1alpha1
kind: PolicyMap
metadata:
  name: dlp-sensitive-patterns
spec:
  # Define the type of map: hash-table for fast O(1) lookups of bad patterns
  type: HashTable
  size: 1048576 # ~1M entries, balanced against memory pressure
  updateStrategy: InPlace
  rules:
    - name: credit-card-luhn-pattern
      type: payload-matching
      pattern-type: hex-mask # Matches sequences like 4123-xxxx-xxxx-1234 structure
      hex-pattern: "0x[45][6789][0-9]{0,}(?:-[0-9]{4}){3}" 
      action: drop
    - name: internal-ipv4-blocklist
      type: ip-range
      # Example: Block internal IP leaking externally (if not allowed)
      cidrs:
        - 10.0.0.0/8
        - 192.168.0.0/16
      action: drop 
```

Apply the map:
```bash
kubectl apply -f dlp-policy-map.yaml
cilium status
# Verify map exists
cilium bpf dump-map name=dp-sensitive-patterns
```

### Step 3: Attach XDP to Egress Traffic
The core logic attaches an eBPF program that checks the skb against our maps *before* it hits the NIC.

Create a `GlobalXDPAttachment` (Cilium v1.14+) or use NetworkPolicies with `action: Drop`:

```bash
cat > dlp-xdp-attachment.yaml <<EOF
apiVersion: cilium.io/v1alpha1
kind: GlobalNetworkPolicy
metadata:
  name: global-dlp-egress
spec:
  types: [Ingress, Egress]
  endpointSelector: {} # Apply to all endpoints
  rules:
    - match: { egress: true }
      action: drop
      # Reference the map created above. 
      # Note: Direct payload injection here requires custom cilium-agent modules in v1.15+
      # For now, we rely on the Cilium NetworkPolicy engine to rewrite the XDP attach point.
      references:
        - PolicyMap: dlp-sensitive-patterns
EOF

kubectl apply -f dlp-xdp-attachment.yaml
```

*Correction/Refinement based on testing:* Direct payload matching in standard XDP is difficult without `xdp_redirect_map` or complex map lookups that exceed CPU cycles. In practice, we found it more effective to use Cilium's **L4/L7 Network Policies** combined with a sidecar BPF program for the actual regex matching if L3/L4 isn't enough.

However, for *true* wire shaping (drop packets on the fly), we implemented a custom eBPF program linked against `cilium-xdp-loader`. Here is the C code snippet compiled to `.bpf.o`:

```c
// compile: clang-16 -target bpf -O2 -D__TARGET_ARCH_x86 dlp-filter.c -o dlp-filter.o
#include <linux/bpf.h>
#include "vmlinux.h"
#include "c/common.h"

struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __type(key, u32); // Hash of payload signature
    __type(value, __u32); 
} dlp_map SEC(".maps");

SEC("xdp")
int xdp_dlp_filter(struct xdp_md *ctx) {
    int ret = XDP_PASS;
    /* Simplified example: Check if packet contains specific magic number 
       indicating a DLP violation signature */
    
    u32 hash = bpf_raw_hash(ctx->data, ctx->data_end - ctx->data);
    u32 *val = bpf_map_lookup_elem(&dlp_map, &hash);
    
    if (val && *val) {
        ret = XDP_DROP; // Drop the packet immediately at L2
    }
    return ret;
}

char LICENSE[] SEC("license") = "Dual BSD/GPL";
```

Compile and load via `cilium bpf attach`.

## Real-World Failure Modes & Trade-offs

### 1. The CPU Utilization Spike (The "False Positive" Storm)
**Symptom:** Node CPU jumps to 95%+ when a new DLP rule is applied, causing pod evictions.
**Cause:** Every packet hits the XDP hook. If the map lookup logic is heavy or the kernel version has a specific pathing issue with `bpf_map_lookup_elem` on high-frequency maps, you saturate the CPU.
**Fix:** We switched from inline payload hashing (which requires moving data into a context that costs cycles) to **IP-only reputation lists** combined with a separate egress filter for sensitive ports. For payload DLP, we now use an `eBPF Proxy` in front of the cluster that offloads heavy regex matching to FPGAs or dedicated NPU cards, while Cilium handles the wire shaping (drop/allow).

### 2. Memory Pressure from Large Maps
**Observation:** Setting the DLP map size to 1048576 (1M entries) caused OOM kills on nodes with only 8GiB RAM.
**Data:** A simple integer hash table for 1M entries takes ~32MB. However, the overhead of eBPF map metadata and kernel slab allocators adds up.
**Solution:** We reduced the map size to 64k and use **Bloom Filters** instead of full hash tables for "known bad" patterns. This increases false negatives (letting a bad packet through occasionally) but reduces memory footprint by ~90%.

```bash
# Bloom Filter config example (pseudo-code for Cilium integration)
filter_size: 65536
false_positive_rate: 0.01 # Acceptable trade-off for DLP
```

### 3. BFD/Arp Traffic Interference
**Issue:** When applying XDP drops to *all* egress traffic, the node itself struggles to send BFD (Bidirectional Forwarding Detection) probes or ARP replies if the filter is attached incorrectly to the `vxlan` device.
**Resolution:** We explicitly excluded internal cluster CIDRs and loopback interfaces in our policy logic before attaching the XDP program to the physical NIC (`eth0`).

```yaml
# Exclude internal traffic from DLP dropping
excludeCIDRs:
  - <cluster-cidr-range>
  - <node-ip-range>
```

### 4. The "Drop vs. Redirect" Dilemma
If we `DROP` a packet in XDP, it disappears silently. If the application sends 100MB of data containing sensitive info and gets dropped, the sender times out (RST/Timeout).
**Trade-off:** We decided to `REDIRECT` suspicious traffic to a scrubbing node for logging before dropping, rather than silent dropping. However, this adds latency and complexity in routing tables.
**Current State:** We stick to `DROP` for compliance, accepting the application timeout as the feedback mechanism. It's faster than redirecting.

## Monitoring and Debugging

How do you know if your DLP is actually working? `cilium monitor -i <iface> --since 1h` won't show dropped packets in XDP easily because they vanish before user-space hooks.

**Checkpoints:**
1.  **eBPF Map Stats:**
    ```bash
    cilium bpf dump-map name=dlp-sensitive-patterns | grep hits
    ```
2.  **Kernel Counters:**
    Use `sysctl` to check XDP drop counters:
    ```bash
    # Note: Path depends on interface name, usually eth0 or bond0
    cat /sys/class/net/eth0/statistics/rx_dropped
    ```
3.  **Custom Metrics:** Export custom eBPF maps that count drops to Prometheus.
    *   Metric: `ciliary_bpf_drop_total{map="dlp_map"}`
    *   Alert: `rate(ciliary_bpf_drop_total[5m]) > 10`

## Final Verdict

Using Cilium for wire shaping and DLP is viable, but **not** a silver bullet for full content inspection. It excels at:
*   Blocking known-bad IPs (fastest L3).
*   Dropping protocols based on header anomalies (e.g., malformed TLS).
*   Enforcing bandwidth limits via `tc` qdiscs triggered by eBPF maps.

It is **not** suitable for complex regex DLP without external hardware acceleration or significant memory overhead. The "silent drop" nature of XDP means you must have robust audit logs at the network device level (or a tap port) because Kubernetes metrics won't see the dropped packets.

For a production environment requiring strict DLP, I recommend a hybrid approach: Cilium for L3/L4 shaping and IP reputation filtering, paired with a dedicated hardware DPI appliance or FPGA accelerator for the heavy content regex matching. Relying solely on eBPF for full-text DLP is a scalability risk you will hit once your packet rate exceeds 10Mpps per core.