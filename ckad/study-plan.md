# CKAD — 6-Week Study Plan

**Budget**: 1.5 ชม./วัน weekday + 2 ชม./weekend = **~55 ชม. รวม**

**Prereq**: KCNA concept-level (หรือเคย deploy pod จริงอย่างน้อย 1 ครั้ง)

## Week 1 — Foundation + Pods

**Goal**: สร้าง pod/deployment ได้ไม่เปิด docs

| Day | Topic | Lab |
|-----|-------|-----|
| Mon | kubectl fluency, aliases, `--dry-run -o yaml` | `dgkanatsios/CKAD-exercises` — Core Concepts 1-10 |
| Tue | Pod lifecycle, phases, restartPolicy | deploy pod, kill, observe |
| Wed | Multi-container pods (sidecar/ambassador/adapter) | deploy nginx + logging sidecar |
| Thu | InitContainers | pod with init that waits for service |
| Fri | Labels, selectors, annotations | `kubectl label/annotate`, `-l` filter |
| Sat | Weekend lab — KodeKloud "Core Concepts" section | ~2 ชม. |
| Sun | Review — ทำ Core Concepts exercises ตาไม่เปิด hint | pass rate > 80% |

## Week 2 — Deployment + Rolling Update

| Day | Topic | Lab |
|-----|-------|-----|
| Mon | Deployment, ReplicaSet | scale, update image |
| Tue | Rolling update: maxSurge, maxUnavailable | observe with `rollout status` |
| Wed | `rollout history`, `undo`, `pause`, `resume` | rollback 2 revisions |
| Thu | Blue/green via Service selector | switch label → traffic ชิฟท์ |
| Fri | Canary pattern (2 deployments + shared selector) | 10% traffic to v2 |
| Sat | KodeKloud "Multi-Container Pods + Deployments" | ~2 ชม. |
| Sun | Review + dgkanatsios Multi-Container exercises | — |

## Week 3 — ConfigMap, Secret, Env, Volume

**⭐ Domain 4 เยอะสุด (25%) — ใช้เวลา 2 สัปดาห์**

| Day | Topic | Lab |
|-----|-------|-----|
| Mon | ConfigMap: literal, file, env-file | mount as env, mount as volume |
| Tue | Secret: Opaque, tls, dockerconfigjson | base64 encode/decode manually |
| Wed | Volume: emptyDir, hostPath | sidecar share log via emptyDir |
| Thu | PersistentVolume + PVC | static PV + pod mount |
| Fri | `subPath`, `readOnly` mounts | ConfigMap partial mount |
| Sat | KodeKloud "Configuration" section | ~2 ชม. |
| Sun | dgkanatsios "Configuration" exercises | pass without hint |

## Week 4 — Security + Observability

| Day | Topic | Lab |
|-----|-------|-----|
| Mon | SecurityContext: runAsUser, runAsNonRoot, readOnlyRootFS | pod as non-root + verify |
| Tue | Capabilities: drop ALL + add NET_BIND_SERVICE | — |
| Wed | ServiceAccount + RBAC (Role + RoleBinding) | SA + role for list pods |
| Thu | Probes: liveness, readiness, startup | http + tcp + exec probe |
| Fri | `kubectl logs`, `exec`, `describe`, `top` | debug crashlooping pod |
| Sat | KodeKloud "Security + Observability" | ~2 ชม. |
| Sun | Full review + weak-area drill | — |

## Week 5 — Services + Networking + Helm

| Day | Topic | Lab |
|-----|-------|-----|
| Mon | Service: ClusterIP, NodePort, LoadBalancer | 3 service types deploy |
| Tue | DNS: service discovery, cluster-local domain | `nslookup` from pod |
| Wed | Ingress: host + path rules, TLS | nginx-ingress + TLS secret |
| Thu | NetworkPolicy: default deny + allow specific | policy block + test |
| Fri | Helm install + values.yaml | install bitnami chart, customize |
| Sat | KodeKloud "Services + Networking" | ~2 ชม. |
| Sun | dgkanatsios exercises full pass — goal: < 75 min | — |

## Week 6 — Mock + Polish

**ห้ามเปิด solution หรือ docs นอกรายการที่อนุญาต**

| Day | Task | Target |
|-----|------|--------|
| Mon | **killer.sh session #1** — 2 ชม. | review ทุกข้อ, note weak |
| Tue | Fix weak areas (kubectl speed, vim settings) | — |
| Wed | Full `dgkanatsios/CKAD-exercises` ทำจบ | < 90 min total |
| Thu | Read [`cheatsheet.md`](./cheatsheet.md) + imperative commands | memorize |
| Fri | Watch CKAD tips video (killer.sh) | adjust strategy |
| Sat | **killer.sh session #2** — 2 ชม. | target > 70% (real exam ง่ายกว่านี้) |
| Sun | Rest + check-in exam slot | — |

## ✅ สมัครสอบได้เมื่อ

- killer.sh #2 > 65% (hard mode — real > 80% ง่าย)
- dgkanatsios ทำจบใน 90 นาที
- พิมพ์ alias + do + now ได้ไม่คิด 3 วินาที

## 🎯 Exam day plan (120 นาที, ~16-19 tasks)

| Time | Action |
|------|--------|
| 0-2 min | Setup: aliases, vim, context awareness |
| 2-90 min | ทำข้อง่าย + กลาง (skip ข้อ > 8% weight ที่ไม่ชัวร์) |
| 90-110 min | กลับมาทำข้อยาก |
| 110-120 min | Review — เช็ค context ทุกข้อ |
