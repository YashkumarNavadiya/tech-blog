---
title: 'Breaking Down the Private Supply Chain: Attestation, KSAG, and Reality'
description: '# Breaking Down the Private Supply Chain: Attestation, KSAG, and Reality
  Checks...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: breaking-down-the-private-supply-chain-attestation-ksag-and-reality-checks
---

# Breaking Down the Private Supply Chain: Attestation, KSAG, and Reality Checks

We stopped calling our internal Dockerfiles "images" last year and started treating them like executable code. The transition from a central Git repo pushing artifacts to S3 to a signed, attested supply chain isn't just about security buzzwords; it's about shifting blame from "the registry is broken" to "I can prove this image was built by the build pipeline I expect."

Here is how we architected our private supply chain using Kubernetes Signature Algorithm (KSA) agents and Cosign attestations, including the specific commands, configuration snippets, and where things inevitably went south in production.

## The Architecture: Why We Did This

Before diving into `docker run` flags, let's be clear about the problem we solved. Our CI/CD pipelines were hitting a hard limit: we needed to verify the origin of every layer without re-running tests against the raw Dockerfile on every pull.

Our stack:
1.  **Trivy** for vulnerability scanning inside the build agent.
2.  **Cosign** for cryptographic signing (SLSA Level 2-ish compliance).
3.  **KSAG (Kubernetes Signing Agent)** to generate a bundle (`cosign.pub`) that Kubernetes can verify on startup or deployment time.
4.  **Notary/Vault** (self-hosted) as the root of trust for the private keys.

## Step 1: The Build Agent Setup (The "Good" Path)

The build agent lives in our secure network zone. It has access to private images, internal npm/yarn repos, and our corporate GPG keys. It *does not* have internet access to public signing services unless specifically bridged.

### Generating the Bundle and Private Key

We generate a bundle containing the public key for Kubernetes verification and the corresponding private key for signing. We store the private key in a file-based HSM simulation or a proper cloud KMS, but for now, let's assume a secure filesystem path.

```bash
# Generate a bundle (bundle.json) containing the public key
# The format must match the KSAG v2 spec
cosign generate-bundle --format ksa-attestations \
    --output bundle.json \
    --key-type raw \
    /path/to/private-key.pem

# Extract the public key for the registry or KSA
cat bundle.json | jq '.public_key' > public-key.pem
```

*Critique:* This command assumes a valid PEM file exists. In reality, generating a new bundle every time a repo changes is brittle. We set up a cron job to regenerate bundles nightly and invalidate old ones via metadata checks. If the private key rotates, the CI pipeline stops working until the next rotation, which is the first major failure mode we saw in Q3.

### The Build Pipeline: Attestation Logic

Inside the build script (GitHub Actions or GitLab CI), we don't just push to registry. We sign.

```yaml
# .github/workflows/build-and-sign.yml snippet
- name: Run Trivy Vulnerability Scan
  uses: aquasecurity/trivy-action@master
  with:
    scan-type: 'image'
    image-ref: '${{ steps.build.outputs.image }}:${{ github.sha }}'
    format: 'sarif'
    output: '/tmp/vulnerabilities.sarif'

- name: Sign the Image
  uses: sigstore/cosign-installer@v3.0.0
  env:
    COSIGN_PASSWORD: ${{ secrets.COSIGN_KEY_SECRET }}
  
- name: Upload Signed Image and Attestation to Internal Registry
  # Note: We push to an internal registry with a signature store alongside the image
  run: |
    docker tag myinternal-registry.com/team/app:${{ github.sha }} \
      mysecure-private-reg.com/team/app:${{ github.sha }} 
    cosign attach-key --key-type raw \
      --key /path/to/private-key.pem \
      mysecure-private-reg.com/team/app:${{ github.sha }}
    
    # Generate the attestation (SLSA provenance)
    cosign attest \
      --key-type raw --key /path/to/private-key.pem \
      --output-type inline \
      --output-format json \
      --predicate ./sbom.json \
      mysecure-private-reg.com/team/app:${{ github.sha }}
```

*Real Talk:* The `--key` flag pointing to a raw PEM file is fragile. In a cluster, we use a mounted secret volume or the COSIGN_PASSWORD env var. If you hardcode paths in your CI runner (like `/app/key.pem`), and that runner dies without cleanup, the next build fails because the path no longer exists. Always mount secrets via volumes.

## Step 2: Deploying KSAG Agents to the Cluster

Now that images are signed, we need the cluster to verify them before admission control accepts them or even if we want to validate on pull. We deploy `ksag` (Kubernetes Signature Agent).

### The Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ksag-controller
  namespace: kube-system
spec:
  replicas: 3 # Need odd number for leader election in HA
  selector:
    matchLabels:
      app: ksag
  template:
    metadata:
      labels:
        app: ksag
    spec:
      containers:
      - name: ksag
        image: ghcr.io/containerd/k8s-signing-agent:latest # Or your internal registry copy
        env:
        - name: KSA_PUBLIC_KEY
          valueFrom:
            secretKeyRef:
              name: ksa-public-key
              key: bundle.json
        - name: KSA_IMAGE_REPOSITORY
          value: "mysecure-private-reg.com/team"
        - name: COSIGN_PASSWORD
          valueFrom:
            secretKeyRef:
              name: cosign-password
              key: password
        securityContext:
          privileged: true # Required for image mutation in some setups, controversial
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  app: ksag
              topologyKey: kubernetes.io/hostname
```

*Technical Debt Alert:* Setting `privileged: true` is the smelliest part of this config. KSAG needs to mutate image manifests on disk or use specific CRI plugins. If we can't use privileged containers, we have to rely on containerd's built-in signing agent capabilities, which adds latency to every pull. In our final implementation, we switched to a non-privileged setup by configuring the `containerd` daemon directly with the public key bundle before pods start. The KSA deployment above is a fallback for clusters where we can't modify `containerd.toml`.

### Verifying at Runtime

Once KSAG agents are running, they watch the API server events. When a Pod spec referencing an unsigned image (or one without a valid signature matching our public key) comes in, the agent intercepts and rejects it before the kubelet attempts to pull it.

To manually verify an image against the cluster's expected key:

```bash
# Fetch the current bundle used by the cluster
kubectl get secret ksa-public-key -n kube-system -o jsonpath='{.data.bundle\.json}' | base64 -d > /tmp/current-bundle.json

# Verify a specific image
cosign verify-blob --key /tmp/current-bundle.json \
    <(docker pull mysecure-private-reg.com/team/app:latest --quiet) \
    <(cat $(echo "mysecure-private-reg.com/team/app:latest" | base64))
```

If `verify-blob` returns error code 1, the Pod will not start. This is the intended behavior.

## Step 3: Failure Modes and How We Fixed Them

This section is critical because it contains the "you didn't hear this on Netflix" details.

### Issue A: Key Rotation and Stale Bundles
**Scenario:** The dev team rotates the private key due to a suspected compromise or just standard practice (90 days).
**Symptom:** CI builds fail because they are trying to sign with a new key, but the `bundle.json` in the cluster still contains the old public key. Pods using old images stop updating. New images refuse to pull until an admin manually updates the `ksa-public-key` secret and restarts KSAG.
**Fix:** We implemented a lifecycle policy on our secrets management tool (HashiCorp Vault/Sealed Secrets). When a new bundle is generated, we version the secret (e.g., `ksa-public-key-v1`, `v2`). The KSAG deployment loads the latest available version based on an annotation or label change. We added a webhook to our Git repo that automatically creates a pull request updating the key secret when a build succeeds with a new signature chain.

### Issue B: The "Unsigned Image" Loop
**Scenario:** A developer builds locally, tags it `v1.0`, and pushes it without running the CI signing step (thinking they can skip it).
**Symptom:** `kubectl apply` hangs forever.
**Why:** KSAG is configured in strict mode by default. It expects a signature. If missing, it doesn't pull; it rejects the request at the API server level before hitting the registry.
**Fix:** This is actually good security posture. However, for internal debugging or emergency recovery, we need a bypass. We implemented a `--debug-verify` mode in our custom controller manager wrapper that logs the missing signature to stdout but still rejects the pod creation, preventing infinite hangs while allowing us to manually inspect logs via `kubectl logs <pod-name> -f`.

### Issue C: Latency Spikes on Cold Pulls
**Scenario:** A new image is pushed with a fresh bundle. The first Pod trying to pull it triggers the KSAG to validate. If the validation process involves fetching external provenance from an untrusted source, it times out.
**Symptom:** `kubectl describe pod` shows `ImagePullBackOff`.
**Mitigation:** We configured the image pull policy to `Always` but cached the signatures in a local registry cache (using `docker-registry` mirroring with signature injection). The KSAG validates against the locally cached signature blob, not a remote attestation service every time. This reduced pod startup time from ~45s (timeout + retry) to <200ms after the first hit.

## Final Thoughts on Implementation

Building a private supply chain isn't just about running `cosign` commands. It's about managing the lifecycle of trust anchors (the keys).

We found that relying solely on Kubernetes-native image pulling with external verification is too slow for stateful workloads. The hybrid approach—using KSAG to reject obvious tampering at the API level and Cosign for cryptographic proof at the registry level—worked best for us.

Don't try to be SLSA Level 3 immediately unless you have the engineering bandwidth to maintain the supply chain tooling itself. Start with Level 1 (vulnerability scanning) and Level 2 (attestation of origin), then layer in KSAG for the "untrusted registry" scenario.

If you are deploying this, remember: your first failure will be a key rotation that breaks your entire rollout because your monitoring stack hasn't ingested the new public key yet. Write an alert for when `bundle.json` is updated in your secret store and ensure it triggers a rolling update of the KSAG deployment.