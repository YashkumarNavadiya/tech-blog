---
title: Create the secret containing user/pass and ACL definitions
description: We spun up the Redis cluster at 3 AM on a Friday because the SRE team
  decided to "optimize" our latency metrics by moving away from a managed solution.
  Let's ju...
pubDate: '2026-12-13'
tags:
- engineering
- tech-blog
author: Yash
slug: create-the-secret-containing-user-pass-and-acl-definitions
---

We spun up the Redis cluster at 3 AM on a Friday because the SRE team decided to "optimize" our latency metrics by moving away from a managed solution. Let's just say I didn't sign off on that immediately, but once we were deep in the migration and realized our current setup was leaking credentials via environment variables and single-node failures were causing total outages, rolling back wasn't an option without weeks of data loss planning.

Here is how we architected a hardened Redis cluster inside Kubernetes using StatefulSets, managed secrets via external controllers, and implemented strict network policies. It's messy in the beginning, but if you skip the hardening steps below, your production environment will be nothing more than a publicly accessible key-value store waiting for an attacker.

### The Architecture: Why StatefulSet over Deployment?
We needed persistence across restarts and specific ordering (Head -> Master -> Replica). A `Deployment` doesn't handle state affinity or ordered startup guarantees well enough for a primary-replica cluster.

**Crucial Decision Point:** Do not mount the Redis data directory inside a single `StatefulSet` pod if you want zero-downtime rolling updates without manual intervention. We split the design:
1.  **Headless Service**: Required for DNS consistency (`redis-headless.<namespace>.svc.cluster.local`) so pods can resolve each other by index, not IP.
2.  **PersistentVolumeClaim (PVC)**: Bound to a `StorageClass` with `accessModes: ReadWriteOnce`. If your storage class doesn't support rebalancing data on failover (like Ceph RBD without specific tuning), you are stuck rebuilding from AOF/RDB snapshots during failovers.
3.  **Security Context**: Every pod must have `runAsNonRoot: true` and `readOnlyRootFilesystem: true`. This is non-negotiable. Even with a fresh image, the entrypoint script often needs to write to `/tmp` or specific config files. We mount those configs as writable sub-paths of the read-only root or use an init container to prepare them.

### Secrets Management: The "No-EnvVar" Rule
Injecting secrets directly into environment variables is forbidden in our policy because they show up in `kubectl get pod`, node logs, and `/proc/.../environ`.

Instead, we utilize **external-secrets.io** or a native Kubernetes Secret with `automountServiceAccountToken: false` (though we usually prefer the operator approach). Here is the exact pattern we use for Redis credentials. We create a secret mounted as files in the container, not env vars.

```bash
# Create the secret containing user/pass and ACL definitions
kubectl create secret generic redis-cluster-secrets \
  --from-literal=master-user='cluster-admin' \
  --from-literal=master-pass='<SECRET_VALUE_GENERATED>' \
  --from-file=acl.rules='/path/to/acl.rules' \
  --namespace=redis-prod

# Apply the label selector to mount these files into every Redis pod
apiVersion: v1
kind: Secret
metadata:
  name: redis-cluster-secrets
  namespace: redis-prod
  annotations:
    external-secrets.io/cluster-name: "prod-cluster"
type: Opaque

# In your deployment yaml, reference this secret path directly
volumeMounts:
- name: redis-auth
  mountPath: "/etc/redis/auth"
  readOnly: false # We write a local file if the entrypoint needs to validate first
```

**The Hardening Check:** After deployment, run this on the node where your Redis pods live. If `/proc/1/environ` shows the password hash or plaintext, something is misconfigured in your sidecar or init container.
```bash
ps aux | grep redis-master
# Verify env vars are NOT populated for 'PASSWORD' or 'REDIS_PASSWORD'
# Check /etc/redis/auth files exist and contain hashes, not plaintext
```

### The Deployment Manifest (Snippet)
Below is the critical `volumeMounts` and `securityContext` section. Notice we mount the secrets as files at `/etc/redis/auth` and pass them to the Redis entrypoint script via command-line arguments (`--user`, `--pass`). We do not rely on `REDIS_PASSWORD` env vars for authentication in production mode; we rely on the ACL file and CLI args.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis-cluster
  namespace: redis-prod
spec:
  serviceName: "redis-headless"
  replicas: 6 # 3 Masters, 3 Replicas (in a 3-node site) or 3/2 for single site
  selector:
    matchLabels:
      app: redis
      tier: data
  template:
    metadata:
      labels:
        app: redis
        tier: data
    spec:
      terminationGracePeriodSeconds: 30 # Give Redis time to flush RDB/AOF before kill -SIGTERM
      
      serviceAccountName: redis-sa
      automountServiceAccountToken: true # Only if we use external-secrets; otherwise false
      
      securityContext:
        runAsNonRoot: true
        runAsUser: 999 # Match the Redis user in the image, not 0
        fsGroup: 999
        seccompProfile:
          type: RuntimeDefault
      
      containers:
      - name: redis
        image: docker.io/library/redis:7.2.4@sha256:abc123... # Pin exact tag/hash
        resources:
          requests:
            memory: "512Mi"
            cpu: "100m"
          limits:
            memory: "2Gi"
            cpu: "1000m"
          
        # Mount secrets as files
        volumeMounts:
        - name: redis-config
          mountPath: /etc/redis/custom.conf
          subPath: custom.conf
          readOnly: true
        - name: redis-auth
          mountPath: /etc/redis/auth
          subPath: acl.rules # Or similar, mounted read-write if needed for init
          
        command: ["docker-entrypoint.sh"]
        args:
          - "--protected-mode" "no"
          - "--requirepass" "" # We disable env pass; we rely on ACL or CLI flags if supported
          - "--aclfile" "/etc/redis/auth/acl.rules"
        
        # Optional: Mount tmpfs for temp files to avoid disk I/O latency during flush
        volumeMounts:
        - name: tmp
          mountPath: /tmp
          
      volumes:
      - name: redis-config
        configMap:
          name: redis-custom-config
      - name: tmp
        emptyDir: {}
```

### Network Policies: Locking Down the Cluster
By default, `Kubernetes Service` endpoints are open to everyone (or at least your VPC CIDR). You do not want Pod A in Redis cluster accessing Pod B unless explicitly allowed. We enforce a "Zero Trust" model inside the namespace.

Create a Namespace-specific NetworkPolicy that denies all ingress by default and only allows traffic from specific pods (masters talking to replicas, head-to-head communication):

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: redis-cluster-allow-internal
  namespace: redis-prod
spec:
  podSelector: {} # Applies to all pods in this ns
  ingress:
  # Allow all traffic from within the same namespace (for master<->replica gossip)
  - from:
    - podSelector: {} 
    - podSelector: {} # Self-referential for health checks or internal tooling if needed
    ports:
    - port: 6379
      protocol: TCP
      
  # Explicitly allow ingress from your load balancer or management IP range (CIDR)
  # This is critical; without this, the service is only accessible from within K8s cluster internals
  - from:
    - ipBlock:
        cidr: 10.240.0.0/16 # Replace with your internal LB or VPC CIDR
    ports:
    - port: 6379
      protocol: TCP

  egress:
  # Redis should generally not make outbound internet connections unless proxying
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
        - 10.240.0.0/16 # Block external egress, allow internal
    ports:
    - port: 443
      protocol: TCP
```

### Failure Modes and What Went Wrong
Even with this setup, things break. Here are the exact scenarios we encountered and how we mitigated them:

1.  **Leader Election Stuck:** Redis Sentinel (if used for master promotion) or Redis Cluster itself can get stuck if the network partition is too long. If a Master node crashes but its PV is full of stale RDB, replicas might not sync correctly during failover.
    *   *Fix:* Ensure `REDIS_REPLICATION_DISK_THRESHOLD` is set correctly so that if disk usage > 80%, it stops writes before the snapshot is invalid. Also, monitor `redis_master_last_io_time_seconds` metric; if it doesn't update in 5s, trigger an alert immediately, not wait for the pod to be Down/Unknown status.

2.  **Secret Rotation Lag:** When rotating passwords (a common requirement post-breach), rotating the Secret in Kubernetes does NOT instantly update running pods unless you implement a specific restart strategy or use `external-secrets` with a watch controller.
    *   *Reality Check:* We initially tried to just update the ConfigMap/Secret and expect rolling updates to pick it up. This failed because Redis reads ACL from a file, not the network, and often caches connection strings.
    *   *Solution:* Our final implementation uses an init-container that fetches the latest secret on startup. If you don't do this, rotating secrets in production is impossible without a restart window.

3.  **PVC Binding Issues:** We assumed `ReadWriteOnce` would work across multiple nodes. If the PV scheduling logic puts two masters on the same node (which happens if not tuned for topology spread), you get immediate failure.
    *   *Fix:* Always specify `topologySpreadConstraints` in your StatefulSet to ensure Masters are on different racks/zones:
        ```yaml
        topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway # Or DoNotSchedule, depending on tolerance
          labelSelector:
            matchLabels:
              app: redis
        ```

### Final Thoughts
There is no "set and forget" Redis cluster in Kubernetes. You must actively manage network policies, secret rotation cycles, and persistence boundaries. The code above provides a hardened baseline, but the real work happens in your CI/CD pipeline ensuring that every image digest is pinned and every deployment includes a post-check for `runAsNonRoot`.

If you skip the NetworkPolicy step, you are running a public service. If you skip the SecurityContext, you are vulnerable to privilege escalation within the pod. And if you ignore the PVC binding constraints, your cluster will split-brain before your monitoring even alerts you.