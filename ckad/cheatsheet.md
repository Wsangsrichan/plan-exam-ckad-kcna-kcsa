# CKAD — kubectl Cheatsheet

## ⚡ Must-have aliases (วินาทีแรกของ exam)

```bash
alias k=kubectl
export do="--dry-run=client -o yaml"
export now="--force --grace-period=0"

# ~/.vimrc
# set expandtab shiftwidth=2 tabstop=2 number
```

## 🏗 Generate YAML (imperative → declarative)

```bash
# Pod
k run nginx --image=nginx $do > pod.yaml

# Deployment
k create deployment web --image=nginx --replicas=3 $do > deploy.yaml

# Service
k expose deployment web --port=80 --target-port=8080 --type=ClusterIP $do > svc.yaml
k create service clusterip web --tcp=80:8080 $do

# ConfigMap
k create cm app-config --from-literal=ENV=prod --from-file=./config.properties $do

# Secret
k create secret generic db --from-literal=password=s3cr3t $do
k create secret tls web-tls --cert=tls.crt --key=tls.key $do

# Job / CronJob
k create job onetime --image=busybox -- /bin/sh -c "echo done" $do
k create cronjob backup --image=busybox --schedule="*/5 * * * *" -- sh -c "echo hi" $do

# ServiceAccount + RoleBinding
k create sa deploy-sa $do
k create role pod-reader --verb=get,list,watch --resource=pods $do
k create rolebinding read-pods --role=pod-reader --serviceaccount=default:deploy-sa $do

# NetworkPolicy (generate skeleton, then edit)
# No imperative — copy from k8s docs bookmark
```

## 🎯 Context & namespace

```bash
k config get-contexts
k config use-context <ctx>
k config set-context --current --namespace=<ns>

# Short form
k config set-context --current --namespace=dev
```

## 🔍 Inspect

```bash
k get pods -A                    # all namespaces
k get pods -o wide               # + node + IP
k get pods -l app=web            # label filter
k get pods --field-selector status.phase=Running
k get pods --sort-by=.metadata.creationTimestamp
k get pods -w                    # watch
k get events --sort-by=.lastTimestamp

k describe pod <name>            # events at bottom — DEBUG GOLD
k explain pod.spec.containers    # discover fields
k explain pod --recursive | less
```

## 🐛 Debug

```bash
k logs <pod>                     # current
k logs <pod> --previous          # crash → previous container
k logs <pod> -c <container>      # multi-container
k logs -f <pod>                  # follow
k logs <pod> --tail=100

k exec -it <pod> -- sh
k exec -it <pod> -c <container> -- sh
k exec <pod> -- env              # one-off

k top pod / node                 # needs metrics-server
k debug <pod> --image=busybox    # K8s 1.23+
```

## 🚀 Deployment ops

```bash
k scale deployment web --replicas=5
k set image deployment/web nginx=nginx:1.25
k rollout status deployment/web
k rollout history deployment/web
k rollout history deployment/web --revision=3
k rollout undo deployment/web
k rollout undo deployment/web --to-revision=2
k rollout pause deployment/web
k rollout resume deployment/web
k rollout restart deployment/web
```

## ✂️ Edit / patch

```bash
k edit deployment web
k patch deployment web -p '{"spec":{"replicas":10}}'
k apply -f manifest.yaml
k replace --force -f manifest.yaml   # delete + recreate
k delete pod web $now                # force no grace
```

## 📝 Label / annotate

```bash
k label pod web env=prod
k label pod web env-                 # remove
k annotate pod web note="do not kill"
k get pods -l 'env in (prod,staging)'
k get pods -l 'env!=dev'
```

## 🔒 Ports

```bash
k port-forward pod/web 8080:80
k port-forward svc/web 8080:80
```

## 🧪 Test connectivity (ephemeral pod)

```bash
k run tmp --image=busybox --rm -it --restart=Never -- wget -O- http://web:80
k run tmp --image=busybox --rm -it --restart=Never -- nslookup web
k run tmp --image=curlimages/curl --rm -it --restart=Never -- curl http://web:80
```

## 💾 Common YAML patterns (copy-paste speed)

### Multi-container with shared emptyDir
```yaml
spec:
  volumes:
  - name: shared
    emptyDir: {}
  containers:
  - name: writer
    image: busybox
    command: ["sh", "-c", "while true; do date >> /data/log; sleep 5; done"]
    volumeMounts:
    - name: shared
      mountPath: /data
  - name: reader
    image: busybox
    command: ["sh", "-c", "tail -f /data/log"]
    volumeMounts:
    - name: shared
      mountPath: /data
```

### ConfigMap → env + volume
```yaml
envFrom:
- configMapRef:
    name: app-config
# OR
env:
- name: DB_HOST
  valueFrom:
    configMapKeyRef:
      name: app-config
      key: db_host
volumeMounts:
- name: config
  mountPath: /etc/config
volumes:
- name: config
  configMap:
    name: app-config
```

### Secret → env
```yaml
env:
- name: PASSWORD
  valueFrom:
    secretKeyRef:
      name: db-secret
      key: password
```

### Probes
```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
readinessProbe:
  exec:
    command: ["cat", "/tmp/ready"]
  periodSeconds: 3
```

### SecurityContext
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
    add: ["NET_BIND_SERVICE"]
```

### NetworkPolicy — deny all
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

### NetworkPolicy — allow from label
```yaml
spec:
  podSelector:
    matchLabels:
      app: db
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: web
    ports:
    - protocol: TCP
      port: 5432
```

## 🎯 Exam tricks

- `k get all -n <ns>` — ได้ทุก resource หลัก (pod/deploy/svc/rs)
- `k get <resource> -o yaml --export` → เก่า, ใช้ `-o yaml` ธรรมดา + ลบ status/metadata.managedFields
- `k create ... $do > f.yaml && vim f.yaml && k apply -f f.yaml` — workflow มาตรฐาน
- ลืม resource แบบไหน → `k api-resources | grep <keyword>`
- ลืม field ใน spec → `k explain pod.spec.containers.resources`
- แก้ไม่ทัน → ข้าม, flag, กลับมา
