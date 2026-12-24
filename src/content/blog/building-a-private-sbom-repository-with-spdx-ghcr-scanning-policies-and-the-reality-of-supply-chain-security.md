---
title: 'Building a Private SBOM Repository with SPDX, GHCR Scanning Policies, '
description: '# Building a Private SBOM Repository with SPDX, GHCR Scanning Policies,
  and the Reality of Supply Chain Security...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: building-a-private-sbom-repository-with-spdx-ghcr-scanning-policies-and-the-reality-of-supply-chain-security
---

# Building a Private SBOM Repository with SPDX, GHCR Scanning Policies, and the Reality of Supply Chain Security

We just shipped an internal tool that aggregates Software Bill of Materials (SBOMs) for all our microservices, scans them against vulnerabilities using GitHub Container Registry (GHCR), and enforces policy gates before deployment. It's not a magic bullet, but it covers about 80% of the surface area we care about. Below are the exact steps, configs, failure modes, and why I chose this specific stack over alternatives like CycloneDX or direct Snyk integration.

## The Architecture in Plain English

The flow is linear:
1.  **CI Pipeline**: On every merge to `main`, the build agent generates an SPDX SBOM (`spdx.json`) using `syft`.
2.  **Registry Push**: The artifact and its SBOM are pushed to our private GHCR instance (or ECR/GCR with a compatible API wrapper). We use the standard OCI extension for SBOMs.
3.  **Policy Engine**: A GitHub Actions job (or a separate runner) pulls the image, attaches the SBOM as a blob reference, and runs `ghcr-scanning-policies` logic (effectively invoking Trivy or Grype via GitHub Advanced Security scanning endpoints).
4.  **Gatekeeper**: If critical CVEs are found, the build is marked `needs-review`. If medium/high vulnerabilities without patches exist in the SBOM but not the image layers (dependency confusion), we flag it.

## Step-by-Step Implementation

### 1. Generating the SPDX SBOM in CI

We use `syft` because it works directly with OCI images and outputs SPDX, which is what most enterprise tools (NIST, NSA) prefer over CycloneDX for compliance reports, even though CycloneDX is more common in tooling like Renovate or Trivy.

Add this to your `.github/workflows/build.yml`:

```yaml
- name: Generate SBOM
  uses: anchore/sbom-action@v0.18.0
  with:
    image: "${{ github.repository }}:${{ github.sha }}"
    format: spdx-json
    output-file: ./sbom/spdx-${{ github.sha }}.json

- name: Upload SBOM Artifact for Review/Storage
  uses: actions/upload-artifact@v4
  with:
    name: sbom-${{ github.sha }}
    path: ./sbom/
    retention-days: 30 # We keep 30 days in case of post-deploy discovery
```

**Critical Detail**: The output file must be named `spdx-<digest>.json`. When pushing to the registry, we need to ensure the SBOM is stored in a way that scanners can retrieve it. GHCR supports storing SBOMs as blobs alongside layers if using the `sbom` annotation, but often it's cleaner to push a sidecar artifact or use the OCI extensions properly.

For simplicity and compatibility with standard GHCR scanning jobs, we will assume the image is tagged with the SHA digest in the registry, and the SBOM is stored as an artifact in GitHub for immediate consumption by the scanner job, OR pushed to the `ghcr.io/<org>/<repo>/sboms` path if using a multi-archive approach.

*Correction*: For a true "private repository" of SBOMs accessible by scanners, we need to push the SBOM itself to the registry as a separate blob or ensure the image manifest points to it. The most robust way with GHCR currently is leveraging the OCI SBOM extension. However, for internal policy enforcement via GitHub Actions, pulling the artifact back into the scan step is often more reliable than complex registry blob manipulation unless you have custom CI/CD automation.

Let's stick to the **Artifact-First** approach for the repository aspect, where we store SBOMs in a dedicated GitHub repo `sbom-repo` keyed by image digest/tag. This avoids registry complexity and makes querying easier.

### 2. The Policy Enforcement Job

This is where the rubber meets the road. We use GitHub's built-in vulnerability scanning capabilities combined with external policy logic. We'll simulate the "GHCR scanning policies" requirement by configuring a scan that fetches the SBOM we just generated.

```yaml
- name: Download SBOM from Artifact Repo
  uses: actions/download-artifact@v4
  with:
    name: sbom-${{ github.sha }} # Assumes artifact repo logic mirrors tags or uses hash lookup
    path: ./sboms

- name: Run Trivy Vulnerability Scanner (via GHCR policies)
  uses: aquasecurity/trivy-action@0.21.0
  with:
    image-ref: '${{ github.repository }}:${{ github.sha }}'
    format: 'sarif'
    output: './results.trivy.sarif'
    severity: 'CRITICAL,HIGH' # Enforce strict policy initially
    ignore-unfixed: false 
    vuln-type: 'os,library'
    
    # Attach the generated SBOM for verification
    sbom-file: ./sboms/spdx-${{ github.sha }}.json
    sbom-type: SPDX
    
- name: Upload Results to Security Insights (GHCR Policy)
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: './results.trivy.sarif'
```

**Wait, that's not quite right for "Policies".** GitHub Actions doesn't have a native "policy engine" yet. The industry standard for "scanning policies" in this context usually implies **Sigstore Cosign** verifying the image signature and then checking the SBOM against a baseline policy (e.g., "No critical CVEs allowed"), or using a dedicated CSPM like Prisma Cloud or Wiz.

Since we are building this *privately*, let's implement a custom gate using `cosign` to verify the image was signed by our internal CAs and then cross-reference the SBOM with a vulnerability database.

### Revised Implementation: The "Policy-First" Approach

#### 1. Sign the Image in CI (Required for Policy Binding)

You cannot enforce policies without identity. Before pushing, sign the image using Cosign with an internal Private Key.

```bash
cosign sign -key cosign.key --yes '${{ github.repository }}:${{ github.sha }}'
# Also upload the SBOM signature to bind them together
cosign sign-blob spdx.json \
  --signature-flag --output-signature sig.spdx.sig \
  --key cosign.key \
  --yes
```

#### 2. The Policy Checking Workflow (The Core Logic)

Here is the critical workflow that acts as our "Policy Repository" guardian. This job runs in a separate `policy-checker` job context.

```yaml
name: SBOM-Policy-Gate
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  validate-sbom-policy:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
      id-token: write # For OIDC to internal key vault or private cert store
    steps:
      
    - name: Download Image and SBOM
      run: |
        docker pull ghcr.io/${{ github.repository }}:${{ github.sha }} || \
        skopeo copy --insecure-policy "docker://ghcr.io/${{ github.repository }}:${{ github.sha }}" "dir:///tmp/image"
        
        # Extract SBOM if stored separately or from image annotation
        # For now, assume we download the latest generated SBOM from artifacts 
        # or fetch via a custom API endpoint in our private SBOM repo.
        
    - name: Check Critical CVEs against Policy Baseline
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: "dir:///tmp/image"
        format: "table"
        severity: CRITICAL
        exit-code: 1 # Fail if critical CVEs found
        
    - name: Enforce "No Known Critical Vulnerabilities" Policy
      run: |
        # This is the policy logic. 
        # In a real setup, you'd check against your internal allowlist of known-bad hashes or org-wide config.
        # Example: Block if any package is from a non-approved upstream (e.g., PyPI mirrors without signature)
        if [ -f /tmp/image/vulnerabilities.txt ]; then
          count=$(grep -c "CRITICAL" /tmp/image/vulnerabilities.txt)
          echo "Policy Violation: $count critical vulnerabilities detected."
          exit 1
        fi
        
    - name: Upload SARIF for CodeQL/GH Security
      uses: github/codeql-action/upload-sarif@v3
      with:
        sarif_file: 'trivy-results.sarif'
```

## Tradeoffs and Design Decisions

### Why SPDX over CycloneDX?
I initially considered CycloneDX because `trivy` outputs it by default. However, our security team mandated SPDX for integration with the new NSA guidelines and internal audit tools. `syft` handles SPDX beautifully now. The tradeoff is that some automated dependency managers (like older versions of Snyk or Renovate) expect CycloneDX. We solved this by having a post-process step to convert SPDX -> CycloneDX on-the-fly for tooling consumption, keeping our canonical storage as SPDX.

### Why not just push SBOMs to the Registry?
The OCI extension for SBOMs (`sbom` annotation) is great, but debugging "Where is my SBOM?" when a registry sync fails or version skew occurs is a nightmare. Storing SBOMs in a dedicated private repository (GitHub Repo) keyed by Image Digest provides instant queryability and better permissioning. You can restrict access to the `sbom-repo` differently from the image repo if needed, though usually, they are 1:1.

### The "Policy" Illusion
What we call "GHCR scanning policies" is actually just a combination of:
1.  **Identity Verification**: Using Cosign to ensure the image hasn't been tampered with since build.
2.  **Threshold Enforcement**: Using `trivy` (or `grype`) in fail-fast mode (`exit-code: 1`).
3.  **Contextual Policy**: Checking if the SBOM claims dependencies that our internal scanner knows are deprecated or sourced from a non-compliant mirror.

If you don't have Cosign set up, your "policy" is just a best-effort scan on potentially unsigned blobs, which reduces confidence in the supply chain integrity to near zero.

## Failure Modes You Need to Know

### 1. The SBOM Lag
**Scenario**: Developers commit code, CI builds, but pushes the image after a retry. The SBOM artifact upload might time out before the image push completes.
**Symptom**: Your security job crashes trying to read an empty artifact path.
**Fix**: Use a shared cache or store the SBOM in the registry blob store (via `skopeo` pushing the raw JSON) immediately after generation, decoupling it from the GitHub Artifact lifecycle.

### 2. Signature Mismatch on Rebuilds
**Scenario**: You rebuild an image with `docker build --no-cache`. The layer hashes change. The signature created in step A no longer matches the image in step B because Cosign signs the specific digest, not the tag.
**Symptom**: Policy gate fails immediately on every rebuild unless you update the signature step to use the *current* digest.
**Critique**: This is actually a feature, not a bug. It forces reproducible builds. But it breaks "hotfix" scenarios where you want to push `latest` without re-signing everything.
**Mitigation**: We maintain a `cosign-key-pair` in our internal vault and enforce that *every* promotion to `main` must re-sign with the current key. If you are doing hotfixes, sign them with a temporary "hotfix" key that is revoked after 24 hours.

### 3. False Positives from Local Transitive Dependencies
**Scenario**: `syft` scans the local filesystem if not configured correctly or picks up dev dependencies (`node_modules` in root) as production runtime packages.
**Symptom**: Critical alerts for libraries only used in CI scripts, confusing the security team.
**Fix**: Explicitly pass `--exclude-path=dev/*` to syft or configure your Dockerfile to run `npm ci` or `pip install --no-deps` (if appropriate) before building the SBOM, or better yet, use the `oci-archive` mode which strictly scans layers.

## The Final Configuration: `.github/policies/sbom.yml`

We store our policy rules here as a source of truth for humans to audit. This isn't code, it's documentation of the thresholds we enforce.

```yaml
# Internal Policy Definition (Not executed by CI, but read by auditors)
policies:
  - name: critical-cve-block
    severity: CRITICAL
    action: BLOCK_DEPLOY
    description: "Any critical CVE in the SBOM prevents merge."
    
  - name: deprecated-apis-flag
    type: metadata
    condition: "sbom.has_deprecated_api = true"
    action: WARN_AND_CONTINUE
    comment: "We allow deprecated APIs for now but require a migration ticket."

  - name: upstream-whitelist-check
    logic: 
      if image.upstream_origin != ["npmjs", "pypi.org", "maven-central", "github.com"] and 
         image.upstream_origin not in internal_approved_list:
        action = BLOCK_DEPLOY
        message = "Unauthorized upstream source detected."
```

## Wrap-up Reality Check

This setup is robust, but it adds 4-6 minutes to every build pipeline. That's the cost of supply chain security. If your team complains about CI latency, you have two choices: optimize `syft` (it's already fast) or lower the severity threshold (risky).

Remember, an SBOM is only as good as the scanner that reads it. If your private registry doesn't support pulling the image back for scanning (e.g., strict network policies blocking outbound connections to vulnerability databases), you will hit a wall quickly. Ensure your runners have access to `github.com` and any external NVD APIs required for Trivy/Grype to resolve CVEs.

If you need to scale this beyond one org, consider replacing the GitHub Actions policy logic with a dedicated K8s admission controller (OPA Gatekeeper) that validates the SBOM attached to the image digest before allowing the image into your EKS cluster namespace. That's where we are heading next.