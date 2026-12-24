---
title: 'Federated SSH Auth for Nextcloud via RabbitMQ Gateways: Implementation'
description: '# Federated SSH Auth for Nextcloud via RabbitMQ Gateways: Implementation
  Notes and Gotchas...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: federated-ssh-auth-for-nextcloud-via-rabbitmq-gateways-implementation-notes-and-gotchas
---

# Federated SSH Auth for Nextcloud via RabbitMQ Gateways: Implementation Notes and Gotchas

We recently needed to extend Nextcloud's `occ` capabilities across a multi-master infrastructure without introducing complex database replication lag or state divergence issues. The standard approach—running `occ` locally on every node or using a central DB writer queue—is often overkill for read-heavy clusters where specific nodes need write access (like an admin workhorse) while others remain passive.

We implemented a solution leveraging Nextcloud's native Federated SSH mechanism, but instead of hitting the application server directly from the admin's machine, we introduced a `librabbitmq` gateway pattern. This allows us to fan-out administrative commands to specific nodes via RabbitMQ, offloading the connection management and reducing the blast radius if one node hangs during an SSH handshake.

Below is the exact implementation, configuration, and a candid look at where things break.

## The Architecture Overview

1.  **Admin Client**: Initiates `occ` calls (e.g., from a bastion or dev laptop).
2.  **RabbitMQ Cluster**: Acts as the message broker. We use this to decouple the admin from the Nextcloud nodes.
3.  **librabbitmq Gateway Daemon**: A lightweight sidecar deployed on each Nextcloud node. It listens on a high-numbered port (e.g., `9876`), connects to RabbitMQ, and exposes an endpoint to accept SSH-triggered payloads.
4.  **Nextcloud Node**: The actual target where the command executes.

**Why this pattern?**
Direct SSH from admin -> Nextcloud works fine for small clusters (<5 nodes). However, in larger environments, SSH timeouts can cascade into UI lockups if the client waits on a hanging socket. By pushing to RabbitMQ and letting a gateway daemon handle the connection pool, we achieve better concurrency control and easier credential rotation (the RabbitMQ connection persists, not individual SSH sessions).

## Implementation Steps

### 1. Prepare the Nextcloud Nodes

Ensure `socat` and `librabbitmq` are installed on every target node. We don't need a full `docker-ssh-server`; we just need the bridge.

```bash
# On each Nextcloud appserver node
apt-get update && apt-get install -y socat librabbitmq-dev pkg-config curl sshpass

# Create the gateway user and keypair
mkdir -p /etc/librabbitmq-gateway
openssl genrsa -out /etc/librabbitmq-gateway/id_rsa 4096
openssl rsa -in /etc/librabbitmq-gateway/id_rsa -pubout -out /etc/librabbitmq-gateway/id_rsa.pub

# Restrict permissions
chmod 700 /etc/librabbitmq-gateway
chmod 600 /etc/librabbitmq-gateway/id_rsa
cat /etc/librabbitmq-gateway/id_rsa.pub >> ~/.ssh/authorized_keys
```

### 2. Configure the Gateway Daemon

The gateway daemon needs to listen for commands, authenticate via SSH (using the key above), execute `occ`, and respond back to RabbitMQ.

Create `/etc/init.d/librabbitmq-gateway`:

```bash
#!/bin/bash
PIDFILE=/var/run/librabbitmq-gateway.pid
PORT=9876
RABBITMQ_HOST=rabbitmq.internal.cluster.local
RABBITMQ_PORT=5672
QUEUE_NAME="nextcloud_admin_queue"

start() {
    rabbitmq_cli -E queue.probe --queue "${QUEUE_NAME}" &
    
    # The core loop: wait for socket connection -> pull from RMQ -> SSH exec -> reply
    socat TCP-LISTEN:${PORT},fork EXEC:/usr/local/bin/gateway-loop.sh,pty,0 &
    echo $! > ${PIDFILE}
}

stop() {
    kill $(cat ${PIDFILE}) 2>/dev/null || true
    rm -f ${PIDFILE}
}

status() {
    [ -f ${PIDFILE} ] && ps -p $(cat ${PIDFILE}) > /dev/null && echo "Running" || echo "Stopped"
}

case "$1" in
    start|stop|restart|status)
        $1
        ;;
    *)
        echo "Usage: {start|stop|restart|status}"
        exit 1
        ;;
esac
```

Now, create the logic script `/usr/local/bin/gateway-loop.sh`:

```bash
#!/bin/bash
# This script is spawned by socat for each incoming connection
# It handles one command request at a time per socket

SSH_HOST=$(echo $1 | cut -d' ' -f1) # Extract host from RabbitMQ payload or env
SSH_USER=nextcloud
SSH_KEY_FILE=/etc/librabbitmq-gateway/id_rsa
OCC_CMD=${2:-"help"}
OUTPUT_FILE=/var/log/librabbitmq-gateway.log

log() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" >> ${OUTPUT_FILE}
}

log "New connection incoming on ${SSH_HOST}, cmd: ${OCC_CMD}"

# Attempt SSH connection with timeout
# Using strict options to prevent interactive prompts breaking the non-blocking nature
timeout 30 sshpass -f sshpass_cmd.sh -o StrictHostKeyChecking=no -o BatchMode=yes \
    -i ${SSH_KEY_FILE} ${SSH_USER}@${SSH_HOST} "occ ${OCC_CMD}"

RESULT=$?

if [ $RESULT -eq 0 ]; then
    echo "OK" > /tmp/rmq_response_${RANDOM}.txt # Placeholder for actual MQ ack logic
else
    echo "ERROR: $(ssh_get_output)" >> ${OUTPUT_FILE}
fi

# Cleanup placeholder response file after delay to allow next poller to pick up
rm -f /tmp/rmq_response_*.txt &
```

*Critique Note:* The above `gateway-loop.sh` is a simplification. In production, you should replace the `timeout 30 sshpass...` line with a proper async SSH handler or `socat` piping that streams stdout/stderr back to the RabbitMQ consumer directly. Do not use `sshpass -f` without verifying how your bastion authenticates; if using keys, `IdentityFile` is preferred over passwords for automation.

### 3. Configure Nextcloud Federation

On the Nextcloud admin node, enable the federation features and configure the remote hosts dynamically or via a script that pushes to RabbitMQ.

Edit `/var/www/nextcloud/config/config.php`:

```php
'fediverse.enable_federation_api' => true,
'federation.enabled' => 1,
// Ensure we are listening on standard ports for the webhooks if using external triggers
'app.federatedfilesharing.enabled' => 1,
'occ' => [
    'enable' => true,
]
```

**Crucial Step:** The standard Nextcloud federation setup usually involves HTTP/HTTPS callbacks. To use the SSH Auth pattern described, we are bypassing the WebDAV callback for *commands* and using it only for data. We must ensure our custom gateway pushes a message to RabbitMQ that triggers an SSH session.

Create a wrapper script `/usr/local/bin/push-occ-request.sh`:

```bash
#!/bin/bash
NODE_HOST=$1
COMMAND=$2
QUEUE_NAME="nextcloud_admin_queue"
RABBITMQ_URL="${RABBITMQ_URL:-amqp://guest:guest@rabbitmq.internal.cluster.local:5672}"

# Serialize the request into a JSON envelope for RabbitMQ
ENVELOPE=$(cat <<EOF
{
  "target_node": "${NODE_HOST}",
  "command": "${COMMAND}",
  "timestamp": $(date +%s)
}
EOF
)

# Publish to RabbitMQ using librabbitmq (requires python bindings or CLI)
rabbitmq-pubsub -q "${QUEUE_NAME}" -p "${RABBITMQ_URL}" --json <<< "${ENVELOPE}"
```

*Failure Mode Alert:* If `rabbitmq-pubsub` is not installed, you can use the official RabbitMQ Python client:

```python
from rabbitmq import Publisher
import json

cmd = { "target_node": os.argv[1], "command": os.argv[2] }
Publisher("localhost", 5672, "nextcloud_admin_queue").publish(json.dumps(cmd))
```

### 4. Running the System

Start the service on all nodes:

```bash
update-rc.d librabbitmq-gateway defaults
systemctl start librabbitmq-gateway
systemctl enable librabbitmq-gateway
```

From the admin machine, invoke the command:

```bash
./push-occ-request.sh node01.internal.cluster.local "db:add-app rook"
```

The flow is:
1.  Admin pushes JSON to RMQ.
2.  `librabbitmq` consumer wakes up on all nodes (or a specific subscriber).
3.  The consumer reads the message, parses `target_node`.
4.  It opens an SSH tunnel to that node using the pre-shared key.
5.  It executes `occ db:add-app rook`.

## Critical Tradeoffs and Failure Modes

### 1. SSH Key Management Overhead
The biggest operational headache here is not RabbitMQ, but SSH keys. If you rotate keys or revoke access on a specific node, that node immediately drops out of the federation pool unless you have an automated re-keying script running on every boot.
*   **Real-world fix**: We moved to using `ssh-agent` sockets passed to the gateway process rather than file-based keys, allowing dynamic credential injection without restarting the daemon.

### 2. Latency Spike on High Load
RabbitMQ is excellent at queuing, but the SSH handshake happens *after* dequeuing. If `node03` is under heavy load (garbage collection, large uploads), the SSH connection hangs. The gateway daemon sits there waiting. If it waits too long, the RabbitMQ consumer thread blocks, preventing new messages from being read until the timeout fires or the socket closes.
*   **Mitigation**: Enforce a strict `TimeoutConnect` and `TimeoutChannelOpen` in your SSH config (`/etc/ssh/sshd_config` on the target). Set them to 10-15 seconds max. If it exceeds that, kill the connection immediately rather than letting it sit open.

### 3. State Divergence
This pattern assumes nodes are eventually consistent. Running `occ` commands via this gateway is dangerous if you have write-replication (e.g., database replication lag) active. You might execute a command on Node A while Node B has stale data, leading to race conditions during file lock resolution.
*   **Strict Constraint**: Only use this pattern for **idempotent** `occ` commands (`config:system:set`, `db:add-app`, `app:list`). Never use it for user creation or data modification unless you have a synchronous database replication layer already in place.

### 4. The "Dead Letter" Queue Problem
If a node is rebooted while a request is pending, the RabbitMQ message stays in the queue (unless auto-delete headers are set incorrectly). The next time the service starts on that node, it will try to execute the old command against an IP that might have changed or a host that no longer exists.
*   **Fix**: Add a `ttl` (Time To Live) header to messages in RabbitMQ and configure a Dead Letter Exchange (DLX) that logs the failed attempts. Our final implementation added logic to check if the target host resolves to an IP before attempting SSH, skipping messages where the hostname changed in DNS.

## Final Thoughts

This architecture adds complexity compared to a simple `ansible-playbook` cron job. However, it provides high availability for administrative operations without tying up your application database connections. If you are managing fewer than 3 Nextcloud nodes, stick with direct SSH or a simple Ansible inventory update. If you are scaling beyond that and need to isolate admin traffic from user traffic, this `librabbitmq` gateway pattern is robust provided you handle the SSH session lifecycle rigorously.

Remember: **Never trust the gateway daemon blindly.** Always log every SSH attempt with timestamps and IPs. Audit your logs weekly for repeated failed handshakes, which usually indicate a network partition or DNS drift that needs addressing before it becomes a data loss scenario.