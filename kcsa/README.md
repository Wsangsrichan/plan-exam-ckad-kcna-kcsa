# 🔴 KCSA — Kubernetes and Cloud Native Security Associate

**Level**: Entry-mid (concept-focused)
**Format**: 60 multiple-choice, online proctored
**Duration**: 90 minutes
**Passing**: 75%
**Cost**: $250 USD
**Validity**: 2 years

## 🎯 What it tests

ความเข้าใจเรื่อง **K8s security** ระดับแนวคิด — 4C's, RBAC, PSA, NetworkPolicy, supply chain, threat model, compliance frameworks **ไม่มี live CLI** เหมือน CKS — เน้นอ่าน/ตอบแบบ concept

## 📊 Domains (6 domains)

| # | Domain | Weight |
|---|--------|--------|
| 1 | Overview of Cloud Native Security | 14% |
| 2 | **Kubernetes Cluster Component Security** | **22%** |
| 3 | **Kubernetes Security Fundamentals** | **22%** |
| 4 | Kubernetes Threat Model | 16% |
| 5 | Platform Security | 16% |
| 6 | Compliance and Security Frameworks | 10% |

_Full breakdown_: [`syllabus.md`](./syllabus.md) · [`domains.md`](./domains.md)

## 📅 Study timeline

**5 สัปดาห์** @ 1 ชั่วโมง/วัน (~35 ชั่วโมง) → [`study-plan.md`](./study-plan.md)

## 🧱 Prereq

- KCNA concept-level (highly recommended)
- 3+ months K8s admin exposure (kubectl comfortable)
- Basic security literacy (what is CIA triad, TLS, etc.)

## 🔑 Key topics (must know inside-out)

1. **4C's**: Cloud → Cluster → Container → Code
2. **Pod Security Standards**: Privileged < Baseline < **Restricted**
3. **RBAC**: Role vs ClusterRole, who can do what
4. **NetworkPolicy**: default deny → whitelist
5. **Admission controllers**: PSA, ValidatingAdmissionPolicy, OPA/Gatekeeper, Kyverno
6. **Supply chain**: SBOM, cosign, SLSA L1-L4
7. **CIS Kubernetes Benchmark** sections (1=Control Plane, 2=etcd, 3=config, 4=Worker, 5=Policies)
8. **STRIDE** threat model applied to K8s

## 📚 Core resources

- [LFS260 — Kubernetes Security Essentials](https://training.linuxfoundation.org/training/kubernetes-security-essentials-lfs260/) — **official**
- [_Container Security_ — Liz Rice](https://www.oreilly.com/library/view/container-security/9781492056690/) — **must read**
- [CNCF KCSA curriculum (GitHub)](https://github.com/cncf/curriculum) — official exam blueprint
- [NSA/CISA K8s Hardening Guide](https://media.defense.gov/2022/Aug/29/2003066362/-1/-1/0/CTR_KUBERNETES_HARDENING_GUIDANCE_1.2_20220829.PDF)
- [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)

## ⚡ Tools to know (no hands-on in exam — แต่ต้องรู้ purpose)

| Tool | Purpose |
|------|---------|
| `kube-bench` | Auto CIS benchmark scan |
| `kubescape` | NSA/CISA hardening scan |
| `trivy` | Image + cluster vulnerability scan |
| `falco` | Runtime threat detection |
| `cosign` / `Sigstore` | Image signing |
| `OPA/Gatekeeper`, `Kyverno` | Policy-as-code admission control |

## ✅ Readiness checklist

- [ ] อ่าน _Container Security_ (Liz Rice) จบ
- [ ] Mock > 85% 2 ครั้ง
- [ ] 4C's, PSA levels, RBAC, NetworkPolicy ตอบได้ไม่คิด
- [ ] CIS Benchmark section headers (1-5) รู้ว่าคุมอะไร
- [ ] รัน `kube-bench` vs kind cluster แล้วอ่านผลเข้าใจ
- [ ] STRIDE 6 ตัว → map กับ K8s attack vectors ได้

## 🎁 Bundle with CKA/CKAD?

- KCSA + CKS → ซื้อ bundle ประหยัด ~30%
- KCSA เป็นก้าวแรก → CKS (hands-on security exam) ถัดไป
