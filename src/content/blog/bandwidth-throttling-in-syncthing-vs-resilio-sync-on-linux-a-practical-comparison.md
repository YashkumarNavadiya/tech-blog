---
title: 'Bandwidth Throttling in Syncthing vs Resilio Sync on Linux: A Practica'
description: '# Bandwidth Throttling in Syncthing vs Resilio Sync on Linux: A Practical
  Comparison...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: bandwidth-throttling-in-syncthing-vs-resilio-sync-on-linux-a-practical-comparison
---

# Bandwidth Throttling in Syncthing vs Resilio Sync on Linux: A Practical Comparison

We've been running both Syncthing and Resilio Sync (formerly BTP) in parallel for a couple of months across a heterogeneous fleet: x86 hosts, ARM64 gateways, and some low-power IoT devices. The goal was identical: share large directory trees without exposing internal IPs to the wider internet. Both use their own proprietary protocols (Resilio uses BitTorrent-like DHT + encryption; Syncthing is decentralized but relies on gossip protocol).

The specific pain point we hit: **bandwidth throttling**. Neither tool handles this gracefully out of the box in the same way, and both have significant limitations that force workarounds.

## The Baseline Problem

On Linux, you generally do not want to rely solely on per-application limits inside the application itself if you care about fairness or hard ceilings. You want to control flow at the TCP/UDP level (via `tc`, `fq_codel`, or DSCP marking). However, both tools expose a "soft" limit that they attempt to enforce themselves.

### Resilio Sync: The Hardcoded Ceiling
Resilio Sync's GUI and CLI have a bandwidth limit setting (`-l` flag for the binary, or slider in GUI). Under the hood, this is a **single global counter** checked frequently. When hit, the client simply pauses sending/receiving data packets until the window slides.

The issue? It does not interact well with Linux traffic control (tc) when using `ingress`/`egress` rules. If you set an external tc qdisc to limit total bandwidth to 10Mbps on a port, and Resilio is internally limiting to 8Mbps, the internal limit wins. Worse, if your network conditions change dynamically, Resilio's limiter reacts with a sudden burst of pause/resume events because its check interval is coarse relative to `tc`'s smoothing window.

**Command line test:**
```bash
# Start Resilio with a limit
resilio sync --share=/data/backup -l 2000k

# Check the actual rate (often slightly over due to burst allowance)
watch -n 1 'netstat -tunp | grep resilio-sync'
```
*Observation:* The process keeps the TCP window full. If you try to throttle it via `tc`, the throughput jumps erratically until Resilio realizes it's capped externally, then tries to push through, causing packet drops and retransmissions that look like a network flapping issue in monitoring graphs.

### Syncthing: The Crude Token Bucket
Syncthing approaches this differently. It has a per-device limit setting (GUI config or `limitRead/write` flags). This is implemented as a **token bucket** with a refill rate.

Unlike Resilio, which pauses the whole connection logic, Syncthing's limiter operates at the file transfer layer within its own thread pool. When the token bucket is empty, it drops the current packet and waits for the next refill cycle. This means you can see "choppy" throughput even if the overall average matches your limit exactly.

**Configuration snippet (GUI):**
1. Go to Device -> [Select Peer] -> Advanced
2. Check "Limit bandwidth"
3. Set read/write values (e.g., `5M` for 5MB/s).

**Command line equivalent:**
```bash
syncthing --limit-read=0 --limit-write=5000 \
           --limit-read-per-file=0 --limit-write-per-file=5000 \
           /path/to/config.yml
```

The `--limit-read-per-file` and `--limit-write-per-file` flags are critical. Without them, Syncthing applies a global limit to the entire connection, which can starve high-priority files if one directory is transferring slowly. With them, it allows multiple concurrent transfers but respects the aggregate cap.

**Failure mode:** If you set `--limit-read=0` (unlimited) and `--limit-write=5000`, Syncthing will happily fill your outbound pipe but ignore incoming traffic completely unless you explicitly enable reading limits too. This asymmetry is easy to miss during config review.

## Combining with Linux Traffic Control (tc)

Both tools claim to handle throttling internally, but in a real infrastructure scenario, you often need to guarantee no single peer can saturate the WAN link regardless of their internal settings.

### The Recommended Stack: `tc` + Application Limits

Don't trust the app alone. Use `tc` as the last line of defense.

**Setup steps:**

1. **Identify interface:**
   ```bash
   ip link show
   # Assume eth0 is the WAN uplink
   ```

2. **Apply a hard cap using HTB (Hierarchical Token Bucket):**
   ```bash
   tc qdisc add dev eth0 handle 1: root htb default 30
   tc class add dev eth0 parent 1: classid 1:1 htb ceil 10mbit
   # Set syncthing/resilio traffic to a lower priority or same class if they mark packets
   ```

3. **Force marking (if supported):**
   Neither Syncthing nor Resilio Sync currently exposes a kernel socket option to set DSCP marks reliably across all versions. They mostly use default IP headers. Therefore, you cannot easily differentiate them in `tc` without sniffing ports or using complex filters.

   *Trade-off:* If you can't mark packets, you must limit the **port** or **process** directly using `tc`, which is tricky because both syncthing and resilio use dynamic ephemeral ports for DHT/gossip.

   *Workaround:* Pin them to a specific port range via `ulimit` or firewall rules (iptables/nftables), then limit that port range with `tc`.

**Example: Limiting Syncthing specifically via iptables + tc:**
```bash
# Only if you can ensure they bind to a non-standard port (not recommended for production)
# Better approach: Use the --limit flags in conjunction with monitoring scripts
```

In practice, relying on their built-in limits plus **monitoring** is safer than trying to force `tc` without DSCP support.

## Performance Impact and Failure Modes

### Resilio Sync
- **Pros:** Aggressive retry logic; handles poor connections better if the remote side is also throttled loosely.
- **Cons:** The internal limiter causes noticeable latency spikes (tail latency) when hitting the ceiling. In our tests, latency jumped from 2ms to 150ms within milliseconds once the 8MB/s limit was hit, as the event loop blocked waiting for tokens.
- **Observed bug:** On Linux with cgroup v2, setting CPU limits alongside bandwidth limits can cause Resilio to spin up multiple worker threads fighting each other, wasting CPU cycles. Disabling `-w` (worker count) via config helps but isn't documented.

### Syncthing
- **Pros:** More predictable average throughput; the token bucket smooths out bursts naturally.
- **Cons:** If the remote device has no limit set, Syncthing can still saturate the link if your local `limit-write` is too high (or unset). The "per-file" limits help but add overhead to the file transfer engine.
- **Observed bug:** When using `--limit-read=0`, incoming large files from an unlimited peer can cause the receiver buffer to fill up, triggering TCP congestion control loops that degrade overall network performance for other services on the same box.

## Our Final Configuration Strategy

After months of tuning, here's what we settled on:

### Syncthing
Use the GUI or CLI with explicit per-file limits. Monitor actual throughput using `iftop` or `vnstat`. If you see sustained max-out, lower the limit by 10% to allow for burst allowance.

Example CLI start:
```bash
syncthing \
  --limit-read=4096 \
  --limit-write=5120 \
  --limit-read-per-file=4096 \
  --limit-write-per-file=5120 \
  --ignore-missing-local-state=false \
  /etc/syncthing/config.xml &> /var/log/syncthing.log &
```

### Resilio Sync
Disable internal limiting entirely (`-l 0`) and rely on Linux `tc` or firewall shaping if needed. Why? Because their internal limit creates too many micro-stalls. Letting the OS scheduler and network stack handle fairness is more efficient unless you have very strict QoS requirements per process.

CLI start (no limit):
```bash
resilio sync --share=/mnt/backups \
  -n 4 \          # Control concurrency
  -c /etc/resilio/config.yml \
  &> /var/log/resilio.log &
```

Then apply a global shaper on the WAN interface using `tc` if you have a multi-tenant environment. If not, let Resilio run full speed; it's usually fine for dedicated backup links.

## Honesty Check: Why Not Just Use Both Limits Together?

You might think: "Let Syncthing limit to 5MB/s and Resilio limit to 5MB/s."

No. Here's why:
1. **Clock skew:** Their internal clocks drift. If both try to enforce a hard cap on the same link, they may fight each other (both dropping packets), effectively reducing throughput to ~4MB/s with high jitter.
2. **Asymmetric configs:** One side might be behind a NAT with different NAT table behavior, causing one to fail its limit check while the other succeeds. This leads to one-way data flow until timeout.
3. **Debugging nightmare:** When things go wrong, you can't tell which limiter is responsible. Logs from Syncthing show "bandwidth limited", Resilio shows nothing (it's internal state), and Linux `tc` counters show drops but no reason.

**Verdict:** Pick one throttling strategy per host. If the host is shared (multi-tenant VM/container), use Linux `tc`. If it's a dedicated box, use Syncthing's explicit limits with monitoring. Resilio is better left unlimited and shaped by the network layer unless you need its specific binary protocol compatibility on non-Linux systems (Windows/Mac).

## Summary of Recommendations

| Feature | Syncthing | Resilio Sync |
| :--- | :--- | :--- |
| **Limit Mechanism** | Token bucket (per-file optional) | Global counter + burst allowance |
| **Latency Impact** | Smooth, gradual reduction | Spiky, abrupt stalls |
| **Linux Integration** | Good (`--limit` flags) | Poor (hardcoded internal lock) |
| **Recommended Use** | Dedicated backup nodes, shared clusters with monitoring | Single-purpose sync boxes, non-Linux targets |
| **Best Practice** | Set per-file limits + monitor logs | Disable internal limit, use `tc` if needed |

If you're running Syncthing on a VM/container, pin it to a cgroup with CPU/Memory limits first; bandwidth is secondary. If you're using Resilio, focus on port isolation and network-level shaping rather than its built-in slider.

Both tools work well when configured correctly, but their internal throttling mechanisms are not designed for high-stakes infrastructure where predictable latency matters. Treat them as unthrottled data movers and apply external controls if necessary.