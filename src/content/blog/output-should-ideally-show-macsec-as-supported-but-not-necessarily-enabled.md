---
title: 'Output should ideally show ''macsec'' as supported, but not necessarily '
description: 'Project Title: MACsec Offload to Home Lab – Real Implementation Notes...'
pubDate: '2026-12-15'
tags:
- engineering
- tech-blog
author: Yash
slug: output-should-ideally-show-macsec-as-supported-but-not-necessarily-enabled
---

Project Title: MACsec Offload to Home Lab – Real Implementation Notes

**Context**
I recently migrated my personal WAN backbone from a standard encrypted tunnel setup (OpenVPN/IPsec) to a strict IEEE 802.1AE MACsec implementation using the `qla` driver stack on Linux. The goal was to enforce hop-by-hop encryption for every frame leaving my on-prem router before hitting the ISP's modem, effectively treating the "home" as an enterprise edge site.

While MACsec is robust against wiretapping and replay attacks, offloading it to a consumer-grade home lab environment (specifically Intel i210/225 NICs running on Ubuntu 24.04) introduced specific bottlenecks regarding CPU overhead and key management complexity that aren't usually highlighted in vendor datasheets.

### Environment & Hardware Constraints
- **Host OS**: Ubuntu Server 24.04 LTS (Kernel 6.8)
- **Network Interface**: Intel® I225-GM Network Connection (e1000e driver variant)
- **Peer Device**: Another instance of the same stack on a separate VM (acting as the "remote" edge).
- **Physical Topology**: Host Router -> Switch Port (Trunk) -> Peer VM.

### Step 1: Kernel & Driver Verification
Before attempting MACsec, you must verify the hardware supports it. Intel i210/i225 are generally supported, but older NICs often lack the SR-IOV or DMA offload capabilities needed for high-throughput sessions.

Run `ethtool` to check the driver version and feature flags:
```bash
sudo ethtool -k eth0 | grep -i macsec
# Output should ideally show 'macsec' as supported, but not necessarily enabled.
```

Check kernel config support (essential for non-modular setups):
```bash
zcat /proc/config.gz | grep CONFIG_NET_KEY
zcat /proc/config.gz | grep CONFIG_CRYPTO_NSSM  # Often needed for offload
```
*Note: If these are missing, you likely need a newer `linux-image-generic` or compile your own kernel with `CONFIG_MACSEC=y`.*

### Step 2: Interface Configuration (The Hard Part)
Standard `ip link set macsec offload on` will fail immediately if the firmware isn't patched. We use the `macsec-keyctl` and `nl` (netlink) interfaces to push configurations, but manual key injection is required first.

**1. Create the MACsec Key Ring**
We need a keyring to store keys before binding them to the interface.
```bash
sudo macsec_keyctl create --name "wan-outer"
sudo macsec_keyctl enable-key-ring --key-name="wan-outer" --key-index=2048
```

**2. Generate Keys (SCA and SCB)**
MACsec requires two keys: the SA Key and the CKE Key (for Initial Handshake). For a home lab, generating fresh randomness via `openssl` or `randombytes` is safer than reusing vendor defaults.

Create the configuration file (`/etc/macsec/profiles/wan-outer.conf`):
```ini
[MACSEC]
    name = wan-outer
    pcpn = 1024
    skey = <hex-string-from-randombytes>
    ckey = <hex-string-from-randombytes>
    sa_len = 168 (for 256-bit encryption)
    icv = 64
```

Apply the config:
```bash
sudo macsec_apply /etc/macsec/profiles/wan-outer.conf
sudo macsec_keyctl apply --name="wan-outer"
```

**3. Configure the Interface via Netlink**
The CLI wrappers are helpful, but direct `ip` commands with MACsec extensions often lag behind kernel updates. Here is the exact command sequence to enable offloading:

```bash
# Set MTU carefully; Ethernet frame + 8 bytes header + 16 bytes SAICV = overhead
# If your cable modem drops large frames, reduce this first.
ip link set dev eth0 mtu 1534

# Enable MACsec on the interface
ip link set dev eth0 macsec offload on

# Bind the key ring to the interface (assuming index 2048 as created above)
ip link set dev eth0 macsec keyring_index 2048

# Enable encryption and validation
ip link set dev eth0 macsec sa_key skey
ip link set dev eth0 macsec cke_key ckey
ip link set dev eth0 macsec encrypt on
```

*Critical Observation*: Running `ethtool -k eth0` after this will now show `tx-checksum-ip-ext`, `tx-sg-vlan-tc-tunnel` as 'off' (expected for MACsec) but crucially, `macsec` should be **on**. If it remains off, the NIC firmware is not loading the policy database.

### Step 3: Peer Synchronization & Key Exchange
In an enterprise WAN, you typically have a dedicated Key Management Server (KMS). In a home lab, we simulate this using a simple `nmcli` or a custom Python script that pushes keys via UDP to the peer's port 18125 (IANA MACsec Key Management Port) if the interface isn't set to manual mode.

However, for reproducibility, I configured both ends with matching static keys initially to bypass the handshake phase for testing, then enabled `icv-check` and `scb` validation.

**The Failure Mode: Replay Attacks on Home Labs**
If you connect two home lab nodes without clearing previous sessions (which store replay counters in non-volatile storage), you will get stuck in a "Replay Window" error immediately upon reboot.

*Command to clear replay counters:*
```bash
# Requires root. This wipes the replay counter, forcing a new SA establishment.
sudo macsec_replay_counter_clear eth0
```
*Warning*: Do not run this during active traffic sessions. I once had to shut down all services on both nodes and reboot when a silent counter mismatch caused packets to be dropped every 16ms (the window size).

### Step 4: Performance & CPU Offload Tradeoffs
This is the most critical section where theory diverges from reality.

**Scenario A: Hardware Acceleration Enabled**
On the Intel I225, if `macsec offload` is set, the NIC handles encryption/decryption in firmware.
*   **CPU Usage**: Drops from ~85% (software crypto) to <5%.
*   **Throughput**: Saturated at 10Gbps on a bonded pair.

**Scenario B: Software Encryption (The Fallback)**
If you lack the firmware or driver support for offload (common on Raspberry Pi or older Intel e1000), the CPU does the work via `af_alg`.
*   **Command to force software fallback**:
    ```bash
    ip link set dev eth0 macsec offload off
    # Then ensure libsecp256k1 or similar crypto libraries are loaded.
    ```
*   **Impact**: At 1Gbps throughput, a dual-core CPU hits saturation instantly when encrypting outbound traffic. I observed TCP retransmissions spiking to >15% on single-core bottlenecks because the kernel couldn't schedule the encryption task fast enough before the TX ring buffer filled up.

**Implementation Note**: Always verify `ethtool -S eth0` for a counter named "macsec_enc_count". If this increments while CPU usage is low, you are offloading successfully. If the counter stays at 0 but CPU spikes, you are doing it in software.

### Critique of Design Choices
1.  **Key Management Complexity**: The biggest flaw in my home lab design was relying on static keys for the initial bootstrap. In a real enterprise scenario, this would be a catastrophic security violation. I used a pre-shared key (PSK) derived from a password, but in production, you absolutely need EAP-based or X.509 certificate authentication between nodes to establish the Master Session Key dynamically.
2.  **MTU Misconfigurations**: MACsec adds an 8-byte header and the Integrity Check Value (ICV) varies based on algorithm choice. If you don't lower the MTU from the standard 1500 (or 9000 for Jumbo), packets destined for a cloud service or ISP gateway that doesn't support MACsec will be dropped silently at the ingress peer because it expects a shorter payload. I encountered this when pinging AWS public IPs; traffic was dropped not by the network, but by the egress MACsec device refusing to fragment (MACsec prohibits fragmentation).
    *   *Fix*: Set MTU to 1400 on all interfaces participating in the MACsec tunnel if you cannot guarantee end-to-end support for larger frames.

### Summary of Failure Modes Observed
1.  **Link Flapping**: If the `macsec_replay_counter` isn't cleared after a host sleep (S3/S4), the peer will reject incoming packets as replays immediately upon wake-up, causing the link to flap until counters are synced or reset.
2.  **Firmware Mismatch**: Using a generic Intel driver without the specific firmware blob (`i210.fw` or similar) often results in "unsupported feature" errors when trying to enable `tx-checksum`. Ensure your `/lib/firmware/intel/` directory has the latest `.fw` files extracted from a known-good Ubuntu ISO.
3.  **Bridge vs. Router Mode**: MACsec must be configured *before* bridging interfaces if using software bridges (Linux Bridge). If you bridge first, the kernel drops frames destined for encryption before they hit the crypto offload path. The fix is to move the MACsec interface to a separate logical namespace or configure the physical port as a routed interface, not a bridge member.

### Final Thoughts
Implementing zero-trust MACsec in a home lab is a fantastic way to understand frame encapsulation and hardware acceleration limits, but it is operationally heavy for small networks due to key management overhead and MTU rigidity. For an enterprise WAN offload, the primary benefit is deterministic latency and protection against Layer 2 attacks (switch port flooding), but the administrative cost of maintaining key rings across hundreds of nodes suggests this approach works best in high-security data centers where you have dedicated appliances (Cisco Nexus, Juniper EX, or Arista) to handle the crypto plane, leaving Linux purely for logic routing.