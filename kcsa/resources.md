# KCSA — Resources

## 🏆 Top-tier

| Resource | Type | Cost | Why |
|----------|------|------|-----|
| [LFS260 — Kubernetes Security Essentials](https://training.linuxfoundation.org/training/kubernetes-security-essentials-lfs260/) | Course | $299 | **Official KCSA prep** |
| [_Container Security_ — Liz Rice](https://www.oreilly.com/library/view/container-security/9781492056690/) | Book | ~$35 | **อ่านจบ = พื้นฐานแน่น** |
| [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes) | PDF | Free | Memorize section headers |

## 🆓 Free

| Resource | Why |
|----------|-----|
| [CNCF KCSA Curriculum (GitHub)](https://github.com/cncf/curriculum) | Official exam blueprint |
| [Kubernetes docs — Security](https://kubernetes.io/docs/concepts/security/) | Ground truth |
| [OWASP Kubernetes Top 10](https://owasp.org/www-project-kubernetes-top-ten/) | Threat modeling |
| [NSA/CISA K8s Hardening Guide](https://media.defense.gov/2022/Aug/29/2003066362/-1/-1/0/CTR_KUBERNETES_HARDENING_GUIDANCE_1.2_20220829.PDF) | Must-read PDF |
| [MITRE ATT&CK for Containers](https://attack.mitre.org/matrices/enterprise/containers/) | Threat model ref |
| [NIST SP 800-190](https://csrc.nist.gov/publications/detail/sp/800-190/final) | Container security guide |

## 💰 Paid (optional)

| Resource | Cost | When |
|----------|------|------|
| KodeKloud KCSA course | ~$30/mo | Video-based prep |
| Udemy — KCSA Practice Tests | $10-20 | 3-4 mock tests |
| A Cloud Guru KCSA | $40/mo | Alternative video course |

## 🔧 Hands-on tools (run locally vs kind cluster)

| Tool | Purpose |
|------|---------|
| `kube-bench` | Run CIS benchmark checks automatically |
| `kubescape` | NSA/CISA hardening scan |
| `trivy` | Image + config + cluster vulnerability scan |
| `falco` | Runtime threat detection |
| `cosign` | Sign + verify container images |
| `kyverno` / `gatekeeper` | Policy-as-code admission control |

## 📚 Deep-reads

- _"Learning Container Security"_ — Nova — Pluralsight
- _"Cloud Native Security Cookbook"_ — Josh Armitage
- [Aqua Security blog](https://blog.aquasec.com/) — up-to-date CVEs + best practices

## 🎙 YouTube

- **Liz Rice** — "What's So Special About Kubernetes Security?"
- **CNCF — Security TAG presentations**
- **Aqua Security YouTube** — container escape demos

## 💬 Communities

- CNCF Slack `#ccn-tag-security`
- r/kubernetes (security tag)
- KubeCon recorded talks (Security track)

## 🎯 Minimum viable path

1. _Container Security_ book (~$35, 15h read)
2. CNCF curriculum free (1h)
3. NSA/CISA hardening guide (free, 3h)
4. Udemy practice tests ($15)
5. Self-lab: kube-bench on kind cluster (2h)

**Total**: ~$50 prep + $250 exam = **~$300**

## 🎯 Recommended path

1. LFS260 course ($299)
2. _Container Security_ book ($35)
3. kube-bench/kubescape/trivy hands-on
4. killer.sh simulator (included with voucher)

**Total**: ~$334 + $250 = ~$584
