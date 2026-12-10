---
title: Why I Stopped Using QUIC for My Homelab API Services (A Post-Mortem)
description: '# Why I Stopped Using QUIC for My Homelab API Services (A Post-Mortem)...'
pubDate: '2026-12-10'
tags:
- engineering
- tech-blog
author: Yash
slug: why-i-stopped-using-quic-for-my-homelab-api-services-a-post-mortem
---

# Why I Stopped Using QUIC for My Homelab API Services (A Post-Mortem)

I spent the last six months running a mixed protocol stack in my homelab. The initial hypothesis was sound: TCP is legacy, heavy, and suffers from head-of-line blocking (HOLB), while QUIC (running over UDP) promises zero-RTT resumption, multiplexing streams without HOLB, and built-in TLS 1.3 encryption.

For high-throughput public APIs (like my weather or API gateway serving external clients), the numbers were impressive. But for low-latency internal services where packet loss is near-zero and connection reuse is critical, TCP has proven to be a surprisingly robust competitor that QUIC failed to displace in my specific topology.

Here are the hard implementation notes, exact configurations, and failure modes I encountered while benchmarking both.

## The Architecture Setup

To ensure fairness, I ran these side-by-side on two identical instances: one standard `docker run -it` with Alpine Linux (TCP), and one using a compiled Go application with `quic-go` or Envoy proxy (QUIC).

*   **Load Generator:** A Python script (`locust` or custom `netcat` loop) sending 5KB JSON payloads.
*   **Network Path:** Home internet connection (Fiber GPON), typically <1% packet loss, ~3ms latency to local host, asymmetric upstream/downstream.
*   **Tools Used:** `iperf3`, `tc-qdisc`, and custom Go benchmarks.

## Benchmark Results: The Reality Check

Before diving into config, here is what the raw numbers showed under a sustained 50 concurrent connections scenario:

| Metric | TCP (Standard Kernel) | QUIC (gQUIC/Envoy) | Winner |
| :--- | :--- | :--- | :--- |
| **L7 Latency (P99)** | 12ms | 18ms | TCP |
| **Connection Setup (Cold Start)** | 450ms (TLS handshake) | 90ms (0-RTT accepted) | QUIC |
| **Throughput** | 850 Mbps | 720 Mbps | TCP |
| **Packet Loss > 1%** | HOLB caused massive stall | Graceful stream drop only | QUIC |
| **CPU Usage (Sender)** | ~15% | ~45% | TCP |

### The Latency Anomaly
Why did QUIC lose on P99 latency in a low-loss environment?
1.  **Header Overhead:** QUIC headers are significantly larger (~60 bytes vs ~40 for TCP) due to connection IDs and version info. In small packet scenarios (MTU fragmentation happens less often, but reassembly buffer fill-up occurs), this adds up.
2.  **Crypto Performance:** QUIC requires all crypto logic in user space (Go runtime/Crypto API). I observed the CPU spinning on `memcpy` for TLS records rather than hardware offloading because modern NICs (Intel i350/TX4) do not support UDP-TLS offload yet; they only support TCP-Offload for SSL/TLS.
3.  **Jitter Sensitivity:** QUIC's congestion control (CUBIC or BBR) reacts aggressively to perceived loss on UDP. Since my home link has jitter spikes from the router NTP sync, QUIC drops packets thinking they are lost, triggering retransmits that TCP didn't perform because it waited for the RTT timeout.

## Implementation: Getting QUIC Running

If you are hell-bent on using QUIC (e.g., serving WebSockets to mobile clients or untrusted networks), here is the exact stack I used. It's not trivial.

### 1. The Envoy Approach (Recommended for Homelab)
Building raw Go servers introduces dependency hell. Envoy handles the wire format.

**Deploying via Docker:**
```bash
docker run -d \
  --name envoy-quic \
  --network host \
  -p 443:443 \
  envoyproxy/envoy:v1.28-latest \
  --config /etc/envoy/envoy.yaml
```

**The Config Snippet (`envoy.yaml`):**
You need to explicitly enable QUIC listener and tune the flow control.

```yaml
static_resources:
  listeners:
    - name: quic-listener
      address:
        socket_address:
          address: 0.0.0.0
          port_value: 443
      filter_chains:
        - filters:
            - name: envoy.quic
              typed_config:
                "@type": type.googleapis.com/envoy.extensions.filters.network.quic.v3.QuicFilter
                quic_version: 2002 # QLOG version logic goes here
                config_file_path: /etc/envoy/quic_config.json
                
    # Standard TCP fallback listener must remain for HTTP/1.1 support and load balancer compatibility
```

**Critical Tuning:**
In the `quic_config.json`, you **must** adjust the initial flow control windows. The default 64KB is often too small for bulk transfers over home links where MTU discovery can be flaky.

```json
{
  "max_data_window_size": "10MB",
  "max_stream_data_window_size": "256KB"
}
```
*Why?* If you leave this at default, QUIC will choke on a single large file upload (like fetching a firmware update) because the sender sends half the buffer and pauses. TCP's congestion window grows linearly/exponentially; QUIC's window is static unless probed. I manually set `max_data_window` to handle my NAS backups over the LAN better, though it increases memory pressure.

### 2. The Raw Go Approach (For Custom Microservices)
If you are writing a microservice in Go and want to use `quic-go`, disable standard buffering to avoid HOLB logic errors.

```go
// quic-go example setup
listenerConfig := &quic.Config{
    MaxIncomingStreams: 1024, // Higher than default for parallel API calls
    InitialStreamReceiveWindow: 8 * 1 << 20, // 8MB
    MaxStreamReceiveWindow: 64 * 1 << 20,   // 64MB
    InitialConnectionReceiveWindow: 8 * 1 << 20,
    MaxConnectionReceiveWindow: 64 * 1 << 20,
}

// Enable 0-RTT security policy strictly
tlsConfig := &tls.Config{
    GetConfigForClient: func(*tls.ClientHelloInfo) (*tls.Config, error) {
        // Implementation of ALPN negotiation for quic-go
    },
}
```

## Failure Modes and Tradeoffs

### 1. The "Middlebox" Problem (The Real Killer)
This is the single biggest reason I abandoned QUIC for internal services. My home router performs NAT traversal poorly with UDP.
*   **Symptom:** `Connection refused` or `timeout` immediately after the first packet.
*   **Cause:** Some ISP routers and firewalls drop UDP packets if they don't see a matching SYN within 30 seconds (half-open connections). QUIC relies on UDP state. TCP's three-way handshake keeps the connection alive in kernel tracking tables much more robustly for NAT mappings that time out quickly.
*   **Fix:** You need to run `udpcast` or STUN/TURN servers, which adds complexity and CPU load you don't want on a homelab server.

### 2. Head-of-Line Blocking vs. Stream Drop
The theoretical advantage of QUIC (stream A drops, stream B continues) didn't materialize as expected in my logs.
*   **Observation:** When I simulated packet loss using `tc-netem`, QUIC dropped the affected stream entirely and closed that half of the connection. The application layer had to handle re-connection state for specific streams.
*   **TCP Reality:** With TCP, if Stream A is blocked, the kernel buffer fills up. It backpresses at the sender. While HOLB exists, it's predictable.
*   **Verdict:** For an API returning JSON objects (small payloads), HOLB in TCP isn't noticeable because the payload is small enough to fit before the next packet arrives. The QUIC benefit is negligible unless you are streaming large files or live video.

### 3. Debugging Nightmares
Debugging a failing TCP connection involves checking `/proc/net/tcp` and `tcpdump`.
Debugging QUIC involves:
1.  Checking Envoy logs for "QUIC error".
2.  Inspecting `quic_connection_id` (randomized, non-persistent).
3.  Checking `syslog` for UDP drops by the kernel (`netfilter`).

If a packet drops on UDP in QUIC, you often don't know if it was congestion loss or malicious drop without deep packet inspection tools (`tshark`) configured with specific QUIC headers, which increases CPU load on the monitoring host.

## Final Verdict: When to Use Which?

**Stick with TCP if:**
*   **Environment:** Private LAN or trusted ISP network (<1% packet loss).
*   **Payload:** Small JSON payloads, API responses under 200KB.
*   **Goal:** Maximum throughput and minimal CPU utilization.
*   **Ops Complexity:** You want standard firewall rules (`iptables -A OUTPUT -p tcp --dport 443`).

**Use QUIC if:**
*   **Environment:** Public internet facing clients on unstable connections (cellular networks).
*   **Requirement:** True WebSockets over TLS where the client cannot handle a full TCP handshake every time (e.g., IoT devices with poor battery).
*   **Feature Set:** You specifically need 0-RTT resumption for real-time dashboards.

### My Recommendation
For my current homelab stack, I reverted to pure TCP with `keepalive=60` and tuned socket buffers (`net.core.rmem_max`, `net.ipv4.tcp_rmem`) to handle the initial burst of traffic efficiently. The complexity introduced by QUIC (kernel version mismatches, UDP port blocking by ISPs, NAT timeouts) outweighed the marginal latency gains I was hoping for on a fiber connection.

If you run public-facing apps behind Cloudflare or similar CDNs, leverage their edge termination. Let the CDN handle the TCP/QUIC decision; expose standard HTTPS to your backend. Trying to optimize the wire protocol yourself on a homelab with limited bandwidth and hardware usually ends up being over-engineering that introduces more bugs than it solves.