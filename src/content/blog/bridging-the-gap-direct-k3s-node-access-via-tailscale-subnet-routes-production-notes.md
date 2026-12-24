---
title: 'Bridging the Gap: Direct K3s Node Access via Tailscale Subnet Routes ('
description: '# Bridging the Gap: Direct K3s Node Access via Tailscale Subnet Routes
  (Production Notes)...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: bridging-the-gap-direct-k3s-node-access-via-tailscale-subnet-routes-production-notes
---

# Bridging the Gap: Direct K3s Node Access via Tailscale Subnet Routes (Production Notes)

We recently needed to bypass our public load balancer's strict ACLs to debug a stateful application running directly on K3s worker nodes. The architecture required accessing `http://<node-internal-ip>:8080` from an external developer machine without opening direct inbound ports on the cluster nodes or the LB.

Standard NAT traversal failed immediately (port exhaustion), and opening 61000+ ephemeral ports in the firewall was a "no-go" for our security posture. The solution we settled on is **Tailscale with Subnet Routes**. This allows us to advertise the entire K3s node subnet as an exit point, forcing external Tailscale clients to route traffic through the cluster's public gateway.

Below are the exact steps, configurations, and the hard truths about what breaks when you do this in production.

---

## Architecture Overview

The topology is simple but tricky:
1.  **Tailscale Node**: Running on a dedicated VM or one of your existing workers, acting as the Tailscale subnet router.
2.  **K3s Cluster**: Hosted behind NAT (usually `eth0`), with an internal network block (e.g., `10.42.0.0/16`).
3.  **Public Gateway**: A VM or cloud instance that has public IP connectivity, handles the K3s API server (`:6443`) and CNI traffic (`:61000`), and runs a Tailscale client with `AdvertiseRoutes`.
4.  **External Clients**: Connect via Tailscale to get IPs in the `ts.net` namespace.

**The Logic:**
When an external client connects to your K3s cluster via Tailscale, their packet hits the Public Gateway first. Because we advertise the K3s subnet (`10.42.0.0/16`) as a route for that gateway, and because the gateway is a Tailscale router, the traffic is routed locally onto the bridge where your actual worker nodes live.

## Prerequisites & Security Context

*   **K3s Version**: Ensure you are on a version that supports standard node join tokens or kubeconfig.
*   **Network**: Your cluster network (e.g., `10.42.0.0/16`) must be reachable from your Public Gateway via its underlying physical/virtual interface. If the gateway is also in a VPC, ensure route tables allow transit between the Tailscale interface and the K3s bridge.
*   **SELinux/AppArmor**: Tailscale often conflicts with strict SELinux policies. Expect to toggle `Permissive` mode or add specific booleans for `tailscaled`.

---

## Step 1: Configure K3s Nodes for IPv4 Connectivity

By default, many cloud providers assign dual-stack (IPv6 + IPv4) or rely on specific CNI IPAM plugins that reserve IPs. For this subnet-routed setup, we need predictable IPv4 routing.

On every node (Worker and Controller), ensure the kernel parameters allow forwarding and proper routing:

```bash
# Edit /etc/sysctl.d/99-tailscale-routing.conf
cat > /etc/sysctl.d/99-tailscale-routing.conf <<EOF
net.ipv4.ip_forward = 1
net.ipv4.conf.all.forwarding = 1
EOF

sysctl -p /etc/sysctl.d/99-tailscale-routing.conf
```

*Critique Note*: Do not enable this on the Tailscale interface itself (`tailscale0`) unless necessary. Routing should happen at the bridge level where your cluster traffic enters. We are leveraging Tailscale's routing daemon to push routes to the host kernel, then allowing those packets to traverse the physical bridge to reach the K3s nodes.

---

## Step 2: Deploy Tailscale on the "Subnet Router" (Public Gateway)

We will deploy `tailscaled` directly via a binary or systemd service on a machine that already has internet access and sits at the edge of your cluster network.

```bash
# Download latest binary
wget -O tailscale.tar.gz https://github.com/tailscale/tailscale/releases/download/v1.78.1/tailscale-1.78.1-linux-amd64.tgz
tar xzf tailscale.tar.gz
sudo mv tailscale /usr/local/bin/

# Create a systemd unit
cat > /etc/systemd/system/tailscaled-subnet.service <<EOF
[Unit]
Description=Tailscale with Subnet Routes for K3s
After=network-online.target

[Service]
ExecStart=/usr/local/bin/tailscale up --login-server=https://ts.net/api/v2beta/login \
  --accept-routes \
  --advertise-exit-node=false \
  --state=/var/lib/tailscale/state \
  --socket-mode=0600 \
  --tun=dev=tuns0

# IMPORTANT: Allow binding to the TUN interface correctly if using tun mode
# Or disable tun for routing-only setups if your kernel supports routing without tun:
Environment=TUN_DEVICE=tuns0

Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
EOF

systemctl enable tailscaled-subnet.service
systemctl start tailscaled-subnet.service

# Get the auth key from your Tailscale admin console or CLI
sudo /usr/local/bin/tailscale up --login-server=https://ts.net/api/v2beta/login <AUTH-KEY>
```

*Failure Mode Check*: If `tailscaled` starts but shows no routes advertised, check `journalctl -u tailscaled-subnet`. You will often see "no local route available for advertisement" if the physical interface (`eth0`) isn't routed correctly to the K3s subnet. **Fix**: Add a static route on the host kernel from `tailscale` network (not needed usually) or ensure your cloud VPC peering allows traffic from the Tailscale peer IP to the K3s subnet CIDR.

---

## Step 3: Advertise the K3s Subnet Route

This is the magic command that exposes your internal cluster network to Tailscale clients.

**⚠️ CRITICAL WARNING**: This opens your entire `/16` block (e.g., `10.42.0.0/16`). If you are using a large /16, this works but is less secure. For tighter security, advertise specific subnets if your CNI allows prefix delegation.

```bash
# Replace <YOUR-TS-NODE-IP> with the IP shown by 'tailscale status'
# Replace <K3S-SUBNET-CIDR> with your actual K3s node subnet (e.g., 10.42.0.0/16)

sudo /usr/local/bin/tailscale up \
  --login-server=https://ts.net/api/v2beta/login \
  <AUTH-KEY> \
  --advertise-routes=<K3S-SUBNET-CIDR> \
  --accept-routes \
  --allow-ping=true
```

*Implementation Detail*: Notice `--accept-routes`. If your external clients are also running Tailscale (which they should be), they might try to send traffic back. Accepting routes ensures bidirectional routing works seamlessly without the "split-horizon" issues seen in corporate environments with strict proxy servers.

---

## Step 4: Verify Routing and Connectivity

From an external machine (your laptop or a separate Tailscale device):

1.  **Check Tailscale Interface**:
    ```bash
    ip addr show tailscale0
    tailnet-up --list-routes
    ```
2.  **Trace the Path**:
    Use `tcpdump` on your subnet router to ensure packets from external IPs hit `tailscale0` and get forwarded to `eth0` (or whatever bridge hosts K3s).

    ```bash
    # On the subnet router
    tcpdump -i tailscale0 -n host <external-ip> and port 8080
    ```

3.  **Test Port 6443 (API Server)**:
    This is usually the hardest to get right due to CNI NAT or firewall egress rules on the cluster nodes themselves.

    ```bash
    curl -k https://<tailscale-peer-ip>:6443/
    ```

*Honest Critique*: You will frequently find that while `curl` works, `kubectl` from the outside might fail because your CNI (like Calico or Flannel) is performing source NAT on node ports. If you see connection resets on high-numbered ports, check your K3s nodes' `/proc/net/ip_route`.

**The "Gotcha"**: Some CNIs (like Cilium with eBPF policy) will silently drop traffic if the source IP isn't whitelisted in their `NetworkPolicies`, even if the underlying firewall allows it. If this is your stack, ensure you have no restrictive NetworkPolicies on the kube-system namespace.

---

## Troubleshooting Common Failures

### 1. Asymmetric Routing / Drop in Middle
If traffic comes in from Tailscale but K3s nodes reply and drop it:
*   **Symptom**: TCP handshake succeeds, data fails to arrive.
*   **Cause**: The cluster's egress firewall (AWS SG, Azure NSG) might be configured to only allow return traffic from specific IPs. If your subnet router changes IPs or uses a tunnel IP, the return path breaks.
*   **Fix**: Ensure your cloud security groups allow `0.0.0.0/0` ingress for specific ports if using this method, OR pin the Tailscale exit node IP strictly in your cloud firewall rules (less flexible but more secure).

### 2. Split-Brain DNS / Internal Discovery Failing
K3s often uses internal hostnames (`my-node-worker-1.default.svc.cluster.local`) which do not resolve over public internet unless you run a CoreDNS instance externally or use the CNI's embedded DNS server with custom hosts file.

*   **Solution**: Edit `/etc/hosts` on your K3s nodes to map external Tailscale names to internal IPs if you are doing FQDN-based routing, though for raw IP access (debugging), this isn't strictly necessary.

### 3. Firewall Ephemeral Ports
K3s uses ephemeral ports for NodePort services. If your subnet router's firewall drops anything outside a tight range, Tailscale traffic works fine (Tailscale handles NAT on egress), but cluster-to-cluster or pod-to-pod traffic initiated by an external client might fail if the reply port isn't open.
*   **Mitigation**: On the K3s nodes, check `iptables` and ensure `OUTPUT` chain allows all ephemeral ports for Tailspace source IPs.

---

## Final Thoughts and Recommendations

This setup is effective for debugging, CI/CD pipelines needing direct node access, or running stateful external daemons on K3s workers without a public LB.

**Tradeoffs**:
*   **Security**: You are exposing your entire internal subnet CIDR to the Tailscale network. Treat this as a "zero-trust" peer where you must trust every device connected to your Tailscale admin instance.
*   **Complexity**: Debugging requires understanding both Linux routing tables and Tailscale's specific routing engine behavior.
*   **Reliability**: If `tailscaled` restarts on the subnet router, traffic drops until the client reconnects and routes are re-advertised. Plan for auto-restart policies (`systemctl --no-block start`).

If you need this for production workloads (not just dev ops), consider wrapping the K3s nodes in a container that listens on a specific port and exposes it via Tailscale instead of opening raw node ports. It adds an abstraction layer but requires significantly less firewall manipulation.