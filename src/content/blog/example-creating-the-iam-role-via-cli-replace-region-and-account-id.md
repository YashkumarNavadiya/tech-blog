---
title: 'Example: Creating the IAM Role via CLI (Replace REGION and ACCOUNT_ID)'
description: We ran into a problem last week where our `redis` stateless pods got
  wiped, and we lost two hours of write-ahead logs because our backup pipeline was
  stuck in a...
pubDate: '2026-12-15'
tags:
- engineering
- tech-blog
author: Yash
slug: example-creating-the-iam-role-via-cli-replace-region-and-account-id
---

We ran into a problem last week where our `redis` stateless pods got wiped, and we lost two hours of write-ahead logs because our backup pipeline was stuck in a "retrying" loop while trying to mount an EBS volume that didn't exist (classic stateless mistake). We needed a reliable way to ship data from ephemeral containers to durable object storage without relying on the lifecycle of the pod itself.

Here is how we architected the solution using Velero for orchestration and S3 Object Lock for immutable retention, along with the specific commands and failure modes we hit during production deployment.

### Architecture Overview
The core strategy relies on **Velero** as the backup server (stateful component running on `kube-system` or a dedicated VM) pushing data directly to an **AWS S3 Bucket**. We avoid mounting backups into Kubernetes storage classes because network throughput becomes the bottleneck for large datasets, and sidecar patterns introduce too much CPU overhead for simple stateless workloads.

**The Stack:**
*   **Backup Server:** Velero operator (v1.x) deployed on EKS/GKE/Azure AKS.
*   **Object Storage:** AWS S3 (or MinIO/OCI Object Storage).
*   **Retention Enforcement:** AWS S3 Object Lock (Governance or Compliance mode).
*   **Network Attachment:** CNI plugin (Calico/Cilium) configured with appropriate security groups allowing outbound traffic to `100.200.0.0/16`.

### Step 1: Pre-requisites and IAM Permissions
Do not use the root admin user for Velero. We created a specific IAM role attached to the Velero pod. This role needs permissions to list, get, put, and delete objects, plus **s3:DeleteObjectVersion** (for cleanup) and **s3:PutObjectAcl**.

Crucially, if you are using AWS EFS or CNI-based networking, ensure the ENI associated with the Velero pod has a security group allowing outbound traffic to S3 endpoints. If this fails, Velero will hang at "waiting for cloud provider client," which is the most common silent killer here.

```bash
# Example: Creating the IAM Role via CLI (Replace REGION and ACCOUNT_ID)
aws iam create-instance-profile --instance-profile-name velero-service-role --iam-instance-profile-for-principal arn:aws:iam::ACCOUNT_ID:root

aws iam attach-role-policy \
    --role-name velero-service-role \
    --policy-arn "arn:aws:iam::aws:policy/service-role/AmazonS3FullAccess" \
    --policy-arn "arn:aws:iam::aws:policy/AWSXrayWriteOnlyAccess" # Optional for tracing

# Note: Do not attach 'AdministratorAccess'. You need fine-grained control to delete old versions.
```

Apply this role to your AWS node group where the Velero operator runs, or attach it directly to the pod if using a dedicated VM with an instance profile mounted.

### Step 2: Deploying Velero with Retention Config
We deploy Velero via the Helm chart (official Bitnami chart is also fine, but we prefer the upstream one for stricter config options). We configure the `defaultBackupStorageLocation` here.

**Key Configuration:** We enable `useVolumeSnapshotMoveData=false`. This forces Velero to stream data directly from the pod's root filesystem to S3 via the backup agent sidecar. If you use volume snapshots on stateless pods, you are essentially snapshotting empty ephemeral volumes anyway, which wastes IOPS.

```yaml
# values.yaml snippet for your Helm install
server:
  image:
    repository: velero/velero
    tag: v1.13.0 # Check for latest patch release
    pullPolicy: IfNotPresent
  
  defaultVolumesToFsBackup: true # Critical for stateless pods without persistent volumes

backupStorageLocation:
  - name: aws-default
    provider: aws
    credential:
      default:
        accessKeyIDFromSecret: true
        secretAccessKeyFromSecret: true
      namespace: velero
      key-id: "velero-access-key" # Populate these via SecretsManager or IRSA
      key-secret: "velero-secret"
    config:
      region: us-east-1
      bucket: company-backups-prod
      prefix: kubernetes/stateless-pods
      enableRestic: false 
      useVolumeSnapshotMoveData: false # Stream data, don't move snapshots
      ttlDuration: 168h # Default 7 days before deletion check
      
backupRepository:
  name: aws-repo

# The retention logic happens in the backup schedule or via S3 Lifecycle rules downstream.
```

**Failure Mode Check:** If `defaultVolumesToFsBackup` is set to `false`, Velero will attempt to take a PV snapshot. On stateless deployments (e.g., `hostNetwork: true` or ephemeral containers), this often fails with `FailedMount` because the filesystem isn't recognized as a valid volume target for the CSI driver.

### Step 3: Implementing Immutable Retention via S3 Object Lock
Relying solely on Velero's TTL (`ttlDuration`) is risky. If your backup pipeline crashes, or if an accidental deletion happens in the Velero control plane before the TTL job runs, data is lost. We implement **S3 Object Lock** to make backups immutable for a set period (e.g., 90 days) regardless of what the application layer does.

We configure a retention policy directly in the S3 bucket lifecycle or via API calls per backup folder. For strict compliance, we use Governance mode (requires permission change) or Compliance mode (legal hold).

**Command to enforce a "Compliance" lock on specific folders after creation:**
Velero supports an annotation `velero.io/backup-location-configuration` which can include object-lock settings in newer versions, but the most robust method is applying the retention via S3 Lifecycle Rules configured externally or via AWS CLI after the backup completes.

```bash
# Enabling Object Lock on a bucket level (Governance mode example)
aws s3api put-object-lock-configuration \
    --bucket company-backups-prod \
    --object-lock-configuration '
      GovernedRetentionMode = enabled
      RetentionMode = Compliance
      DefaultRetention: 
        Mode = Compliance
        Years = 90
    '
```

**The Catch:** Once you set `Compliance` mode with a 90-year lock, **you cannot delete anything until 90 years pass**. This is often overkill for dev environments but essential for regulated industries. If you need flexible retention (e.g., keep daily backups for 7 days, then drop to weekly), use **Governance Mode** and write a Lambda function or CloudWatch Event to purge versions exceeding the threshold via API (requiring explicit permissions).

We chose Governance mode + an internal cleanup cron job using AWS CLI because pure compliance locks our hands for too long.

### Step 4: The Backup Schedule
We schedule backups every 6 hours. For stateless pods, we don't need to worry about downtime windows as heavily, but we do want granularity.

```bash
velero backup create \
    --selector="app.kubernetes.io/name!=postgresql" \ # Exclude DBs if handled differently
    --include-namespaces=production \
    --ttl-duration 168h \
    -l 'backup=schedule'
```

*Wait, that command doesn't schedule it.* The correct way to schedule via CLI or Kubernetes CRD is essential here.

**Using a Cron Job for Scheduling (Alternative to Velero CRDs if you want tighter control):**
Velodo uses its own scheduling mechanism. Create a `BackupSchedule` CR:

```yaml
apiVersion: velero.io/v1
kind: BackupSchedule
metadata:
  name: default-stateless-backup
spec:
  schedule: "0 */6 * * *" # Every 6 hours
  backupSpec:
    ttl: 168h
    includedNamespaces:
      - production
    includedClusterScopedResources: []
    hooks:
      preBackup:
        resources:
          - group: ""
            kind: pod
            objectLabels: {}
    labels:
      app: stateless-backup
```

### Step 5: Failure Modes and Mitigation
We have seen backups fail silently for days before alerting. Here are the specific failure modes we've debugged:

1.  **DNS Resolution in Pods:** Stateful apps sometimes use `hostNetwork`. If they do, the DNS name of the object storage (e.g., `company-backups.s3.us-east-1.amazonaws.com`) must resolve from inside the pod's network namespace. If not, Velero hangs with `context deadline exceeded`.
    *   *Fix:* Ensure `/etc/resolv.conf` in the Velero service account points to valid internal DNS or that the node's NAT table routes S3 traffic correctly.

2.  **Velero Operator Crashes:** The operator often restarts due to memory pressure during large data streams. If it crashes, new backups stop until the pod restarts.
    *   *Fix:* Set `resources.requests.memory: "1Gi"` minimum. We increased this to `4Gi` on our high-throughput nodes to prevent OOM kills during a full cluster snapshot.

3.  **S3 Capacity Limits:** S3 allows infinite storage, but Velero's internal indexing can lag if you have millions of small files (e.g., logs backed up alongside app state).
    *   *Fix:* We exclude `/var/log` and `kubelet` directories explicitly in the backup scope unless they are part of the application config mount.

4.  **The "Retrying" Loop:** If the S3 endpoint times out, Velero enters a retry loop that can span hours, consuming network bandwidth and making the cluster appear unstable.
    *   *Fix:* Configure `restorePVFailurePolicy: Retry` only for PVs, but ensure the network connection is stable. We added an EC2 Spot Instance fleet for Velero to avoid single-point-of-failure if the main AZ dies, though we stick to one AZ for simplicity in most stateless setups.

5.  **Data Corruption on Read:** If the backup agent sidecar doesn't flush data before the pod evicts, you might get partial archives.
    *   *Fix:* Ensure the Velero sidecar has enough buffer space and that the application writes to a temp directory mounted with a large `nofail` flag if necessary.

### Final Thoughts
Automating backups for stateless Kubernetes pods is less about "restoring" and more about "mirroring." By pushing data to object storage with immutable retention policies, we ensure that even if the cluster is completely destroyed (AZ failure), the application state survives as long as our network connectivity to the backup region holds.

The tradeoff is complexity in managing the Velero operator itself versus the simplicity of restoring a single PVC. For stateless workloads, this approach reduces restoration time from hours to seconds because we aren't waiting for volume attachments to complete; we just redeploy the pod and the data is already there (or pulled from the backup store via Velero restore).

We are currently evaluating moving to **Velero v2** which changes the architecture slightly to use a sidecar model that persists longer on nodes, but until then, the standard operator + S3 Object Lock workflow remains the most battle-tested pattern.