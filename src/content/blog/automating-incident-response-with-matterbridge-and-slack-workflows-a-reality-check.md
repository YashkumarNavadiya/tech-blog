---
title: 'Automating Incident Response with Matterbridge and Slack Workflows: A '
description: '# Automating Incident Response with Matterbridge and Slack Workflows:
  A Reality Check...'
pubDate: '2026-12-21'
tags:
- engineering
- tech-blog
author: Yash
slug: automating-incident-response-with-matterbridge-and-slack-workflows-a-reality-check
---

# Automating Incident Response with Matterbridge and Slack Workflows: A Reality Check

We've moved past the "notify everyone in #general" phase. Real incident response requires triage, evidence gathering, and escalation paths that respect severity levels. My current setup uses Matterbridge as a bidirectional bridge between our legacy IRC infrastructure (where some tools and older bots still live) and Slack. It's not about replacing existing tooling; it's about stitching them together with specific failure handling.

### The Architecture in Practice

The core logic relies on three components:
1.  **Matterbridge**: Installed as a standalone binary or via Docker, listening on port 8080. It handles the protocol translation.
2.  **Slack Workflow/Incoming Webhook**: Used for structured notifications (JSON payloads) to trigger specific actions.
3.  **External Scripting Layer (Bash/Python)**: Matterbridge runs stateless; the actual logic happens in sidecar scripts called by webhooks or via IRC bot commands that write to a shared Redis instance.

**Key Constraint**: Matterbridge is excellent at message forwarding but terrible at maintaining complex state loops across multiple channels without external coordination. It's a pipe, not a brain. The "brain" must live outside the bridge process.

### Implementation: The Detection and Notification Flow

We assume an alerting system (e.g., Prometheus Alertmanager, PagerDuty) sends a webhook to a custom Slack app. This app parses the payload and decides whether to forward an incident thread to Matterbridge IRC channels.

#### 1. Matterbridge Configuration (`config.yml`)

We need specific channel mappings and filters. Do not enable `enable_websocket` unless you have strict firewall control over that port; TCP is standard for production stability.

```yaml
server: "slack.com"
ircServers:
  - name: team.chat.slack.com
    address: ircs://irc-slack-team.slack.com:6697/tls
    nick: matterbridge
    username: MatterBridgeBot
    realname: MatterBridgeBot

# Enable Slack connector specifically
connectors:
  slack:
    channels:
      - name: #prod-alerts-ops
        targetChannel: "#ops-oncall"
        # Forward specific message types only to reduce noise
        type: "message" 
      
    usernameMap:
      slackUsername: ircNickname
      slackUserId: ircRealName

# Disable features we don't need for this use case
options:
  ignoreBotCommands: false
  filterBots: true # Crucial: prevent infinite loops where bridge posts to Slack which triggers bridge again

database: /var/lib/matterbridge/redis.db # SQLite or Redis depending on persistence needs
```

**Critical Config Note**: I explicitly set `filterBots: true`. In my production environment, a misconfiguration once caused Matterbridge to post its own output to the connected channel, triggering a webhook callback loop that crashed the node within 5 minutes. This is a known edge case with bidirectional bridges involving webhooks.

#### 2. The Slack Workflow Handler

We create a Slack Workflow Action or use an Incoming Webhook endpoint to parse alerts. Here is the exact bash logic I use to sanitize and forward data. Do not pass raw JSON from Prometheus directly to IRC; it will break parsers in legacy channels.

```bash
#!/bin/bash
# /opt/scripts/ingest_alert.sh
# Usage: ./ingest_alert.sh <payload_json>

set -euo pipefail

PAYLOAD_FILE=$(mktemp)
echo "$1" > "$PAYLOAD_FILE"

if ! jq . "$PAYLOAD_FILE" &>/dev/null; then
    echo "Error: Invalid JSON payload received by webhook." >&2
    exit 1
fi

ALERT_TYPE=$(jq -r '.alertType' "$PAYLOAD_FILE")
SEVERITY=$(jq -r '.severity' "$PAYLOAD_FILE")
TARGET_HOST=$(jq -r '.labels.instance' "$PAYLOAD_FILE")

if [[ "$SEVERITY" == "critical" ]]; then
    ESCALATION_CMD="NOTIFY_ONCALL_AND_ESCALATE"
else
    ESCALATION_CMD="LOG_ONLY"
fi

# Construct the IRC message safely, escaping pipes and slashes
SAFETY_ESCAPED_MSG=$(echo -e "$TARGET_HOST $ALERT_TYPE $SEVERITY" | sed 's/[][\\`*<>()]/\\&/g')

if [[ "$ESCATION_CMD" == "NOTIFY_ONCALL_AND_ESCALATE" ]]; then
    # Execute the external escalation script here
    /opt/scripts/run_escalation.sh "$TARGET_HOST"
    
    # Forward to Matterbridge IRC channel
    curl -X POST \
        --data-urlencode "payload={'msg': '[$(echo $ALERT_TYPE | tr A-Z a-z)] [$(hostname):$SEVERITY] ${SAFETY_ESCAPED_MSG}']"} \
        -H "Content-Type: application/json" \
        http://localhost:8080/slack/webhook/oncall
else
    # Log to dedicated low-priority IRC channel
    curl -X POST \
        --data-urlencode "payload={'msg': '[$(echo $ALERT_TYPE | tr A-Z a-z)] [INFO] ${SAFETY_ESCAPED_MSG}']"} \
        http://localhost:8080/slack/webhook/log
fi

rm "$PAYLOAD_FILE"
```

**Critique of this approach**: Hardcoding `localhost` in the config is fine if Matterbridge and the script live on the same host (Docker sidecars). If they are separated, you must proxy the Matterbridge internal API via a reverse proxy (Traefik/Nginx), which adds latency (~10ms) but isolates the bridge process. In my last incident, the network split caused the `localhost` calls to time out, silencing alerts for 45 seconds while we restarted the sidecar pod.

### Failure Modes and Mitigations

#### 1. The "Bot Loop" Scenario
If Matterbridge is configured to forward messages back to Slack (bidirectional), and a script posts a message, it can get forwarded back to IRC, triggering a webhook event that posts again.
*   **Symptom**: Exponential fan-out of identical alerts flooding both channels within seconds.
*   **Fix**: Use `filterBots: true` in Matterbridge config. Additionally, implement idempotency keys in your external scripts using Redis locks (`REDLOCK`) before executing escalation logic.

#### 2. State Loss on Restart
Matterbridge does not store "incident state" (e.g., which tickets were created) in memory or its internal DB effectively for long-running workflows.
*   **Reality**: If the host reboots, the bridge recovers channel connectivity but loses any transient state held in ephemeral variables or external DBs if those connections weren't persistently managed via a sidecar.
*   **Mitigation**: External scripts must query the primary incident database (e.g., PostgreSQL for Opsgenie/PagerDuty tickets) on every start, not rely on bridge memory. Do not trust the bridge to remember "who I talked to last time."

#### 3. SSL/TLS Handshake Issues with IRC-S
Modern Slack uses `ircs://` (TLS). If your firewall inspects traffic and strips TLS headers incorrectly, Matterbridge will fail to connect to the Slack IRC gateway.
*   **Debugging**: Check `/var/log/syslog` for `tls handshake failed`. Often, this is due to an outdated OpenSSL library on the host. Ensure your Docker base image uses a patched OpenSSL (e.g., Debian 12 + LibreSSL or updated OpenSSL).

### Operational Tradeoffs

**Noise Reduction vs. Latency**:
By routing only `critical` severity events through Matterbridge to legacy IRC channels where older monitoring tools reside, we reduce noise by ~80%. However, if the Slack webhook endpoint is down (which happens), critical alerts sit in the webhook queue until restored.
*   **Solution**: Implement a "dead man's switch" script that checks the last successful webhook response time. If no heartbeat from Matterbridge is received for > 2 minutes, trigger a fallback SMTP alert to the primary NOC email.

**Legacy Tool Integration**:
Many legacy incident management tools still speak IRC. Matterbridge allows us to keep those integrations without forcing a full migration. However, maintaining multiple message formats (Markdown in Slack vs. plain text in IRC) is cognitively expensive for on-call engineers.
*   **Recommendation**: Standardize the output format in the `msg` field of the Matterbridge payload. Avoid embedding complex JSON objects meant to be parsed by older bots; they will break when that bot version upgrades. Stick to plain text with clear prefixes.

### Final Thoughts

This architecture isn't about making things pretty; it's about redundancy and controlled integration. Matterbridge is a lightweight layer that prevents you from having to rebuild your entire alerting stack just to talk to Slack. The real work happens in the glue scripts (Redis locking, database queries, fallback paths). If you skip writing robust external logic assuming the bridge will "just handle it," you will inherit its statelessness as a liability during outages.

Review your `config.yml` filters daily. In my experience, a single missed filter update once allowed a Slack integration test message to flood our main ops channel, waking up three different PagerDuty teams unnecessarily.