---
title: Building A Self Hosted Gitlab Ci Cd Pipeline
description: Before spinning up GitLab, you need a Kubernetes cluster. For this guide,
  I assume a managed K8s (EKS/GKE) or self-managed (k3s/rke2). If you are using `ki
pubDate: '2026-12-09'
author: Yash
tags:
- building
- self
- hosted
- gitlab
slug: building-a-self-hosted-gitlab-ci-cd-pipeline
---

## Infrastructure Prerequisites and Storage Strategy

Before spinning up GitLab, you need a Kubernetes cluster. For this guide, I assume a managed K8s (EKS/GKE) or self-managed (k3s/rke2). If you are using `kind` for local dev, the advice below applies but note that the storage constraints differ significantly.

**Storage Class Selection:**
GitLab requires persistent storage for the database and uploads. Do not use `emptyDir`. You need a StorageClass with ReadWriteMany (RWX) or ReadWriteOnce (RWO) depending on your volume driver. For NFS, it's RWX. For Ceph/RBD, ensure RWO is supported if you want to avoid potential data corruption issues during failovers.

Create the PVCs manually or via the Helm chart values. Here is a production-safe snippet for the GitLab Helm install using an external Postgres and Redis instance (do not run stateful apps inside ephemeral K8s namespaces).

```bash
# Install official GitLab Helm chart with values override for storage
helm repo add gitlab https://packages.gitlab.com/charts
helm repo update

helm install gitlab gitlab/gitlab \
  --namespace gitlab \
  --create-namespace \
  --set global.hosts.domain="gitlab.internal" \
  --set global.https.enabled=true \
  --set global.https.tlsSecretName="gitlab-tls-secret" \
  --set persistence.size=50Gi \
  --set persistence.storageClass="nfs-storage-class" \
  --set postgresql.auth.postgresPassword="supersecret123" \
  --set redis.password="redispass123" \
  --wait
```

**Note on SSL:**
GitLab will not function without valid TLS certificates. If you are using an internal domain, generate a cert with your CA (e.g., Vault, HashiCorp PKI) or use Let's Encrypt if your ingress controller supports ACME challenges. Do not rely on self-signed certs for production traffic; browsers and CI jobs will fail validation checks.

## GitLab Runner Integration

The GitLab instance is useless without runners executing the jobs. The official recommendation is to use the Kubernetes executor, but it requires specific configuration to avoid mounting host binaries.

**Deployment Strategy:**
I recommend deploying runners as DaemonSets or Deployments in a dedicated namespace (`gitlab-runner`). Using the `kubernetes` executor avoids the overhead of Docker-in-Docker (DID) and sidesteps kernel capability issues.

```bash
helm repo add gitlab https://packages.gitlab.com/charts
helm install runner gitlab/gitlab-runner \
  --namespace gitlab-runner \
  --set runner.executors.kubernetes.enabled=true \
  --set runner.executors.kubernetes.namespace="default" \
  --set runner.executors.kubernetes.tokenSecretName="gitlab-runner-token" \
  --set runner.executors.kubernetes.dind.enabled=false \
  --wait
```

**Token Management:**
You must generate a registration token within GitLab UI. Do not hardcode this in the Helm values; manage it via a Kubernetes Secret and mount it as an environment variable or use the `--token` flag during runner registration.

```bash
# Example of creating a secret for the runner token
kubectl create secret generic gitlab-runner-token \
  --from-literal=registration-token="glpat-xxxxxxxx" \
  -n gitlab-runner
```

**Critical Failure Mode:**
The Kubernetes executor is sensitive to `--privileged` containers. If your cluster enforces Pod Security Standards (PSS) like `Restricted`, the default runner config might be denied. You must adjust the `podSecurityContext` in your runner deployment or use a specific admission controller policy that allows CI runners.

## CI/CD Pipeline Configuration

Here is a minimal `.gitlab-ci.yml` file that demonstrates how to interact with the cluster. Avoid mounting secrets directly into the job context; use GitLab's built-in variables masked by `CI_JOB_TOKEN`.

```yaml
stages:
  - build
  - test
  - deploy

variables:
  GIT_STRATEGY: clone
  DOCKER_DRIVER: overlay2
  DOCKER_TLS_CERTDIR: "/certs"

build_job:
  stage: build
  image: docker:latest
  services:
    - docker:24.0-dind
  script:
    - docker login -u $CI_USER_ID -p $CI_JOB_TOKEN registry.gitlab.com
    - docker build -t gitlab-internal/my-app:$CI_COMMIT_SHA .
    - docker push gitlab-internal/my-app:$CI_COMMIT_SHA

test_job:
  stage: test
  image: alpine:latest
  script:
    - apk add --no-cache curl make
    - npm install
    - npm run test

deploy_job:
  stage: deploy
  when: manual
  environment: production
  image: bitnami/kubectl:latest
  script:
    - kubectl apply -f k8s-deployment.yaml
    - kubectl rollout restart deployment/my-app
```

**Critique of this config:**
Using `docker:latest` with `dind` in the build stage is heavy. In a self-hosted environment, you should push images to an internal registry (MinIO or AWS ECR) before deploying. This reduces image layer caching issues and network latency during CI runs.

## Failure Modes and Debugging

### 1. "Pipeline Stuck" on Image Pull
If your CI job hangs at `docker pull`, check the registry credentials. The `CI_JOB_TOKEN` is not always accepted by private registries without specific scopes.
*   **Fix:** Ensure your GitLab instance has a service account or token configured for the internal registry. If using AWS ECR, you need to assume an IAM role and pass the ARN via environment variables.

### 2. Database Connection Refused
If GitLab pods show `CrashLoopBackOff` immediately after startup:
*   **Symptom:** Logs show `psql: could not connect to server`.
*   **Cause:** NetworkPolicies blocking traffic between the GitLab pod and the external Postgres/Redis instances.
*   **Fix:** Inspect your CNI (Calico/Cilium) policies. Ensure the namespace selector allows egress from `gitlab` pods to the database service IPs.

### 3. Runner Token Expiration
Runners have a limited lifespan if not configured correctly. If using the Kubernetes executor, ensure the runner pod is scheduled on nodes that are not cordoned for maintenance.
*   **Symptom:** CI jobs fail with "Job token expired".
*   **Fix:** Rotate the registration token in GitLab UI and update the runner secret.

### 4. Disk Space Exhaustion
GitLab stores uploads, logs, and backups on disk. If you do not configure a retention policy for `gitlab-rails` or `gitlab-shell`, disk usage will grow indefinitely.
*   **Fix:** Configure `gitlab-shell` to use the `gitlab-shell` cron job to clean up old artifacts. Set up a monitoring alert (Prometheus + Alertmanager) on the `/var/opt/gitlab` mount point.

## Honest Tradeoffs and Maintenance Reality

**1. Operational Overhead vs. Cost Savings**
You save money on GitLab.com licensing, but you pay for compute resources (CPU/RAM). A typical production GitLab instance requires at least 8 vCPUs and 32GB RAM minimum, plus separate nodes for the database (Postgres) and cache (Redis). The total cost often exceeds a single managed SaaS tier once you factor in storage egress fees and backup costs.

**2. Backup Strategy**
GitLab does not handle its own backups reliably without external tools. You must configure `gitlab-shell` to use the `gitlab-shell` cron job for artifact cleanup, but you need an external solution for database snapshots (e.g., pg_dump + S3). Relying on the built-in backup feature is insufficient for disaster recovery scenarios involving data corruption.

**3. Security Surface Area**
Self-hosting means you are responsible for patching the application and dependencies. GitLab updates frequently (monthly releases). You must automate upgrades or face security vulnerabilities in your CI runners. Ignoring minor versions exposes you to CVEs like Log4j-style issues within the Rails stack.

**4. Network Latency**
If your CI jobs pull images from a public registry, they will fail due to network policies or rate limits. You need an internal registry (MinIO or Harbor) and a mirror of Docker Hub/GitLab Registry. This adds complexity to your image pipeline but is mandatory for corporate environments without direct internet access.

**5. Monitoring**
GitLab provides basic metrics via Prometheus, but you need to scrape the `gitlab` container directly. Set up Grafana dashboards to track `gitlab_rails_queue` and `gitlab_ci_builds`. If queue depth exceeds 100, your CI runners are under-provisioned or network-bound.

**Final Reality Check:**
Self-hosting GitLab is not about saving money; it's about data sovereignty and compliance. If you choose this path, allocate budget for a dedicated DBA or engineer to manage the Postgres instance. Do not try to run the database on the same node as the application if you can avoid it. The separation of concerns reduces blast radius during upgrades.
