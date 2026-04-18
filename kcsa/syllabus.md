# KCSA — Full Syllabus

## 🎯 Exam blueprint

60 multiple-choice questions, 90 minutes, 75% to pass, online proctored (PSI).

## 📋 Knowledge Areas Checklist

### Overview of Cloud Native Security (14%)
- [ ] Explain the 4C's (Cloud, Cluster, Container, Code)
- [ ] Cloud provider and infrastructure security basics
- [ ] Identify isolation techniques (namespace, network, node, sandbox)
- [ ] Artifact repository security (private registry, scanning, signing)
- [ ] Workload and application code security practices
- [ ] Controls and frameworks overview

### Kubernetes Cluster Component Security (22%)
- [ ] API Server authentication methods (certs, tokens, OIDC)
- [ ] Admission controllers (PSA, Webhooks, ValidatingAdmissionPolicy)
- [ ] etcd security (encryption at rest, TLS, access)
- [ ] kubelet hardening (`--anonymous-auth`, `--authorization-mode`)
- [ ] Controller Manager, Scheduler, kube-proxy security
- [ ] Pod Security context (runAsUser, readOnlyRootFilesystem, caps)
- [ ] Container runtime security (gVisor, Kata, seccomp, AppArmor)
- [ ] Client security (kubeconfig, OIDC, service accounts)
- [ ] Storage security (CSI encryption, PV access modes)
- [ ] Networking security (CNI, service mesh, mTLS)

### Kubernetes Security Fundamentals (22%)
- [ ] Pod Security Standards (Privileged, Baseline, Restricted)
- [ ] Pod Security Admission modes (enforce, audit, warn)
- [ ] Authentication and Authorization flows
- [ ] RBAC: Role vs ClusterRole, RoleBinding vs ClusterRoleBinding
- [ ] Secrets management and encryption
- [ ] Isolation and Segmentation (namespace + NetworkPolicy + RuntimeClass)
- [ ] Audit Logging (levels, policy file, backends)
- [ ] NetworkPolicy semantics (default allow → deny pattern)

### Kubernetes Threat Model (16%)
- [ ] Trust boundaries and data flow in K8s architecture
- [ ] STRIDE model applied to K8s
- [ ] Persistence techniques (DaemonSet, CronJob, hostPath)
- [ ] DoS attacks (resource exhaustion, evictions)
- [ ] Malicious code / container escape (runc CVEs, kernel vulns)
- [ ] Network-based attacks (ARP spoof, DNS hijack)
- [ ] Privilege escalation vectors (privileged, hostPID, docker sock)
- [ ] Access to sensitive data (Secrets, ConfigMaps, etcd)

### Platform Security (16%)
- [ ] Supply chain: SBOM, image signing (cosign), SLSA levels
- [ ] Image repository security and vulnerability scanning
- [ ] Observability: Falco, audit logs, Prometheus
- [ ] Service mesh (Istio, Linkerd) — mTLS, authz policies
- [ ] PKI and certificate management (cert-manager)
- [ ] Secure connectivity (Ingress TLS, WAF)
- [ ] Admission control tools (OPA/Gatekeeper, Kyverno)

### Compliance and Security Frameworks (10%)
- [ ] Compliance frameworks (PCI, HIPAA, SOC2, GDPR)
- [ ] Threat modelling frameworks (STRIDE, PASTA)
- [ ] Supply chain standards (SLSA, FedRAMP)
- [ ] Security automation (kube-bench, kubescape, trivy)
- [ ] CIS Kubernetes Benchmark sections
- [ ] NIST SP 800-190 risks
- [ ] NSA/CISA Kubernetes Hardening Guidance

## 📚 Pre-exam self-check questions

1. What are the 4C's of cloud native security in order?
2. Which Pod Security Standard level disallows `hostPath`?
3. What is the difference between Role and ClusterRole?
4. How does a `ValidatingWebhookConfiguration` differ from `ValidatingAdmissionPolicy`?
5. What 3 capabilities does `privileged: true` grant?
6. What does SLSA L3 require that L2 does not?
7. Which CIS Benchmark section covers etcd?
8. What are the 3 PSA enforcement modes?
9. Which tool scans CIS benchmarks on a live cluster?
10. What is the attack surface if you mount `/var/run/docker.sock` in a pod?

## 🎓 Skills distribution

| Skill type | Coverage |
|------------|----------|
| Conceptual (theory) | 70% |
| Config-reading (YAML identification) | 20% |
| Troubleshooting scenarios | 10% |

Unlike CKAD — **no live CLI work**. ต้องอ่าน YAML + ตอบเป็น multiple choice
