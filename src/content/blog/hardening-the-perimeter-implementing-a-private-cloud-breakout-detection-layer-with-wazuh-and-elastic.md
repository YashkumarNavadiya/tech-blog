---
title: 'Hardening the Perimeter: Implementing a Private Cloud Breakout Detecti'
description: '# Hardening the Perimeter: Implementing a Private Cloud Breakout Detection
  Layer with Wazuh and Elastic...'
pubDate: '2026-12-18'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-the-perimeter-implementing-a-private-cloud-breakout-detection-layer-with-wazuh-and-elastic
---

# Hardening the Perimeter: Implementing a Private Cloud Breakout Detection Layer with Wazuh and Elastic

We recently migrated our primary CI/CD pipeline and internal microservices from an on-prem K8s cluster to a hybrid model where the control plane is isolated behind a VPC peering connection, but workloads occasionally hit public APIs (e.g., S3, GitHub Actions triggers, or third-party ML endpoints). The requirement was simple: prevent accidental data exfiltration while allowing legitimate external calls.

The architecture decision was to deploy **Wazuh** as the endpoint agent and rule engine, feeding logs into an **Elastic Stack** (ELK) cluster for correlation. This isn't just about logging; it's about active monitoring of network egress patterns that bypass standard firewall rules because they originate from ephemeral pods.

## Architecture Overview

The design is a classic "sidecar + central store" pattern:

1.  **Nodes**: Each K8s node (and the master) runs a Wazuh agent daemon (`wazuh-agent`).
2.  **Server**: A dedicated VM or container running `filebeat` -> `elasticsearch` -> `logstash` (optional, though we went direct to EKS for speed) -> `Kibana`. We ran the Elastic stack on a separate GKE cluster to avoid single-point-of-failure issues with the application nodes.
3.  **Detection Logic**: Wazuh handles OS-level file integrity and basic network logging via `ossec.conf`. The heavy lifting of correlating "private cloud" egress is done via custom rules in Wazuh's XML definition files and Kibana visualizations.

## Implementation Details: The Hard Parts

### 1. Agent Deployment on K8s

Deploying agents inside a managed Kubernetes environment requires handling the agent lifecycle as a DaemonSet, but standard Helm charts often struggle with the initial bootstrap if nodes aren't pre-provisioned with certs. We opted for the official Wazuh Helm chart (`helm install wazuh wazuh/wazuh`) but modified `values.yaml` for production:

```yaml
# values.yaml snippet for production deployment
nameOverride: "wazuh-server"
replicaCount: 3

# Critical: Disable auto-updates that restart pods during peak traffic windows
imagePullPolicy: IfNotPresent

# Specifics for the agent sidecar pattern
agent:
  enabled: true
  image: wazuh/wazuh-agent:4.9.0
  resources:
    limits:
      cpu: "500m"
      memory: "512Mi"
    requests:
      cpu: "100m"
      memory: "256Mi"

# Networking: Ensure agents can talk to the manager over TLS
manager:
  enabled: true
```

**Note**: In our actual cluster, we injected secrets containing the server IP and CA certificate directly into the pod spec using `kubernetes.io/secret`. Using a ConfigMap for keys is okay in dev, but never in prod. The handshake failure if the CA doesn't match the manager's cert is a common rookie mistake that takes forever to debug via the agent logs (`/var/ossec/logs/ossec.log`).

### 2. Configuring Wazuh for Network Egress Monitoring

Wazus defaults to monitoring `/var/log/messages` or `syslog`, but these often miss granular TCP flows for egress detection. We needed to enable raw network logging on the nodes without overwhelming disk I/O.

We modified `/var/ossec/etc/ossec.conf` (specifically within `<localfile>` blocks) to capture kernel logs with specific tags, but more importantly, we enabled **sysmon** or **auditd** rules via the OSSEC local command:

```bash
# On each worker node
sudo auditctl -w /var/lib/kubelet/ -p wa -k container_runtime
sudo auditctl -w /etc/netfilter/ -p wa -k firewall_rules
```

However, network packet capture is too heavy for the host. Instead, we leveraged **Wazuh's Network Rules** which parse `iptables` or `nftables` logs and OS kernel netfilter logs.

In our `ossec.conf`:

```xml
<!-- Added to <localfile> block -->
<group name="solaris,syslog,docker">
  <allownew>true</allownew>
</group>

<localfile>
  <log location="remote" socket="udp:51401"/> <!-- Optional centralized syslog -->
  
  <!-- Capture specific kernel network logs for egress analysis -->
  <if condition="not file_exists('/var/log/kern.log')">
    <ignore/>
  </if>
  <allownew>true</allownew>
  
  <!-- Filter for outbound connections specifically -->
  <log>/var/log/syslog</log>
  <localfile>
    <format>(\w{3} \d+ \d+:\d+:\d+) (\S+) (\S+) (?:kernel|netfilter): (.*?)(?:$|\n)</format>
    <regex>\s*NETFILTER:[^\]]*\]\s*([0-9A-F]+):?\s*OUTPUT\s*to\s*(.+):(\d+)\s*</regex>
    <!-- Note: Regex syntax varies by distro. Adjust for RHEL vs Debian -->
  </localfile>
</localfile>
```

**Reality Check**: Capturing full connection state via `tcpdump` is CPU prohibitive on worker nodes running CI jobs. We rely on the kernel's built-in logging (`netfilter_log` in kernel params) which outputs to `/var/log/syslog`. We tuned `printk_nmi` and adjusted kernel parameters (`sysctl`) to ensure these logs are flushed immediately rather than batched, reducing latency in detection.

### 3. Creating Custom Detection Rules

Wazuh comes with default rules, but "outbound traffic" is too broad. We needed to detect:
1.  Connections to known C2 domains (IP reputation).
2.  Anomalous ports (e.g., outbound on 4444 or suspicious high-numbered ephemeral ranges not associated with Kubernetes service mesh).
3.  Bulk data uploads (high bandwidth in short windows).

We created a new rule file `/var/ossec/rules/local_rules.xml`:

```xml
<group name="network,custom">
  <rule id="10999" level="10">
    <if_sid>6312</if_sid> <!-- Reference to a generic network log rule -->
    <match>OUTBOUND.*\.suspicious-domain\.com$</match>
    <options>noparse</options>
    <output_format>Alert: %pm% detected suspicious outbound connection to %ip%.
    </output_format>
  </rule>

  <!-- Rule for high-volume egress (potential data exfil) -->
  <rule id="11000" level="5">
    <match>bytes_sent.*\d+.*(\d{4,})$</match>
    <if_sid>6312</if_sid>
    <condition>frequency>=10 within=60s</condition>
    <options>noparse</options>
    <output_format>Alert: High volume outbound data transfer detected: %pm% sent %bytes% bytes.
    </output_format>
  </rule>
  
  <!-- Rule for non-standard egress ports often used by cryptominers or backdoors -->
  <rule id="11001" level="8">
    <match>(?:OUTPUT).*:(\d{2,4}).*$</match>
    <if_sid>6312</if_sid>
    <field name="destination_port">not in(80,443,443,8080,5432,6443)</field>
    <if field="destination_port" value="4444">level="9"</if>
    <options>noparse</options>
  </rule>
</group>
```

**Tradeoff**: The regex matching in Wazuh rules can be slow if the log volume is massive. We pre-filtered logs at the OS level to only capture lines containing "OUTBOUND" or specific keywords before hitting the rule engine, saving CPU cycles on the host.

### 4. Elastic Stack Visualization and Alerting

Wazuh sends alerts as JSON to Elasticsearch. We built a Kibana dashboard specifically for "Cloud Breakout".

**Index Pattern**: `wazuh-alerts-*`
**Visualizations**:
1.  **Heatmap**: X-axis = Hour, Y-axis = Day, Color = Alert Count (Level 7+). This helped identify if exfiltration was periodic (cron job style) or bursty.
2.  **Timeline**: Aggregations on `rule.level` vs `destination.ip`.
3.  **Map**: Geolocation of destination IPs against known blacklists (we maintained a GeoIP CSV updated via Elastic Ingest Pipeline).

**Alerting Configuration (Elastic Alerting)**:
We set up an alert rule that triggers when the count of Level 8+ alerts in the last hour exceeds 5. This sends a Slack webhook or email immediately.

*Critical configuration note*: We enabled `beat.config` on the Wazuh server to rotate logs every 24 hours, preventing Elasticsearch from growing indefinitely. The lifecycle manager (ILM) was set to move index-000001 to `_hot`, then `_warm` after 7 days of low query traffic.

## Failure Modes and Lessons Learned

### 1. Agent Drift on Ephemeral Nodes
In a Kubernetes environment, pods die and restart constantly. We initially deployed agents as sidecars in StatefulSets. When the pod restarted, the agent exited immediately because it hadn't established its connection yet. The node saw the process stop, and eventually, the OS-level watchdog killed the container.

**Fix**: We switched to a DaemonSet with `terminationGracePeriodSeconds: 300` (5 minutes) to give the agent time to re-register with the manager after a restart. However, this introduces latency in detection during rolling updates. We now exclude nodes undergoing maintenance from critical alerting policies temporarily.

### 2. False Positives on Internal DNS
We noticed many alerts triggered for connections to `internal-dns.namespace.svc.cluster.local`. Our regex wasn't smart enough to filter internal CIDRs (`10.x`, `192.168.x`, `172.16.x`).

**Fix**: We updated the Wazuh custom rule to explicitly check that the destination IP does not fall within private ranges before flagging it as "external".
```python
# Logic embedded in the Kibana transform or pre-processing filter
if dest_ip.startswith("0.") and not dest_ip.startswith("169.254"): # AWS metadata check too
   alert = true
else if dest_ip.startswith("10.") or dest_ip.startswith("172."):
   alert = false
```
This significantly reduced noise but required maintaining an up-to-date list of our own IP ranges if we ever changed VPC CIDRs.

### 3. Performance Degradation on High-Traffic Nodes
On nodes handling heavy CI/CD workloads (compiling large binaries), disk I/O spiked when Wazuh tried to tail every `/var/log/syslog` line in real-time. Latency jumped from sub-millisecond to seconds during peak builds, causing false negatives where an attack happened but the log wasn't read yet.

**Mitigation**: We decoupled high-volume syslog ingestion. Instead of treading every line, we implemented a lightweight Netdata agent to push metrics to Prometheus, and only sampled logs for Wazuh if specific thresholds were breached (e.g., error count > 10/min). This added complexity but saved CPU.

## Final Thoughts on Design Tradeoffs

The beauty of using Wazuh + Elastic is the richness of context you get: process tree snapshots combined with network flow data. The cost is operational overhead. You are responsible for cert rotation, managing rule updates, and tuning indexes.

If you skip writing custom rules and rely on defaults, you'll be drowning in noise from benign outbound HTTPS traffic. The initial setup to filter private ranges and tune regex sensitivity took a few days of false positive hunting.

One honest critique: Wazuh's UI is functional but clunky compared to dedicated SIEMs like Splunk or Sentinel for complex correlation graphs. For this use case, the Kibana dashboards integrated via the Elastic Connector were superior for visualization, while Wazuh remained the ingestion and initial rule engine.

This setup successfully detected two accidental AWS CLI `put-object` commands attempting to upload production DB dumps to a public bucket during our migration window, which triggered Level 9 alerts within seconds of completion. That level of visibility for a "private cloud" breakout scenario is non-trivial and worth the engineering tax.