# KCNA — 5 Domains Breakdown

## 1. Kubernetes Fundamentals (46%)

ส่วนที่หนักที่สุด — ท่องให้คล่อง

### Core objects
- **Pod** — smallest unit, 1+ containers sharing network/storage
- **Deployment** — manages ReplicaSets, rolling updates, rollback
- **ReplicaSet** — ensures N pods running (usually managed by Deployment)
- **Service** — stable network endpoint (ClusterIP / NodePort / LoadBalancer / ExternalName)
- **Ingress** — HTTP/HTTPS routing, TLS termination
- **ConfigMap / Secret** — external config
- **Namespace** — virtual cluster partition
- **Volume / PV / PVC** — storage abstractions
- **DaemonSet** — pod on every node (logging, monitoring agents)
- **StatefulSet** — ordered, stable identity (DB, Kafka)
- **Job / CronJob** — batch workloads

### Architecture
- **Control plane**: kube-apiserver, etcd, kube-scheduler, kube-controller-manager
- **Node**: kubelet, kube-proxy, container runtime
- **CNI / CSI / CRI** — networking/storage/runtime interfaces

### API model
- Declarative YAML, `kubectl apply`
- Labels, selectors, annotations
- Operators + CRDs (conceptual)

## 2. Container Orchestration (22%)

- Container runtime: **containerd** (default), CRI-O, Docker (deprecated as K8s runtime)
- Image: layers, registry, tag vs digest
- Networking: Pod-to-Pod, Service, DNS (CoreDNS)
- Scheduling: taints, tolerations, node affinity, resource requests/limits
- Security: Pod Security Standards (Privileged/Baseline/Restricted), RBAC basic
- Service Mesh concept: Istio, Linkerd (อ่านผ่าน ๆ)

## 3. Cloud Native Architecture (16%)

- 12-factor app principles (stateless, config via env, etc.)
- Microservices vs monolith tradeoffs
- Immutable infrastructure
- GitOps concept: ArgoCD, Flux
- Serverless: Knative
- **CNCF landscape** — รู้ว่ามี project อะไรบ้าง (ไม่ต้องเจาะลึก)
- Project maturity: **Sandbox → Incubating → Graduated**
- Open standards: OpenTelemetry, OpenMetrics, OCI

## 4. Cloud Native Observability (8%)

3 pillars:
- **Logs** — Fluentd, Fluent Bit, Loki
- **Metrics** — Prometheus (pull model), exporters
- **Traces** — Jaeger, Zipkin, OpenTelemetry

Concepts:
- Grafana for dashboards
- Alertmanager
- SLI / SLO / SLA differences
- Cost observability (OpenCost)

## 5. Cloud Native Application Delivery (8%)

- **CI/CD**: concept, artifact, pipeline
- **GitOps**: declarative, Git as source of truth
- **ArgoCD / Flux** — รู้ว่าทำอะไร (ไม่ต้อง deploy เอง)
- **Helm** — package manager, charts, templating
- **Kustomize** — YAML overlays (alternative to Helm)
- Progressive delivery: canary, blue-green, feature flags
- OCI artifacts (Helm 3 charts เก็บใน OCI registry ได้)

## 🧠 High-yield facts (มักจะถูกถาม)

- Control plane components + port (kube-apiserver: 6443)
- etcd = key-value store, backup strategy
- kubectl verbs: get/describe/logs/exec/apply/delete
- CNCF Graduated projects (2025): Kubernetes, Prometheus, Envoy, CoreDNS, containerd, Fluentd, Helm, Istio, ArgoCD, Linkerd, ... (รู้ชื่อ 15+ ตัว)
- Pod lifecycle phases: Pending → Running → Succeeded/Failed
- Deployment strategies: RollingUpdate (default), Recreate
