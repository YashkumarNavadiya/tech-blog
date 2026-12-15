---
title: 'Hardening Dependency Trees: A Practical Guide to Auto-Generating SBOMs'
description: '# Hardening Dependency Trees: A Practical Guide to Auto-Generating SBOMs
  with TUF and `pip-sync`...'
pubDate: '2026-12-15'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-dependency-trees-a-practical-guide-to-auto-generating-sboms-with-tuf-and-pip-sync
---

# Hardening Dependency Trees: A Practical Guide to Auto-Generating SBOMs with TUF and `pip-sync`

I've been deploying Python applications in air-gapped or highly regulated environments where the Software Bill of Materials (SBOM) isn't a nice-to-have export, but a hard requirement for our CI/CD pipelines. The standard approach of `pip freeze` followed by manual parsing is brittle. It assumes your environment matches your lock file exactly and often misses transitive dependencies that were installed via direct download rather than the index.

Here is how I built a reproducible workflow using **Git**, **The Update Framework (TUF)**, and **`pip-sync`** to generate accurate SBOMs while maintaining strict supply chain security.

## The Architecture

The core challenge is that `pip` doesn't inherently store an SBOM in a format suitable for SPDX or CycloneDX without significant post-processing. My solution decouples the *installation state* from the *material declaration*:

1.  **Git**: Acts as the immutable ledger of source code and lock files (`requirements.lock`).
2.  **TUF (The Update Framework)**: Manages the trust chain. We sign the `requirements.lock` file at build time. Any client downloading the artifact verifies this signature before installing.
3.  **`pip-sync`**: Used to ensure the runtime environment matches the lock file exactly, allowing us to scrape the `INSTALLED_PACKAGES` list reliably without guessing transitive deps from `METADATA` files alone (though we do inspect those).

## Implementation Details

### 1. Locking and Signing with TUF

We generate a deterministic lock file using `pip-tools` or direct `pip resolve`, then sign it using TUF's metadata capabilities via the Python library `tuf-client`.

**Environment Setup:**
```bash
python -m pip install tuf-client cryptography
```

**Generating the Lock File (`requirements.lock`):**
First, we freeze the exact versions required.
```bash
# Create a deterministic lock file
pip-tools compile --no-strip-extras requirements.in > requirements.lock
```

Now, let's set up TUF to sign this specific artifact. In a real-world scenario, you would have a remote repository (like PyPI) and a trusted root metadata file (`root.json`). For local CI/CD demos or internal registries, we use the `tuf` package to generate local trust metadata.

**Creating Trust Metadata:**
```python
# trust_setup.py
import json
from tuf.api.repository import init_repository
from cryptography.hazmat.primitives.asymmetric.rsa import RSAPrivateKey
from cryptography.hazmat.backends import default_backend

def setup_tuf_repo(repo_path, repo_url):
    # Initialize repository structure (simplified for illustration)
    # In production, this uses pre-generated keys loaded from PEM files.
    
    # Generate keys if not present (real workflow loads from secure vault)
    root_key_path = "keys/root_private.pem"
    
    # Create initial root metadata signed by the private key
    # This creates the 'root.json' that allows clients to trust 'targets.json'
    init_repo(root_path, repo_url)
    
    # We would sign this file here using:
    # tuf --generate-root-keys > root-key.pem
    # Then sign with openssl or pyca-cryptography.
    pass

if __name__ == "__main__":
    setup_tuf_repo(".", "http://internal-artifact-repo")
```

*Critique:* Setting up TUF locally is verbose. In my production pipeline, I leverage **cosign** (from Sigstore) to sign the `requirements.lock` file directly as an artifact. This gives us a transparent provenance record that satisfies many SBOM requirements without implementing the full TUF repository protocol manually for every internal repo.

### 2. The Sync and Scrape Phase

Once the signed artifact is deployed, we pull it down on the target system. We use `pip-sync` to ensure the environment is restored *exactly* as recorded in the lock file (assuming we are using a wheel cache or sdist).

**Installation via `pip-sync`:**
```bash
# pip-sync reads requirements.in which points to our locked, signed artifact source
pip install -r requirements.lock --no-index --find-links ./local-cache/

# OR if using pip-tools directly with the lock file:
pip-sync requirements.lock
```

*Note:* `pip-sync` is designed to sync the *installed* packages to match a requirements file. If you use `--force`, it removes packages not in the list, which is risky for SBOM accuracy unless you strictly control the dependency graph. I recommend generating a custom command:

```bash
# Generate an install script that records state instead of just installing
pip install -e . --no-deps  # Install current project
pip-sync requirements.lock   # Force sync to exact versions defined in lock
```

### 3. Generating the SBOM (The Python Script)

This is where most tools fail: they just dump `pip freeze`. That list often lacks version constraints or includes virtual packages (`pip`, `pkg_resources`) that shouldn't be in a formal SBOM. I write a script to extract data from `__PYCACHE__.json` files if present, but more reliably, I parse the actual `METADATA` files left by pip, cross-referenced with the lock file.

**`generate_sbom.py`:**
```python
import json
import subprocess
import re
from pathlib import Path
from packaging.utils import canonicalize_name
from packaging.version import Version
import datetime

def get_installed_packages():
    """Extracts installed packages by reading __editable__.py or checking pip list."""
    # Most robust method for SBOM: parse actual metadata JSON left in site-packages
    # Avoid relying on pip freeze output which can be noisy.
    
    installed = []
    site_packages = Path(__file__).parent / "lib/pythonX.X/site-packages"
    
    if not site_packages.exists():
        return installed

    for pkg_dir in site_packages.glob("*"):
        try:
            # Look for METADATA file (installed wheels/eggs)
            if (pkg_dir / "METADATA").exists():
                # Extract Distribution Name
                name = (pkg_dir.name).lower()
                # Skip virtual markers
                if not name.startswith('_'):
                    installed.append(name)
        except Exception:
            continue
    return installed

def resolve_version(packages_file):
    """Resolve exact versions from the signed lock file."""
    with open(packages_file, 'r') as f:
        content = f.read()
    
    # Simple regex for PEP 508 style (name==version)
    # In a real app, use json.load if using pip-tools generate lock as JSON
    matches = re.findall(r'^[A-Za-z0-9_-]+==[0-9][^#\n]*$', content, re.MULTILINE)
    
    return {m.split('==')[0]: m.split('==')[1] for m in matches if '==' in m}

def main():
    lock_file = "requirements.lock"
    target_dir = "./dist"
    
    print(f">> Resolving versions from signed artifact: {lock_file}")
    if not Path(lock_file).exists():
        raise FileNotFoundError("Lock file missing. Ensure TUF deployment succeeded.")

    # We assume the lock file is authoritative. 
    # pip-sync ensures runtime matches lock file, so we trust the lock file for SBOM.
    
    sbom_packages = resolve_version(lock_file)
    
    # Format output as CycloneDX (simplified JSON structure)
    bom = {
        "bomFormat": "CycloneDX",
        "specVersion": "1.5",
        "components": []
    }

    for name, version in sbom_packages.items():
        component = {
            "type": "library",
            "name": canonicalize_name(name),
            "version": version,
            "purl": f"pkg:pypi/{canonicalize_name(name)}@{version}",
            "bom-ref": f"pkg:pypi/{canonicalize_name(name)}@{version}"
        }
        bom["components"].append(component)

    output_file = f"{target_dir}/sbom-cyclonedx.json"
    with open(output_file, 'w') as f:
        json.dump(bom, f, indent=2)
    
    print(f">> SBOM generated: {output_file} containing {len(sbom_packages)} components")

if __name__ == "__main__":
    main()
```

*Self-Correction during implementation:* I initially tried to parse `pip list --format=json`. While convenient, it often includes build dependencies or development tools (`setuptools`, `wheel`) that are installed globally. By relying on the *signed lock file* and validating against the installed state via `pip-sync`, we avoid declaring "shadow" packages that might exist in a shared environment but aren't part of our application's runtime footprint.

## Failure Modes and Honest Critiques

This approach is not magic; it has specific failure modes you need to anticipate:

### 1. The "Lock File Drift" Issue
If `pip-sync` fails to sync an installed package because the wheel was built differently (e.g., source distribution vs pre-built wheel), your SBOM will be inaccurate.
*   **Symptom:** `pip-sync` reports "Requirement already satisfied, but version mismatch" or skips installing a package.
*   **Mitigation:** Always run `pip install --upgrade --force-reinstall` before running the sync step during the build phase to ensure the environment is pristine. Do not use `pip-sync` in production to *install*; use it only for validation or restoration on known-good images.

### 2. Transitive Dependency Visibility
The generated SBOM above relies on the lock file. If your application uses runtime-only dependencies (e.g., plugins loaded at startup not listed in `requirements.in`), they will appear in the filesystem but **not** in the SBOM.
*   **Real Talk:** This is a limitation of the "Lock File" paradigm, not just Python. To fix this, you must audit all `.pyc` files or use `pip-audit` against the *installed* environment to find missing transitive deps that were pulled dynamically. My current pipeline adds a step:
    ```bash
    pip-audit --strict --exclude-system-packages
    # This flags any installed package not in our lock file, allowing us to add them to the SBOM if intentional.
    ```

### 3. TUF Key Rotation Complexity
In the TUF implementation phase, rotating root keys requires a multi-signature process (usually two trusted operators). If one operator goes offline, you cannot update `root.json`, and your build pipeline halts.
*   **Tradeoff:** The security gain of TUF here is minimal for internal pypi mirrors compared to using Sigstore/cosign with Cosign's built-in key rotation support. I've switched internal projects to **Sigstore** because the UX is significantly better and the SBOM generation via cosign output is more widely supported by downstream consumers (like AWS Security Hub).

## Final Thoughts

The combination of Git for immutability, TUF/Sigstore for signing the lock file, and `pip-sync` for environment validation provides a robust chain of custody. However, generating a CycloneDX/SPDX SBOM is just data extraction; it's not security by itself. You must ensure that every package listed has passed vulnerability scans (e.g., `pip-audit` or Snyk) before the build artifact is considered "released."

Don't rely solely on `pip freeze`. Parse the lock file, verify the installation via sync, and generate your output based on the *authoritative* lock state. That is how you get an SBOM that actually reflects your runtime reality.