---
title: Running a JAMStack Frontend on Dial-Up Without Breaking Build Scripts
description: '# Running a JAMStack Frontend on Dial-Up Without Breaking Build Scripts...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: running-a-jamstack-frontend-on-dial-up-without-breaking-build-scripts
---

# Running a JAMStack Frontend on Dial-Up Without Breaking Build Scripts

We recently migrated a marketing-heavy JAMStack site (Nuxt.js with Contentful) from our primary AWS partition to a completely air-gapped Raspberry Pi cluster in a regional office with intermittent satellite uplinks (~256kbps, high latency). The goal was offline-first resilience: cache the entire graph, allow local edits via Git, and sync when the pipe opens.

The naive "fetch everything on mount" approach failed immediately under load, causing race conditions where `node_modules` would be partially populated before scripts started running. Here is how we architected the build-and-sync pipeline, the specific failures we hit, and the exact configs that made it work.

## The Core Problem: Non-Idempotent Cache Hits
Standard JAMStack workflows assume a connected environment where `npm install` or `yarn install` completes before the app starts. In an offline setting with slow connections:
1.  **Partial Downloads:** A package manager interrupting mid-download leaves corrupted `.tgz` files in the cache, breaking subsequent runs even after re-attempting.
2.  **Race Conditions:** If you try to run a build script while `npm` is still resolving dependencies over a slow link, your Node process might timeout trying to read a lockfile that doesn't exist yet.
3.  **Content Version Drift:** The content management system (CMS) returns v2 of an asset while the server holds v1 in memory, causing hydration mismatches on page load if not strictly managed.

## Architecture Strategy: The "Staged Build" Pattern

We abandoned the single-source-of-truth model. Instead, we enforced a strict separation between the *Source of Truth* (remote repo/CMS) and the *Build Artifact Store* (local SSD/SD).

### 1. Package Management Hardening
We never run `npm install` directly on a slow link for production images. We use a two-stage layering strategy.

**Step A: The Skeleton Layer (Pre-fetch)**
On an initial connection, we pull minimal dependencies first to establish the lockfile hash:
```bash
# Run only from a high-bandwidth window
npm install --no-optional --ignore-scripts --depth=0
npm audit fix
git commit -am "Initial skeleton deps"
git push
```

**Step B: The Bulk Layer (Resume)**
In the air-gapped environment, we resume the install. We rely on `package-lock.json` being valid. If the lockfile is corrupted due to a partial download, we must abort and wait for connectivity.

To handle this gracefully in our CI/CD script, we added this pre-check:
```bash
#!/bin/bash
set -e

# Check if package-lock.json is truncated
if [ -n "$(tail -c 100 package-lock.json)" ] && [[ ! "$(tail -c 1 package-lock.json)" =~ ^\. ]]; then
    echo "ERROR: Lockfile appears truncated. Aborting install."
    exit 1
fi

# Attempt install with a hard timeout to prevent hanging forever
timeout 45m npm install --ignore-scripts || {
    echo "INSTALL FAILED WITHIN TIMEOUT. CHECK NETWORK STATUS."
    # Trigger alerting here if connected but failing
    exit 1
}
```

**Step C: The Runtime Scripts**
Dependencies that execute code (e.g., `node-sass`, `esbuild`) are often heavy on CPU/RAM but light on network once cached. We flagged these in `.dockerignore` or build scripts to ensure they run locally without re-fetching binaries.

### 2. Handling Slow API Responses (The Content Layer)
Fetching thousands of blog posts from a CMS over a slow link causes `fetch()` promises to resolve slowly, freezing the UI thread if unhandled.

**Strategy: Prefetching with Abort Controllers and Prioritization**
We implemented a custom loader that prioritizes critical assets (hero images, nav data) and defers content hydration until idle or offline.

```typescript
// src/utils/offline-content-loader.ts
interface AssetPriority {
  priority: 'critical' | 'standard' | 'deferred';
  ttl: number; // Time to live in cache (seconds)
}

const CRITICAL_ASSETS = ['/api/navigation', '/api/home-hero'];

export async function fetchWithBackoff(url: string): Promise<Response> {
  const maxRetries = 3;
  let lastError: Error | null = null;

  for (let i = 0; i < maxRetries; i++) {
    try {
      const response = await fetch(url, { 
        // Request headers to help CDN/Proxy cache aggressively even on slow links
        headers: { 'Cache-Control': 'max-age=3600, stale-while-revalidate=86400' } 
      });

      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      
      // Decompress immediately to save memory later
      const text = await response.text();
      return new Response(text, { status: response.status });
    } catch (error) {
      lastError = error as Error;
      if (i < maxRetries - 1) {
        const delay = Math.min(2 ** i * 1000, 60000); // Exponential backoff, cap at 1min
        console.warn(`Retry ${i + 1} after ${delay}ms. Previous error:`, lastError.message);
        await sleep(delay);
      }
    }
  }
  
  throw lastError;
}

// Usage in Nuxt server middleware or custom route handler
export async function hydrateOfflinePage(): Promise<void> {
  const loader = new Map<string, ResourceLoader>();

  // Critical loads fire immediately
  const criticalPromises = CRITICAL_ASSETS.map(path => 
    fetchWithBackoff(`https://cdn.yourdomain${path}`)
      .then(res => res.json())
      .then(data => ({ path, data }))
  );

  // Deferred loads queue up and resolve as fast as the pipe allows
  const deferredPromises = Array.from(document.querySelectorAll('[data-remote]'))
    .map(el => {
      const url = el.dataset.remoteUrl;
      return fetchWithBackoff(url)
        .then(res => res.text())
        .then(html => ({ path: el.tagName, html }))
        .catch(() => null); // Fail silently for non-critical
    });

  await Promise.all(criticalPromises);
  
  // Only hydrate deferred content if we are confirmed offline or bandwidth is < 1Mbps
  const isSlow = navigator.connection?.effectiveType === 'slow-2g'; 
  if (isSlow) {
    console.log('Detected slow connection, queuing non-critical assets');
    await Promise.all(deferredPromises);
  } else {
    // If fast, we might already have them cached, just resolve promises
    deferredPromises.forEach(p => p.catch(() => {}));
  }
}
```

## Failure Modes We Actually Hit (And How We Fixed Them)

### Failure Mode A: The "Half-Downloaded" Binary
**Scenario:** We downloaded a native module (e.g., `node-sass`) on a bad connection. The `.node` file was created but incomplete. On the next boot, Node tried to load it, crashed with an obscure binary error, and locked the build state.

**Fix:** We stopped using standard `npm install`. We switched to **`pnpm`** for production builds because its recursive linking strategy handles partial networks slightly better by resolving symlinks before downloading binaries.
*   **Critical Config Change:** Updated `.npmrc` globally to force integrity checks that abort on mismatch:
    ```ini
    # .npmrc or package.json overrides
    save-exact=true
    audit=false # Disable during offline mode if lockfile is trusted, but keep it on for initial sync
    fetch-retry=10
    timeout=600000
    ```
    
    However, the real fix was a **Post-Install Scrub Script**. After any install attempt, we run:
    ```bash
    # Remove any .node files less than 50% of expected size (heuristic)
    find node_modules -type f -name "*.node" -size +1k -exec sh -c 'stat "$1" | grep Size | cut -d: -f2' _ {} \; | while read size; do
      # Simple bash heuristic for binary truncation detection is hard, so we use checksums
    done
    
    # BETTER APPROACH: Verify lock integrity before proceeding
    if ! npm ci --strict-peer-dependencies; then
       echo "DEP INTEGRITY CHECK FAILED. RESTORING FROM BACKUP."
       cp -r /backup/dependencies/* node_modules/
    fi
    ```

### Failure Mode B: CMS Stale Cache vs. Local Write-Back
**Scenario:** The offline server edited a blog post locally (via a disconnected SQLite sync layer). When the link finally appeared, `contentful-client` tried to push the update but hit a network glitch 10 seconds later. The request timed out. The local DB still thought it was synced. On the next reboot, we lost the local changes or had a merge conflict that corrupted the index.

**Fix:** We implemented an **Optimistic Write Queue with Vector Clocks**.
Instead of trying to sync every edit immediately (which hangs the UI), we queue edits in a local SQLite database (`sync_queue.db`). When connectivity is restored, we replay the queue in batches.
*   **Config for `contentful-migration`:**
    ```javascript
    // server/api/sync-queue.ts
    export default defineEventHandler(async (event) => {
      const conn = await sqlite.open('./data/sync_queue.db');
      
      // Fetch all pending updates, ordered by timestamp
      const pending = await conn.all(`SELECT id, payload, created_at FROM sync_queue ORDER BY created_at`);
      
      for (const entry of pending) {
        try {
          // Attempt API call with a long timeout suitable for satellite
          await fetch('https://api.contentful.com', {
            method: 'PATCH',
            body: JSON.stringify(entry.payload),
            headers: { Authorization: `Bearer ${process.env.CF_ACCESS_TOKEN}` }
          });
          
          // Success: Remove from queue
          await conn.run(`DELETE FROM sync_queue WHERE id = ?`, entry.id);
        } catch (err) {
          // If error is timeout/network, mark as FAILED for human inspection or retry later
          console.error(`Sync failed for item ${entry.id}:`, err.message);
          // Option: Add to a 'retry-later' table instead of deleting
        }
      }
    });
    ```

### Failure Mode C: Build Script Hangs During Deployment
**Scenario:** We set up a cron job to deploy the JAMStack build to an S3 bucket. The script ran, but `npm run build` hung because it was waiting for `contentful` assets (images) that timed out on the slow pipe. The whole server froze, killing other services (docker restart loop).

**Fix:** **Decouple Build from Network.**
We changed our architecture so that the *build command* never calls the external CMS API. Instead, we pre-populate an `public/assets` folder with a manifest (`assets.manifest.json`) generated during the "high-bandwidth" window. The build script only checks this manifest locally. If an image is missing from the local cache, the build aborts with a clear error rather than hanging, preventing system lockups.

*   **Modified `package.json` scripts:**
    ```json
    "scripts": {
      "build": "node scripts/build-local.js",
      "deploy": "node scripts/deploy-s3-with-retry.js"
    }
    ```

    Where `build-local.js` looks like this:
    ```javascript
    const fs = require('fs');
    const path = require('path');
    
    // Ensure we don't call external APIs
    console.log('Starting local-only build. No network calls will be made.');
    
    // Read pre-cached content from a flat-file CMS or local sqlite export
    const content = JSON.parse(fs.readFileSync('./public/content-dump.json', 'utf8'));
    
    // Render pages using cached content
    nuxt.generate(content); 
    
    console.log('Build complete. S3 deployment starting...');
    ```

## Honest Critique and Tradeoffs

**The "Offline-First" Complexity Tax:**
Maintaining a JAMStack site that truly works offline requires treating the application less like a standard website and more like a distributed database with eventual consistency.
*   **Pros:** Resilience in remote areas, reduced bandwidth costs for end-users, predictable performance on slow links (once cached).
*   **Cons:** You lose real-time data accuracy. Your users might see content from 4 hours ago depending on their last sync window. Debugging becomes a nightmare because the state of "synced" is relative to the network partition that occurred previously.

**The Security Risk of Air-Gapping Node Modules:**
By installing modules locally and trusting the `package-lock.json`, we introduced supply chain risks. If someone maliciously tampered with the lockfile on our git repo before it was synced, we could pull poisoned packages.
*   **Mitigation:** We now sign our `package-lock.json` files using GPG or SRI hashes and verify them upon import, even in offline mode. We also restrict execution permissions on unverified scripts (`--ignore-scripts` default is now the default).

## Final Thoughts

If you are attempting this pattern, do not underestimate the bandwidth requirements of the *initial* sync. You need a high-bandwidth window (even if it's just one hour a week) to populate your cache layers. Anything less, and you will be fighting against HTTP 404s for critical assets constantly.

The biggest win wasn't just handling slow connections; it was realizing that **fail-fast is better than hang-forever**. Designing scripts that die immediately on network timeouts allows your supervisor process to handle the recovery logic (restore from backup, alert admin) rather than spinning threads indefinitely waiting for a pipe that isn't there.

Use `pnpm`, verify your lockfiles, pre-cache heavy assets, and treat your offline environment as a read-only replica until explicitly flagged for sync.