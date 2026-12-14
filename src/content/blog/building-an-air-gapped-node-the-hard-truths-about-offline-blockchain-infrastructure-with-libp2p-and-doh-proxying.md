---
title: 'Building an Air-Gapped Node: The Hard Truths About Offline Blockchain '
description: '# Building an Air-Gapped Node: The Hard Truths About Offline Blockchain
  Infrastructure with libp2p and DoH Proxying...'
pubDate: '2026-12-14'
tags:
- engineering
- tech-blog
author: Yash
slug: building-an-air-gapped-node-the-hard-truths-about-offline-blockchain-infrastructure-with-libp2p-and-doh-proxying
---

# Building an Air-Gapped Node: The Hard Truths About Offline Blockchain Infrastructure with libp2p and DoH Proxying

We often get asked how to build a node that is "offline" by default but can still sync or validate blocks when needed without exposing the private LAN directly to the open internet. The honest answer is: you don't do it the way the public documentation suggests. Standard setups try to keep the node online 24/7, relying on firewall rules to filter traffic. That's fine for most, but not for strict air-gapped or high-assurance environments where an active NAT traversal tool (like `libp2p`'s default Kademlia discovery or DNS resolver) is a liability.

Here is how we implemented an architecture that physically disconnects the node, syncs it via a trusted proxy tunnel when required, and uses DNS-over-HTTPS (DoH) to hide resolvers from local DNS leaks. This isn't theoretical; I've deployed variations of this for validator staking nodes in disconnected data centers.

## The Architecture: Why `libp2p` Needs Help Here

`libp2p` is amazing for peer discovery, but its default behavior includes automatic connection attempts to the DHT and public peers. In a strictly offline environment (physically unplugged from external networks), you want zero outbound traffic when the machine sleeps or is in maintenance mode.

The challenge: How do we re-enable connectivity *only* when explicitly authorized?
Solution: A hardware-enforced proxy chain. The node never has a direct route to the internet. It only connects to a specific, hardened jump host (bastion) via SSH or a custom tunnel. This jump host handles the heavy lifting of resolving DNS and connecting to public libp2p nodes.

### Why DNS-over-HTTPS (DoH)?
Standard recursive resolvers (like your ISP's or an internal `10.x.x.x` server) are known for privacy leaks. If you route queries through them, you might leak node metadata (IPs, timestamps, user-agents). DoH forces encryption of the DNS query itself. In our setup, the jump host runs a local DoH resolver (using `coredns-doh` or forwarding to Cloudflare/AdGuard), and the node's `libp2p` stack resolves names over this encrypted channel *through* the proxy tunnel.

## Implementation Notes

### 1. The Hardware and Network Topology
- **Target Machine**: RPi 4 (6GB) or similar x86 mini-PC.
- **Physical State**: No cable connected to a router that has public IP access. Connected only to an internal switch for local storage/backup, or truly air-gapped.
- **Jump Host**: A separate VM or machine with a single floating IP in your cloud/datacenter. This machine is the *only* egress point.
- **Protocol**: SSH tunnel + `masqnet` logic (custom script) or `socat` to forward specific ports.

### 2. Prerequisites on the Target Node
We assume the target node is running Debian/Ubuntu based (common for Go binaries). We need to ensure no default network manager tries to grab an IP address automatically until we plug it in.

```bash
# Edit /etc/netplan/01-netcfg.yaml or /etc/network/interfaces
# Set config to 'manual' so IP assignment only happens when cable is physically attached or via specific trigger script
networking:
    version: 2
    ethernets:
        enp0s31f6:
            dhcp4: no
            dhcp6: no
```

### 3. Installing and Configuring the Node Software (Geth/Ethereum as example)
We are using Geth with libp2p discovery disabled by default to prevent auto-discovery leaks until the proxy is active.

```bash
# Fetch latest stable release
wget https://gethstore.blob.core.windows.net/builds/geth-linux-amd64-1.10.26-e3c13b9.tar.gz -O geth.tgz
tar -xvzf geth.tgz --strip-components=1
mv geth /usr/local/bin/

# Create config directory
mkdir -p ~/ethereum_config

# Initialize genesis (skip this if you have a pre-downloaded chaindata)
geth init --datadir=~/ethereum_config/config/geth-keystore.json config.json
```

**Critical Config Edit (`config.json`)**:
We explicitly disable DNS discovery and public nodes until the proxy is ready. This prevents `libp2p` from trying to dial random IPs if a DNS leak occurs internally.

```json
{
  "nodekeyhex": "", 
  "http": false,
  "ws": false,
  "rpcapi": "eth,net,web3",
  "authrpc": {
    "enabled": true,
    "api": "eth,net,web3,txpool,debug",
    "timeout": "10s"
  },
  "maxpeers": 50, 
  "discovery": {
      "v4": false, 
      "v5": false 
  },
  "p2p": {
      "port": 30303,
      "bootnodes": "" 
  }
}
```
*Tradeoff Note*: By setting `discovery.v4` and `v5` to `false`, we rely entirely on the external bootstrap file or manual peer list. This is safer but harder to maintain. We manage our `ENR` (Ethereum Node Record) distribution via a private IPFS gateway accessible only through the jump host.

### 4. The Proxy Tunnel Setup (The "Wake Up" Mechanism)
This is where the real engineering happens. We create a persistent SSH tunnel from the Jump Host to the Target. This tunnel carries the DoH traffic and the specific libp2p ports.

On the **Jump Host**:
```bash
# Start a long-lived SSH session that forwards port 30303 (libp2p) and 8545/8546 (RPC)
ssh -N -L 30303:localhost:30303 -L 8545:localhost:8545 user@<target-ip>

# Or better, use a systemd timer to restart this tunnel if the connection drops
systemctl enable ssh-tunnel-proxy.service
```

On the **Target Node**:
When the admin decides it's time to sync (e.g., checking for an upgrade or validating a specific block range), they execute a command on the Jump Host. This command opens the SSH tunnel, effectively giving the target node a route to the internet *for that session*.

However, we need the `libp2p` agent to know it can dial peers. We inject the DoH config dynamically or configure the Go runtime via environment variables passed over the tunnel.

```bash
# On Target Node (via SSH session)
export COREDNS_DOH=https://1.1.1.1/dns-query
export DOH_PORT=443
# Ensure /etc/resolv.conf is updated to not leak queries elsewhere before libp2p initializes
echo "nameserver 127.0.0.1" > /etc/resolv.conf 
```

*Failure Mode Alert*: If `resolv.conf` points to a non-encrypted resolver, `libp2p` will try to use it for DHT discovery if you haven't explicitly configured the bootstrap list in the config file above. Always override `/etc/resolv.conf`.

### 5. Syncing via the Tunnel
Once the tunnel is established:

1.  Restart Geth inside the connected state.
2.  Use a local `ipfs` or `dns` resolver pointed at the jump host (or a hardened internal resolver) so that any DNS lookup for bootnodes goes through HTTPS.
3.  Monitor the logs. You should see libp2p attempting to connect to peers via the tunneled interface.

```bash
geth --datadir=~/ethereum_config/config geth \
     --rpc.allow-unencrypted-tcp=true \
     --allow-insecure-unlock=true \
     console &
```

## Critique of Our Design Choices

### Why not just use a firewall?
Firewalls are stateless or session-based at the packet level. They don't inherently prevent DNS leaks if the OS itself queries an insecure nameserver. We need *application-layer* isolation. The SSH tunnel provides both network isolation and a controlled path for encrypted DNS.

### The "Single Point of Failure" Reality
This entire setup relies on the Jump Host being up. If our cloud provider locks out our account or the jump host crashes, the node becomes permanently unreachable until we manually spin it back up. In production validator setups, we have automated failover scripts that re-provision a new Jump Host and attempt to reconnect via a different IP range if possible. For smaller setups, accept that manual intervention is required.

### Sync Speed Limitations
Syncing a full node through a 1Gbps SSH tunnel (limited by the jump host's egress) is fine for initial sync if bandwidth isn't the bottleneck. However, libp2p protocol overhead adds latency. If you are behind a congested proxy, peer handshakes will fail. We observe that limiting concurrent connections (`--maxpeers`) to 20-30 helps prevent the node from getting flooded by slow peers trying to use our limited tunnel capacity.

### Security Posture
We achieved "offline" by design rather than configuration. The node cannot accidentally update itself because it has no path to untrusted package repositories or P2P networks. All updates must be downloaded, verified (SHA-256), and transferred via the secure tunnel while in a known-good state.

## Final Thoughts

This approach trades convenience for security and data sovereignty. It requires more operational overhead (managing the jump host, ensuring SSH certs are valid, maintaining the tunnel scripts). If your threat model involves "accidental internet access," this is likely overkill compared to a standard VPS. But if you are dealing with sensitive data where any network packet could be an exfiltration vector, physically unplugging the node and using a trusted proxy chain with DoH is a robust pattern that has stood the test of time in high-security infrastructures.

Remember: Tools like `libp2p` are designed for openness. When you force them into a restricted environment, you must manually configure their defaults (disable discovery, hardcode resolvers) because they will try to break out of your constraints by default. Always read the config file before deploying.