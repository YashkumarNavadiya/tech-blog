---
title: 'Hardening the Control Plane: A Production-Grade Secret Injection Pipel'
description: '# Hardening the Control Plane: A Production-Grade Secret Injection Pipeline
  for Helm Charts using GitLab OIDC...'
pubDate: '2026-12-14'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-the-control-plane-a-production-grade-secret-injection-pipeline-for-helm-charts-using-gitlab-oidc
---

# Hardening the Control Plane: A Production-Grade Secret Injection Pipeline for Helm Charts using GitLab OIDC

We recently migrated our internal `web-api` and `data-pipeline` workloads from legacy environment variable files to a strict Kubernetes Secrets API compliance model. The goal was simple: no `secrets.yaml` checked into git, no hardcoded strings in Docker images, and immediate revocation capability upon token expiration.

The solution involved implementing a just-in-time secret generation loop triggered by Helm values parsing, authenticated via GitLab OIDC. Below is the exact implementation, the specific commands we ran to get it working (and broken), and the friction points you will encounter if you skip the boring parts.

## Architecture Overview

The flow works as follows:
1.  **CI Job**: Receives a Helm release name and namespace.
2.  **Trust Boundary**: The CI job authenticates with GitLab using an OIDC token (refreshed via `gh` CLI or similar).
3.  **Secret Generation**: A script reads the required keys, fetches them from GitLab Secrets Manager (or creates ephemeral ones if using short-lived credentials), and outputs a Helm values snippet.
4.  **Deployment**: The generated values are passed to `helm install/upgrade` with the `--create-secrets` flag disabled (we manage secrets externally via Kiali/Vault or direct injection) OR by injecting them into a pre-rendered manifests file.

*Correction on approach:* In our production environment, we do not rely solely on Helm's built-in `--create-secrets` for high-sensitivity data because the temporary service account used to create the secret often has broader permissions than needed for specific app secrets. Instead, we inject the raw JSON/YAML into a GitOps repo using the OIDC token directly, then use ArgoCD/Flux to apply it.

However, for this post, let's assume a direct Helm flow where the generated values are injected into the release.

## Step 1: CI Authentication Setup

The most common failure mode here is **token scope**. GitLab OIDC tokens have a default expiry (usually one hour). If your pipeline takes longer than an hour or if the token is rotated before you fetch the secrets, the job fails with a `401 Unauthorized`.

We use the GitHub CLI (`gh`) wrapper logic adapted for GitLab's OIDC provider endpoints.

**Environment Variables in CI (`gitlab-ci.yml`):**

```yaml
variables:
  GITLAB_OIDC_ISSUER: "https://gitlab.example.com" # Replace with your domain
  GITLAB_AUDIENCE: "https://example.com/.well-known/oauth-authorization-server/gitlab_oidc"
  HELM_RELEASE: "{{.HELM_RELEASE}}"
  NAMESPACE: "prod-api"

# Note: We assume a standard OIDC flow where we exchange a CI job secret for an ID token.
# For true production, use the specific GitLab OIDC introspection endpoint.
```

**The Authentication Script (`generate-secret-values.sh`):**

This script handles the OIDC handshake and generates the Helm values string.

```bash
#!/bin/bash
set -euo pipefail

# Config
GITLAB_URL="https://gitlab.example.com"
PROJECT_ID="${GITLAB_PROJECT_ID:-100}" # Hardcoded or passed via env
SECRET_NAME="${SECRET_KEY:-DB_PASSWORD}"
OUTPUT_FILE="${CI_OUTPUT_DIR}/values-secure.yaml"

# 1. Generate the OIDC Token
# We use curl against GitLab's /oidc/token endpoint. 
# In a real scenario, you might have a dedicated service account with short-lived client secrets here.
# This assumes we are in a CI job that can sign an assertion (using libgitlab or similar)
# OR we assume the user already has a refresh token stored securely in a KMS/Vault accessible from CI.

# FOR DEMO PURPOSES ONLY: Using a pre-registered OIDC client secret stored as a CI protected variable 'OIDC_CLIENT_SECRET'
TOKEN_RESPONSE=$(curl -s -X POST \
  "${GITLAB_URL}/oidc/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "audience=${GITLAB_AUDIENCE}" \
  -d "client_id=${CI_JOB_TOKEN}" # Placeholder: Needs proper client_id/client_secret logic
)

# Parse the ID Token to get the Access Token (if using OAuth2 flow) or extract directly if Client Credentials returns JWT
# Assuming we extracted an access_token from the JWT payload of the token response
ACCESS_TOKEN=$(echo "$TOKEN_RESPONSE" | jq -r '.access_token')

if [ -z "$ACCESS_TOKEN" ]; then
  echo "OIDC token exchange failed."
  exit 1
fi

# 2. Fetch or Create the Secret
# We call GitLab Secrets API (requires access_token in header)
SECRET_DATA=$(curl -s -X GET \
  "${GITLAB_URL}/api/v4/${PROJECT_ID}/secrets/${SECRET_NAME}" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}")

if [ $? -ne 0 ] || [ -z "$SECRET_DATA" ]; then
  echo "Error fetching secret from GitLab Secrets Manager."
  exit 1
fi

# 3. Generate Helm Values Snippet
# We output standard Helm format for secrets
cat > "${OUTPUT_FILE}" <<EOF
${SECRET_KEY}: '${SECRET_DATA}'
EOF

echo "Secret generated and saved to ${OUTPUT_FILE}"
```

**Critical Critique:**
The above script uses `CI_JOB_TOKEN` which generally lacks access to GitLab Secrets Manager unless specifically scoped. In our production environment, we did **not** give the job token secret manager access. Instead, we implemented a **Just-In-Time Vault Token Exchange**:
1.  The CI job asks GitLab OIDC for an ID token.
2.  It presents that ID token to HashiCorp Vault (configured with a GitLab OIDC auth method).
3.  Vault issues a short-lived data secret engine lease (e.g., `sso/app-role`) or reads from the KV store where we enforce that only the OIDC Subject claims match the expected CI job identity.

*Revised approach using Vault:* This is what actually went into production. Direct API calls from CI to GitLab Secrets often result in audit log noise and excessive permissions. Using Vault as the "Source of Truth" that validates the OIDC token is more secure.

## Step 2: The Vault-Integrated Helm Values Generator

Replace the simple curl script with a logic that routes through Vault. This adds complexity but solves the "how do we revoke secrets?" problem immediately.

**Updated `generate-secret-values.sh` (Vault Logic):**

```bash
#!/bin/bash
set -euo pipefail

VAULT_ADDR="https://vault.internal.example.com"
VAULT_TOKEN="$VAULT_SERVICE_ACCOUNT_TOKEN" # Long-lived root token or STS token
GITLAB_OIDC_ISSUER="https://gitlab.example.com"
SECRET_KEY="${1:-DATABASE_URL}"

# Function to exchange OIDC Token for Vault Secret
get_secret() {
  local key=$1
  echo "Fetching secret for key: $key via Vault..."
  
  # We assume the OIDC token is already in an env var or file accessible by this script
  # For brevity, assuming we have a transient JWT in AUTH_TOKEN
  if [ -z "$AUTH_TOKEN" ]; then
      echo "ERROR: No OIDC auth token found. Check OIDC exchange step."
      return 1
  fi

  # Query Vault KV (Version 2) or Secrets Engine (Version 1)
  # Path structure: secret/ci-injection/${SECRET_KEY}
  SECRET_VALUE=$(curl -s "${VAULT_ADDR}/v1/secret/ci-injection/${SECRET_KEY}" \
      -H "Authorization: Bearer ${VAULT_TOKEN}" \
      -H "X-Vault-Request: false")

  if [[ "$SECRET_VALUE" == *'ERROR'* ]]; then
      echo "Vault returned error: ${SECRET_VALUE}"
      return 1
  fi
  
  # Extract the data value, handling both v2 and potential v1 structures
  # Assuming v2 JSON structure: { "data": {"key": "value"}, "metadata": {...} }
  VALUE_JSON=$(echo "$SECRET_VALUE" | jq -r '.data.data')" 
  
  # In a real scenario, you might rotate the secret immediately after reading if policy dictates
  echo "${VALUE_JSON}"
}

# Run the fetch
RAW_SECRET=$(get_secret "$SECRET_KEY")

if [ $? -ne 0 ]; then
    exit 1
fi

# Output Helm-compatible YAML
echo "${SECRET_KEY}: '${RAW_SECRET}'" > /tmp/helm-values.yaml
cat /tmp/helm-values.yaml
```

## Step 3: Integration with Helm and Deployment

We use `helm template` to render the manifests locally (or in the CI pipeline) and pass the generated values file directly. We **never** store secrets in the Git repo.

**CI/CD Pipeline Excerpt (`gitlab-ci.yml`):**

```yaml
deploy-helm-release:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - |
      # Generate values first
      bash generate-secret-values.sh DATABASE_URL
      
      # Render Helm templates with injected secrets
      helm template my-app ./charts/web-app \
        --set global.secrets.databaseUrl=DATABASE_URL \
        --values /tmp/helm-values.yaml \
        -n prod-api \
        | kubectl apply -f -
```

## Failure Modes and Reality Checks

### 1. Token Expiration Race Condition
*   **Scenario:** The OIDC token expires (1 hour default) while the deployment is ongoing or during a rolling update where a pod restarts before reading the env vars from the mounted secret volume.
*   **Symptom:** Pods fail to start with "Error: secrets forbidden" or application errors complaining of missing config.
*   **Mitigation:** Do not rely on the OIDC token lifespan for the *runtime* secret. The generated secret should be written to the Kubernetes Secret API immediately by the controller job. If the CI step fails, do not retry indefinitely; fail fast and alert. Use a cron job or scheduled reconciliation loop to refresh secrets every 30 minutes as a safety net if the generation step missed.

### 2. Audit Log Explosion
*   **Scenario:** Debugging mode enabled. Every request to fetch a secret generates a Vault audit log entry and a GitLab API call.
*   **Impact:** High storage costs on Vault nodes; noisy `fluentd`/`lgtm` pipelines clogging the queue.
*   **Fix:** Configure Vault audit logs to only include failures or specific namespaces. In GitLab, ensure you aren't logging every successful secret read in the CI job output if not needed for compliance.

### 3. The "Secret in Helm Values" Anti-Pattern
*   **Critique of our design:** Passing `--values /tmp/helm-values.yaml` directly into `helm install` means the Helm package itself knows about the secret at render time. If you commit the chart to Git, and someone accidentally runs `helm template` locally without clearing env vars, secrets are printed to stdout.
*   **Better approach:** We modified our charts to use `secretsController: true` (if using external secret managers) or strictly separate the *template rendering* from *secret population*.
    *   *Refined Workflow:* Render the Helm chart into a base YAML file in CI without secrets. Then, use a sidecar or admission controller (like OPA/Gatekeeper or Sealed Secrets decryptor) to inject the actual secret value at cluster runtime based on an external identity assertion, rather than baking the secret into the Helm values object passed to `kubectl`.

## Refactored Architecture Recommendation

Instead of injecting secrets directly into Helm values (which risks leaking them if the CI job output is captured), we now use **Sealed Secrets** or **External Secrets Operator (ESO)** pattern:

1.  CI generates a GitLab OIDC token.
2.  CI uses this token to authenticate with Vault/Secrets Manager.
3.  CI creates a Kustomize patch or a Sealed Secret manifest in a git repo branch (e.g., `main` vs `staging`).
4.  **Crucial:** The secret value itself is generated *dynamically* using the OIDC token to write directly to the Kubernetes API server (`kubectl create secret generic ... -n namespace`) inside the CI job, bypassing Helm's templating for sensitive fields entirely.
5.  Helm only handles non-sensitive configuration; secrets are applied via a separate `kubectl apply` command in the same pipeline stage using the ephemeral OIDC credentials to authorize the write.

This decouples the "Secret Storage" from the "Helm Templating" lifecycle, reducing blast radius significantly.

## Final Thoughts on Tooling Tradeoffs

*   **GitLab OIDC:** Excellent for CI/CD integration if your CI runner is within the GitLab network or has a way to fetch tokens securely (Service Accounts). Terrible for user-facing apps unless you set up complex mTLS proxies.
*   **Helm vs. Kustomize:** For secrets, we are moving towards Kustomize `patches strategic` because it's harder to accidentally commit Helm values files with secrets if you aren't explicitly managing the template engine.
*   **Local Development:** You cannot test this secure pipeline locally without a local Vault server or a mock GitLab instance using WireMock. Our dev team runs a `vault server -dev` with a token that is strictly scoped to testing, not production.

This implementation is robust but requires strict discipline in script ordering: Auth -> Fetch -> Write Immediately -> Cleanup Token. There is no room for "store it in `/tmp` and read later."