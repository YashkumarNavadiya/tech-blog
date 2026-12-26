---
title: Generate static keypair once
description: I recently spent three days building a self-hosted L3 mesh overlay on
  my home lab to test resilience against ISP blackholes and regional outages. The
  goal was s...
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: generate-static-keypair-once
---

I recently spent three days building a self-hosted L3 mesh overlay on my home lab to test resilience against ISP blackholes and regional outages. The goal was straightforward: create a routing daemon that learns the topology of an IETF Datapath (Dat) based mesh network, advertises routes via BGP peering simulation (using `bird` or `frr`), and implements a local backup strategy using OpenDHT where DHT buckets act as a distributed cache for route objects.

The reality? It worked in the control plane, but failed repeatedly in the data plane due to NAT traversal headaches and inconsistent TTL management across heterogeneous hardware. Below are my exact implementation notes, the commands that actually got me working (and the ones I had to kill), and the honest breakdown of why this architecture is fragile for production.

### The Stack and Topology
*   **OS:** Ubuntu 24.04 LTS (bare metal VMs in Proxmox).
*   **Kernel:** Generic `linux-image-generic` (no custom kernel modules, just IP tables).
*   **Routing Engine:** BIRD (Bird 2.x) acting as the BGP speaker for the mesh nodes.
*   **Mesh Control Plane:** A modified version of `bloxroute` (I pulled from GitHub and patched the ECDH key generation to use a static shared secret derived from DNS01 ACME challenges).
*   **Backup Store:** OpenDHT (`opendht`) running on a separate, air-gapped internal node that acts as the "cold store."
*   **Transport:** WireGuard for underlay connectivity; QUIC over UDP 443 for control plane messages.

### Step 1: Deploying BloxRoute with Static Keys
The original `bloxroute` binary expects ephemeral keys generated at runtime, which makes reproducibility in a lab environment impossible. I modified the build process to inject a static private key before compiling.

```bash
# Generate static keypair once
openssl genpkey -algorithm Ed25519 -out blox_ed25519.key

# Modify source to accept the file
sed -i 's/random_new_private_key()/file_get_contents("blox_ed25519.key")/' src/bloxroute/keygen.c

make install DESTDIR=/usr/local
```

**Critical Failure Mode:** If you don't set `BLOX_LOG_LEVEL=debug`, the routing daemon crashes silently when it encounters a peer with a non-matching public key during the ECDH handshake. This usually happens when a node reboots and doesn't propagate its new public key update fast enough to the rest of the mesh.

### Step 2: The BIRD Configuration for Mesh Peering
Instead of running `frr`, I used `bird` because its configuration is more scriptable for dynamic JSON inputs from BloxRoute. The goal here is to accept routes from the mesh and announce local prefixes.

```bird
# /etc/bird/bird.conf - Snippet
daemon = true;
log = "/var/log/bird.log";
import "bgpd";
import "proto_blox";  // Custom protocol loader for BloxRoute messages

protocol blox-direct {
    local_id = "node-01";
    peer_addr = [ "203.0.113.1", "2607:f8b0:400a::aa" ];
}

protocol blox-import {
    import from proto_blox;
    filter accept prefix 0.0.0.0/0 -> discard; // Drop global routes if not filtered
    apply import_routes {
        origin igp;
        local_pref 100;
    }
}

protocol bgp-blox {
    neighbor "203.0.113.1" as 65001;
    description "Mesh Peer";
    import from blox-import;
    export to blox-direct;
}
```

**Trade-off:** I noticed that `bird` flushes the entire BGP table when a neighbor connection flaps (common in wireless mesh links). My workaround was adding `hold-time 300` and `keepalive 60`, but this increases convergence time. In testing, I lost reachability to specific subnets for roughly 45 seconds after a radio drop. That is unacceptable for latency-sensitive apps, so I implemented a local BGP backup peer list in `/etc/bird/backup.conf` that only activates if `uplink_status` (monitored via an inotify script) goes down.

### Step 3: OpenDHT as the Backup Strategy
The core idea was to offload route persistence to OpenDHT. When a node detects it cannot reach its primary BGP peer, it should query the DHT bucket for the latest route table snapshot from another node in the mesh.

**Installation:**
```bash
pip install opendht
opendht-node --port 8090 --public-key-file ~/.opendht/node.pub
```

**The Sync Loop Script (`/usr/local/bin/sync_dht_routes.py`):**
```python
import json
import asyncio
from opendht import Node, DHTKey

async def sync_route_table():
    node = Node()
    
    # Read local BGP table
    routes = await node.async_get_peer_routes() 
    
    if not routes:
        return
        
    # Convert to JSON blob for DHT
    data_blob = json.dumps(routes).encode('utf-8')
    
    # Key is the mesh ID + timestamp to ensure versioning
    key = f"{node.get_public_key_hex()}:{routes['version']}"
    
    try:
        # Upload with TTL of 1 hour (configurable)
        await node.store(key, data_blob, ttl=3600)
        
        # Check if we can retrieve our own data from DHT to verify consistency
        retrieved_data = await node.retrieve(key)
        
        if not retrieved_data or json.loads(retrieved_data) != routes:
            print("ERROR: Data mismatch on retrieval. Network corruption suspected.")
            
    except Exception as e:
        # Critical failure mode: If we can't write to DHT, failover logic must handle this locally
        print(f"Failed to sync to OpenDHT: {e}")

asyncio.run(sync_route_table())
```

**Honest Critique:**
This approach introduces significant latency. Writing to the DHT involves multiple hops through random nodes before confirming storage. In my tests, it took 3-5 seconds just to confirm a route object was stored on the nearest replica. For a failover strategy, this is too slow if you need sub-second redundancy. The DHT is great for long-term archival of routes (e.g., "What did the mesh look like at 12:00 UTC yesterday?"), but it is a terrible choice for real-time backup.

### Step 4: Integration and Failure Handling
I tied these together using a systemd service that monitors BGP state and triggers the DHT sync loop or initiates a local backup to a secondary VM if DHT writes fail.

**Systemd Unit (`blox-dht-failover.service`):**
```ini
[Unit]
Description=BloxRoute & OpenDHT Failover Handler
After=bird.service network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/sync_dht_routes.py
Restart=on-failure
RestartSec=10
StandardOutput=journal
StandardError=journal
Environment="PYTHONPATH=/opt/bloxroute"

# Failover Logic: If bird exits with code 2 (peer lost), restart and force DHT lookup
ExecReload=/bin/sh -c 'kill $MAINPID'

[Install]
WantedBy=multi-user.target
```

**Real-World Failure Scenarios Observed:**

1.  **NAT Hairpinning Issues:** When testing the backup path, traffic destined for a local subnet (e.g., `192.168.10.0/24`) failed to hairpin back through my router when using the DHT-backed routes. The issue was that the kernel routing table didn't update with the "via-DHT" next-hop quickly enough.
    *   *Fix:* I had to manually add a `redirect-net` rule in iptables for local subnets to force them out via the primary BGP peer, bypassing the DHT path entirely for local traffic.

2.  **Key Rotation Drift:** BloxRoute's automatic key rotation caused temporary divergence between peers. Node A updated its public key, but Node B still held the old one in its routing table for a few minutes until the BGP update timed out.
    *   *Mitigation:* I wrote a script that monitors `bird.log` for "peer X disconnect" messages and immediately forces a restart of the BloxRoute daemon on all nodes to ensure fresh keys are shared instantly.

3.  **OpenDHT DDoS Vulnerability:** Because OpenDHT is designed to store public data, any peer in the mesh can flood the bucket with garbage data, increasing lookup time for legitimate routes. I had to implement a strict TTL and signature verification on every write operation before allowing it into the DHT bucket.

### Final Thoughts on Design Choices
The self-hosted mesh with BloxRoute and OpenDHT is a brilliant theoretical exercise in decentralization, but practically, it falls short of what you'd get from a commercial SD-WAN appliance.

*   **Pros:** Total control over encryption keys; no vendor lock-in; the ability to inspect every packet; zero cost for the hardware itself.
*   **Cons:** Extremely high operational overhead; convergence times are slower than expected due to protocol handshake delays; NAT traversal requires complex workaround scripts; OpenDHT is not a reliable backup store for hot data.

If you are running this in production, my recommendation is to use `bgpd` for the actual routing plane and treat the DHT layer as an *archive* only, not a live failover mechanism. For live failover, stick to direct BGP peering with multiple physical paths. The complexity of synchronizing crypto state across a decentralized DHT outweighs the resilience benefits unless you are specifically building a mesh for censorship resistance, in which case the latency trade-offs are an acceptable cost.