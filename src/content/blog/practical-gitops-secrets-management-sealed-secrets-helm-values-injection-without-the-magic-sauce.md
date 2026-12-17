---
title: 'Practical GitOps Secrets Management: Sealed Secrets + Helm Values Inje'
description: '# Practical GitOps Secrets Management: Sealed Secrets + Helm Values
  Injection — Without the Magic Sauce...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: practical-gitops-secrets-management-sealed-secrets-helm-values-injection-without-the-magic-sauce
---

# Practical GitOps Secrets Management: Sealed Secrets + Helm Values Injection — Without the Magic Sauce

I've spent too many years spinning up ephemeral clusters just to test an idea because managing secrets manually in a CI pipeline is a nightmare. The goal here isn't to build a monolithic vault system; it's to get a production-ready, auditable workflow where secrets are stored in Git (encrypted) and injected into Helm releases during the render phase.

This guide walks through implementing this pattern using Bitnami's `sealed-secrets-controller`, `kubectl-sealed-secrets` for encryption, and standard Helm templating for value merging. I'll also discuss why this approach is failing us occasionally and how to mitigate it.

## The Architecture in a Nutshell

We are avoiding direct plaintext secrets in Git. Instead:
1.  **Secret Storage**: Encrypted YAML files (`secrets.yaml`) live in your `charts/secrets` directory.
2.  **Encryption Key**: A single base64-encoded private key is stored in `kustomize/` or a separate S3 bucket; the public key goes into the controller's configmap.
3.  **Deployment Flow**:
    *   CI builds the Helm chart, rendering templates that reference values from the sealed secret.
    *   `kubectl apply -f secrets.yaml` decrypts them to `deployment.yaml` equivalents on the cluster side.
    *   Helm renders final manifests using those decrypted values or passes the Sealed Secret resource itself as a dependency if the app supports mounting it directly (though most apps expect standard EnvVar mounts, so we usually decrypt inside the CI/CD environment before applying).

*Correction note*: Wait, there's a nuance here. If you use `sealed-secrets`, you cannot simply "read" the secret values in the CI pipeline to inject them into Helm charts unless you have the private key locally (which defeats security) OR you rely on the `sealed-secrets-controller` running in production to decrypt *after* deployment.

The correct pattern for GitOps with Sealed Secrets involves a slight deviation from pure "values injection" during build time if we want strict security:
1.  Apply the `SealedSecret` object to the cluster.
2.  Let the controller create the actual `Secret`.
3.  Helm templates usually reference standard K8s secrets mounted as volumes or env vars.
4.  **The Problem**: If your app needs a specific value (e.g., `postgres-password`) *before* the secret is mounted, and you are using Sealed Secrets, how do you pass that to Helm's `values.yaml` during the render step?

**The Solution**: You don't pass them during render. You let the `sealed-secrets-controller` create the raw Secret first. Your Helm charts then mount that secret as a volume (`/secrets/db-password`) or env var. The application reads it at runtime.

However, many engineers want to avoid mounting large secrets and prefer env vars for simplicity. To do this with Sealed Secrets requires injecting the *decrypted* value into the Helm values file **after** decryption but **before** chart rendering. This implies the CI/CD runner needs the private key temporarily.

Let's build the setup assuming we use a sidecar or local decrypt step to inject values, as that's the most flexible pattern, acknowledging the trade-off of exposing the key to the CI agent.

## 1. Prerequisites and Controller Setup

First, ensure the `sealed-secrets-controller` is running in your cluster. Without this, you cannot apply sealed secrets.

```bash
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.20.0/controller-manifest.yaml
```

Verify it's up:
```bash
kubectl get pods -n kube-system | grep sealed-secret
```

You need the public key injected into the controller's ConfigMap so it can encrypt data, but the decryption happens server-side automatically upon `apply`.

## 2. Creating the Sealed Secret

Let's define a PostgreSQL secret. We generate a random password programmatically or via CI variable substitution (e.g., `${DB_PASSWORD}`).

**File**: `secrets/secrets.yaml`

```yaml
apiVersion: sealedsecrets.bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: app-postgres-secrets
spec:
  encryptedData:
    username: e3NoZmVsbGUu...
    password: e3NoZmVsbGUu...
    app-db-url: e3NoZmVsbGUu...
  template:
    metadata:
      name: postgres-secrets-deploy
      namespace: production
    secret:
      type: Opaque
      data:
        username: {{ .username }}
        password: {{ .password }}
        app-db-url: {{ .app-db-url }}
```

*Critique*: Notice the `template` section. This is where you define the structure of the resulting Kubernetes Secret. The `encryptedData` fields are base64-encoded blobs generated by the CLI using your private key.

**Generate the Sealed Secret**:
You need your private key (`~/.ssh/id_rsa.pub` style public key for signing, but here we talk about the sealed-secrets controller key). Let's assume the standard `kubeseal` workflow.

```bash
# Replace <your-public-key> with the output of get-kube-key.sh or similar from your setup script
# For a single-user dev cluster, you often just have one private/public pair stored in K8s namespace.

export KS_KEY=$(cat keys/sealed-secrets.pub) 
export KS_PRIVATE_KEY=$(cat keys/sealed-secrets.pem) # Required for kubeseal to encrypt if using standalone controller mode or specific setups

# NOTE: Standard Sealed Secrets use a public key to encrypt and private key on cluster to decrypt.
# You usually store the PUBLIC KEY in the Secret's data field in kustomize/namespace and the PRIVATE KEY in your CI agent vault.

# Let's assume we have generated the encrypted blob manually for this example or via kubeseal:
kubeseal --private-key keys/sealed-secrets.pem \
  -f secrets/secrets.yaml > secrets/secrets-enc.yaml
```

Deploy it:
```bash
kubectl apply -f secrets/secrets-enc.yaml
```

**Verification**: Check that the real secret exists. The controller automatically creates a `Secret` named `postgres-secrets-deploy` (matching the template spec) with the decrypted data.

```bash
kubectl get secret postgres-secrets-deploy -n production -o yaml
```

You will see the plaintext `password` and `username` fields are now populated in standard K8s Secret format.

## 3. Integrating with Helm Values Injection

This is the tricky part. Standard Helm templates don't natively understand Sealed Secrets. They expect raw values.

If your application expects environment variables (e.g., `PGPASSWORD`) rather than mounted volumes, you have two options:
1.  **Mount the Secret Volume**: Best practice. The app reads files `/var/run/secrets/postgres-username` and `/var/run/secrets/postgres-password`. Helm just points to the secret name. No value injection needed.
    *   `values.yaml`: `secrets: enabled: true, name: postgres-secrets-deploy`
2.  **Value Injection (The "Hard" Way)**: You want to inject `password: <plaintext>` into `values.yaml` so the app reads an env var. To do this, you must decrypt the secret in your CI/CD pipeline before rendering Helm.

### The CI Pipeline Strategy

We need a step that fetches the private key (from a secure vault or injected artifact), decrypts the sealed secret, and generates the values file.

**Step 1: Fetch Private Key**
In your GitHub Actions, GitLab CI, or Jenkins job, retrieve the private key from AWS KMS, HashiCorp Vault, or a pre-encrypted artifact stored in S3 (decrypted in-memory). *Never commit this key to Git.*

**Step 2: Decrypt Sealed Secret**

```bash
# Using kubeseal locally with the private key
kubeseal --private-key <path-to-private-key> -f secrets/secrets.yaml > decrypted-secret.json
# Wait, kubeseal outputs YAML. 
kubeseal --private-key <path-to-private-key> -f secrets/secrets.yaml > secrets/secrets-actual.yaml
```

**Step 3: Extract Values and Generate Helm Values**

You can write a script to extract the values from the decrypted Secret object (using `kubectl` logic locally) or parse the JSON/YAML output.

```bash
#!/bin/bash
# decrypt_and_generate_values.sh
set -e

PRIVATE_KEY_PATH="${PRIVATE_KEY_PATH:-./keys/sealed-secrets.pem}"
SEAL_FILE="./secrets/secrets.yaml"
OUTPUT_VALUES="./charts/production/values-prod.yaml"

# Decrypt
kubeseal --private-key "$PRIVATE_KEY_PATH" -f "$SEAL_FILE" > /tmp/decrypted-secret.yaml

# Extract specific values using yq (install yq if not present)
# This assumes the decrypted secret structure matches our template
DB_PASSWORD=$(yq '.data.password' < /tmp/decrypted-secret.yaml | base64 -d)
DB_USERNAME=$(yq '.data.username' < /tmp/decrypted-secret.yaml | base64 -d)
DB_URL=$(yq '.data.app-db-url' < /tmp/decrypted-secret.yaml | base64 -d)

# Generate the Helm values file
cat > "$OUTPUT_VALUES" <<EOF
secrets:
  enabled: true
  username: ${DB_USERNAME}
  password: ${DB_PASSWORD}
  connectionUrl: ${DB_URL}
EOF

echo "Generated $OUTPUT_VALUES"
```

Now your CI pipeline renders the chart using this generated values file.

### Helm Chart Template Adjustments

Your `templates/deployment.yaml` inside your Helm chart should look like this:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  template:
    spec:
      containers:
        - name: app
          env:
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: postgres-secrets-deploy # Uses the Sealed Secret controller output
                  key: username
            - name: DB_PASS
              valueFrom:
                secretKeyRef:
                  name: postgres-secrets-deploy
                  key: password
            # Alternatively, if using injected env vars from values.yaml:
            # - name: DB_URL
            #   valueFrom:
            #     configMapKeyRef:
            #       name: app-config
            #       key: db-url
```

*Correction*: If you inject into `values.yaml`, you might want to mount the secret as a volume directly in the Helm template, bypassing env var injection entirely for security best practices. The script above generates values, but if you are mounting secrets via Kubernetes API objects (which is what Sealed Secrets creates), you don't strictly need the plaintext values in `values.yaml` unless your app explicitly requires reading them as environment variables at startup before the volume mount is fully operational (rare).

**Recommended Hybrid Approach**:
1.  Keep `sealed-secrets.yaml` in Git.
2.  Do **not** inject plaintext into Helm `values.yaml`.
3.  Instead, have your Helm chart accept the *name* of the secret as a value: `secrets.secretName: postgres-secrets-deploy`.
4.  In the template, mount that secret directly.
    *   This removes the need to decrypt and re-encrypt or handle private keys in the CI pipeline for value injection. The controller handles the decryption automatically on the cluster side.

**Why this is better**: It eliminates the need to store/rotate the private key in your CI agent if you don't want to. You only need the public key (which is safe in Git) to generate the Sealed Secret initially? No, you need the private key to *apply* it initially.
Actually, `kubeseal` requires the private key to encrypt. The controller uses its own private key.
Standard flow:
1.  Generate Sealed Secret using your CI's private key (stored securely).
2.  Apply Sealed Secret.
3.  Controller creates standard Secret.
4.  Helm chart references that standard Secret by name.

This avoids injecting plaintext into Helm values entirely. The "injection" happens via the K8s API server reconciling the SealedSecret -> Secret transformation.

## 4. Failure Modes and Gotchas

Here is where things break in production, based on my experience:

### A. Key Rotation Nightmare
If you rotate the private key used to sign/seal secrets, **all existing Sealed Secrets become invalid**. The controller can no longer verify them, and `kubectl delete` or even reading them fails because the cluster thinks they are untrusted.
*   **Mitigation**: Rotate keys sparingly. If rotation is needed, you must migrate all existing sealed secrets using a temporary bridge tool or by exporting them, changing the key, and re-sealing everything (risky during migration window).

### B. CI/CD Pipeline Latency
The `kubeseal` command + decryption step adds ~200ms to your build time, negligible usually. However, if you use external secrets managers (like AWS Secrets Manager) for the private key retrieval, network latency can spike build times significantly.
*   **Fix**: Cache the decrypted artifact or keep the private key in a local ephemeral vault mounted into the CI runner.

### C. The "Race Condition" on Deployment
If you update a Sealed Secret, the controller updates the underlying `Secret` object asynchronously (usually seconds). If your Helm deployment happens immediately after `apply -f sealed-secret.yaml`, your pods might start with stale environment variables if they are not yet mounted from the updated Secret.
*   **Fix**: Add a small `sleep` or rely on K8s liveness probes. Better yet, use an operator like External Secrets Operator that watches for changes and reconciles faster, but that moves away from Sealed Secrets. For Sealed Secrets, just let the controller work; it's designed to be eventual consistency.

### D. Namespace Conflicts
Sealed Secrets have a `template.metadata.namespace` field. If you deploy across multiple namespaces without updating this, the controller will try to create secrets in the wrong namespace, or fail with "secret already exists" if you reuse names incorrectly.
*   **Fix**: Ensure `metadata.name` and `namespace` in the template spec are unique per environment (dev/staging/prod).

### E. Mounting Paths vs Env Vars
The biggest architectural friction is deciding whether to mount secrets as volumes (`/etc/secrets/`) or inject env vars.
*   **Env Vars**: Easy for simple apps, but if the secret contains special characters or newlines, they get base64 encoded by Helm logic sometimes incorrectly depending on how you reference `secretKeyRef`.
*   **Volumes**: Robust, handles any character set, but requires app changes to read files.
*   **Recommendation**: Always mount as volumes for sensitive data. Pass the secret name via Helm values (`secrets.dbSecret: my-db-secrets`). The Helm template mounts it at a standard path like `/run/secrets/db`.

## Summary of Tradeoffs

| Approach | Pros | Cons |
| :--- | :--- | :--- |
| **Sealed Secrets + Mount Volumes** | No plaintext in Git; CI doesn't need private key for *values* injection (only initial apply); Secure. | Requires app to read files; Slight delay between apply and pod startup. |
| **Sealed Secrets + Env Var Injection** | Standard `secretKeyRef` works well; Familiar to ops. | Requires decrypting secrets in CI to get plaintext values for env var config maps; Private key must be accessible in CI pipeline at encryption time. |
| **External Secrets Operator (ESO)** | Auto-syncs cloud vaults; Handles rotation automatically. | More complex controller setup; Doesn't fit the "static GitOps" model as tightly unless configured with a Git source backend which reverts to similar logic. |

## Final Configuration Example

Here is a minimal, working `values.yaml` entrypoint for your Helm chart that assumes the Sealed Secret is already applied and creates a standard K8s Secret object:

```yaml
# values.yaml (generated in CI after applying sealed-secrets)
secrets:
  enabled: true
  name: "app-postgres-secrets-deploy" # Must match the template.metadata.name in SealedSecret
  mountPath: "/var/run/secrets/db"
```

And your deployment template snippet:

```yaml
# templates/deployment.yaml
- name: db-container
  env:
    - name: PGUSER
      valueFrom:
        secretKeyRef:
          name: {{ .Values.secrets.name }}
          key: username
    - name: PGPASSWORD
      valueFrom:
        secretKeyRef:
          name: {{ .Values.secrets.name }}
          key: password
  volumeMounts:
    - name: db-credentials
      mountPath: /var/run/secrets/db
      readOnly: true
```

Wait, mixing `secretKeyRef` and `volumeMounts` for the same secret is redundant. Choose one.
If you choose volumes (recommended):
```yaml
  volumeMounts:
    - name: db-secrets
      mountPath: /etc/secrets
      readOnly: true
  
  volumes:
    - name: db-secrets
      secret:
        secretName: {{ .Values.secrets.name }} # Created by sealed-secrets-controller
```

This setup gives you GitOps immutability (secrets in Git), automatic decryption via the controller, and no plaintext leakage into your CI logs or Helm values history. It's not perfect (key rotation is painful), but it's robust enough for 90% of enterprise use cases without needing a full vault cluster.