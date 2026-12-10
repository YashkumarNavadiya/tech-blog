---
title: 'Stop Talking to Yourself: Hardening a Home Lab with gRPC-Firewall (ftl'
description: '# Stop Talking to Yourself: Hardening a Home Lab with gRPC-Firewall
  (ftl)...'
pubDate: '2026-12-10'
tags:
- engineering
- tech-blog
author: Yash
slug: stop-talking-to-yourself-hardening-a-home-lab-with-grpc-firewall-ftl
---

# Stop Talking to Yourself: Hardening a Home Lab with gRPC-Firewall (ftl)

I spent three weeks building an internal API mesh for my home lab using gRPC. My initial architecture looked clean until I realized that every `net/http` service was just as open as the rest of my fleet, and frankly, more dangerous because they speak binary on port 50051 and bypass standard firewall rule parsers if not configured correctly.

I migrated from a raw Linux `ufw` setup to **gRPC-FTL** (Firewall Rules). This isn't some new cloud-native magic; it's actually just Go code that parses your protobuf definitions and generates equivalent iptables/nftables rules. It's a great idea in theory, but the reality of maintaining stateful connections and handling version mismatches between clients and servers is where things get messy. Here is the unvarnished truth about implementing this in a production-grade (or semi-production) home lab.

## The Architecture Reality Check

The premise is simple: you generate firewall rules from your `.proto` files. If Service A calls Service B, Service B's host allows inbound connections only on ports used by that specific interface definition.

**Pros:**
*   Zero false positives (rules literally match your API contract).
*   Self-documenting security posture. The firewall config is a mirror of your data schema.
*   Easy to onboard new services without touching `iptables` manually.

**Cons (The Honest Ones):**
*   **Fragility:** If you change a service port dynamically (e.g., container orchestration picks a random hostPort), the generated rules break immediately unless you pin ports or manage them carefully.
*   **Tooling Overhead:** You need a running Go environment to generate and validate rules before applying them. There is no "point-and-click" UI like there is in cloud consoles.
*   **No Magic Security:** It doesn't automatically add TLS termination or authentication. It only controls *ports*. If an attacker finds a non-gRPC port on the same host, they are still in.

## Implementation Walkthrough

I'm running Ubuntu 24.04 with Docker Compose and Portainer. I want Service A (`service-a`) to talk to Service B (`service-b`).

### Prerequisites

First, ensure you have the `grpcftl` CLI installed. I recommend installing it globally via Go or downloading the binary directly.

```bash
go install github.com/grpc-ecology/ftl/cmd/grpcftl@latest
# Verify installation
grpcftl version
```

### 1. Define Your Contract (.proto)

Keep your `.proto` files tight. Do not over-document internal implementation details that shouldn't be exposed publicly, even if they are internal to the lab.

```protobuf
// service-a.proto
syntax = "proto3";

package v1;

service AuthService {
  rpc Login(Request) returns (Response) {}
}

message Request { string username = 1; }
message Response { bool success = 1; }
```

### 2. Generate and Apply Rules Locally

Before touching the firewall, validate logic locally. This catches port conflicts early.

```bash
cd /path/to/lab/code

# Generate rules for all proto files in current directory
grpcftl generate --output-dir ./generated-rules

# Preview what would change (DRY run)
grep "ACCEPT" ./generated-rules/iptables-save.txt
```

Look at the output. Does it include ports 80/443? If you are serving static files alongside gRPC, you likely need to manually append those rules or adjust your docker-compose port mapping strategy.

### 3. Applying Rules to the System Firewall

I opted for `nftables` over `iptables` for a modern Linux distro because of the syntax cleanliness and built-in NAT handling. However, gRPC-FTL usually outputs `iptables-save` format.

```bash
# Flush existing rules (Be careful! This wipes your current firewall state)
sudo iptables -F

# Apply the generated rules
sudo iptables-restore < ./generated-rules/iptables-save.txt

# Save configuration to persist across reboots
sudo apt install iptables-persist # Or equivalent for your distro
sudo iptables-save > /etc/iptables/rules.v4
```

### 4. Handling the Docker/K8s Bridge Network Issue

This is where most people fail. If you run services in Docker, they usually bind to `0.0.0.0` on a random hostPort (e.g., `30051`). gRPC-FTL rules expect specific source IPs and ports.

**The Failure Mode:**
If your application starts with a different port than the one declared in your `.proto` comments or config, the firewall silently drops traffic. Since gRPC is verbose, you'll see "Connection refused" logs, but `tcpdump` will show packets hitting the DROP policy.

**The Fix:**
You must enforce static hostPorts in your docker-compose file for any service intended to receive external calls or internal mesh calls defined in the proto.

```yaml
# services/service-b.yml
ports:
  - "40051:40051" # Fixed port matching .proto definition
```

If you use random ports, gRPC-FTL is effectively useless for you unless you implement a dynamic registry scanner that updates rules on container start/stop events. I wrote a small bash script to automate this:

```bash
#!/bin/bash
# scan-for-open-grpc.sh
echo "Scanning host for open gRPC ports..."
OPEN_PORTS=$(sudo netstat -tulnp | grep ':50051\|:40051' | awk '{print $4}' | cut -d: -f2)

if [ "$OPEN_PORTS" ]; then
    echo "Updating firewall rules for detected ports: $OPEN_PORTS"
    # Inject logic here to regenerate and apply rules dynamically
fi
```

## Failure Modes and Debugging

### 1. The "Silent Drop"
When `iptables` is active and a rule drops traffic, standard curl or telnet commands return nothing. You get no error message, just timeout.
**Debug Step:** Use `tcpdump`.
```bash
sudo tcpdump -i any port 50051 -n
# Look for "flags [.] ack 4294967295" or lack of SYN response
```
If you see the packet arrive but no reply, check your `iptables` verbose logs (`-v`).

### 2. NAT and Internal Meshing
If Service A and Service B are on different Docker networks (or VMs behind a router), simple firewall rules might not suffice if the source IP changes due to network translation. gRPC-FTL rules generated by default often assume a flat network or specific internal IPs. If you have SNAT/DNAT happening, your generated rules will be overly restrictive or permissive depending on how you configured the input.

**Critique:** This tool assumes you control the host networking stack well. In complex homelabs with VLANs and multiple NICs, this tool can become a nightmare to maintain without deep knowledge of network namespaces.

### 3. TLS is Not Included
Do not expect gRPC-FTL to handle mTLS certificates. It only opens/closes ports. If you rely on this for security beyond port control, you are negligent. The generated rules will allow traffic on port 50051 regardless of whether the client presented a valid certificate or an MITM attack occurred at the proxy layer. Always place a TLS termination point (like `nftables` with IPtables helper modules or a sidecar proxy like Envoy) in front of this logic if encryption is a requirement.

## Final Thoughts on Maintenance

I found myself spending more time debugging port mapping inconsistencies in my docker-compose files than actually maintaining the firewall rules. The "self-healing" promise of gRPC-FTL only holds if your application deployment strategy guarantees consistent port assignments.

For a small home lab, generating rules from proto files is fantastic for learning and documentation—it forces you to think about network boundaries explicitly. But for stability, I ended up sticking to standard `ufw` or `firewalld` rules that mirror the `.proto` file manually in a CI pipeline step, rejecting dynamic rule changes generated on-the-fly unless strictly validated against a golden image.

The biggest lesson? **Don't let your security tool become a bottleneck.** If generating rules takes 5 minutes and breaks when you spin up a new container, it's not production-ready until that latency is solved. In a home lab, sometimes writing the `iptables` rules yourself with a clear comment referencing the proto file is faster and less brittle than wrestling with a code generator that demands perfect environment setup every time.