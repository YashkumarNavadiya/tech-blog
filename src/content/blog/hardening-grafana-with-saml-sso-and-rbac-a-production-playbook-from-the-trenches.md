---
title: 'Hardening Grafana with SAML/SSO and RBAC: A Production Playbook from t'
description: '# Hardening Grafana with SAML/SSO and RBAC: A Production Playbook from
  the Trenches...'
pubDate: '2026-12-16'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-grafana-with-saml-sso-and-rbac-a-production-playbook-from-the-trenches
---

# Hardening Grafana with SAML/SSO and RBAC: A Production Playbook from the Trenches

We recently migrated our internal monitoring stack from local admin logins to enterprise SSO. The goal was simple: remove local user databases and enforce identity governance via Okta. The result wasn't a magical fix; it was a refactor of `grafana.ini`, a handful of database migrations, and a few nights spent debugging permission denials in the UI.

Here is the exact implementation path we followed, including the configs that actually work and the ones that didn't.

## Prerequisites and Architecture Decisions

Before touching files, establish your architecture. We use an `nginx` reverse proxy in front of Grafana. This is non-negotiable for production; you want to offload TLS termination and session management away from the Go application.

**The Stack:**
*   **Grafana:** 10.x (LTS) running in Docker/Kubernetes or native binary.
*   **IdP:** Okta (configurable, but applies to Auth0/Azure AD similarly).
*   **Proxy:** Nginx with `mod_lua` or standard Lua module.
*   **Database:** PostgreSQL (for SAML token storage and session data if not handled entirely by the IdP).

**Key Design Choice:** We opted for "Ticket Granting" where Grafana issues its own internal tokens after validating the SAML assertion from Okta, rather than relying solely on the IdP's session cookie. This allows our proxy to validate tokens once and cache them, reducing calls back to Okta per dashboard render.

## 1. The Database Migration (Don't Skip This)

Out of the box, Grafana stores login sessions in Redis or memory. For SAML persistence across browser refreshes, we need a persistent store.

If you are on PostgreSQL, run this migration script. **Warning:** Do not run this against a live database without a backup. It alters the `user` table to support identity provider mappings.

```sql
-- Create the role mapping helper if it doesn't exist
DO $$
DECLARE
    row_count INTEGER;
BEGIN
    -- Check if 'auth_providers' table exists (usually added in recent versions)
    IF NOT EXISTS (SELECT FROM information_schema.tables WHERE table_name = 'auth_providers') THEN
        RAISE EXCEPTION 'Your Grafana schema is outdated. Please upgrade via grafana-cli plugin install or check version compatibility.';
    END IF;

    -- We typically handle users via the admin interface now, but if migrating legacy users:
    UPDATE "user" SET name = 'sso_enabled' WHERE login != '';
END $$;
```

*Reality Check:* In modern Grafana versions (v10+), you often don't touch the DB directly for SAML setup. You use `grafana-cli` or the Admin API to link users. I tried a manual import using `curl` against `/api/admin/users/import` earlier this week, but it failed on concurrent updates. Stick to the UI for user creation/mapping after enabling SSO.

## 2. Nginx Configuration: The Security Boundary

We do not expose Grafana directly to the public internet. All traffic goes through Nginx. We configure SAML authentication here.

Create `conf.d/grafana-saml.conf`:

```nginx
# Include standard SSL and logging includes...

server {
    listen 443 ssl http2;
    server_name monitoring.internal.example.com;

    # Redirect all HTTP to HTTPS immediately
    if ($scheme != "https") {
        return 301 https://$host$request_uri;
    }

    location / {
        proxy_pass http://grafana:80; # Or internal IP
        
        # CRITICAL: Forward headers for SAML assertion validation
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # We use Lua or an external auth proxy (like `saml2o` or `grafana-auth-proxy`) here.
        # Example using Lua if you have nginx-extras:
        lua_need_client_cert on; 
        # OR, more commonly in production:
        
        # Enforce basic auth check before hitting Grafana if not doing full SAML here
        # But for full SAML, we usually rely on a dedicated auth proxy service.
        
        # If using the recommended 'grafana-auth-proxy' sidecar pattern:
        proxy_pass http://auth-proxy-upstream; 
    }

    location /metrics {
        # Ensure metrics are only accessible to trusted IPs (Prometheus)
        allow 10.0.0.0/8; # Internal network
        deny all;
        return 200 '';
    }
}
```

**The Tradeoff:** Many tutorials suggest putting the SAML config directly in Nginx using `auth_request`. This is fragile because it couples your proxy code version to Okta's specific endpoint formats. We found success using the official `grafana-auth-proxy` Go binary running as a sidecar or separate pod. It handles the `idp_initiated_sso` flow and injects cookies that Nginx just passes through.

## 3. Grafana Configuration (`grafana.ini`)

The heavy lifting happens here. Stop using environment variables for secrets; they get printed in logs if you aren't careful. Use a `.env` file or Vault sidecar in prod.

```ini
# grafana.ini - Production SAML Segment

[security]
admin_user = grafana_admin # Do not use default 'admin'
admin_password = $GRAFANA_ADMIN_PASS # Loaded from env, never commit to git

[session]
provider_file = /etc/grafana/session.db
secure_cookie_names = Grafana_Session
enable_cookie_domain_management = false # Disable unless using strict subdomains

[auth.saml]
enabled = true
name = Okta SSO
client_id = $OKTA_CLIENT_ID
client_secret = $OKTA_CLIENT_SECRET
signing_algos = ["RS256"]
hosted_domains = "example.com"
skip_org_role_sync_on_user_login = false # Important for RBAC propagation

[auth.generic_oauth]
enabled = false # Disable local login completely in prod
```

**Configuration Pitfall:** When setting `client_secret`, do not hardcode it in the Docker Compose file. Use a secrets manager. We saw a case where an engineer committed a leaked secret to GitHub because they pasted the long JWT secret directly into the docker-compose.yml environment variables list. Rotate immediately and use K8s Secrets or HashiCorp Vault injected at runtime.

**Assertion Validation:** Ensure `signing_algos` matches your IdP. If Okta rotates keys, Grafana will silently reject logins if it doesn't have the public JWK set up to validate signatures. This usually manifests as "Login failed: invalid assertion" in no-man's-land. We solved this by exposing a health check endpoint on our proxy that scrapes Okta's JWKS URL and auto-refreshes the key cache every hour via a cron job or kube-scheduler logic.

## 4. Role-Based Access Control (RBAC) Strategy

This is where most implementations break. The temptation is to map SAML `Groups` directly to Grafana `Datasource Permissions`. Don't do that at scale. It leads to "Permission Matrix Hell."

**Our Approach:**
1.  **SAML Attributes:** Okta sends a custom claim, e.g., `groups: ["infra", "finance"]`.
2.  **Grafana Folders:** We organize dashboards by folder (e.g., `/infra/`, `/finance/`).
3.  **Folder Permissions:** We grant read-only access to specific groups on specific folders.

**Why not Global Roles?** Setting a user to `Viewer` globally allows them to see *everything*. If we add a dashboard for "HR Data" and forget to restrict it, everyone sees PII. Folder-level restriction is granular.

**Setting Up via Admin API (Reproducible Steps):**

Do not do this manually in the UI every time. Write a script that calls the `POST /api/org/roles` and `PUT /api/org/folders/{id}` endpoints.

```bash
#!/bin/bash
# set_grafana_permissions.sh
GRAFANA_URL="https://monitoring.internal.example.com"
GRAFANA_TOKEN="${GRAFANA_ADMIN_TOKEN}" # Rotated every 90 days

curl -X POST "${GRAFANA_URL}/api/auth/okta/sso/test" \
  --header "Authorization: Bearer $GRAFANA_TOKEN" | jq .

# Define folder permissions structure
FOLDERS='[
  {"id": "infra-fab", "title": "Infrastructure Fab", "permissions": [{"role": "Admin", "orgRole": "Admin"}, {"role": "Viewer", "orgRole": "Editor"}]},
  {"id": "fin-fab", "title": "Finance Fab", "permissions": [{"role": "Viewer", "orgRole": "Viewer"}]}
]'

# This logic is simplified; in reality, you iterate over user attributes from LDAP/SAML
# and apply folder permissions.
```

**Failure Mode:** When a user logs in via SSO for the first time, their session might be created with no dashboard access because the RBAC sync hasn't propagated yet. We experienced this during maintenance windows. The fix is to force a role sync immediately after login by creating a background job that runs every 5 minutes if `lastSync` < 300 seconds.

**RBAC Sync Delay:** Grafana's user import/role assignment has a slight delay (usually <1 minute) due to DB indexing and the admin API queueing requests. During this window, SSO users might hit "Forbidden" on dashboards they technically own. Mitigation: Add a 30-second spinner overlay on the landing page for new SSO users or redirect them to a role-sync landing page that shows "Syncing permissions...".

## 5. Operational Hardening and Monitoring

Once deployed, the system is live. Now we monitor it.

**Metrics to Track:**
1.  `grafana_saml_authentication_failures_total`: Spike here indicates IdP token issues or clock skew between Okta and Grafana.
2.  `grafana_users_current`: Ensure user count isn't growing uncontrollably (orphaned users from failed logins).
3.  `nginx_upstream_time`: High latency here suggests Okta is slow issuing tokens, which blocks dashboard loading.

**Clock Skew Issue:** SAML relies on timestamps. If your server clock drifts by more than the IdP's tolerance (usually 5 minutes), assertions become invalid. We installed `ntpd`/`chrony` with strict restrictions and added a Grafana alert firing when system time differs from NTP by >2 mins.

**Cleaning Up:** Old sessions accumulate if users stop logging in for months. We set up a cron job (`0 3 * * *`) that runs:
```bash
/usr/bin/grafana-cli --path.json admin/org/users/delete --url https://monitoring.internal.example.com --token <TOKEN> --since "90 days"
```
*Caution:* This is destructive. Test in a staging cluster first. We learned the hard way that deleting users who had dashboards with local references (not SSO linked) broke those panels. Always verify user ownership before bulk deletion.

## Final Thoughts on Tradeoffs

The biggest tradeoff here is complexity vs. security. By offloading authentication to an IdP and managing permissions via folders rather than global roles, we gained strict access control but introduced a dependency on external identity flows. If Okta goes down, no one can see Grafana unless you have a fallback (which we kept disabled for now, but should be enabled for DR).

Also, remember that SSO doesn't automatically mean "secure." We still enforce `https://` strictly at the Nginx layer and validate TLS certificates in the chain. One engineer once tried to bypass this with a self-signed cert during a migration; it broke the OAuth flow because the browser blocked the mixed content or rejected the certificate pinning.

Keep your logs rotated and compressed. The sheer volume of SAML events can bloat disk space quickly. Use `logrotate` with compression (`gzip`) and retention policies aligned with your compliance requirements (e.g., 1 year).

This setup is solid, but treat it as a managed service where every change requires a peer review and a rollback plan. Monitoring the SAML handshake latency is now part of our daily incident response runbook.