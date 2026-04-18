# KCSA — Domain Breakdown

## Domain 1 — Overview of Cloud Native Security (14%)

### Key concepts
- **4C's of cloud native security**:
  - **Cloud** — provider responsibility (IAM, VPC, encryption at rest)
  - **Cluster** — K8s components (API server, etcd, kubelet)
  - **Container** — image, runtime (gVisor, Kata)
  - **Code** — app-level (dep scanning, SAST)
- **Defense in depth** — multiple layers
- **Cloud provider & infrastructure security** — shared responsibility model
- **Controls and frameworks** — NIST, CIS, MITRE ATT&CK for containers
- **Isolation techniques** — namespace vs node vs cluster
- **Artifact repository & image security** — signing, scanning, private registry
- **Workload & application code security** — least privilege, secrets mgmt

### High-yield facts
- Cloud native = container + K8s + microservices + declarative infra
- Supply chain security: signed images + SBOM + admission control
- Immutable infra → rebuild, don't patch

---

## Domain 2 — Kubernetes Cluster Component Security (22%) ⭐

### Key concepts
- **API Server**
  - Authentication: certs, tokens, OIDC, webhooks
  - Authorization: RBAC, ABAC, webhook, Node
  - Admission controllers: PSA, ValidatingWebhook, MutatingWebhook
- **etcd**
  - Encryption at rest (EncryptionConfiguration)
  - TLS between peers and with API server
  - Access restrictions (localhost only, client cert)
- **kubelet**
  - Rotate certs (`--rotate-certificates`)
  - Anonymous auth disabled (`--anonymous-auth=false`)
  - Authorization mode: Webhook (default)
- **Controller Manager / Scheduler** — localhost binding, ServiceAccount per controller
- **kube-proxy** — iptables vs IPVS
- **Pod Security** — PodSecurityAdmission (PSA), PodSecurityPolicy (deprecated)
- **Secrets**
  - etcd encryption
  - ExternalSecrets / Sealed Secrets / Vault
  - Never mount Secret as env (leaked in ps/describe)
- **Container runtime**
  - Runtime sandbox: gVisor, Kata, Firecracker
  - seccomp, AppArmor, SELinux
- **Networking**
  - CNI plugins with NetworkPolicy support (Calico, Cilium)
  - Service mesh (Istio, Linkerd) — mTLS
- **Storage** — CSI with encryption, volume access modes
- **Client security** — kubeconfig permissions (0600), short-lived tokens

### High-yield facts
- PSA replaces PSP (removed in 1.25)
- etcd encryption is NOT on by default
- kubelet 10250 and 10255 — know which is authenticated
- ValidatingAdmissionPolicy (K8s 1.26+) — CEL-based, in-tree alternative to OPA

---

## Domain 3 — Kubernetes Security Fundamentals (22%) ⭐

### Key concepts
- **Pod Security Standards**
  - **Privileged** — unrestricted
  - **Baseline** — minimum safe
  - **Restricted** — hardened (runAsNonRoot, readOnlyRootFilesystem, drop all caps)
- **Pod Security Admission** — enforce/audit/warn modes
- **Authentication, Authorization** — see Domain 2
- **Secrets** — types: Opaque, tls, dockerconfigjson, bootstrap-token
- **Isolation & Segmentation**
  - Namespaces (soft isolation)
  - NetworkPolicy (pod-to-pod)
  - RuntimeClass (strong isolation with gVisor/Kata)
- **Audit logging** — policy file, levels (None/Metadata/Request/RequestResponse)
- **Network Policy**
  - Default deny → allow specific
  - Ingress vs Egress
  - podSelector, namespaceSelector, ipBlock

### High-yield facts
- Restricted PSA requires: non-root + readOnlyRootFS + drop ALL caps + no hostPath + no privilege escalation
- Default K8s networking = flat, all pods can reach all pods → need NetworkPolicy
- Audit log is OFF by default in most distros

---

## Domain 4 — Kubernetes Threat Model (16%)

### Key concepts
- **Kubernetes Trust Boundaries and Data Flows**
- **STRIDE threat model**
  - **S**poofing — weak auth
  - **T**ampering — image tampering, in-flight modification
  - **R**epudiation — missing audit log
  - **I**nformation disclosure — exposed dashboard, etcd leak
  - **D**enial of service — resource exhaustion, kubelet abuse
  - **E**levation of privilege — privileged pod, hostPath mount
- **Persistence**
  - Backdoor container, DaemonSet
  - cronjob-based persistence
- **Denial of Service**
  - Pod without resource limits
  - Evicted pods → cascading
- **Malicious Code Execution and Compromised Apps in Containers**
  - Container escape (CVE-2019-5736 runc)
  - Kernel vuln
- **Attacker on the Network** — ARP spoof, mTLS bypass
- **Access to Sensitive Data**
- **Privilege Escalation**
  - hostPID/hostIPC/hostNetwork
  - Docker socket mount (`/var/run/docker.sock`)
  - `privileged: true`
  - CAP_SYS_ADMIN

### High-yield facts
- Attack vectors in order: supply chain → exposed API → privileged pod → lateral movement
- MITRE ATT&CK for Containers — know high-level tactics

---

## Domain 5 — Platform Security (16%)

### Key concepts
- **Supply Chain Security**
  - **SBOM** (Software Bill of Materials) — CycloneDX, SPDX
  - **Image signing** — cosign, Sigstore, Notary
  - **SLSA** (Supply-chain Levels for Software Artifacts) — levels 1-4
  - **Admission control** — verify signatures (Kyverno, Connaisseur)
- **Image Repository** — private registry, vulnerability scanning (Trivy, Clair, Grype)
- **Observability**
  - Falco — runtime threat detection
  - Prometheus + Grafana
  - OpenTelemetry traces
- **Service Mesh** — Istio, Linkerd
  - mTLS between services
  - AuthorizationPolicy
  - Zero trust networking
- **PKI** — cert-manager, Let's Encrypt, internal CA
- **Connectivity** — Ingress TLS, WAF, CDN
- **Admission Control**
  - OPA/Gatekeeper (policy-as-code with Rego)
  - Kyverno (YAML-based policy)

### High-yield facts
- cosign = de facto image signing
- SLSA L3 requires non-falsifiable provenance
- Falco rules live in YAML (open-source CNCF project)

---

## Domain 6 — Compliance and Security Frameworks (10%)

### Key concepts
- **Compliance Frameworks**
  - PCI-DSS (cardholder data)
  - HIPAA (healthcare)
  - SOC 2 (service orgs)
  - GDPR (EU data)
- **Threat Modelling Frameworks** — STRIDE, PASTA, LINDDUN
- **Supply Chain Compliance** — SLSA, FedRAMP
- **Automation and Tooling**
  - kube-bench (CIS benchmark scan)
  - kubescape (NSA/CISA hardening guidance)
  - trivy (image + cluster scan)
  - Polaris (best practices validation)
- **Security Benchmarks**
  - **CIS Kubernetes Benchmark** — most important
  - **NIST SP 800-190** — application container security
  - **NSA/CISA Kubernetes Hardening Guidance**

### High-yield facts
- kube-bench runs CIS Benchmark checks automatically
- CIS Benchmark sections: 1=Control Plane, 2=etcd, 3=Control Plane config, 4=Worker Nodes, 5=Policies
- NIST SP 800-190 covers 5 risks: image, registry, orchestrator, container, host OS

---

## 🧠 Must-remember security primitives

1. RBAC: Role = namespace-scoped, ClusterRole = cluster-wide
2. PSA levels: Privileged < Baseline < Restricted (restricted = hardened)
3. NetworkPolicy default = allow-all → explicit deny needed
4. etcd encryption is OFF by default
5. ServiceAccount tokens auto-mount in pods unless `automountServiceAccountToken: false`
6. `privileged: true` = container ≈ root on host
7. Secrets are base64, NOT encrypted (unless etcd encryption on)
8. 4C's: Cloud → Cluster → Container → Code (outer to inner)
