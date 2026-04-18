# KCNA — 4-Week Study Plan

**Budget**: 1 ชั่วโมง/วัน (~28 ชั่วโมงรวม) + 1 mock test weekend

## Week 1 — Foundation

| Day | Topic | Resource | Action |
|-----|-------|----------|--------|
| Mon | Container basics | LFS250 ch 1-2 | อ่าน + ดูวิดีโอ |
| Tue | K8s architecture | LFS250 ch 3 | วาด diagram เอง |
| Wed | kubectl get/describe/logs | `shared/kubectl-essentials.md` | ลองใน kind |
| Thu | Pod + ReplicaSet | K8s docs | deploy ตัวอย่าง |
| Fri | Review week 1 | — | quick self-quiz 10 ข้อ |
| Sat | Andrew Brown KCNA video 1/2 | YouTube | ดูเต็ม 2 ชม. |
| Sun | Rest | — | — |

## Week 2 — Core objects

| Day | Topic | Resource | Action |
|-----|-------|----------|--------|
| Mon | Deployment + rolling update | K8s docs | kubectl apply + scale |
| Tue | Service (ClusterIP/NodePort/LB) | K8s docs | deploy 3 types |
| Wed | Ingress + TLS (concept) | K8s docs | อ่าน |
| Thu | ConfigMap + Secret | K8s docs | mount as env + volume |
| Fri | StatefulSet + DaemonSet + Jobs | K8s docs | deploy ตัวอย่าง |
| Sat | Andrew Brown KCNA video 2/2 | YouTube | ดูจบ |
| Sun | Review — ตอบปากเปล่าให้กระจกฟัง | — | checklist ใน `syllabus.md` |

## Week 3 — Orchestration + Architecture

| Day | Topic | Resource | Action |
|-----|-------|----------|--------|
| Mon | Scheduling: requests/limits | K8s docs | set ใน Deployment |
| Tue | Taints + tolerations | K8s docs | ลอง isolate node |
| Wed | RBAC basics + ServiceAccount | K8s docs | create ServiceAccount |
| Thu | 12-factor app | 12factor.net | อ่าน 3 ข้อ |
| Fri | CNCF landscape + project tiers | landscape.cncf.io | รู้ชื่อ 15+ projects |
| Sat | GitOps concept + ArgoCD video | YouTube | ดู 30 นาที |
| Sun | Quick mock — free KCNA practice | killer.sh / Udemy | 20 ข้อ |

## Week 4 — Observability + Delivery + Final

| Day | Topic | Resource | Action |
|-----|-------|----------|--------|
| Mon | 3 pillars: logs/metrics/traces | OpenTelemetry docs | อ่าน overview |
| Tue | Prometheus + Grafana concept | Prometheus docs | deploy local |
| Wed | Helm + Kustomize | Helm docs | `helm install` test chart |
| Thu | SLI/SLO/SLA + cost obs | SRE book ch 4 | อ่าน |
| Fri | Full review all 5 domains | `domains.md` | เช็ค checklist ครบ |
| Sat | **Mock exam #1** — 60 questions | Udemy / killer.sh | target > 80% |
| Sun | **Mock exam #2** + weak-area fix | — | target > 85% → **สมัครสอบได้** |

## สมัครสอบเมื่อไหร่?

- **Mock >= 85%** อย่างน้อย 2 ครั้ง
- Review weak domain ครบทุก topic
- ซื้อ voucher ช่วง KubeCon / Black Friday → save 30%
- จอง slot 48 ชม. ก่อน (PSI schedule)

## ถ้าไม่ผ่าน?

- **Retake ฟรี 1 ครั้ง** รวมใน voucher
- เปิด `results.md` → note ว่า domain ไหนอ่อน
- ทบทวน 1-2 สัปดาห์ก่อน retake
