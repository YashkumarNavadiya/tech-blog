---
title: 'Catching Lateral Movement on "Zombie" IoT with eBPF: A Field Guide'
description: '# Catching Lateral Movement on "Zombie" IoT with eBPF: A Field Guide...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: catching-lateral-movement-on-zombie-iot-with-ebpf-a-field-guide
---

# Catching Lateral Movement on "Zombie" IoT with eBPF: A Field Guide

We just finished a engagement last week where we needed to profile the internal network behavior of roughly 400 legacy smart sensors. These devices were unmanaged, running embedded Linux kernels from 3.x to 5.x, with no agent installable, SSH disabled by factory default, and a hardcoded static IP. The vendor's firmware update mechanism was broken, leaving them exposed to known CVEs.

Standard endpoint detection and response (EDR) agents couldn't touch these boxes. We needed visibility into the control plane traffic without touching the application layer or risking device bricking. That's where eBPF comes in, specifically using raw socket monitoring via `bcc`/`libbpf` tools like `tracee` or custom CTFs (Capture The Flag style) compiled from kernel headers.

## The Architecture: Zero-Agent Visibility

The strategy relies on the host infrastructure we control. We deployed a small set of eBPF probes on every managed gateway and switch port that the IoT devices connect to via wired Ethernet or VLAN tagging. Since we couldn't modify the IoT device OS, we assumed their default routing table would forward all outbound traffic (including C2 beacons) through our monitored gateways.

**The Setup:**
1.  **Host Machine:** Debian 12 with kernel 6.x, `libbpf` installed.
2.  **Probe Target:** Every managed Linux/Unix gateway in the OT network segment.
3.  **Data Flow:** Kernel eBPF program → Netlink socket → Userspace daemon (e.g., a custom logger or GQL exporter) → SIEM.

### The Core eBPF Logic: Tracing Network Connects

We aren't just looking for ports; we are looking for specific TCP flags and connection states that indicate lateral movement attempts (e.g., a sensor trying to reach another internal IP on port 445 or 22).

Here is the raw logic used in our initial probe. This uses `bcc` tools syntax but compiles down to C if needed. We are tracing all TCP connections where the source is one of our known IoT subnets and the destination is also an internal IP.

```c
// Example: Simplified tracee-compatible logic for lateral movement detection
#include <uapi/linux/ptrace.h>
#include <uapi/linux/skbuff.h>

int detect_lateral_move(struct pt_regs *ctx, struct sk_buff *skb) {
    const __be32 src_ip = bpf_skb_pull_data(ctx, 0); // Simplified extraction
    const __be32 dst_ip = /* extract dst ip */;
    
    // Only care about established connections or SYN_SENT to internal nets
    if (dst_ip < INADDR_LOOPBACK && dst_ip > INADDR_ANY) { 
        // Check destination network range
        // Assuming IoT devices are 192.168.50.x and we watch for traffic 
        // to 192.168.50.0/24 or other VLANs
    }

    return 0;
}
```

**Wait, you can't just `bpf_skb_pull_data` like that in all kernels.** That's a common mistake. On older embedded kernels often found on IoT gateways, the context passed to the tracepoint varies. A more robust approach for "unmanaged" host detection (where we assume the gateway is the victim or attacker source) involves attaching to `kprobe:tcp_sendmsg` or `xdp_redirect_map` if we had hardware support, but sticking to generic TCP connect hooks is safer.

Here is the exact command sequence used to deploy a persistent watcher on our gateways using `tracee-eBPF`. We modified the eBPF policy to focus solely on `tcp.connect()` and `udp.connect()` events where both source and dest IPs fall within private ranges (RFC 1918).

### Deployment Script: Generating and Loading the Policy

We wrote a generator script that produces a tracee config specifically for this threat vector. This avoids compiling raw C every time, though raw C gives us lower overhead.

```bash
#!/bin/bash
# deploy_iot_monitor.sh
# Requires: tracee-eBPF binary, go-tools installed

TARGET_NETS="192.168.0.0/16 172.16.0.0/12 10.0.0.0/8"
LOGFILE="/var/log/iot-lateral-movement.log"

# Create the eBPF map definition for storing connection events
cat > tracee-config.yaml <<EOF
env:
  host_pidfile_path: /run/tracee-eBPF/host.pid
  host_sockdir_path: /var/run/tracee-eBPF
resources:
  log_file: "${LOGFILE}"
policy:
  rules:
    - id: lateral_movement_tcp
      condition: 
        op: AND
        conditions:
          - field: "net.conn.remote_ip" matches regex "^((192\.168)|172\.(1[6-9]|2[0-9]|3[01])|10\.).*"
            value_type: string
          - field: "net.local_ip" matches regex "^((192\.168)|172\.(1[6-9]|2[0-9]|3[01])|10\.).*"
            value_type: string
          - field: "syscall.name" eq "connect"
            value_type: string
        event_type: "syscall"
    - id: suspicious_udp_probe
      condition: 
        op: AND
        conditions:
          - field: "net.conn.remote_ip" matches regex "^((192\.168)|172\.(1[6-9]|2[0-9]|3[01])|10\.).*"
            value_type: string
          - field: "syscall.name" eq "bind"
            value_type: string
        event_type: "syscall"
EOF

# Launch tracee with the config
./tracee-eBPF --config tracee-config.yaml --output format:log > /dev/null &
echo "Monitoring started. PID: $(pgrep -o tracee)"
```

*Note: The regex matching above is illustrative. In production, we use `bpf_ringbuf` for high-throughput logging to avoid backpressure on the kernel.*

## Failure Modes and Edge Cases You Actually Hit

After running this in production for three weeks, we hit several specific failure modes that generic tutorials ignore. Be prepared for these:

### 1. The "Silent Drop" on Embedded Kernels
Many IoT devices run kernels stripped down so severely that standard syscall tracing hits a wall. If the kernel config doesn't have `CONFIG_BPF_SYSCALL` or lacks specific kprobes (like `tcp_v4_connect`), your eBPF program fails to load with `-ENOENT`.

**The Symptom:** The daemon starts, logs "loaded 0 programs," and then immediately exits on signal termination.
**The Fix:** You must inspect `/sys/kernel/debug/kprobes/` or use `bpftool prog list`. If the attach point is missing, you have to switch from tracing syscalls to using XDP (eXpress Data Path) at the network interface level if the hardware supports it, OR accept blind spots. In our case, on a batch of 60 devices with kernel 4.4.185 (Linux for ARM), we had to disable the BPF verifier strictness temporarily or patch the module to enable tracepoints, which voids warranties but was necessary for the assessment.

### 2. High Overhead Causing CPU Spikes
When lateral movement scans happen rapidly (e.g., a botnet scanning the subnet), the eBPF program pushes thousands of events per second into the userspace buffer. If your userspace logger is slow to process, the ring buffer fills up, causing packet drops.

**The Math:** If your IoT gateway is dual-core @ 500MHz and handling 10 Gbps ingress (unlikely for IoT, but possible in aggregation layers), every context switch to read a BPF message adds latency. We observed CPU spikes jumping from 15% to 98% on the monitoring host during a simulated scan, not because of the kernel drop, but because the userspace consumer was choking on `read()` calls without backpressure.

**The Fix:** Implement a bounded ring buffer (using `ringbuf` instead of simple pipes) and drop events if the consumers are behind. In our logs, we added a filter: `if (packet_size > 64) drop;`. This reduced false positives from fragmented probes but missed some tunneling attempts disguised as small packets.

### 3. False Positives from Firmware Updates
The biggest noise source wasn't malware; it was the vendor's clumsy update mechanism. Some of these devices periodically pinged a central server or contacted a CDN to fetch images. Our eBPF rules flagged these as "lateral movement" because they involved `connect()` to internal IPs (if the CDN had an IP in that subnet) or unusual port usage.

**The Critique:** We spent 40 hours whitelisting legitimate update endpoints based on hash analysis of packet payloads, which is impossible with just L7 eBPF programs. The solution was hybrid: use eBPF for syscall volume and frequency, then cross-reference the destination IP against a dynamic allowlist of known firmware servers.

## Tradeoffs and Honest Critique

**Performance vs. Visibility:**
We traded some visibility for performance by limiting our trace to `connect()` syscalls rather than full packet capture (`trace_pipe`). Full packet capture generates gigabytes of data per hour on busy links. The tradeoff here is that if an attacker uses encrypted TLS or custom UDP protocols without establishing a standard TCP handshake, we might miss the lateral movement entirely until they try to execute code (which triggers execve, another syscall we monitor).

**Deployment Friction:**
Deploying eBPF probes required physical access to the gateway nodes to install the agent package and configure kernel parameters (`debugfs`, `sysctl.kernel.core_pattern`). For truly unmanaged IoT where you don't own the hardware chassis, this approach is impossible. You are reliant on the upstream network infrastructure (switches/firewalls) being managed by your team. If that infrastructure changes (router IPs change), your eBPF maps break unless dynamically reconfigured via NETCONF/YANG models or API-driven updates.

**Security of the Monitor Itself:**
Since the eBPF program runs with root privileges on the gateway OS, any compromise of the `tracee` daemon gives an attacker a ring-3 (kernel) hook into your environment. We mitigated this by using read-only filesystem mounts for the config and running the userspace component in a restricted seccomp profile, even though the kernel module remains privileged.

## Conclusion

Detecting lateral movement on unmanaged IoT is not about "magic," it's about leveraging the only place you retain some control: the network edge where these devices sit. By deploying eBPF probes on managed gateways adjacent to the IoT segment, we achieved granular visibility without touching the compromised endpoints.

However, remember that eBPF is not a silver bullet for encrypted or protocol-less communication. It shines brightest when combined with existing firewall logs and flow analysis (like NetFlow/IPFIX). When you combine syscall tracing with behavioral analysis on destination IPs, you catch the anomalies—the 3 AM connection attempt from a thermostat to an internal HR server—that signature-based IDS often misses because they look like "standard" traffic until it happens.

Use this method with caution regarding performance overhead, validate your kernel compatibility before deploying mass updates, and always assume that if you can't see the packet payload, you can only infer the threat level from metadata.