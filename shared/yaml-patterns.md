# Shared — YAML Patterns (copy-paste speed)

> เก็บ pattern ที่ใช้บ่อยในการสอบ CKAD + review ใน KCSA/KCNA

## 🏃 Pod — minimal

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    app: web
spec:
  containers:
  - name: nginx
    image: nginx:1.25
    ports:
    - containerPort: 80
```

## 🏢 Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
```

## 🌐 Service

```yaml
# ClusterIP (default)
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
  - port: 80           # service port
    targetPort: 8080   # container port
    protocol: TCP
  type: ClusterIP

---
# NodePort
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080    # 30000-32767

---
# LoadBalancer
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 8080
```

## 🚪 Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - app.example.com
    secretName: web-tls
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
```

## 🔧 ConfigMap — create + consume

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DB_HOST: "db.example.com"
  LOG_LEVEL: "info"
  config.json: |
    {
      "feature": "on"
    }
---
# Consume as env
spec:
  containers:
  - name: app
    envFrom:
    - configMapRef:
        name: app-config
    # OR single keys
    env:
    - name: DB_HOST
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: DB_HOST
    volumeMounts:
    - name: config
      mountPath: /etc/config
  volumes:
  - name: config
    configMap:
      name: app-config
      items:              # optional: pick specific keys
      - key: config.json
        path: app.json
```

## 🔐 Secret — types + consume

```yaml
# Opaque (generic)
apiVersion: v1
kind: Secret
metadata:
  name: db
type: Opaque
stringData:              # auto-base64 (use instead of data)
  password: "s3cret"

---
# TLS
kind: Secret
type: kubernetes.io/tls
metadata:
  name: web-tls
data:
  tls.crt: <base64>
  tls.key: <base64>

---
# Docker registry
type: kubernetes.io/dockerconfigjson

---
# Consume
spec:
  containers:
  - name: app
    env:
    - name: DB_PW
      valueFrom:
        secretKeyRef:
          name: db
          key: password
    volumeMounts:
    - name: creds
      mountPath: /etc/creds
      readOnly: true
  volumes:
  - name: creds
    secret:
      secretName: db
      defaultMode: 0400
```

## 📦 Volume patterns

### emptyDir (shared between containers)
```yaml
volumes:
- name: cache
  emptyDir: {}
containers:
- name: app
  volumeMounts:
  - name: cache
    mountPath: /cache
- name: sidecar
  volumeMounts:
  - name: cache
    mountPath: /shared
```

### hostPath
```yaml
volumes:
- name: host-log
  hostPath:
    path: /var/log
    type: Directory
```

### PVC + PV
```yaml
# PV (admin)
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-1
spec:
  capacity:
    storage: 1Gi
  accessModes: [ReadWriteOnce]
  hostPath:
    path: /data
---
# PVC (user)
kind: PersistentVolumeClaim
metadata:
  name: data-claim
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 500Mi
---
# Pod mounts PVC
spec:
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: data-claim
  containers:
  - name: app
    volumeMounts:
    - name: data
      mountPath: /data
```

## 🏥 Probes

```yaml
containers:
- name: app
  image: app:1.0
  livenessProbe:
    httpGet:
      path: /healthz
      port: 8080
    initialDelaySeconds: 10
    periodSeconds: 5
    failureThreshold: 3
  readinessProbe:
    tcpSocket:
      port: 8080
    periodSeconds: 3
  startupProbe:
    exec:
      command: ["cat", "/tmp/started"]
    failureThreshold: 30
    periodSeconds: 10
```

## 🔒 SecurityContext

```yaml
# Pod-level
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
  - name: app
    image: app:1.0
    securityContext:           # container overrides
      runAsNonRoot: true
      readOnlyRootFilesystem: true
      allowPrivilegeEscalation: false
      capabilities:
        drop: [ALL]
        add: [NET_BIND_SERVICE]
```

## 🚧 InitContainers

```yaml
spec:
  initContainers:
  - name: wait-for-db
    image: busybox
    command: ['sh', '-c', 'until nslookup db; do sleep 2; done']
  containers:
  - name: app
    image: app:1.0
```

## 🎛 Resource requests/limits

```yaml
resources:
  requests:
    cpu: 250m        # 0.25 CPU
    memory: 256Mi
  limits:
    cpu: "1"         # 1 CPU
    memory: 1Gi
```

## ⏰ Job + CronJob

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: compute
spec:
  completions: 5       # total successful runs
  parallelism: 2       # concurrent
  backoffLimit: 3      # retries
  template:
    spec:
      restartPolicy: OnFailure
      containers:
      - name: worker
        image: busybox
        command: ["sh", "-c", "echo working; sleep 5"]

---
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup
spec:
  schedule: "0 */6 * * *"
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: backup
            image: backup:1.0
```

## 🕳 NetworkPolicy

```yaml
# Default deny all
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]

---
# Allow from specific pod label
kind: NetworkPolicy
metadata:
  name: web-to-db
spec:
  podSelector:
    matchLabels:
      app: db
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: web
    ports:
    - protocol: TCP
      port: 5432

---
# Allow egress to DNS only
spec:
  podSelector:
    matchLabels:
      app: restricted
  policyTypes: [Egress]
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
    ports:
    - protocol: UDP
      port: 53
```

## 👥 RBAC

```yaml
# ServiceAccount
apiVersion: v1
kind: ServiceAccount
metadata:
  name: deploy-bot

---
# Role (namespaced)
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
rules:
- apiGroups: [""]
  resources: [pods, pods/log]
  verbs: [get, list, watch]

---
# RoleBinding
kind: RoleBinding
metadata:
  name: deploy-bot-reader
subjects:
- kind: ServiceAccount
  name: deploy-bot
  namespace: default
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

## 📊 ResourceQuota

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
    pods: "30"
```
