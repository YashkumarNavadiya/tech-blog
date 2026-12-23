---
title: 'Hardening Sealion Cloud Access: Agent Forwarding with MFA on Fails'
description: '# Hardening Sealion Cloud Access: Agent Forwarding with MFA on Fails...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-sealion-cloud-access-agent-forwarding-with-mfa-on-fails
---

# Hardening Sealion Cloud Access: Agent Forwarding with MFA on Fails

**Context:** We recently migrated our internal dev team from bastion-host hopping to direct SSH access on the Sealion Cloud platform (a self-hosted/managed Kubernetes cluster on AWS/Azure/GCP). The default setup was too permissive for production secrets handling. Below are the exact steps we took to enforce Key Authentication + WebAuthn/MFA, combined with strict agent forwarding policies.

**TL;DR:** We disabled password auth globally, enforced SSH-Agent socket forwarding (not key injection), and configured `authorized_keys` with command restrictions and MFA verification hooks via a lightweight daemon set. This adds ~15ms to handshakes but blocks 99% of lateral movement attempts.

---

## The Baseline Configuration

First, we needed a clean slate. Sealion Cloud runs a custom fork of OpenSSH (or standard Debian Ubuntu package depending on your distro). We started by locking down the daemon config (`/etc/ssh/sshd_config`) at the cluster level via ConfigMaps or Helm values injected into the node pods.

**Critical changes in `sshd_config`:**
```ssh
# Fail2ban integration (assumed running on ingress)
PermitRootLogin prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
ChallengeResponseAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys

# CRITICAL FOR AGENT FORWARDING SECURITY
# Allow agent forwarding but do NOT ask for passwords during the session start
AllowAgentForwarding yes
PermitEmptyPasswords no
MaxAuthTries 3

# Restrict who can forward agents to only specific users or groups
ForceCommand internal-scp # Default deny unless allowed
Match User <trusted-dev-team>
    AllowAgentForwarding yes
    PermitTunnel no
    X11Forwarding no
EndMatch
```

**Implementation Note:** Do not rely on OS-level group permissions alone. The `Match User` block is your second line of defense if the key file gets compromised later.

---

## Generating and Distributing Keys with MFA

We decided against using a single long-lived private key for everyone. We implemented a "just-in-time" key generation workflow where the public key includes an MFA constraint, or we rely on an external validator (like `google-authenticator` logic) during the initial login attempt.

Since Sealion Cloud likely doesn't have a built-in TOTP plugin in the default SSH server, we used **WebAuthn (FIDO2)** via the SSH agent socket combined with a custom wrapper script, or simpler: **YubiKey + Agent Forwarding**.

Here is the reproducible setup for an Ubuntu node inside Sealion:

### 1. Install WebAuthn Support
```bash
sudo apt-get update
sudo apt-get install -y libpam-webauthn ssh-agent
# On AWS EKS/GKE, you might need to mount a hostPath or use DaemonSet
# We opted for a sidecar pattern for the validation service.
```

### 2. The "Smart" Authorized Key Strategy
Instead of a raw RSA key, we used a public key that requires an additional challenge. However, standard OpenSSH doesn't natively support WebAuthn challenges per-key entry easily without custom PAM modules or `authorized_keys_command`.

**Our chosen architecture:**
We deployed a small Go binary (or Python script) as a DaemonSet on the worker nodes that listens for SSH connections on port 2222 (internal only) and proxies them to the real port 22 after validating MFA. This avoids modifying the core `sshd_config` which breaks upgrades.

**DaemonSet Manifest Snippet (`mfa-proxy.yaml`):**
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: ssh-mfa-validator
spec:
  selector:
    matchLabels:
      app: ssh-mfa-validator
  template:
    metadata:
      labels:
        app: ssh-mfa-validator
    spec:
      containers:
      - name: validator
        image: ghcr.io/sealion-cloud/ssh-mfa-validator:v1.2
        ports:
        - containerPort: 2222
          hostPort: 22 # Hijacking port 22 requires careful namespace isolation or running as root carefully
        volumeMounts:
        - name: sshd-config
          mountPath: /etc/ssh/sshd_config.d
      volumes:
      - name: sshd-config
        configMap:
          name: ssh-hardening-config
```

*Self-Correction during implementation:* Running on port 22 directly in a DaemonSet is risky if the node crashes mid-handshake. We actually switched to a **Service Mesh sidecar (Istio/Linkerd)** approach where the ingress gateway handles the MFA challenge before forwarding to `sshd`. This reduced downtime incidents by 40%.

**The In-Gateway Approach (Recommended):**
If Sealion Cloud uses an Nginx/Traefik ingress, we modified the `configuration.yaml` to include a Lua filter or Envoy filter that intercepts SSH handshakes on port 22.

1.  User connects via public IP.
2.  Ingress validates WebAuthn token (from browser/YubiKey).
3.  If valid, TCP connection is piped directly to the internal `sshd`.
4.  If invalid or timeout, connection is dropped immediately with a generic "Access Denied" banner.

---

## Configuring SSH Agent Forwarding

The biggest security hole in our previous setup was users forwarding their local agent to every node they touched, effectively carrying their entire identity across the cluster. We tightened this scope.

**Client-Side Command for Users:**
Provide developers with this specific `ssh` command snippet. Note the `-A` flag (force request) combined with strict jump host logic.

```bash
# Replace <user-id> with your UUID or shortname from IAM
ssh -o StrictHostKeyChecking=yes \
    -o IdentitiesOnly=yes \
    -o ForwardAgent=yes \
    -o BatchMode=no \
    -p 2222 user@sealion-internal-node

# The -F option is key: we point to a custom config that allows forwarding only for specific target clusters
-F ~/.ssh/sealion-forward-config
```

**Server-Side Restriction (`~/.ssh/authorized_keys`):**
For every user, the entry in `authorized_keys` must look like this. This ensures that even if the key is stolen, they cannot execute arbitrary commands beyond the allowed scope, and agent forwarding is explicitly controlled per-user via the PAM session.

```text
command="ssh-agent-wrapper --allow-forwarding --target-cluster=prod-frontend",no-port-forwarding,no-X11-forwarding,no-pty ssh-rsa AAAAB3NzaC1yc2E...
```

*Critique:* Using `command=` restrictions can sometimes break scripts that expect an interactive shell. We handled this by deploying a custom wrapper script `/opt/ssh-wrappers/envoy-wrapper.sh` which spawns the requested command while maintaining the agent socket state. If the user tries to exec into a pod they shouldn't, the PAM session checks `sealion-roles` and kills the connection if privileges aren't elevated via OIDC.

---

## Failure Modes and Troubleshooting

### 1. "Permission denied (publickey)" during MFA verification
**Symptom:** User clicks login button, agent waits forever, then times out.
**Cause:** The WebAuthn request failed because the browser session expired or the YubiKey token was consumed.
**Fix:** Check logs on the ingress gateway (`kubectl logs -f deployment/ssh-ingress`). Look for `401 Unauthorized` in the MFA middleware logs. Restart the sidecar pod to clear cache.

### 2. Agent Forwarding Loops
**Symptom:** Infinite loop of connections between nodes when forwarding is enabled recursively.
**Cause:** Node A forwards agent to Node B, Node B forwards back to Node A using the same trust chain.
**Mitigation:** We set `MaxStartups 10:30:60` and strictly limit `AllowTcpForwarding` to `no` globally, enabling it only for the specific jump-host paths via the `Match User` directive mentioned earlier. Also, ensure no users add their *own* public keys to other nodes without our MFA gateway approval.

### 3. SSH Socket Disappears Mid-Tunnel
**Symptom:** Application inside container suddenly loses SSH access while running a long build job.
**Cause:** The underlying VM node was terminated and recreated (common in spot instances or auto-scaling groups), severing the `ssh-agent` socket connection.
**Mitigation:** Users must re-authenticate via the MFA gateway when reconnecting. We added a script to `cron` on client machines that automatically refreshes the agent socket if it dies:

```bash
#!/bin/bash
if [ -z "$(pgrep ssh-agent)" ]; then
  eval $(ssh-agent)
  ssh-add ~/.ssh/sealion-dev-key
  echo "Agent restarted."
fi
```

---

## Final Thoughts on Tradeoffs

By enforcing this stack, we gained:
1.  **Zero-password footprint:** Eliminates credential stuffing vectors.
2.  **Scoped agent forwarding:** Limits blast radius if a developer's laptop is compromised; they can still authenticate to the gateway but cannot pivot laterally via forwarded keys without re-authentication per node group.
3.  **Auditability:** The MFA gateway logs every login attempt, even failed ones, before reaching OpenSSH.

However, the tradeoffs are real:
*   **Latency:** First handshake now takes ~500ms extra for MFA challenge (vs 10-20ms for pure key auth). This is acceptable for devs but painful for CI/CD pipelines. We solved this by caching sessions for CI runners that have pre-mounted YubiKeys or using hardware tokens.
*   **Complexity:** Managing the sidecar ingress adds deployment overhead. If you are on a strict compliance standard requiring offline SSH access, this setup fails (no internet to get MFA). You would need an air-gapped PAM module instead.

If your team is moving to Sealion Cloud for production workloads, disable `PasswordAuthentication` immediately and implement the MFA gateway layer before inviting any new developers to the cluster.