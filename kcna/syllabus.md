# KCNA — Full Syllabus

## Week-by-week topic map

### Week 1 — Foundation (domain 1 part A)
- Container basics: image, layer, runtime
- What is Kubernetes? Why? (vs raw Docker)
- Cluster architecture: control plane + nodes
- kubectl basics: get/describe/apply

### Week 2 — Core objects (domain 1 part B + domain 2)
- Pod, Deployment, ReplicaSet
- Service + Ingress
- ConfigMap, Secret
- Namespace, Labels, Selectors
- Volumes, PV, PVC
- DaemonSet, StatefulSet, Job, CronJob

### Week 3 — Orchestration + Architecture (domain 2 + domain 3)
- Scheduling: requests/limits, taints, tolerations, node affinity
- Networking: Pod network, Service DNS, CNI
- RBAC basics
- 12-factor app
- GitOps concept
- CNCF landscape + project tiers

### Week 4 — Observability + Delivery + Review (domain 4 + 5)
- Logs / metrics / traces
- Prometheus pull model, exporters
- ArgoCD / Flux / Helm / Kustomize — purpose only
- OCI, OpenTelemetry
- Full mock exam × 2

## Knowledge checklist (ต้องตอบปากเปล่าได้)

- [ ] ความต่างของ Deployment vs StatefulSet vs DaemonSet
- [ ] ทำไม Pod ถึงเป็น smallest unit (ไม่ใช่ container)
- [ ] Service 4 types ต่างกันยังไง
- [ ] ConfigMap vs Secret ใช้ต่างกันเมื่อไหร่
- [ ] Rolling update vs Recreate
- [ ] Prometheus pull vs push
- [ ] GitOps ≠ CI/CD (แต่ซ้อนกันได้)
- [ ] CNCF project: Graduated vs Incubating ต่างกันยังไง
