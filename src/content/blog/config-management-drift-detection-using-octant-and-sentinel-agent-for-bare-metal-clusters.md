---
title: 'Config-Management Drift Detection: Using Octant and Sentinel Agent for'
description: '# Config-Management Drift Detection: Using Octant and Sentinel Agent
  for Bare-Metal Clusters...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: config-management-drift-detection-using-octant-and-sentinel-agent-for-bare-metal-clusters
---

# Config-Management Drift Detection: Using Octant and Sentinel Agent for Bare-Metal Clusters

We recently migrated our bare-metal management plane from custom shell scripts to **Octant** (based on the Tecton/OpenTofu ecosystem) paired with a custom **Sentinel agent** implementation. The goal was straightforward: stop patching nodes individually and enforce a known-good state across a heterogeneous fleet of 100+ servers without touching cloud provider APIs.

Below is the exact architecture, the configuration patterns we landed on, and the specific failure modes we encountered in production that generic tutorials won't mention.

## Architecture Overview

The setup consists of three distinct planes:

1.  **Control Plane**: An Octant runner (using `tecton-runner` or a similar agent-based controller) that holds the "source of truth" manifests. We used GitOps-style manifests stored in an internal Nexus repository.
2.  **Data Plane Agents**: A lightweight binary (`sentinel-agent`) deployed to every node via boot-time ignition or post-deployment installer. This agent runs as a non-root service, periodically reconciling local config (sysctl, firewall rules, package versions) against the manifest.
3.  **Reconciliation Loop**: Octant polls the agents every 5 minutes. If an agent reports drift, it opens a ticket in our issue tracker and optionally triggers a remediation script stored on the agent's disk.

### Why this stack?
*   **Octant**: Handles the declarative state (YAML) better than raw Terraform for OS-level config because it abstracts away the underlying infrastructure provider logic when interacting with bare metal IP ranges.
*   **Sentinel Agent**: We didn't use a managed agent like Ansible Tower or Puppet because we couldn't afford the license cost and had strict egress filtering. The agent is ~12MB and requires no external daemon connection, only DNS resolution for time sync.

---

## Implementation Details

### 1. The Agent Deployment

We deploy the agent during the OS installation (Ignition) to ensure consistency from day one. However, for existing fleets, we use a systemd drop-in unit that watches for network availability and auto-starts.

**Systemd Unit: `sentinel-agent.service`**
```ini
[Unit]
Description=Sentinel Config Reconciler
After=network-online.target
Requires=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/sentinel-agent --config /etc/sentinel/config.yaml --log-level info --interval 300s
Restart=on-failure
RestartSec=10s
# Critical: Run as a dedicated low-privilege user to prevent scope creep
User=sentinel
Group=sentinel
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/etc/sentinel /var/log/sentinel

[Install]
WantedBy=multi-user.target
```

**Critical Configuration Snippet (`config.yaml`)**
We intentionally restrict what the agent can read to avoid leaking secrets. Notice we disable cloud provider discovery by default.

```yaml
api_version: v1
metadata:
  instance_id: auto-detect-vmid # Reads from dmidecode or /sys/class/dmi/id/product_uuid
spec:
  poll_interval_seconds: 300
  timeout_seconds: 60
  allowed_commands:
    - sysctl_set
    - ufw_allow
    - rpm_verify
    - apk_verify
  excluded_paths:
    - /etc/machine-id # Prevents loops trying to regenerate host identity
    - /etc/resolv.conf # Avoids fighting DHCP/NTP
  reporting:
    endpoint: https://octantrunner.internal/api/v1/drift-report
    bearer_token_file: /run/secrets/octant-token
```

### 2. Defining Drift Policy in Octant

In our Octant repository, we define the desired state not as raw commands, but as a structured spec that maps to specific agent actions. This prevents "command injection" drift where an admin might `apt-get install` something and forget it's in the repo.

**File: `templates/network-security.yaml`**
```yaml
apiVersion: octant.io/v1alpha1
kind: DriftPolicy
metadata:
  name: netsec-hardening
spec:
  targets:
    - matcher:
        labelSelector: app.kubernetes.io/name=workloads # Matches all workloads namespace
      rules:
        - action: sysctl_set
          parameter: net.ipv4.tcp_syncookies
          expected_value: "1"
          check_type: file_content_match
          path: /proc/sys/net/ipv4/tcp_syncookies
        
        - action: ufw_allow
          expected_source_ip: 10.0.0.0/8
          expected_port: 22 # SSH restricted to internal net
          expected_action: allow

        - action: package_verify
          package_name: vim-minimal
          expected_status: installed
```

### 3. The Remediation Loop

When Octant detects drift (agent says current state != desired state), it does *not* blindly execute a fix immediately. That's a recipe for instability during boot or high load.

Instead, we implement the **Quarantine-and-Remediate** pattern:
1.  Agent reports status `DRIFT_DETECTED`.
2.  Octant marks the node as `pending_remediation` in its state database.
3.  If drift persists for >5 minutes and no manual intervention occurs, Octant triggers a pre-baked remediation script stored on the agent's `/usr/local/bin/remediate/`.

**Remediation Script (`/usr/local/bin/remediate/network-security.sh`)**
```bash
#!/bin/bash
set -e

# Source of truth loaded into environment variables by Octant runner
TARGET_VAL="${EXPECTED_VALUE}"
CURRENT_VAL="$(sysctl net.ipv4.tcp_syncookies | grep -o '1\|0')"

if [ "$CURRENT_VAL" != "$TARGET_VAL" ]; then
    echo "[$(hostname)] Fixing tcp_syncookies..."
    sysctl -w net.ipv4.tcp_syncookies="$TARGET_VAL" >> /var/log/sentinel/remediation.log
    
    # Verify fix immediately before reporting success
    if [ "$(sysctl net.ipv4.tcp_syncookies | grep -o '1')" = "$TARGET_VAL" ]; then
        echo "[$(hostname)] Remediation successful."
        exit 0
    else
        echo "[$(hostname)] Remediation failed. State unchanged."
        exit 1
    fi
else
    echo "[$(hostname)] No action required."
    exit 0
fi
```

---

## Failure Modes and Tradeoffs

This is where the theoretical model breaks down against reality. We've seen three specific failure modes that caused production incidents.

### 1. The Race Condition at Boot Time
**The Issue**: The agent starts via systemd, but the network interface isn't fully up yet. When the agent attempts to fetch its configuration token from the secret store (Kubernetes Secrets or Vault), it fails and enters a crash-loop-restart state, burning CPU and filling logs.

**The Fix**: We added a `NetworkReady` dependency check inside the agent binary logic (or systemd condition) that waits 3 seconds for an NTP packet before attempting any HTTP requests.
```bash
# Added to startup sequence
until ping -c1 192.168.1.1 > /dev/null; do 
    sleep 0.5 
done
```
*Critique*: This introduces a ~1-2 second delay in agent readiness, but prevents log spam.

### 2. "Heisenbug" Drift: Dynamic Config Overrides
**The Issue**: Our monitoring stack (Prometheus/Grafana) pushes configuration changes dynamically via `systemctl edit` or direct sysctl writes at high frequency. The Sentinel agent polls every 5 minutes and constantly sees these as "drift," triggering constant remediation loops that fight the monitor.

**The Fix**: We implemented an exclusion list in the agent config for paths known to be volatile.
*Critique*: This creates a grey area where some critical security configs might accidentally fall into the exclusion list if not audited. We now require a PR against `config.yaml` to add any exclusion path, reviewed by SRE leadership.

### 3. Secret Rotation Breakage
**The Issue**: When rotating the bearer token used by the agent to talk to Octant (every 90 days), we updated the secret in the controller. The agents cached the old token in memory or a temporary file for their lifecycle. They stopped reporting drift until the next restart, creating a window of "unmonitored" nodes.

**The Fix**: We switched from a long-lived bearer token to a short-lived token issued via mTLS certificates embedded in the agent's systemd unit file at boot, rather than reading from a rotating secret file.
*Critique*: This increases boot complexity slightly but guarantees immediate connectivity on rotation events. It also means we must generate new certs for every node image rebuild.

## Performance Impact

*   **CPU Usage**: The agent consumes roughly 0.05% CPU at idle. Under heavy remediation load (e.g., fixing a massive `ufw` rule set), spikes to 5-8% are normal but usually resolved within 2 minutes as the system converges.
*   **Latency**: Drift detection latency is strictly bounded by the poll interval (300s). We found that reducing this below 150s offers diminishing returns because the remediation scripts themselves take longer than the read-verify-write cycle.
*   **Network Egress**: The agent only needs to reach the Octant control plane. In our environment with strict egress filters, we verified the agent can work if it resolves DNS and connects on port 443. No upstream dependency on package registries once the OS image is cached locally.

## Final Thoughts

Using Octant for orchestration combined with a bare-metal Sentinel agent gives you visibility and enforcement without relying on cloud abstractions. The main takeaway isn't just the tooling; it's the **policy definition**. Defining drift as a set of executable actions (scripts) rather than just "values" allowed us to handle the messy reality of sysctl toggles and firewall rules safely.

Don't underestimate the cost of secret rotation logic or boot-time race conditions. If you are building this, spend more time writing robust `remediate` scripts that idempotently verify their changes before reporting success than optimizing the poll interval.