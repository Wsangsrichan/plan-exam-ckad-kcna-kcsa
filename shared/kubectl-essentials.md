# Shared — kubectl Essentials

> ใช้ได้ทั้ง KCNA (concept), CKAD (daily), KCSA (audit review)

## 🏗 Basic verbs

| Verb | What |
|------|------|
| `get` | List/show resources |
| `describe` | Detail view + events |
| `create` | Imperative create |
| `apply` | Declarative create/update |
| `edit` | In-place edit (opens $EDITOR) |
| `delete` | Remove |
| `logs` | Container logs |
| `exec` | Run command in container |
| `port-forward` | Local → pod/service tunnel |
| `explain` | Field documentation |

## 🎯 Target resources

| Shortcut | Full |
|----------|------|
| `po` | pod |
| `deploy` | deployment |
| `rs` | replicaset |
| `svc` | service |
| `ing` | ingress |
| `cm` | configmap |
| `sa` | serviceaccount |
| `ns` | namespace |
| `pv` / `pvc` | persistentvolume / claim |
| `netpol` | networkpolicy |
| `hpa` | horizontalpodautoscaler |
| `ds` | daemonset |
| `sts` | statefulset |
| `cj` | cronjob |

## 📋 List + filter

```bash
k get pods                              # current namespace
k get pods -n kube-system               # specific ns
k get pods -A                           # all namespaces
k get pods -o wide                      # + node + IP
k get pods -o yaml                      # full YAML
k get pods -o json | jq '.items[0]'     # pipe to jq
k get pods -l app=nginx                 # label filter
k get pods -l 'env in (prod,staging)'   # set-based
k get pods --field-selector status.phase=Running
k get pods --sort-by=.metadata.creationTimestamp
k get pods --show-labels                # inline labels
k get events --sort-by=.lastTimestamp   # event timeline
```

## 🔍 Describe (events!)

```bash
k describe pod nginx
# Events: at the bottom — READ THIS for debugging
```

## 📝 Create (imperative)

```bash
# Pod
k run nginx --image=nginx
k run nginx --image=nginx --restart=Never          # Pod (not deploy)
k run nginx --image=nginx --port=80 --expose       # + ClusterIP svc

# Deployment
k create deploy web --image=nginx --replicas=3

# Service
k expose deploy web --port=80 --target-port=8080
k expose deploy web --type=NodePort

# ConfigMap
k create cm app-config --from-literal=ENV=prod
k create cm app-config --from-file=./config.json
k create cm app-config --from-env-file=./env.list

# Secret
k create secret generic db --from-literal=pw=s3cret
k create secret tls web-tls --cert=tls.crt --key=tls.key
k create secret docker-registry gcr \
  --docker-server=... --docker-username=... --docker-password=...

# Job / CronJob
k create job one --image=busybox -- echo hello
k create cj backup --image=busybox --schedule="0 */6 * * *" -- echo hi

# ServiceAccount + RBAC
k create sa deploy-bot
k create role pod-reader --verb=get,list,watch --resource=pods
k create rolebinding bot-reader --role=pod-reader --serviceaccount=default:deploy-bot

# Ingress
k create ingress web --rule="app.example.com/*=web:80"
```

### Dry-run to YAML
```bash
export do="--dry-run=client -o yaml"
k run nginx --image=nginx $do > pod.yaml
k create deploy web --image=nginx $do > deploy.yaml
```

## 🛠 Modify

```bash
k apply -f manifest.yaml
k apply -f ./directory/                  # recursive
k replace --force -f manifest.yaml       # delete+recreate

k edit pod nginx                         # opens editor
k patch deploy web -p '{"spec":{"replicas":5}}'
k scale deploy web --replicas=10
k set image deploy/web nginx=nginx:1.25
k label pod nginx env=prod
k label pod nginx env-                   # remove
k annotate pod nginx note="foo"
```

## 🗑 Delete

```bash
k delete pod nginx
k delete -f manifest.yaml
k delete pods --all
k delete pod nginx --force --grace-period=0    # immediate
```

## 🐛 Debug

```bash
k logs nginx
k logs nginx -c sidecar          # multi-container
k logs nginx --previous          # crashed previous instance
k logs nginx -f                  # follow
k logs nginx --tail=100
k logs -l app=web --all-containers=true

k exec -it nginx -- sh
k exec nginx -- env
k exec nginx -c sidecar -- ls /etc

k top pod                        # CPU/mem (needs metrics-server)
k top node

k debug nginx --image=busybox    # 1.23+
k debug node/node-1 --image=busybox
```

## 🚢 Rollout

```bash
k rollout status deploy/web
k rollout history deploy/web
k rollout history deploy/web --revision=3
k rollout undo deploy/web
k rollout undo deploy/web --to-revision=2
k rollout restart deploy/web
k rollout pause deploy/web
k rollout resume deploy/web
```

## 🌐 Networking

```bash
k port-forward pod/nginx 8080:80
k port-forward svc/web 8080:80
k proxy                                 # reverse proxy to API server
k cluster-info
```

## 📊 Context / namespace

```bash
k config get-contexts
k config current-context
k config use-context <name>
k config set-context --current --namespace=dev

# Quick namespace switch (with kubens)
kubens dev
kubectx <cluster>
```

## 🔎 Discovery

```bash
k api-resources                         # all resource types
k api-resources | grep security         # find resource by keyword
k api-versions                          # all versions
k explain pod                           # top-level doc
k explain pod.spec                      # drill down
k explain pod.spec.containers           # further
k explain pod --recursive | less        # full tree
```

## 🔒 Auth check

```bash
k auth can-i create pods
k auth can-i get pods --as=system:serviceaccount:default:deploy-bot
k auth can-i '*' '*'                    # am I admin?
```

## ⚡ 10 commands you'll use 80% of the time

1. `k get pods -A`
2. `k describe pod <name>`
3. `k logs -f <pod>`
4. `k exec -it <pod> -- sh`
5. `k apply -f <file>`
6. `k delete -f <file>`
7. `k get all -n <ns>`
8. `k rollout status deploy/<name>`
9. `k config set-context --current --namespace=<ns>`
10. `k run <name> --image=<img> $do > pod.yaml`
