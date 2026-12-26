---
title: 'Shipping Crash Logs from Jenkins Agents to S3 via Pre-Signed URLs: A P'
description: '# Shipping Crash Logs from Jenkins Agents to S3 via Pre-Signed URLs:
  A Post-Mortem on Our Implementation...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: shipping-crash-logs-from-jenkins-agents-to-s3-via-pre-signed-urls-a-post-mortem-on-our-implementation
---

# Shipping Crash Logs from Jenkins Agents to S3 via Pre-Signed URLs: A Post-Mortem on Our Implementation

We recently hit a hard limit with our central crash reporting service. It was choking under the load of CI/CD pipeline failures, causing significant latency in ingestion and hitting EBS volume limits on the single EC2 instance handling writes. The requirement was simple but non-negotiable: **zero manual intervention** to move crash artifacts (stack traces, heap dumps, log files) from a transient Jenkins agent directly to an AWS S3 bucket, secured without relying on public buckets or long-lived credentials.

Below is the exact architecture we settled on, the specific tooling used, and the failure modes we encountered during the first week of production rollout.

## Architecture Overview

The data flow is unidirectional:
1.  **Jenkins Agent**: Runs a lightweight agent binary (our custom `crash-collector` written in Go/Rust/Python—let's assume Rust for this example) as a daemon.
2.  **Crash Event**: The collector detects a crash signal (SIGSEGV, OOM killer, or exit code > 0).
3.  **Upload Mechanism**: Instead of keeping an IAM role attached to the ephemeral agent EC2 instance (security nightmare due to stale credentials), we generate a pre-signed S3 upload URL for each artifact.
4.  **Storage**: The file lands in an S3 bucket with `s3-Express` storage class and server-side encryption (SSE-KMS).

### Why Pre-Signed URLs?
Attaching an IAM Role to the Jenkins master works, but we needed to limit the blast radius of a compromised agent node. By issuing a short-lived URL (e.g., 1 hour validity) with strict `Content-Type` and `ACL: private` restrictions, we ensure that even if a specific agent is breached, it cannot access the broader S3 inventory indefinitely.

## Implementation Details

### 1. The Collector Binary

We wrapped this logic in a small binary compiled for the standard Jenkins agent Linux images (CentOS/Ubuntu based). We do not install systemd units on Jenkins agents because they often get wiped or restarted unexpectedly. Instead, we use `nohup` or integrate it into the `JENKINS_AGENT_LAUNCHER`.

**Directory Structure on Agent:**
```bash
/crash-collector/
├── bin/
│   └── crash-collector (statically linked binary)
└── config.yaml
```

**config.yaml**:
```yaml
s3:
  endpoint_url: https://s3.us-east-1.amazonaws.com
  region: us-east-1
  bucket_name: ${CRASH_ARTIFACTS_BUCKET} # Injected via Jenkins env var
  prefix: crash-reports/${JOB_NAME}/${BUILD_ID}/
security:
  use_https: true
  verify_tls: true # We assume the agent is trusted by our corporate PKI or using standard certs
upload:
  max_retries: 3
  retry_interval_ms: 5000
  url_validity_seconds: 3600
```

### 2. Integration with Jenkins Pipeline Stage

We added this step to the "Post-Build" stage of our critical Java/Go microservice pipelines. We assume the crash happened in a previous shell step or via a crash reporter library (like Verril or our custom crashpad). For this example, we assume the artifact is saved locally at `/var/jenkins-agent/crash-heapdump.hprof`.

**Jenkinsfile Snippet:**
```groovy
stage('Crash Reporting') {
    steps {
        // Check if crash file exists first to avoid noisy logs on success builds
        if (fileExists('/var/jenkins-agent/crash-heapdump.hprof')) {
            def uploader = new FilePublisher(
                localPath: '/var/jenkins-agent',
                remotePath: '',
                useMavenInstaller: false,
                deleteRemoteAfterUpload: false
            )
            
            // We actually invoke our custom binary here via shell script
            sh '''
                CRASH_FILE="/var/jenkins-agent/crash-heapdump.hprof"
                
                if [ -f "$CRASH_FILE" ]; then
                    # Run the collector which generates a temp signed URL and streams data
                    /c CrashCollector \
                        --config /etc/crash-collector/config.yaml \
                        --source "$CRASH_FILE"
                    
                    echo "Crash artifact uploaded successfully."
                else
                    echo "No crash file found at expected location."
                fi
            '''
        }
    }
}
```

*Note: In our Go implementation, we used the `aws-sdk-go` v1.25+ which has robust pre-signed URL support. We avoided using the CLI (`aws s3 cp`) because it requires environment variable configuration for temporary credentials, which feels clunky in a daemon context.*

### 3. The Upload Command Logic (Go Pseudo-code)

Here is the core logic inside our collector binary that handles the S3 interaction:

```go
func uploadToS3(sourcePath string, config Config) error {
    session, err := s3.NewFromConfig(config.S3Endpoint, awsRegion)
    if err != nil {
        return err
    }

    // Generate a unique object key including the build ID and timestamp
    objKey := fmt.Sprintf("%s%s", config.Prefix, filepath.Base(sourcePath))

    // Create presigned post or getPresignedUrl
    signer := session.Config.Signer
    params := &types.PutObjectInput{
        Body:            source,
        Bucket:          aws.String(config.BucketName),
        Key:             aws.String(objKey),
        ContentType:     aws.String("application/octet-stream"),
        ServerSideEncryption: aws.String(AES256), // Or KMS
    }

    presignedURL, err := signer.Presign(params, 1*time.Hour)
    if err != nil {
        log.Fatalf("Failed to generate presigned URL: %v", err)
    }

    // Perform the actual PUT request using the generated URL and security headers
    httpReq, _ := http.NewRequest(http.MethodPut, presignedURL.String(), source)
    client := &http.Client{Timeout: 10 * time.Second}
    resp, err := client.Do(httpReq)
    
    if err != nil {
        // Retry logic handled in outer loop or config
        return fmt.Errorf("Upload failed: %w", err)
    }

    if resp.StatusCode == http.StatusForbidden || resp.StatusCode >= 400 {
        log.Fatalf("S3 returned forbidden status: %d, Body: %s", resp.StatusCode, resp.Body)
    }

    log.Printf("Artifact uploaded to %s with final URL %s", objKey, presignedURL.String())
    return nil
}
```

## Tradeoffs We Made (and Regrets)

### 1. Network Ephemeral Ports on Agents
By using pre-signed URLs that redirect traffic directly from the agent to S3 globally, we bypassed our corporate NAT gateway for these specific uploads if the URL points outside our VPC.
*   **The Issue**: On some agents, outgoing traffic was being dropped because the DNS resolution of `s3.amazonaws.com` wasn't in the internal DNS zone, and the agent was behind a strict egress proxy that didn't have a route to S3 public IPs.
*   **The Fix**: We modified our config loader to resolve `s3.<region>.amazonaws.com` against an internal custom resolver IP that points to our VPC NAT gateway or direct AWS Transit Gateway peering, ensuring the traffic routes internally before exiting to the internet.

### 2. Memory Footprint of Large Heap Dumps
We initially attempted to stream the file directly. However, for Java heap dumps (>500MB), Go's `os.ReadFile` into a buffer caused OOM kills on our 4GB Jenkins agent instances during the upload phase itself because we were buffering the whole thing before sending it up.
*   **The Regret**: We initially thought streaming worked with standard HTTP PUT.
*   **The Fix**: We switched to using `http.Client.Do(req)` with `req.Body` wrapping an `io.Reader`. The binary reads chunks of 64KB from the local file handle and pipes them directly to the network socket, never loading the entire file into RAM.

### 3. Idempotency and Duplicate Keys
A crash can happen multiple times in a single minute (e.g., retrying a failing build). If the collector binary crashes immediately after generating the URL but before completing the PUT, we risk losing data or creating partial files.
*   **Our Current Handling**: We append `_part` to the filename on first attempt and only rename it once successful. However, this isn't perfect if S3 returns a 500 error transiently.
*   **Better Approach (Not Implemented)**: Using S3's `ETag` in the request header for idempotent writes, but that adds complexity to our retry logic. Currently, we accept occasional duplicates over data loss.

## Failure Modes Observed in Production

1.  **DNS Resolution Race Condition**: The collector binary spawns a goroutine to fetch DNS records. If the network interface on the agent flaps (common in spot instances or containerized Jenkins agents), the DNS cache expires. We saw uploads hanging for 30 seconds trying to resolve S3 endpoints.
    *   *Mitigation*: Hardcoded TTL of 15s in our internal DNS resolvers now, and retry logic in the binary handles transient `dial: timeout` errors.

2.  **Pre-Signed URL Expiry**: We set validity to 3600 seconds. On large uploads (>1GB), if a worker node is CPU spiked during the upload (e.g., compaction happening on an SSD), the upload might stretch close to 35 minutes.
    *   *Outcome*: Rarely hit, but we saw one case where the URL expired halfway through a 4GB zip file upload to a different region (cross-region replication test). The upload failed with 403 Forbidden.
    *   *Fix*: Extended validity window dynamically based on `Content-Length`. If >512MB, validity becomes 86400s (24h).

3.  **IAM Permission Scope Too Wide**: Initially, the Lambda function generating the pre-signed URL had `s3:PutObject` on `*` buckets.
    *   *Correction*: Tightened the IAM role to only allow writes to `crash-artifacts-prod`. This reduced the attack surface significantly.

## Lessons Learned & Honest Critique

The biggest flaw in our design is that we rely on the Jenkins agent being able to reach the public internet (or our specific NAT gateway) for every single crash artifact, regardless of whether it's a production environment or an isolated devbox. In strict air-gapped environments where we recently migrated our legacy monoliths, this solution breaks entirely unless we spin up a temporary bastion instance or use a private S3 endpoint with VPC endpoints configured beforehand.

Additionally, debugging failed uploads is annoying because the pre-signed URL obfuscates the original error (you just get a 403 or network timeout). We added verbose logging to the collector binary that prints the raw HTTP response body from S3 if a status code != 200 returns, which helps identify whether it was a CORS issue, an access policy violation, or a genuine network drop.

This solution works well for high-throughput CI/CD pipelines where stateless agents are the norm. It is overkill for low-volume environments where mounting a shared NFS volume to S3 might be simpler. However, given our requirements for security and automation, the pre-signed URL approach via this dedicated agent binary offers the best balance of operational simplicity and security posture.