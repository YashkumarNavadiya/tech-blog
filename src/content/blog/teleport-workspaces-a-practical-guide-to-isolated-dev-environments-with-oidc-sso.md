---
title: 'Teleport Workspaces: A Practical Guide to Isolated Dev Environments wi'
description: '# Teleport Workspaces: A Practical Guide to Isolated Dev Environments
  with OIDC SSO...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: teleport-workspaces-a-practical-guide-to-isolated-dev-environments-with-oidc-sso
---

# Teleport Workspaces: A Practical Guide to Isolated Dev Environments with OIDC SSO

I've spent the last few weeks rolling out isolated development environments for our backend team using Teleport's Workspaces feature. The goal was simple: give each developer (and their ephemeral containers) access only to specific Kubernetes namespaces and MySQL replicas without needing static long-lived credentials or broad RBAC policies.

Below is exactly how I configured it, the tradeoffs I encountered during the pilot, and where things broke so you can avoid them.

## Architecture Overview

The pattern we are building follows this topology:
- **Teleport Server**: Manages sessions, certificates, and identity.
- **Teleport Workspaces**: Defines logical environments (e.g., `dev-west`, `staging-eu`).
- **Kubernetes Cluster(s)**: Target clusters where namespaces are scoped.
- **Identity Provider**: Keycloak or Auth0 acting as OIDC provider.
- **Dev Nodes**: Standalone Linux VMs (not necessarily joining the cluster) that connect to Teleport via SSH.

We do **not** require dev nodes to join the Teleport server as Kubernetes nodes; they just need SSH access and a Teleport client agent running locally. The workspace permissions are enforced at the Teleport level before a shell is even established.

## Step 1: Prerequisites and Deployment Assumptions

Before touching configs, ensure you have:
- A running Teleport server (version 14.0+ recommended for latest workspace features).
- OIDC provider configured in Teleport (`/etc/teleport/config.yaml`).
- At least one Kubernetes cluster registered with Teleport via the `tsh k8s` API or by adding node roles.

My deployment used a single HA pair of Teleport servers behind an Nginx ingress. For the dev environment, we spun up three small VMs (2 vCPU, 4GB RAM) running Ubuntu 22.04 with SSH port 22 open to our corporate firewall but nothing else.

## Step 2: Configuring OIDC SSO in Teleport

Edit your Teleport configuration file (`/etc/teleport/config.yaml`). Under `auth_service`:

```yaml
auth_service:
  enabled: true
  cluster_name: mycompany-dev
  trust_domain: mycompany.dev.svc

# Enable OIDC
static_tokens: false
web_login_user_authentication_type: "oidc"
user_database_type: "external"

oidc_provider:
  auth_url: https://auth.internal.net/realms/mycompany/protocol/openid-connect/auth
  token_url: https://auth.internal.net/realms/mycompany/protocol/openid-connect/token
  client_id: teleport-client-id
  client_secret_env_var: OIDC_CLIENT_SECRET

# Map OIDC claims to Teleport user attributes
openid_connect_user_mapping:
  username: preferred_username
  email: email
  groups: groups  # Will be used for workspace scoping later
```

After applying the config, restart Teleport:

```bash
sudo systemctl restart teleport
```

Test login with `tsh login --web-browser`. Verify that your OIDC group membership (e.g., `dev-team`, `infra-sre`) appears in the user's metadata.

## Step 3: Defining Workspaces and Permission Scoping

Workspaces are defined in Teleport's server configuration or via Terraform/Ansible playbooks using the `tsh workspace create` command or editing `config.yaml` directly.

Here is a minimal example of a workspace config embedded in `config.yaml`:

```yaml
workspace:
  enabled: true

workspaces:
  - name: dev-west
    description: "Development environment for US West team"
    type: kubernetes
    target_cluster_name: cluster-west-internal
    access_filter:
      namespaces: ["dev-team-namespace"]
      service_accounts: ["svc-dev-tools"]
    rbac_filter:
      - role: "developer-read-only"
        resource_type: "kubernetes_namespace"
        resource_name: "*.dev-team-namespace.*"
    sso_requirements:
      allowed_groups: ["dev-west-team"]
      
  - name: staging-eu
    type: kubernetes
    target_cluster_name: cluster-east-internal
    access_filter:
      namespaces: ["staging-team-nl", "staging-team-de"]
    sso_requirements:
      allowed_groups: ["infra-sre", "dev-staging-eu"]
```

Note that `rbac_filter` here is a high-level abstraction; Teleport will combine this with global RBAC rules and generate the final session token restrictions. You must also define custom roles in your Kubernetes clusters (RBAC `ClusterRoleBinding`) that map to these permission boundaries.

To apply, reload Teleport:

```bash
teleport operator reload --config /etc/teleport/config.yaml
```

Then verify workspace registration:

```bash
tsh list workspaces
# Output should show "dev-west" and "staging-eu" with their cluster bindings.
```

## Step 4: Linking Dev Nodes to a Workspace

On each developer machine, install the Teleport client (binary or package manager):

```bash
curl -L https://get teleport.sh | sh
sudo tee /etc/teleport/teleport.conf <<EOF
auth_server_add 'tcp://<teleport-primary>:3024'
client_name 'dev-node-ubuntu-01'
log_std_out true
enable_ssh_sessions true
enable_web_login false  # Optional: disable if not using tsh ui
EOF

sudo tee /etc/teleport/ssh_known_hosts <<EOF
<teleport-primary>:3024 <sha256-base64-hash-of-cert>
EOF
```

Authenticate to Teleport with your OIDC credentials (no password prompts if SSO is enforced):

```bash
tsh login --web-browser --domain mycompany.dev.svc
```

Now you can check which workspaces are available:

```bash
tsh workspace list --available
# Output will list "dev-west", "staging-eu" etc. depending on your cluster registration and user group.
```

Switch context to a specific workspace for isolated sessions:

```bash
tsh workspace use dev-west
```

This sets the `--workspace` flag implicitly for all subsequent commands until switched away.

## Step 5: Running Isolated Development Sessions

To spin up an ephemeral development container in a scoped namespace, we use a combination of Teleport session recording and kubectl over the Teleport-authenticated SSH tunnel.

Example workflow inside a Teleport session on a dev node:

```bash
# Start an interactive shell with workspace context recorded
tsh ssh root@cluster-west-internal --workspace=dev-west --record
```

Inside that shell, you can now run kubectl commands restricted to the dev namespace:

```bash
kubectl get pods -n dev-team-namespace
kubectl exec deploy/frontend-web --init-container -it bash
```

Teleport will automatically attach audit logs and session recordings if configured in `config.yaml`:

```yaml
teleport_aws_s3:
  bucket: teleport-audit-logs
  key_prefix: sso-workspaces/
session_recording:
  enabled: true
  type: s3
```

After the developer is done, exit the session. The ephemeral node remains active but no longer has shell access unless explicitly re-authenticated.

## Step 6: Failure Modes and Tradeoffs I Encountered

### 1. OIDC Group Synchronization Lag

**Issue:** When a user was moved from `dev-west-team` to another group in Keycloak, Teleport did not pick up the change immediately; sessions persisted until token refresh (~5 minutes by default).

**Impact:** Users could accidentally access `staging-eu` if they held cached tokens while transitioning roles.

**Mitigation:** Reduce OIDC token lifetime and enable short-lived JWT validation intervals. Configure Keycloak to push group membership changes via webhook or manual audit sync every 10 minutes.

```yaml
oidc_provider:
  # Shorten token expiration from default 2h to 30m for dev envs
  refresh_token_lifetime: 30m
  id_token_issuer_url: https://auth.internal.net/realms/mycompany/.well-known/openid-configuration
```

Also, enforce re-authentication on workspace switch:

```bash
tsh logout
tsh login --web-browser
```

### 2. Kubernetes RBAC Drift Between Clusters

**Issue:** We assumed that defining workspaces with `access_filter` would be enough. However, Teleport relies on the underlying K8s API for resource listing and execution. If a developer's user didn't exist in the target cluster's OIDC mapping or lacked a corresponding ServiceAccount token binding, commands like `kubectl get pods` failed despite valid Teleport session.

**Impact:** False positives during access reviews; developers blocked mid-session with confusing errors.

**Resolution:** Use Teleport's built-in service account proxy for Kubernetes access:

```bash
# Generate temporary kubeconfig for a workspace-specific role
tsh kube create \
  --workspace=dev-west \
  --namespace=dev-team-namespace \
  --role=kube-admin-dev \
  > ~/kubeconfig-workspace.yaml
```

Then apply that kubeconfig to `kubectl` instead of relying on global cluster RBAC. This decouples Teleport permissions from direct K8s user tokens.

### 3. Session Recording Storage Costs

**Issue:** Enabling S3 session recording for all dev workspaces led to unexpected cost spikes because we didn't implement lifecycle policies.

**Impact:** Audit storage bills jumped by 40% in the first month.

**Fix:** Add retention rules at the Teleport level via external scripts or configure MinIO/Cloudflare R2 with cheap tiers:

```bash
# Example AWS CLI lifecycle rule applied post-upload
aws s3api put-lifecycle-configuration \
  --bucket teleport-audit-logs \
  --lifecycle-configuration '{ "Rule": [{"ID":"workspace-dev", "Status":"Enabled", "Filter":{"Prefix":"sso-workspaces/workspace"}, "Expiration":{"Days":7}}]}'
```

### 4. SSH Agent Integration Limitations

**Issue:** Developers wanted to use local `ssh-add` keys for additional isolation, but Teleport's workspace mode overrides SSH agent forwarding in favor of its own certificate-based auth.

**Impact:** Some tools expecting standard SSH key auth failed silently.

**Workaround:** Allow optional hybrid auth in Teleport by enabling both OIDC and public key login:

```yaml
auth_service:
  allowed_user_groups: ["*"] # Allow fallback
public_key_auth_enabled: true
```

But this reduces the "zero-trust" benefit of SSO-only isolation. In production, we locked down to OIDC-only for full auditability.

## Final Thoughts and Recommendations

Teleport Workspaces provide a clean way to isolate dev environments with strong identity boundaries via OIDC SSO. The setup isn't trivial—you need tight integration between your IdP, Kubernetes RBAC, and Teleport's session policy engine.

Key takeaways:
- Don't rely solely on workspace filters; enforce them at the K8s level too.
- Keep OIDC token lifetimes short for dynamic team rotations.
- Monitor audit storage growth proactively.
- Plan for hybrid auth fallback only if necessary; pure SSO is more auditable.

If you're rolling this out, start with a non-critical namespace and iterate on your OIDC sync intervals before pushing to prod workloads.