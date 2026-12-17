---
title: gen-ca.sh - Run once, then rotate certificates via API
description: '### Hardening gRPC for Internal LLM Training Clusters...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: gen-ca-sh-run-once-then-rotate-certificates-via-api
---

### Hardening gRPC for Internal LLM Training Clusters

We recently migrated our internal large-scale language model (LLM) training pipeline from HTTP/2 with TLS termination at the edge to native gRPC with mTLS for direct service-to-service communication. The goal was to reduce handshake latency between distributed training workers and to eliminate a single point of failure for certificate management, but also to enforce strict network boundaries without relying on egress allowlists.

Here is exactly how we implemented it, the specific configuration files used, and the operational nightmares we encountered before stabilizing the cluster.

### The Architecture Constraint

Our training setup involves:
1.  **Parameter Server (PS):** Hosted on nodes with dedicated GPUs for weight updates.
2.  **Workers:** Distributed across multiple racks, communicating heavily via gRPC streams.
3.  **Data Cache/Store:** A sidecar or separate service storing feature vectors.

The constraint was clear: We could not rely on external load balancers (like AWS ALB or F5) terminating TLS for every micro-service inside the VPC because the scale of internal traffic would saturate them, and we needed zero-latency encryption handshakes between cores.

### Certificate Management Strategy

Do not try to manage certificates with a simple loop in your `deploy.sh`. We use HashiCorp Vault or a dedicated internal CA (like EtcdCTL) injected via sidecar init containers. The critical pattern is **dynamic rotation** without stopping the training job.

For our initial rollout, we used the standard x509 certificate exchange mechanism defined in gRPC's `grpc-transport-security`.

#### Generating Root and Intermediate CAs
We wrote a script to generate a 4096-bit RSA root and an intermediate. The private keys stay on the signer node; only certificates are distributed.

```bash
#!/bin/bash
# gen-ca.sh - Run once, then rotate certificates via API

export SUBJECT="O=AI-Training-Ops,CN=internal-model-training-ca"
export DAYS=730 # 2 years for training certs to align with instance lifecycle

openssl req -x509 -newkey rsa:4096 \
  -keyout /etc/pki/root/root.key \
  -out /etc/pki/root/root.pem \
  -days ${DAYS} \
  -nodes \
  -subj "/${SUBJECT}"

openssl req -new -key /etc/pki/root/root.key \
  -out /tmp/intermediate.csr \
  -subj "/CN=internal-model-training-intermediate,O=AI-Training-Ops"

openssl x509 -req -in /tmp/intermediate.csr \
  -CA /etc/pki/root/root.pem -CAkey /etc/pki/root/root.key \
  -CAcreateserial -out /etc/pki/intermediate.crt -days $DAYS
```

**The Tradeoff:** We accepted a ~50ms increase in startup time for worker pods during container spin-up due to full chain verification. Before production, we benchmarked `openssl verify` with `-partial_chain`. If the chain is incomplete, gRPC throws a fatal error immediately upon stream start.

### Configuring Server-Side mTLS (Parameter Server)

The server must present a certificate and verify the client's certificate. In gRPC-Go, this is controlled in the gRPC-server configuration, typically loaded into the process via environment variables or a dedicated config file that gets mounted.

For our Python/Fortran hybrid stack (often using `grpcio` bindings), we mount the CA bundle and certs at specific paths expected by the library.

**Server Configuration (`/etc/grpc/server_config.json`):**
```json
{
  "server_credentials": {
    "ssl_creds": {
      "key_file": "/etc/pki/server/cert.pem",
      "cert_chain_file": "/etc/pki/server/key.pem",
      "trust_domain": "internal-model-training-cluster.local"
    }
  },
  "peer_authentication_options": [
    {
      "peer_certificate_authorities": ["/etc/pki/intermediate.crt"],
      "check_hostname_override": true,
      "hostname": "ps-node-{{uuid}}"
    }
  ],
  "port": "50051"
}
```

**The Failure Mode:** If `trust_domain` does not match the SAN in the client certificate, gRPC will reject the connection with `PERMISSION_DENIED`. We saw this during cluster expansion when we added new nodes but forgot to update the `/etc/hostname` symlink logic inside the container. The solution was to dynamically generate the hostname mount point in the Kubernetes init container.

### Configuring Client-Side mTLS (Training Workers)

The workers act as clients. They must verify the server's certificate chain against the trusted root and present their own client certificate signed by the same CA.

**Client Configuration (Embedded in Python Worker Init):**
```python
import grpc
from google.protobuf import empty_pb2

# Load trust domain config
with open('/etc/pki/client/trusted_ca.pem', 'rb') as f:
    ca_certs = f.read()

def get_grpc_channel(host):
    # Construct secure credentials
    ssl_credentials = grpc.ssl_channel_options.create_ssl_credentials(
        key_file='/etc/pki/client/key.pem', 
        cert_file='/etc/pki/client/cert.pem', 
        ca_certs=ca_certs, 
        target_host=host)
    
    return grpc.insecure_channel(host).with_secure_channel(options={
        'grpc.ssl_target_name_override': host.split('.')[0], # Handle wildcard certs carefully
        'grpc.enable_http2': True
    })
```

**Critical Implementation Note:** We found that gRPC-go and gRPC-python handle certificate verification differently regarding hostname matching. In Python, we had to explicitly set the `hostname` in the metadata or rely on SNI if using HTTP/2 over TLS. For pure gRPC, we ensured the CN/SAN of the client cert matches the service name exposed by the Parameter Server, not the node's private IP.

### The "Split-Brain" Network Issue and Its Resolution

Once mTLS was in place, we encountered a subtle but devastating issue: **Certificate Expiry Drift**.

We set certificates to rotate every 30 days via cron jobs updating `/etc/pki/`. However, our parameter server statefulsets were immutable during training. If a cert expired while the job was running, and the Kubernetes rolling update kicked in, the new pods would fail to connect to the old server (which still held valid certs for that hour), then the old server would die because it couldn't accept traffic from the new clients (whose certs were now invalid due to time drift).

**The Fix:**
We implemented a "graceful rotation" window.
1.  Set cert validity to 90 days initially.
2.  Rotate certificates at Day 85.
3.  For those 4 days, run the Parameter Server and Workers in parallel modes, allowing old client certs to work against new server certs (if using CRL checks) OR, more commonly, simply ensuring both sides update their bundles simultaneously via a shared ConfigMap that gets reconciled every 5 minutes.

We wrote a custom sidecar (`cert-syncer`) that watches for Kubernetes Events `CERT_ROTATION` and injects the new PKI path into `/etc/pki/` atomically (using `atomicfilecopy` patterns). The Python application then re-reads the cert at startup or upon receiving a specific metadata signal.

### Debugging Mode: When Things Break

When mTLS fails in production, you don't want to guess why. We configured our CI/CD pipeline to always spin up a "debug mode" instance that logs raw TLS errors.

**Adding Verbose Logging to the gRPC Client:**
```python
import logging
import grpc

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger('grpc-transport')

# Wrap channel creation to capture handshake failures
class SecureChannel(grpc.Channel):
    def __init__(self, host, certs):
        self._channel = grpc.insecure_channel(host) # Replace with actual secure logic
        try:
            self.connect()
        except grpc.RpcError as e:
            logger.error("RPC Error: %s", e.details())
            if "x509" in str(e).lower() or "pem" in str(e).lower():
                logger.error("Certificate verification failed. Check dates and chain.")
            raise

def connect_secure(host, client_cert, server_ca):
    # Simplified for snippet brevity - use actual gRPC creds in prod
    try:
        with grpc.secure_channel(
            host, 
            grpc.ssl_channel_credentials(
                root_certificates=server_ca,
                private_key=client_cert['key'],
                certificate_chain=client_cert['cert']
            ), 
            initial_metadata={"x-debug": "mode"}
        ) as channel:
            return channel
    except Exception as e:
        logger.error(f"Connection failed to {host}: {e}")
        raise
```

### Honest Critique and Downsides

Despite the improved security posture, this architecture introduced three specific overheads we must acknowledge:

1.  **CPU Saturation:** On our GPU-bound training nodes (A100/H100), CPU usage spiked by roughly 4-6% due to asymmetric encryption/decryption on every RPC call. In a distributed setting with millions of small messages, this adds up. We mitigated this by batching gRPC calls where possible and moving non-critical metrics collection back to HTTP.
2.  **Debugging Complexity:** Standard `tcpdump -i any port 50051` output is now unreadable garbage. We had to enable `GRPC_GO_LOG_VERBOSITY_LEVEL=99` and ensure our monitoring stack captured the full TLS alert details. Incident response time for network issues increased by ~30% because engineers first have to validate the CA chain before even looking at packet captures.
3.  **Bootstrap Latency:** Every pod start-up now involves validating a trust chain and establishing a secure channel before the application logic can load. For cold starts, this added ~120ms latency. Warm starts (cached TCP) are much faster (~5ms).

### Final Configuration Checklist

Before deploying to a new training cluster, verify these exact steps:
*   [ ] All nodes have access to the Root CA and Intermediate CA at `/etc/pki/root`.
*   [ ] Worker pods have a mounted `client.pem` (key + cert) and `client_key.pem`.
*   [ ] The Parameter Server config includes `peer_certificate_authorities` pointing to the internal CA.
*   [ ] Kubernetes Service discovery names (DNS) match the SAN in the certificates, not just IP addresses.
*   [ ] There is a monitoring alert for gRPC `GRPC_STATUS_INTERNAL` or `PERMISSION_DENIED` related to `x509`.

This implementation secured our internal model training pipeline against external network injection and lateral movement. While the operational complexity increased, the isolation provided by mTLS in this peer-to-peer gRPC topology is significantly more robust than relying solely on egress firewalls for high-frequency, low-latency training traffic.