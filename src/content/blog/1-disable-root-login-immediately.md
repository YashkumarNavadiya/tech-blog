---
title: 1. Disable root login immediately
description: '### Secure-by-Default SSH Hardening for Multi-Cloud VMS Using TFVars
  and Secrets Management...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: 1-disable-root-login-immediately
---

### Secure-by-Default SSH Hardening for Multi-Cloud VMS Using TFVars and Secrets Management

We just migrated three environments (AWS, GCP, Azure) to a shared IaC repository structure. The goal was simple: no hardcoded keys in git, no weak defaults from the cloud provider, and consistent config across all regions. Here is what actually happened when we tried to implement "secure-by-default" using `terraform` variables (`tfvars`) integrated with HashiCorp Vault (or a similar secrets manager).

#### The Baseline Reality
Before touching anything, acknowledge that `cloud-init` or the OS package manager often leaves root login enabled, password authentication active, and X11 forwarding open. If you apply raw Terraform without an overlay, you inherit these risks.

Our baseline hardening script runs via `cloud-init` user-data injected at launch:

```bash
#!/bin/bash
set -e

# 1. Disable root login immediately
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config

# 2. Kill password auth, forcing key-only
sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/^#\?PubkeyAuthentication.*/PubkeyAuthentication yes/' /etc/ssh/sshd_config

# 3. Restrict X11 and GSSAPI (often forgotten)
sed -i 's/^#\?X11Forwarding.*/X11Forwarding no/' /etc/ssh/sshd_config
sed -i 's/^#\?GSSApiAuthentication.*/GSSApiAuthentication no/' /etc/ssh/sshd_config

# 4. Limit max auth tries to 3 (hard limit)
sed -i 's/^#\?MaxAuthTries.*/MaxAuthTries 3/' /etc/ssh/sshd_config

# 5. Disable empty passwords
sed -i 's/^#\?PermitEmptyPasswords.*/PermitEmptyPasswords no/' /etc/ssh/sshd_config

# 6. Restrict protocol versions (SSH-2 only)
sed -i 's/^#\?Protocol.*/Protocol 2/' /etc/ssh/sshd_config

systemctl restart sshd
```

#### The Infrastructure as Code Strategy: TFVars vs. State Secrets

**The Pattern**
We split secrets management into two distinct layers in our `main.tf`:
1.  **Long-term credentials** (AWS Access Keys, Client IDs, Client Secrets): Stored in the secrets manager, injected at build time or runtime via environment variables. Never touched manually.
2.  **Per-instance ephemeral secrets** (SSH Private Key for bootstrapping, Database passwords): These are short-lived and instance-specific.

**The Anti-Pattern**
Do not pass the SSH private key string as a variable directly in `terraform.tfvars`. If you must hardcode something during the apply phase to avoid external lookup logic in the script itself, store it in your secrets manager.

Our variable definition strategy looks like this:

```hcl
variable "bootstrap_ssh_private_key" {
  type        = string
  default     = null # Force injection via environment or plugin
  sensitive   = true
  
  # Validation to ensure we don't have a plaintext key in CI unless explicitly set from vault
  validation {
    condition     = (var.bootstrap_ssh_private_key != "" || var.use_vault) ? true : false
    error_message = "SSH private key must be provided. Do not use placeholder keys like 'id_rsa_placeholder'. Use Vault or the SSH Plugin."
  }
}

variable "use_vault" {
  type        = bool
  default     = true
}
```

**Implementation: Fetching Secrets at Runtime vs. Build Time**

We faced a specific problem: Terraform runs in ephemeral runners (GitHub Actions, GitLab CI). You cannot mount a local Vault agent securely easily if the runner dies.

*Solution:* Use the `ssh` command plugin for Terraform or fetch the key from HashiCorp Vault CLI within the provider block using an environment variable passed from the CI job.

If using HashiCorp Vault with dynamic SSH keys (via PDS), the flow is:
1.  TF Provider calls Vault API `/auth/token/login`.
2.  Provider gets a short-lived token and generates a fresh RSA/ECC key pair in memory.
3.  The private key is passed to the `ssh-keystore` plugin or mounted as an ephemeral file, and the public key is used in the EC2/GCP VM metadata or Terraform resource.

**Example: AWS EC2 with Dynamic Key Injection**

```hcl
resource "aws_instance" "secure_node" {
  ami                    = var.ami_id
  instance_type          = var.instance_type
  tags                   = var.tags
  
  user_data               = templatefile("cloud-init-hardening.yaml", { ssh_key_path = "${var.bootstrap_ssh_private_key}" }) # Pass key path to cloud-init
  
  provisioner "remote-exec" {
    inline = [
      "/bin/bash -c '${local_script_to_download_and_run}'"
    ]
  }

  # CRITICAL: Ensure the SSH public key is injected via Instance Metadata or IAM Role, not hardcoded in terraform.tfvars
  vpc_security_group_ids = [aws_security_group.this.id]
}
```

Wait, there's a catch. If you store the private key in `terraform.tfvars`, and that file gets committed to Git, your keys are leaked. Even if you use `.gitignore` for `*.tfvars`, CI runners often check out `terraform.tfvars` by default or via `terraform init -input=false`.

**The Fix:** Never store long-term secrets in `tfvars` files checked into the repo. Use an external secrets provider (Vault, AWS Secrets Manager, Azure Key Vault) and read them inside Terraform using providers that accept dynamic lookups.

#### Failure Modes and Real-World Pitfalls

Here are the specific things that broke our initial rollout:

**1. The "Cloud Init" Race Condition**
When launching GCP VMs or EC2 instances with user-data, there is a timing issue. If you inject an SSH public key via metadata service (e.g., EC2 User Data referencing the Instance Identity document) but try to verify connectivity immediately after `apply`, the OS is still mounting volumes and initializing services. The SSH daemon might not be listening on port 22 yet, or the firewall (SG/Firewall Rules) hasn't attached the rule allowing traffic from the bastion host.

*Solution:* Always wait for `cloud-init` to report "done" before attempting health checks. In Terraform `null_resource` with `local-exec`, use `wait_for`:
```hcl
resource "null_resource" "check_ssh_health" {
  triggers = {
    timestamp = timestamp() # Force recreation after AMI launch
  }
  
  provisioner "remote-exec" {
    connection {
      type        = "ssh"
      host        = self.triggers.instance_ip # or get from aws_instance resource
      user        = "ubuntu" # Hardened to non-root if possible, but root is needed for hardening
      private_key = var.bootstrap_ssh_private_key
      port        = 22
    }
    
    script = <<-EOT
      # Verify sshd is up and accepting connections
      timeout 5 bash -c "echo 'test' | nc ${get_resource_attribute(host)} 22" && echo "SSH Up" || exit 1
    EOT
  }
}
```
*Critique:* Using `null_resource` to poll adds latency. If the AMI launch times out (large disk formatting), this script hangs. Add explicit timeouts to `null_resource`.

**2. The `terraform.tfvars` Trap**
Many teams define a file `terraform.tfvars` containing:
```hcl
root_password = "SuperSecret123!"
ssh_private_key = "-----BEGIN RSA PRIVATE KEY..."
```
Even if you set `.gitignore`, CI runners (like GitHub Actions) often read this file. If your runner dies and the state file is corrupted, or if someone accidentally runs `terraform apply` on a dev machine without setting the environment variable to disable reading `tfvars`, you expose keys.

*Correct Approach:*
Use environment variables passed from the CI pipeline that override defaults, but never commit the actual secrets.
Example `.env.example` in `.gitignore`:
```bash
export TF_VAR_ssh_private_key_from_vault="true"
export VAULT_ADDR="https://vault.internal:8200"
export VAULT_TOKEN_FILE="/run/secrets/vault-token"
```
In `main.tf`:
```hcl
locals {
  ssh_private_key_path = pathexpand("~/.ssh/vault-ssh-key") # Placeholder logic
}
# Logic to fetch key from Vault and write to local temp dir before TF runs
data "vault_mount" "kv" {
  path     = "secret/terraform/ssh-keys"
  version  = data.vault_kv_version.latest.version
}

resource "local_file" "ssh_private_key_decrypted" {
  content       = var.encrypted_ssh_key_content # Assume encrypted at rest, decrypted via Vault KMS or plugin
  filename      = pathexpand("~/.ssh/id_rsa_prod")
  file_permission = "0400"
}

resource "null_resource" "inject_ssh_key" {
  triggers = {
    key_version = data.vault_kv_version.latest.version
  }

  provisioner "local-exec" {
    command = <<-EOT
      mkdir -p ~/.ssh
      cat ${local_file.ssh_private_key_decrypted.filename} >> ~/.ssh/id_rsa_prod
      chmod 600 ~/.ssh/id_rsa_prod
    EOT
  }
  
  depends_on = [data.vault_kv_version.latest]
}

variable "encrypted_ssh_key_content" {
  type = string
}
```
*Critique:* This is verbose. The cleanest way is using the `vault-ssh-plugin` which mounts the key directly into `/tmp/ssh-keys` without intermediate file writes if configured correctly with `file_permission`. However, that requires specific provider configurations not always available in older Terraform versions. Stick to the `local-exec` pattern if stability is paramount; it's less prone to plugin version incompatibility.

**3. The "Hardening Script" Overwrite Problem**
Our cloud-init script disables root login and password auth. However, later maintenance steps (running as a deployer user who has sudo via SSH) might need to re-enable these temporarily for debugging. If the hardening script runs *after* a failed deploy attempt where we needed root access, we lock ourselves out.

*Design Tradeoff:* Always ensure the bootstrapping SSH key allows one-time root login or has a special comment in the authorized_keys (`command="/usr/bin/sudo /bin/bash --login"`) to avoid lockouts during the hardening script execution itself. We added:
```bash
# Allow root login ONLY via the bootstrap key for the first boot sequence
PermitRootLogin yes # Override sed command temporarily or handle logic in cloud-init user-data order
```
Actually, better approach: Configure `root` user in `/etc/ssh/sshd_config.d/custom.conf` to allow login *only* from the specific public key used by Terraform.
```bash
Match User root
    AllowTcpForwarding no
    PermitRootLogin yes # Conditional on key identity? Hard to do natively in sshd_config without pam.
```
Since PAM doesn't support "AllowLogin if Key == X" easily without complex setup, we accepted the risk of a brief window or used `sshd_config` comments to toggle later.
Final decision: Disable root login permanently (`PermitRootLogin no`) but ensure the bootstrap user has `sudo` and full access. This forces privilege escalation via `sudo`, which is auditable.

#### Final Configuration Checklist

Before merging the PR for this Terraform module, verify:

1.  **No Plaintext Secrets in State:** Run `terraform state list` and grep for any secrets. Ensure no secret values exist in the `.tfstate` file (only references).
2.  **Key Permissions:** Verify `0400` permissions on private keys before applying to SSH daemon.
3.  **Firewall Rules:** Ensure Security Groups / Firewalls only allow port 22 from specific IPs/CIDRs, not 0.0.0.0/0.
4.  **Vault Integration:** Confirm the CI runner has valid TLS certificates and network access to Vault. Use short-lived tokens (STS) if possible instead of long-lived workloads tokens.
5.  **Rollback Plan:** If the hardening script breaks production, can you revert? Yes, use a "golden AMI" that is already hardened but allows temporary `PermitRootLogin yes` for emergency access, and have an automation job to run the hardening script again on next reboot.

#### Summary
This approach eliminates hardcoded secrets from codebases, uses dynamic key generation via Vault to minimize exposure window, and enforces strict SSH defaults at OS launch time. The tradeoff is complexity in the CI pipeline setup; you need a Vault agent or sidecar running in your runners to inject keys securely. If you skip this step and revert to `terraform.tfvars`, you are reintroducing supply-chain risk.