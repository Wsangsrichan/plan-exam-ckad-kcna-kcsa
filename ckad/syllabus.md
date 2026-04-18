# CKAD — Full Syllabus (5 Domains)

## Domain 1 — Application Design and Build (20%)

- Define, build, and modify container images
- Understand Jobs and CronJobs
- Understand multi-container Pod design patterns (ambassador, adapter, sidecar)
- Utilize persistent and ephemeral volumes

### Key concepts
- `docker build` / `buildah` — image creation (exam ใช้ pre-built)
- InitContainers
- Sidecar pattern (logging, proxy, config reload)
- Ambassador pattern (service discovery, proxy)
- Adapter pattern (metrics normalization)
- emptyDir, hostPath, configMap, secret volumes
- PersistentVolumeClaim basics

## Domain 2 — Application Deployment (20%)

- Use Kubernetes primitives to implement common deployment strategies (blue/green, canary)
- Understand Deployments and how to perform rolling updates
- Use the Helm package manager to deploy existing packages

### Key concepts
- Rolling update: `maxSurge`, `maxUnavailable`
- `kubectl rollout status/history/undo`
- `kubectl scale deployment --replicas=5`
- Blue/green via Service selector switch
- Canary via 2 Deployments + Service label match
- Helm: `helm install/upgrade/rollback/list`
- Helm values.yaml basics

## Domain 3 — Application Observability and Maintenance (15%)

- Understand API deprecations
- Implement probes and health checks
- Use provided tools to monitor Kubernetes applications
- Utilize container logs
- Debugging in Kubernetes

### Key concepts
- livenessProbe / readinessProbe / startupProbe
- HTTP / TCP / exec probes
- `kubectl logs -f`, `--previous`, `--tail`, `-c <container>`
- `kubectl describe pod` — events at bottom
- `kubectl exec -it <pod> -- sh`
- `kubectl top pod/node` (needs metrics-server)
- `kubectl debug` (K8s 1.23+)

## Domain 4 — Application Environment, Configuration and Security (25%) ⭐ BIGGEST

- Discover and use resources that extend Kubernetes (CRD)
- Understand authentication, authorization and admission control
- Understand requests, limits, quotas
- Understand ConfigMaps
- Create & consume Secrets
- Understand ServiceAccounts
- Understand SecurityContexts

### Key concepts
- **CRD** — `kubectl get crd`, basic concept (ไม่ต้องสร้าง)
- **RBAC**: Role, RoleBinding, ClusterRole, ClusterRoleBinding
- **ServiceAccount**: `spec.serviceAccountName` in Pod
- Resource **requests vs limits**, ResourceQuota per namespace
- ConfigMap: from-literal, from-file, from-env-file, mount as volume/env
- Secret: base64 (not encryption!), types (Opaque, dockerconfigjson, tls)
- **SecurityContext**: runAsUser, runAsNonRoot, readOnlyRootFilesystem, capabilities (drop/add)
- Pod Security Standards: Privileged/Baseline/Restricted

## Domain 5 — Services and Networking (20%)

- Demonstrate basic understanding of NetworkPolicies
- Provide and troubleshoot access to applications via services
- Use Ingress rules to expose applications

### Key concepts
- Service types: ClusterIP (default), NodePort, LoadBalancer, ExternalName
- `targetPort` vs `port` vs `nodePort`
- DNS: `<service>.<namespace>.svc.cluster.local`
- Ingress: host + path rules, backend service+port
- TLS secret for Ingress
- **NetworkPolicy**: pod-to-pod isolation, `podSelector`, `ingress`, `egress`
- Default deny → whitelist pattern

## 🧠 Topics most commonly tested (ตาม community reports)

1. ConfigMap / Secret mount (3-4 ข้อใน exam)
2. Multi-container Pod with shared volume
3. SecurityContext runAsNonRoot / readOnly
4. NetworkPolicy deny-all + specific allow
5. Deployment rolling update + rollback
6. Service + Ingress chain
7. PVC + Pod volume mount
8. Job with completions + parallelism
9. Probes (livenessProbe)
10. Helm install + upgrade
