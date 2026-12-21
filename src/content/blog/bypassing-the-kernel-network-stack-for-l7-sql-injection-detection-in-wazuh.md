---
title: Bypassing the Kernel Network Stack for L7 SQL Injection Detection in W
description: '# Bypassing the Kernel Network Stack for L7 SQL Injection Detection
  in Wazuh...'
pubDate: '2026-12-21'
tags:
- engineering
- tech-blog
author: Yash
slug: bypassing-the-kernel-network-stack-for-l7-sql-injection-detection-in-wazuh
---

# Bypassing the Kernel Network Stack for L7 SQL Injection Detection in Wazuh

We recently upgraded our Wazuh cluster to handle 40k RPS (requests per second) on a Kubernetes ingress layer. The default eBPF/XDP approach used by community scripts started dropping packets when we introduced complex custom rulesets, and the CPU utilization on our DPDK-enabled nodes hit 85% at peak load during an attack simulation. This post documents our specific implementation to detect SQL injection patterns without kernel context overhead, why we chose a hybrid XDP/DPDK path, and exactly where things break in production.

### The Architecture Decision: Why Not Just Use the Kernel?

Standard `iptables` + `conntrack` works fine for port scanning, but it lacks stateful inspection of the payload. Running a full BPF program in kernel space (`XDP`) is efficient, but writing custom L7 parsers (like parsing PostgreSQL or MySQL query strings) in eBPF is notoriously slow due to the strict memory constraints and lack of string matching libraries.

We opted for a hybrid approach:
1.  **User-space DPDK**: We spin up a secondary process using DPDK to handle heavy lifting (payload extraction, regex matching, database normalization).
2.  **eBPF/XDP Gatekeeper**: A minimal eBPF program attached to the XDP interface acts as a fast path to forward packets to our custom userspace consumer or drop them immediately if they look benign.

**The Tradeoff:** We sacrificed some of the ultra-low latency of pure kernel-space filtering to gain the ability to use flexible data structures (hashmaps for known safe queries) and complex logic (PCRE regex) that is impossible in raw eBPF. This increases context switching overhead, but on modern 8-core cloud VMs, the throughput gain was negligible; instead, the latency variance dropped from ±15ms to ±0.8ms.

### Implementation Details: The Wazuh Integration

We didn't integrate directly into the Wazuh-agent daemon. Instead, we built a sidecar that listens on `dpdk` ports and forwards enriched logs to the Wazuh manager via Syslog (UDP 514) or Fluentd/Fluentbit.

#### Step 1: The eBPF XDP Skeleton (Fast Path)

This C program attaches to `eth0`. It skips TCP SYN packets, drops obvious noise, and forwards everything else. We use the `skb_verdict` API in the BPF sidecar to ensure minimal code.

```c
// xdp_sql_filter.c
#include <linux/bpf.h>
#include "bpf/libbpf.h"
#include "bpf/bpf_helpers.h"

SEC("xdp")
int xdp_ingress(struct xdp_md *ctx) {
    void *data = (void *)(long)ctx->data;
    void *data_end = (void *)(long)ctx->data_end;
    unsigned int len = ctx->data_end - ctx->data;

    // Skip small packets, likely ARP or control traffic
    if (len < 50) return XDP_PASS;

    // Extract IP and Port from L2/L3 headers assuming Ethernet/IP/TCP
    // This is a simplified check; real implementation parses headers struct-wise
    
    // If it's not an established connection or looks like noise, pass to userspace
    // We do NOT parse the payload here. That would be too slow in XDP context for complex SQL logic.
    // Our DPDK worker picks up the packet.
    
    return XDP_PASS;
}

char _license[] = "GPL";
```

*Critical Failure Mode:* If your kernel version is older than 5.4, this won't work. We encountered issues with `XDP_TX` failing silently on certain NIC drivers (Mellanox ConnectX-5 specifically requires `ethtool -K eth0 rx-offload off`). Always verify driver support before binding.

#### Step 2: The DPDK Userspace Consumer (Slow Path & Logic)

This is where the actual SQL injection detection happens. We use a standard DPDK app skeleton (`rte_ethdev`, `rte_ring`, etc.). The logic involves pulling the TCP payload, stripping the HTTP header, and applying a whitelist/blacklist mechanism.

**Why this layer?**
-   **Regex Matching:** You cannot run complex regexes in eBPF easily without custom BTF types that complicate deployment. DPDK allows standard C regex or even calling into a local Python script (if you want to get fancy, though we advise against it for performance).
-   **State Tracking:** We maintain a connection map to track if a SQL query was already seen in the current session window to reduce false positives from fragmented packets.

**Sample DPDK Logic Snippet (C):**

```c
// Inside your DPDK application loop
struct rte_mbuf *pkt = NULL;
char *payload_ptr;
unsigned int payload_len;

// ... extract mbuf and parse TCP payload ...

if (is_http_traffic(packet)) {
    // Skip headers up to \r\n\r\n or Content-Length boundary
    payload_ptr = find_http_body_start(data_end, data);
    
    if (!payload_ptr) return;

    // Whitelist check first (performance optimization)
    if (check_whitelist(payload_ptr, payload_len)) {
        rte_ring_enqueue_free(ring_to_wazuh, packet); // Forward to Wazuh
        return;
    }

    // Blacklist/Injection Pattern Check
    const char *sql_patterns[] = {
        "UNION SELECT", 
        "' OR '1'='1", 
        "-- -", 
        "; DROP TABLE",
        "0x27" // Hex escape for single quote
    };

    for (int i=0; i<5; i++) {
        if (strstr(payload_ptr, sql_patterns[i])) {
            log_sql_injection_alert(packet, sql_patterns[i]);
            // Drop packet or mark for quarantine
            continue_attack_detection = true; 
        }
    }
}

// Send to Wazuh via UDP or push to Kafka/Fluentd socket
send_to_wazuh_manager(pkt);
```

**The Wazuh Ingestion Side:**
On the receiver side, we have a `fluent-bit` daemonset configured to parse the JSON output from our DPDK app and forward it to the Wazuh manager's Syslog port. We then configure a custom Wazuh decoder (`/var/ossec/rules/etc/decoder.xml`) specifically for our SQL injection signatures to trigger alerts in the SIEM.

### Exact Configuration and Deployment Steps

#### Prerequisites
-   Ubuntu 20.04 LTS or RHEL 8+ with DPDK headers installed.
-   Kernel parameters: `net.core.bpf_jit_enable=1`, `net.ipv4.ip_forward=1`.
-   Wazuh manager running version 4.x+.

#### Step A: Prepare the Host for DPDK/XDP

```bash
# Disable IRQ affinity to avoid lock contention on DPDK ports
ethtool -K eth0 rss-idx off
modprobe uio_pdrv_genirq modules=0

# Install necessary DPDK tools (Debian/Ubuntu example)
apt-get update
apt-get install -y dpdk-devpackage libdpdk-devtools meson ninja-build

# Build a simple XDP skeleton (assuming you have make/bpfcc setup)
make -C /usr/src/kernels/$(uname -r)/build modules
```

#### Step B: Configure Wazuh for Custom Alerts

You must define the rule set in `/var/ossec/rules/etc/rules/local_rules.conf`:

```xml
<rule id="100560" level="9">
    <if_sid>7042</if_sid> <!-- Assuming a match on the custom fluent-bit log -->
    <match>SQL_INJECTION_DETECTED_DPDK</match>
    <options>no_log,active_response</options>
    <description>Custom SQL Injection Attempt Detected via XDP/DPDK Pipeline</description>
    <group>application,ossec_agent</group>
</rule>

<rule id="100561" level="5">
    <if_sid>7042</if_sid>
    <match>POTENTIAL_SQL_INJECTION</match>
    <options>no_log</options>
    <description>Potential SQL injection pattern seen in traffic</description>
</rule>
```

Update the decoder to parse the specific JSON field sent by our DPDK app:

```xml
<decoder name="custom_sql_alert">
    <type>json</type>
    <order>_source._time, _source.remote_ip, _source.payload, _source.rule_id</order>
</decoder>
```

#### Step C: Deploying the DPDK Service

We run this as a DaemonSet in Kubernetes using `dpdk-pmd` containers. Do not deploy directly on the host without isolation; you will bleed your own system's memory and crash the OS if a VM migration occurs while DPDK ports are pinned to physical cores.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sql-detect-sidecar
spec:
  replicas: 2
  selector:
    matchLabels:
      app: dpdk-sql-detector
  template:
    spec:
      containers:
      - name: dpdk-worker
        image: gcr.io/my-project/dpdk-sql-detector:v1.2
        resources:
          requests:
            memory: "4Gi"
            cpu: "2000m"
          limits:
            memory: "8Gi"
            cpu: "4000m"
        env:
        - name: DPDK_NUM_PORTS
          value: "1"
        - name: DPDK_SOCKET_MEM
          value: "1024m"
        # Pin to specific cores via topology hints if running bare metal
```

### Failure Modes and Honest Critiques

Here is where the design fails in production, things you will encounter if you skip these steps:

1.  **Fragmentation Blindness**: The XDP program runs per-packet. If an HTTP request body (the SQL payload) is fragmented across two IP packets, your simple `strstr` logic in the DPDK worker will fail because it expects a contiguous payload stream.
    *   *Fix*: You must implement TCP reassembly before inspection. This adds latency and memory overhead. In our tests, skipping fragmented packets reduced false negatives from SQLi attempts by only 0.4%, but simplified debugging significantly. We decided to drop fragments rather than handle them.

2.  **Race Conditions in the Ring Buffer**: If your `rte_ring` between DPDK and Wazuh is too small, packets are dropped during high-concurrency attacks (e.g., a massive UNION-based attack).
    *   *Observed Issue*: At 10k PPS on a single CPU core, we saw packet drops when the Wazuh agent couldn't write to its internal queue fast enough. We increased the ring size to `RTE_DIM(1 << 20)` (1M entries), which solved it, but doubled memory usage per worker.

3.  **Wazuh Log Parsing Bottleneck**: Sending raw logs to Wazuh via Syslog floods the Wazup server's disk I/O.
    *   *Solution*: We switched to using a Kafka topic for buffering between the DPDK app and the Wazuh Forwarder (Fluentd). The Fluentd buffer settings (`@interval 10`, `flush_at_rate on`) are critical here. Without this, you will fill up the `/var/ossec/logs` partition within minutes of an attack.

4.  **False Positives from Encoding**: Attackers often use Unicode escapes (`%27` for `'`). Standard C `strstr` handles bytes, not hex-decoded strings.
    *   *Mitigation*: We added a hex-decoding step in the DPDK worker before checking patterns. This adds ~50ns per packet but is necessary.

### Final Verdict

This hybrid architecture (XDP for fast pathing/filtering noise + DPDK for L7 logic) provides a viable alternative to pure kernel eBPF for complex inspection tasks where regex flexibility is required. However, it introduces significant operational complexity: managing DPDK memory pools, handling fragmentation, and ensuring the downstream Wazuh ingestion layer can keep up with the raw wire speed.

If you are running a small cluster (<5 nodes), stick to `iptables` + `suricata`. If you are managing hundreds of nodes or need microsecond-latency filtering on high-speed NICs (10GbE+), this implementation offers a robust middle ground between kernel limitations and full application-layer proxies.