# KCSA — 5-Week Study Plan

**Budget**: 1 ชม./วัน (~35 ชม. รวม)
**Prereq**: KCNA level concepts (or 3 months K8s admin experience)

## Week 1 — Foundation + 4C's

| Day | Topic | Resource |
|-----|-------|----------|
| Mon | 4C's of cloud native security | LFS260 intro, _Container Security_ ch 1 |
| Tue | Shared responsibility model | Cloud provider docs (AWS/GCP/Azure K8s security) |
| Wed | Isolation techniques overview | K8s docs — namespaces, nodes, sandboxes |
| Thu | Artifact repository + scanning | Trivy, Clair docs |
| Fri | Workload + code security practices | OWASP Top 10 + OWASP K8s Top 10 |
| Sat | _Container Security_ ch 2-3 | Book deep-read |
| Sun | Review — self-quiz 10 ข้อ | — |

## Week 2 — Cluster Component Security

| Day | Topic | Resource |
|-----|-------|----------|
| Mon | API Server auth methods | K8s docs — authentication |
| Tue | Admission controllers + PSA | K8s docs — admission-controllers |
| Wed | etcd encryption at rest | K8s docs — encrypt data |
| Thu | kubelet hardening | CIS Benchmark section 4 |
| Fri | SecurityContext deep-dive | K8s docs + `_Container Security_` ch 4 |
| Sat | Container runtime isolation (gVisor/Kata) | gVisor docs overview |
| Sun | Review + quiz 10 ข้อ | — |

## Week 3 — K8s Security Fundamentals

**⭐ Week นี้หนักสุด — 22% ของข้อสอบ**

| Day | Topic | Resource |
|-----|-------|----------|
| Mon | Pod Security Standards (Privileged/Baseline/Restricted) | K8s docs — PSS |
| Tue | PSA enforce/audit/warn modes | K8s docs — PSA |
| Wed | RBAC inside-out | K8s docs — RBAC |
| Thu | Secrets lifecycle + etcd encryption | Sealed Secrets docs |
| Wed | NetworkPolicy patterns | K8s docs + Calico tutorials |
| Fri | Audit logging | K8s docs — auditing |
| Sat | **Mock #1** — 30 questions (half-exam) | Udemy KCSA practice |
| Sun | Review weak areas | — |

## Week 4 — Threat Model + Platform Security

| Day | Topic | Resource |
|-----|-------|----------|
| Mon | STRIDE applied to K8s | MITRE ATT&CK for Containers |
| Tue | Privilege escalation vectors | CNCF attacker playbook |
| Wed | Supply chain: SBOM + cosign + SLSA | Sigstore docs |
| Thu | OPA Gatekeeper + Kyverno | Gatekeeper tutorial |
| Fri | Service mesh security (Istio mTLS) | Istio docs — security |
| Sat | Falco runtime detection | Falco quickstart |
| Sun | Review + quiz 20 ข้อ | — |

## Week 5 — Compliance + Final

| Day | Topic | Resource |
|-----|-------|----------|
| Mon | CIS Kubernetes Benchmark | Read sections 1-5 headers |
| Tue | NIST SP 800-190 | Doc skim |
| Wed | NSA/CISA Hardening Guidance | Doc skim |
| Thu | kube-bench + kubescape + trivy | Run each tool against a kind cluster |
| Fri | Full review all 6 domains | `domains.md` checklist |
| Sat | **Mock #2** — 60 questions full | killer.sh or Udemy |
| Sun | **Mock #3** + fix weak — สมัครได้เมื่อ > 85% | — |

## สมัครสอบเมื่อไหร่?

- **Mock >= 85%** อย่างน้อย 2 ครั้ง
- 6 domains ทุก checkbox เข้าใจ
- _Container Security_ (Liz Rice) อ่านจบ
- CIS Benchmark section headers ครบ

## ถ้าไม่ผ่าน?

- Retake ฟรี 1 ครั้งใน voucher
- Review `results.md` → weak domain → ทบทวน 1-2 สัปดาห์
- Focus Domain 2+3 (44% รวม) ถ้ายังไม่แม่น

## 🎯 Exam day

- 90 นาที × 60 ข้อ = **1.5 นาที/ข้อ**
- Flag + skip ข้อยาก, กลับมาทำ
- Remote proctored — เตรียม webcam + quiet room + clean desk
- PSI: ห้ามมีกระดาษ, ห้ามลุกจากเก้าอี้
