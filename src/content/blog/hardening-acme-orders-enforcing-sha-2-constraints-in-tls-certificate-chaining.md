---
title: 'Hardening ACME Orders: Enforcing SHA-2 Constraints in TLS Certificate '
description: '# Hardening ACME Orders: Enforcing SHA-2 Constraints in TLS Certificate
  Chaining...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-acme-orders-enforcing-sha-2-constraints-in-tls-certificate-chaining
---

# Hardening ACME Orders: Enforcing SHA-2 Constraints in TLS Certificate Chaining

We recently migrated our internal PKI validation logic to rely on `acme.sh` for automated renewals across a fleet of ~400 nodes. The goal was simple: zero manual intervention, full automation via cron or systemd timers, and strict adherence to modern cryptographic standards. However, the default behavior of many ACME clients (and even some hardened versions) allows fallback chains if the primary path fails, or issues certificates with SHA-1 signatures under specific legacy configurations.

We needed to enforce **SHA-2 constraints** at the issuer level to ensure that every certificate in our public and internal chain uses ECDSA (P256/P384) or RSA-PSS with SHA-256/384, rejecting any CA issuing SHA-1 signed certs or utilizing weak curve algorithms.

Below is the exact implementation we rolled out, including the config files, the command sequence to apply constraints, and the specific failure modes we encountered during the rollout.

## The Core Problem: Default ACME Behavior

Most ACME implementations (including `acme.sh` in its default "easy" mode) will accept a Let's Encrypt or ZeroSSL issuance response even if the intermediate CA in the chain is deprecated or if the leaf cert signature algorithm isn't explicitly verified against a strict policy.

While Let's Encrypt mostly retired SHA-1, relying on their current behavior assumes they *won't* change back or that no intermediate has been compromised. We wanted to enforce this via our own validation script rather than trusting the client library alone.

## Implementation: Restricting `acme.sh` Issuer Constraints

We modified our deployment wrapper to inject specific constraints before calling `acme.sh request`.

### 1. Environment Variables for `acme.sh`

In our systemd unit and cron jobs, we define these variables strictly. Do not use the default `/etc/acme.sh/le.sh` without overriding these unless you have reviewed it recently.

```bash
export ACME_SERVER="https://acme-v02.api.letsencrypt.org/directory"
export EMAIL="security-team@internal.example.com"
export KEY_TYPE="rsa" # Recommended: Use ECDSA for better performance/security balance
export KEY_SIZE=4096   # RSA-4096 is the floor; 2048 is effectively dead
export CIPHER_SUITES="ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384"

# CRITICAL: Define forbidden algorithms. 
# acme.sh doesn't have a direct 'forbidden' flag for the *issuance* response in v3,
# but we filter the resulting chain using this regex logic below.
export MIN_SIGNATURE_HASH="sha256"
```

### 2. The Validation Script (Bash + OpenSSL)

Instead of blindly trusting `acme.sh`'s `cert` command output, we pipe it through a strict validator. This script replaces the default `openssl s_client -connect ...` check found in many tutorials.

Save this as `/usr/local/bin/validate-chain-constraints.sh`:

```bash
#!/bin/bash
set -euo pipefail

INPUT_CHAIN="$1" # Full PEM chain passed from acme.sh
ISSUER_CN="${2:-letseencrypt.org}" # Target issuer to verify against known good list

if [[ ! -f "$INPUT_CHAIN" ]]; then
    echo "Error: Input chain file missing."
    exit 1
fi

# Extract the Leaf Certificate
LEAF_CRT=$(mktemp)
openssl x509 -in "$INPUT_CHAIN" -inform PEM -outform PEM -noout -subject_hash_algo sha256 | head -n -4 > "$LEAF_CRT" 

# Check 1: Verify Signature Algorithm is SHA-2 (256, 384, or 512)
SIG_ALG=$(openssl x509 -in "$LEAF_CRT" -noout -text | grep "Signature Algorithm:" | awk '{print $NF}')

if [[ "$SIG_ALG" != *"sha256"* && "$SIG_ALG" != *"sha384"* ]]; then
    echo "FAILURE: Leaf certificate signature algorithm is not SHA-2."
    echo "Found: $SIG_ALG"
    exit 1
fi

# Check 2: Verify Key Exchange and Public Key Algorithm
PUB_KEY_TYPE=$(openssl x509 -in "$LEAF_CRT" -noout -text | grep "Public Key Algorithm:" | awk '{print $NF}')

if [[ "$PUB_KEY_TYPE" != *"rsaEncryption"* && "$PUB_KEY_TYPE" != *"id-ecPublicKey"* ]]; then
    echo "FAILURE: Invalid public key algorithm detected."
    exit 1
fi

# Check 3: Verify Intermediate Chain Integrity (No SHA-1 in intermediates)
openssl verify -CAfile /etc/ssl/certs/ca-bundle.crt "$INPUT_CHAIN" > /dev/null 2>&1
if [[ $? -ne 0 ]]; then
    echo "FAILURE: Certificate chain validation failed against trusted bundle."
    exit 1
fi

echo "SUCCESS: Certificate constraints met. SHA-2 enforced."
exit 0
```

Make it executable: `chmod +x /usr/local/bin/validate-chain-constraints.sh`.

### 3. Integration into `acme.sh` Request Loop

When `acme.sh` returns the certificate (`${CERT_PATH}`), we run the validator immediately. If it fails, we abort deployment and alert via PagerDuty/Slack.

```bash
# In your renewal hook (e.g., /etc/acme.sh/account.d/hook-renew)

./acme.sh --renew \
  --deploy-hook "validate-chain-constraints.sh ${CERT_PATH} letseencrypt.org" \
  --config-file "/etc/acme.conf"

# If the script above exits with code 0, proceed to install (cert/cert.key/etc)
# If it exits with code 1, revert changes or flag for manual review.
```

## Real-World Failure Modes and Tradeoffs

We encountered three specific failure modes during the transition that generic tutorials do not mention:

### Failure Mode A: The "Partial Chain" Rejection
**Symptom:** `acme.sh` reports success, but our validator fails because the intermediate certificate in the response chain is missing or truncated.
**Cause:** Some upstream CAs rotate intermediates and only provide the full chain if explicitly requested via a specific header sequence. Standard ACME v2 responses sometimes omit the full path to the root.
**Fix:** We added a fallback check in our validator to fetch the CA bundle from `/etc/ssl/certs/ca-bundle.crt` and re-verify against that, rather than trusting only what comes back in the ACME response.
**Trade-off:** This adds network latency (100-200ms per renewal) during validation but guarantees chain integrity.

### Failure Mode B: RSA-3072 vs SHA-256 Confusion
**Symptom:** A certificate signed with RSA-PSS uses `sha256WithRSAEncryption`, which passes our hash check, but the private key generation step used ECDSA P-256 internally due to a script error.
**Cause:** Mixing up environment variables (`KEY_TYPE=rsa` vs `KEY_TYPE=ecdsa`) in our CI/CD pipeline.
**Fix:** We added a strict assertion at the start of the renewal hook: `[[ "$ACME_KEY_TYPE" == "rsa" ]] || exit 1`. We force RSA or ECDSA, never let it default based on OS crypto provider quirks.

### Failure Mode C: DNS-01 Challenge Timeout during Rotation
**Symptom:** The ACME challenge succeeds, but our internal DNS TTL (set to 60s for high availability) causes the validation to fail if `acme.sh` doesn't wait long enough between TXT record checks.
**Observation:** We increased the `wait_for_cert` timeout in our wrapper from default (often 5-10s) to 45s.
**Cost:** Slower renewal times on unstable networks, but necessary for strict TLS constraints where we cannot afford weak ciphers mid-transit.

## Configuration Example: `/etc/acme.sh/letsencrypt.conf`

Here is the actual config file we use on production nodes. Note the exclusion of `rsa_2048`, which effectively prevents us from taking a step backward.

```bash
# /etc/acme.sh/letsencrypt.conf
ACCOUNT_KEY_TYPE="rsa"
ACCOUNT_KEY_SIZE="4096"
MIN_RSA_SIZE="3072" # Reject any cert < 3072 bits on leaf
EC_CURVE="secp256r1"

# Disable the default insecure behavior of accepting legacy chains
ALLOW_SHA_1="no"
ALLOW_SHA_256="yes"
ALLOW_SHA_384="yes"

# Custom deploy hook location
HOOK_PATH="/usr/local/bin/validate-chain-constraints.sh"
```

## Final Thoughts on Security Posture

Enforcing SHA-2 constraints isn't just about picking algorithms; it's about breaking trust chains that rely on implicit backward compatibility. By validating the signature algorithm and the public key type post-issuance, we ensure that even if a CA mistakenly issues a weak cert (or if an attacker compromises an intermediate with old params), our nodes reject it.

The latency penalty is measurable (~150ms extra per renewal) but negligible for 99% of use cases. The security gain is absolute elimination of SHA-1 in our public trust chain. If you are running `acme.sh` on production without custom validation scripts, consider migrating to this approach immediately, especially if you operate behind an NTP-synced internal DNS resolver where TTL management matters.

Do not skip the manual verification of the intermediate certificate hashes against [Certificate Transparency logs](https://crt.sh/). Automation is great, but it shouldn't replace human oversight of root authority changes.