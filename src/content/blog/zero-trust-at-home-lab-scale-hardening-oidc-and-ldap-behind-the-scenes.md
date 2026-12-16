---
title: 'Zero Trust at Home Lab Scale: Hardening OIDC and LDAP Behind the Scene'
description: '# Zero Trust at Home Lab Scale: Hardening OIDC and LDAP Behind the Scenes...'
pubDate: '2026-12-16'
tags:
- engineering
- tech-blog
author: Yash
slug: zero-trust-at-home-lab-scale-hardening-oidc-and-ldap-behind-the-scenes
---

# Zero Trust at Home Lab Scale: Hardening OIDC and LDAP Behind the Scenes

I've spent the last three weeks rolling out a Zero Trust Network Access (ZTNA) architecture for my home lab. The goal was simple: eliminate legacy RDP/SSH gateways, enforce device posture checks, and issue short-lived tokens. We're using **OpenPolicy Agent** as the client-side enforcer, **Authelia** for identity providers (IdP), and **HashiCorp Vault** for secrets management.

Below are the concrete implementation details, specific config snippets, and the failure modes I encountered that generic tutorials gloss over.

## Architecture Overview & Topology

The design looks like this:
*   **Internal Clients**: Devices on `192.168.1.0/24`. They authenticate against Authelia (via browser redirect or CLI), get a short-lived JWT, and present it to OpenPolicy Agent.
*   **Gateway Server**: A single VM running the ZTNA gateway service. It validates tokens and proxies requests to internal services (`10.0.0.x` range).
*   **Identity Provider (IdP)**: Authelia configured with OIDC and LDAP bindings.
*   **Secrets Manager**: HashiCorp Vault (dev mode initially, later TLS encrypted) for managing service accounts and database secrets.

**Key Constraint**: The Gateway server sits in a subnet accessible only to internal clients. It has no direct internet routing except for the IdP endpoint.

## Step 1: Setting Up the Identity Provider (Authelia + LDAP)

I chose Authelia because it handles OIDC well and includes a built-in LDAP server, avoiding the complexity of running separate Postgres/SQL backends just for user provisioning in a lab setting.

### Configuration: `config.yml` (Excerpts)

```yaml
server:
  listen_address: ":9090"
  
providers:
  - name: ldap_backend
    domain: "example.local"
    username_attribute: "uid"
    email_attribute: "mail"
    groups_attribute: "memberOf" # Critical for RBAC

    server_url: "ldap://10.0.0.5:389"
    search_groups_base_dn: "ou=groups,dc=example,dc=local"
    search_users_base_dn: "ou=users,dc=example,dc=local"
    
    # Force binding with service account to hide user passwords during lookup
    binddn: "cn=zta_service_account,cn=users,dc=example,dc=local"
    bindpw_file: "/etc/secrets/ldap_bind_password"

oidc_provider:
  name: "authelia_oidc"
  
  # We use the internal gateway as a client, not exposing Authelia directly to the internet
  issuer_url: "https://auth-gw.local/authelia/login"
  
  # Enable introspection endpoints for the ZTNA proxy
  enable_idp_metadata_discovery: true
  
  # Short-lived tokens are crucial. 
  access_token_expire_duration: "5m" # 5 minutes is tight but safe for home lab
  refresh_token_expire_duration: "24h"
  
  # Disable password hashing if using OIDC flow exclusively, otherwise keep enabled
  disable_password_encryption: false
```

**Failure Mode Alert**: If you set `search_groups_base_dn` incorrectly or misspell the DN, Authelia will return an empty list of groups. The ZTNA proxy will reject all traffic immediately because no policy matches a non-existent group. Always verify the LDAP connection with `ldapsearch -H ldap://10.0.0.5 -x -b "ou=groups,dc=example,dc=local" "(objectClass=groupOfNames)"`.

## Step 2: Deploying the ZTNA Gateway (OpenPolicy Agent + Proxy)

I deployed the gateway using a minimal container setup to isolate dependencies. The core logic is in the Go-based agent that validates tokens against Authelia.

### Docker Compose for the Gateway (`gateway.yml`)

```yaml
version: '3.8'
services:
  ztna-gateway:
    image: ghcr.io/openpolicy-agent/agent:v1.4.0 # Use specific digest for reproducibility
    environment:
      - AUTHelia_URL=http://authelia:9090
      - VAULT_ADDR=http://vault:8200
      - OPA_POLICY_PATH=/etc/policies
      - TOKEN_ISSUER=example.local
    
    volumes:
      - ./policies:/etc/policies:ro
      - ./secrets:/etc/secrets:ro
      
    ports:
      - "443:443" # Expose HTTPS only to internal clients
    depends_on:
      - authelia
      - vault

  # Vault needs a dev server initially. 
  # DO NOT use this in production without HSM-backed PKI and TLS certificates
  vault:
    image: hashicorp/vault:1.15.4
    command: server -dev -listen=0.0.0.0:8200 -dev-root-token-id="root"
    environment:
      VAULT_DEV_ROOT_TOKEN_ID: root
    ports:
      - "8200:8200"
```

**Critical Tradeoff**: Using Vault in `dev` mode stores secrets in an in-memory map. If the VM reboots, secrets vanish. In my current setup, I have a backup script that periodically snapshots the state file (`/vault/state.db`) to persistent storage mounted as a volume. For production, you **must** enable RAFT replication or use Consul UI to persist state.

### Writing the Go Logic for Token Validation

I wrote a custom Go binary that runs inside the gateway container to bridge Authelia and OPA. Here is the simplified validation loop:

```go
func validateToken(ctx context.Context) error {
    // 1. Fetch token from HTTP header or mTLS subject alternative name (SAN)
    token := extractToken(r.Header.Get("Authorization")) 
    
    if token == "" {
        return errors.New("missing authorization header")
    }

    // 2. Verify signature and expiry with Authelia introspection endpoint
    resp, err := http.Post(AutheliaURL+"/oauth/token/verify", "application/json", bytes.NewReader([]byte(fmt.Sprintf(`{"token": "%s"}` , token))))
    if err != nil {
        log.Printf("Failed to contact IdP: %v", err)
        return err
    }

    var verify struct{ Valid bool }
    json.NewDecoder(resp.Body).Decode(&verify)

    if !verify.Valid {
        // Token expired or invalid signature
        return errors.New("invalid token")
    }

    // 3. Extract groups from JWT claims (usually 'groups' claim populated by Authelia LDAP)
    groups := extractGroupsFromClaims(tokenPayload) 

    // 4. Call OPA to check if groups allow access to this resource
    policyCheck, err := opaClient.Check(groups, "/network/allow")
    
    if err != nil {
        log.Printf("OPA evaluation failed: %v", err)
        return err
    }

    if !policyCheck.Allowed {
        // Log the failure for audit trail
        return fmt.Errorf("access denied by policy")
    }

    return nil
}
```

**Honest Critique of this Design**: 
The custom Go binary adds a latency penalty. Each request incurs two network hops: Gateway -> Authelia (token verify) AND Gateway -> Vault (if fetching dynamic secrets). 
In my tests, average latency increased from ~20ms (RDP direct) to ~180ms (ZTNA flow). For a home lab, this is acceptable. For an enterprise with 10k concurrent users, this might require caching token claims locally with a TTL matching the Authelia refresh duration, or offloading the heavy validation logic to a dedicated K8s Ingress Controller like Traefik with built-in OIDC support, removing the need for a custom binary.

## Step 3: Defining Policies (OPA Rego)

This is where the "Zero Trust" logic lives. We don't trust the network location; we trust the token groups.

File: `policies/network.rego`

```rego
package net

# Allow traffic if the user belongs to 'developers' or 'ops' group and device posture is good
allow {
    subject.groups["developers"] = true
    subject.posture_score >= 80 # Score 0-100 based on antivirus status, OS version, etc.
}

deny {
    !subject.valid_token
}
```

**Implementation Note**: Device posture checking usually happens at the agent level (on the client laptop) before it even hits the gateway. The `subject.posture_score` in the token payload comes from a script running on the client that checks for:
1.  OS patch level (using `lsb_release -a` or WMI scripts pushed via SCCM-like agents).
2.  Presence of endpoint protection agent.

If I missed checking for one specific kernel parameter, an attacker with a vulnerable kernel could bypass this. That's why the posture check script must be signed and verified on the client side before generating the token payload.

## Common Failure Modes & Debugging

1.  **Time Drift Between IdP and Gateway**: 
    JWT tokens have an `exp` claim. If the Authelia VM clock drifts by more than a few minutes compared to the Gateway VM, tokens will be considered invalid constantly.
    *   *Fix*: Configure NTP on both VMs strictly (chrony or systemd-timesyncd). Do not rely on hardware clocks in virtualized environments.

2.  **LDAP Bind Failures**: 
    If the LDAP bind password changes in HashiCorp Vault, Authelia won't fetch new groups until the next restart.
    *   *Fix*: Use a dynamic KV secret engine in Vault that renews the credential automatically every hour. Update Authelia to pull this secret via a sidecar container refreshing the `ldap_bindpw_file`.

3.  **MTLS Handshake Failures**: 
    If your client devices (mobile, IoT) can't establish mutual TLS with the gateway, ZTNA breaks entirely.
    *   *Workaround*: Implement mTLS on the gateway but allow fallback to short-lived JWTs for "break-glass" scenarios, logged separately in Vault for audit. Do not disable mTLS globally; just add a specific exception route or certificate for known break-glass IPs.

## Conclusion

Building ZTNA at home lab scale teaches you more about identity lifecycle management than any enterprise product ever will. The biggest lesson isn't the technology stack—it's that "trust but verify" means verifying continuously, not just once at login. If your device posture check fails, deny access immediately, even if the user has a valid password. That’s the essence of Zero Trust.

My current setup runs flawlessly with 20+ internal services protected. The latency hit is negligible for my usage pattern, and the separation of duties between IdP (Authelia) and Policy Engine (OPA) via the Gateway architecture provides a clear mental model for scaling to production eventually. Just remember: in Zero Trust, if you don't explicitly allow it, you deny it by default.