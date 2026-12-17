---
title: Pin versions explicitly. We found v0.3.x had issues with newer Kuberne
description: I built the `secrets-store-csi-driver` integration into our Azure GitOps
  workflow roughly 18 months ago to stop using deprecated TLS/SSH mount keys and to
  move...
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: pin-versions-explicitly-we-found-v0-3-x-had-issues-with-newer-kubernetes-1-26-clusters-regarding-mount-propagation
---

I built the `secrets-store-csi-driver` integration into our Azure GitOps workflow roughly 18 months ago to stop using deprecated TLS/SSH mount keys and to move away from plain text Vault secrets in our deployment manifests. It wasn't a smooth ride, but it standardized how we handle sensitive config across ~40 clusters in EKS and AKS.

Here is the hard-won implementation guide based on what actually works (and what breaks).

### The Architecture: Why This?
Before writing the code or editing YAML, we needed to answer why. We have Azure Key Vault containing DB passwords, TLS certs, and API keys. We are using ArgoCD for GitOps.

**The Old Way (Don't do this):**
1.  Read secret from KV to a file `secret.yaml`.
2.  Mount `secret.yaml` as a volume in the pod spec.
3.  App reads `/app/secrets.yaml`.
*Failure Mode:* If your cluster is public or internet-facing, that YAML blob travels across the network unencrypted until it hits the pod's loopback interface. It also couples your secret rotation to the application restart cycle.

**The New Way (CSI Driver):**
1.  Mount a generic path like `/mnt/secrets-store` on every pod in the namespace.
2.  Use labels and annotations to tell Kubernetes which specific Key Vault paths map to that mount point.
3.  The CSI driver dynamically injects secrets at runtime without restarting the pod (usually).

### Prerequisites & Namespace Setup
We operate on a multi-cluster management plane. We need the CRDs for the secret store API installed first. Do not install this from `bitnami.azure-secrets-store-csi-driver` unless you want to fight version mismatches with the Azure SDK. Use the official upstream chart or Helm repo that pins to a specific driver version matching your Azure region support.

```bash
helm repo add azure-helm https://azure.github.io/azure-secrets-store-csi-driver/helm/
helm repo update
# Pin versions explicitly. We found v0.3.x had issues with newer Kubernetes 1.26+ clusters regarding mount propagation.
helm upgrade --install secrets-store-csi-driver \
    azure-helm/azure-secrets-store-csi-driver \
    --namespace kube-system \
    --set image.repository="cr.azure.com/kubecm/secrets-store-csi-driver" \
    --set image.tag="v0.3.17" 
```

*Note:* The registry `cr.azure.com` is often preferred over `k8s.gcr.io` for the driver binary itself in public clouds, but private registries require updating this field in your values.yaml. If you use ACR, set `pullPolicy: Always`.

### Configuring Azure Key Vault
The driver relies on the **Azure AD Application** identity within the Kubernetes cluster, not the service principal used to install the Helm chart. This is the #1 place where things fail.

**The Identity Requirement:**
The Kubernetes Service Account (often `azure-secrets-store-csi-driver-agent` or similar) must have a specific RBAC setup *inside* the cluster that allows it to read Key Vault secrets. You cannot use an arbitrary user; you need a managed identity or a service account with specific permissions.

Create a role assignment using your Azure CLI context. Assume we are injecting `my-app-secret`:

```bash
# 1. Grant the driver identity (usually found in the pod spec as azure-ad) read access
az keyvault show \
    --resource-group "prod-rg" \
    --name "prod-kv" \
--query "properties.accessPolicies[?id=='<SUB-ID>'].id" \
   -o table  # Inspect which ID the driver is running as

# 2. Add an access policy for the cluster's service principal
# You need to map this to the specific path in the pod spec later
az keyvault set-policy \
    --name "prod-kv" \
    --resource-group "prod-rg" \
    --secret-permissions get list \
    --object-id "<SERVICE-PRINCIPAL-OID>" \ # Get this from 'az ad sp show' on the cluster identity
    --secret-labels "app=my-app-secret"
```

**Critical Failure Mode:** If the pod cannot reach the Key Vault endpoint, it will hang at `MountVolume.SetUp` forever. Check your Network Security Group (NSG) rules on the VNet where the K8s nodes sit. Azure Key Vault often blocks direct ingress from public IPs if not whitelisted properly, and the CSI driver runs inside the pod subnet, which might be restricted.

### The Application Manifest: Annotations and Labels
This is where most documentation lies. The syntax looks like this:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-app-pod
  namespace: production
  annotations:
    # This tells the CSI driver which Key Vault paths to mount
    # Syntax: azure//<secret-name>:<key-value-path>
    secrets-store.csi.x-k8s.io/secrets-store-csinode-annotation: "azure://prod-kv.prod-rg.com/secrets/web-api-key:web_api_key"
spec:
  containers:
  - name: nginx
    image: nginx:1.24
    volumeMounts:
    - mountPath: "/mnt/secrets-store"
      name: secrets-store-inline
```

**The Syntax Trap:**
The annotation string is not a simple comma-separated list in older versions; it follows a specific mapping format. In v0.3.x+, the format `azure://<vault-name>.<namespace>/<secret-path>:<key-name>` is standard.

If you have nested keys, e.g., KV path `/configs/db-user/password`, and your app expects `DB_PASSWORD`, define it as:
`azure://prod-kv.prod-rg.com/configs/db-user:DB_PASSWORD`

**Do not rely on `kubernetes.io` generic secrets here.** They are static. The magic of this integration is that the file `/mnt/secrets-store/my-key` updates automatically when you rotate the secret in Key Vault and trigger a reload (or sometimes just mount refresh depending on driver version).

### Handling TLS Certificates
You mentioned integrating with GitOps stores. If you are using Helm values for secrets, the CSI driver handles rotation gracefully **only if** your application supports SIGHUP or graceful reload.

However, for TLS certs specifically, there is a nuance:
1.  Mount the cert to `/mnt/secrets-store/certs/<domain>/tls.crt` and `key`.
2.  Ensure your Nginx/Envoy config watches that directory via `watchdog` or similar mechanisms, OR rely on the Kubernetes Service account's reload hooks if using Ingress controllers like NGINX Ingress with dynamic secret support enabled.

If you see `cert expired` errors in your pod logs immediately after rotation, check the volume mount type. It must be a **ReadWriteMany (RWX)** or **ReadWriteOnce** depending on your storage class, but specifically, the CSI driver creates files with permissions that might need adjustment if your security policy restricts world-readable files.

```bash
# Often required to fix permission errors where the app can't read the mounted secret
chmod 600 /mnt/secrets-store/certs/*.pem
chown -R $(whoami) /mnt/secrets-store
```
*Self-Correction:* Ideally, configure your security context in the pod spec to allow the driver to create files with correct ownership without needing manual `chmod` scripts that bypass PodSecurityPolicies.

### Failure Modes and Debugging
This is the section where theory meets reality. Here are the exact scenarios you will encounter:

**Scenario A: The "Mount Pending" Loop**
Pod stays in `ContainerCreating` or `Error`.
*   **Cause:** Usually RBAC on Key Vault, or the CSI driver node agent can't reach Azure metadata endpoint.
*   **Debug Command:** Drop into the pod and run:
    ```bash
    kubectl exec -it <csi-driver-pod> -- sh
    ls /mnt/secrets-store/
    # Look for specific error logs inside the driver container
    tail -f /var/log/azure-secrets-store-csi-driver.log
    ```
*   **Common Issue:** The `AZURE_TENANT_ID`, `AZURE_CLIENT_SECRET`, or `AZURE_CLIENT_ID` environment variables in the driver pod are missing because you didn't pass them via the Helm values correctly.

**Scenario B: Secret Not Appearing Immediately**
You rotate the secret in Azure Portal, update the Helm values (or annotation), restart the pod, and the new file isn't there or has old content.
*   **Cause:** Cache issues on the CSI driver side or the application didn't re-read the file system properly.
*   **Fix:** Ensure you are using `--watchdog` enabled if applicable. If not, explicitly delete the PVC/Volume mount in the pod spec (recreate the deployment) to force a fresh mount request. Note: You generally cannot update an existing running pod's secret files without rotating the pod itself unless the driver supports hot-patching (which it does partially, but apps must handle `SIGHUP` or file watch events).

**Scenario C: Namespace Isolation Issues**
You try to mount secrets into a namespace that doesn't have the correct Service Account token mounted.
*   **Cause:** The CSI driver sidecar often requires access to the K8s API to resolve DNS and validate tokens. If your cluster is running with external IP ranges blocked, the node agent might fail to pull images or fetch certificates.

### Integration with ArgoCD (The GitOps Store)
Since we are doing GitOps, the secret manifests live in your repo. The CSI driver annotation goes into the deployment YAML in the repo.

When an ArgoCD sync happens:
1.  ArgoCD applies the Deployment YAML containing the `secrets-store.csi.x-k8s.io` annotations.
2.  The PVC (if managed by the app) is created.
3.  The CSI driver watches for new volumes on the node.
4.  If the secret in Azure changes, you edit the KV.
5.  The pod needs to restart (unless using a config reload pattern).

**Tradeoff:** We decided *against* storing the actual secret values in Git (even as hashed). We keep the source of truth strictly in Azure Key Vault. This means our CI/CD pipeline (`argocd-app-of-apps` or similar) only needs to read the *annotation* string, not the secret value itself. This keeps our repo clean and secure.

### Summary of Tradeoffs
*   **Pros:** Centralized rotation, no static secrets in manifests, better audit trail from Azure side.
*   **Cons:** Higher complexity in troubleshooting (now you are debugging K8s volumes + Azure AD + Key Vault policies). Initial pod startup is slower as the driver establishes the mount. You lose the ability to "statically" copy a secret to a pod; it must be injected via the CSI driver path.
*   **Recommendation:** Start with one namespace. Validate that the `csi-driver-agent` logs show successful mount events before rolling this out to critical production workloads. If you see frequent mount failures, audit your Azure AD application permissions immediately; that is 90% of issues in our experience.