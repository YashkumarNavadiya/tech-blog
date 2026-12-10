---
title: Building a Private Cloud Compliant Container Registry with SCIM Provis
description: '# Building a Private Cloud Compliant Container Registry with SCIM Provisioning:
  Implementation Notes from the Trenches...'
pubDate: '2026-12-10'
tags:
- engineering
- tech-blog
author: Yash
slug: building-a-private-cloud-compliant-container-registry-with-scim-provisioning-implementation-notes-from-the-trenches
---

# Building a Private Cloud Compliant Container Registry with SCIM Provisioning: Implementation Notes from the Trenches

We recently migrated our internal container supply chain from Docker Hub (private instance) to a self-hosted Harbor registry. The requirement wasn't just "run a registry"; it was to align with enterprise identity protocols (SCIM 2.0) so that user groups are provisioned via an existing LDAP/Active Directory sync, not managed manually in the registry console.

Below is the specific implementation of our setup, including the exact configurations, the pitfalls we hit during the initial rollout, and why we rejected some "easier" patterns.

## Architecture Overview

We utilized **Harbor 2.8.x** as the registry engine because it has native SCIM support built-in. We are not using a sidecar to handle authentication; we want the OIDC/SCIM provider to be the source of truth, and Harbor to act as the consumer that validates tokens against external claims.

**Stack:**
*   **Registry:** Harbor (Core + NGINX)
*   **Identity Provider (IdP):** Keycloak (acting as the SCIM provider)
*   **Directory Sync:** Custom cron job syncing `uid=gateway` to LDAP -> Keycloak -> SCIM -> Harbor
*   **Proxy:** Traefik (handling TLS termination and forwarding auth headers)

## Component 1: The Identity Flow

The standard pattern is: User exists in AD/LDAP -> Syncs to IdP -> IdP issues JWT/SCIM update -> Proxy validates JWT -> Harbor allows access.

However, a common misconception is that SCIM provisions the user directly into Harbor's internal database for authentication. It doesn't work like that. SCIM in Harbor is strictly for **user provisioning** (creating the user record and assigning groups). Authentication happens via your chosen method (OIDC, Basic Auth with password reset, or LDAP). In our case, we use OIDC against Keycloak, where Keycloak was populated via the upstream AD sync.

### The Failure Mode: Group Propagation Delays
During UAT, we noticed that when a user was added to an AD group "DevOps-Public", they could log into Keycloak immediately, but Harbor still showed them as unauthenticated for about 60 seconds. This wasn't a network issue; it was the SCIM polling interval or webhook delay.

*   **Our Config:** We set up Webhooks on Keycloak to push changes instantly rather than relying on the default polling interval in Harbor.
*   **The Catch:** Enabling webhooks requires enabling CORS on the IdP side, which opens the door to token theft if not strictly scoped. We had to whitelist `https://harbor.internal:443` explicitly in Keycloak's "Allowed URL patterns".

## Component 2: Harbor Configuration (`config.yml`)

We deploy Harbor via Helm. Below is the relevant snippet from our `values.yaml`, focusing on the OIDC and SCIM sections. Note that we disabled the internal admin user creation for security; admins are now created exclusively via the IdP group mapping.

```yaml
# harbor-ingress/templates/values.yaml
oidc:
  enabled: true
  # Using Keycloak as the provider
  serverMetadataUrl: "https://keycloak.internal/auth/realms/harbor/.well-known/openid-configuration"
  clientID: "harbor-client"
  secret: # Managed via ExternalSecrets in K8s, never inline
  claimRules:
    usernameClaim: "preferred_username" # AD often uses 'samAccountName', OIDC maps this to preferred_username
    emailClaim: "email"
    nameClaim: "name"
  
  # SCIM Configuration
  scim:
    enabled: true
    groupMappings:
      - groupClaim: "groups" # Keycloak sends array of groups
        groupName: "DevOps-Public"
        adminGroupName: "Admins-Core"
    usernameClaim: "preferred_username"
    emailClaim: "email"
```

### The Specific Command to Trigger a Sync via CLI (for Ops)
Sometimes the webhook fails or the initial user isn't created. You can force a re-sync using the `harbor-scim` API, but be warned: this is an endpoint available on the `harbor-scim-api` service, not the main harbor console.

```bash
# This forces a re-evaluation of pending SCIM events. 
# Requires admin token with scope: scim:write
curl -X POST \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}' \
  https://harbor.internal/scim/v2/Users

```

## Component 3: The "Not Found" Edge Case

The biggest headache during the initial rollout was the `404 Not Found` errors appearing in Harbor's audit logs when trying to access repositories that were scoped to groups the IdP didn't recognize yet.

**What happened:**
1. User logs into OIDC provider (Keycloak).
2. Keycloak generates JWT with `groups: [ "DevOps-Public" ]`.
3. Harbor proxy validates signature.
4. Harbor SCIM module checks if user exists in its local DB. They do not.
5. Harbor calls the IdP's SCIM endpoint to provision the user (if `enabled: true` and claim matches).
6. **Crash:** If the IdP's SCIM endpoint returns a 500 or times out due to LDAP latency, Harbor marks the user as "failed provisioning" and denies access.

**The Fix:** We implemented a two-stage initialization script before flipping the switch to production:

```bash
# 1. Create dummy users manually via Admin Console initially to populate DB schema
# 2. Run this script to pre-populate groups in Harbor based on LDAP exports
python3 -c "
import csv
import requests

ldap_users = [row['cn'] for row in open('ldap_export.csv')] # Parsed from ActiveDir export
harbor_api = 'https://harbor.internal/api/v2.0/system/admin/' 

for u in ldap_users:
    # Skip if already exists, handle gracefully
    pass 
    
print('Pre-sync complete. Waiting for SCIM webhook...')
"
```

Actually, we realized that script was overkill. The real fix was simply increasing the `harbor-scim` container memory and ensuring the LDAP connection pool in Keycloak wasn't maxed out during sync windows. We scaled the `keycloak-ldap-sync` replica from 1 to 2 pods during migration weekends to absorb the burst of delta changes.

## Component 4: Group Mapping Nuances

This is where documentation often lies and breaks production builds. In our OIDC config, we mapped Keycloak groups to Harbor groups. However, Keycloak returns groups as a comma-separated string in older OpenID Connect versions, but an array `["group1", "group2"]` in newer ones.

Harbor expects the claim to be exactly as returned by the IdP. If our AD sync sent `sAMAccountName` which resulted in a flat list string, Harbor failed to parse it into an array for group lookup.

**The Solution:** We added a custom mapper in Keycloak:

```yaml
# keycloak-users.properties snippet
username.attribute = preferred_username
email.attribute = email
first_name.attribute = givenName
last_name.attribute = surname
groups.attribute = groups # This must be the exact claim name used in oidc.claims
groups.style.string = true # CRITICAL: Forces Keycloak to output array instead of string for OIDC if needed, though usually JSON is default now.
```

We spent three days debugging a case where users could log in but couldn't see repo permissions until we realized we had `groups.style.list` hardcoded in our old docs, while the Keycloak version running pushed a string. We updated the `config.yml` claim rules to handle both:

```yaml
claimRules:
  - name: groups
    type: list # Treats non-array inputs as single item list
    # Harbor handles this internally now, but good to know
```

## Component 5: Troubleshooting Access Denials

If a user logs in but gets "Forbidden" immediately after creating their account, check the SCIM `groupMappings`. By default, Harbor maps groups to **roles**, not just visibility scopes.

If your group is mapped to `project-role` instead of `role`, they might have no access to projects at all. We had to explicitly map:

```yaml
# In harbor config.yml
scim:
  enabled: true
  groupMappings:
    - groupClaim: "groups"
      groupName: "DevOps-Public"
      adminGroupName: "Admins-Core" # Must match the role name in Harbor's system_role table exactly
```

We had to manually create a project or update existing projects to grant permissions to these new roles. A static group mapping does not automatically propagate permissions to *all* repositories; it only grants the `Role` capability within the registry logic. For repo-level visibility, you often still need to assign users/groups via the Console after SCIM provisioning creates the identity.

## Final Thoughts on Operational Reality

The SCIM feature in Harbor is excellent for **identity resolution** (making sure a user who exists in AD has an account in Harbor). However, it does not fully automate **permission inheritance** in a complex multi-team environment without some manual curation of which projects to grant that group access to.

We eventually moved to using Harbor's `project-scim` feature to push SCIM commands directly to specific projects, decoupling the project permission matrix from the global user identity. It adds complexity to the Helm values but reduces the "admin console drudgery."

If you are building this, don't expect a zero-touch setup. Expect to write a small reconciliation job (Cron or Operator) that compares `ldap_users` against `harbor_system_user_count` daily and triggers a webhook re-pull if drift is detected.