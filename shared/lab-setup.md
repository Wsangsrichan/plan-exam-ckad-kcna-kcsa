# Shared — Local Lab Setup

> สำหรับฝึก CKAD + ทดลอง KCSA tools (kube-bench, kubescape, trivy) local

## 🎯 Choose your cluster

| Tool | Best for | Install time |
|------|----------|--------------|
| **kind** | CKAD practice, CI | 1 min |
| **minikube** | beginners, GUI dashboard | 3 min |
| **k3d** | lightweight, multi-node test | 1 min |
| **Docker Desktop K8s** | Mac/Windows, 1-click | 5 min |

## 🐳 kind (Kubernetes in Docker) — recommended

### Install
```bash
# Linux
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind

# Mac
brew install kind
```

### Create cluster
```bash
# Single node
kind create cluster --name ckad

# Multi-node
cat <<EOF | kind create cluster --name ckad --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
EOF

# Verify
kubectl cluster-info --context kind-ckad
kubectl get nodes
```

### Delete
```bash
kind delete cluster --name ckad
```

## 🎡 minikube

```bash
# Install (Linux)
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Start (docker driver)
minikube start --driver=docker --nodes=2

# Dashboard
minikube dashboard

# Stop / delete
minikube stop
minikube delete
```

## 🐑 k3d (k3s in Docker)

```bash
# Install
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

# Create
k3d cluster create mycluster --agents 2

# Delete
k3d cluster delete mycluster
```

## 🔧 kubectl install

```bash
# Linux
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Mac
brew install kubectl

# Verify
kubectl version --client
```

## 🎨 Nice-to-have CLI tools

| Tool | Install | What |
|------|---------|------|
| **kubectx** | `brew install kubectx` | Fast context switch |
| **kubens** | (included w/ kubectx) | Fast namespace switch |
| **k9s** | `brew install k9s` | Terminal UI |
| **stern** | `brew install stern` | Multi-pod log tail |
| **yq** | `brew install yq` | YAML processor |
| **helm** | `brew install helm` | Package manager |

## 🔒 KCSA tools (run vs kind cluster)

```bash
# kube-bench — CIS benchmark scan
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml
kubectl logs -l job-name=kube-bench

# kubescape — NSA/CISA hardening scan
curl -s https://raw.githubusercontent.com/kubescape/kubescape/master/install.sh | bash
kubescape scan framework nsa

# trivy — image + config scan
brew install trivy       # or download release
trivy k8s --report=summary cluster
trivy image nginx:latest

# falco (runtime detection) — needs kernel module
# Skip on kind — use production cluster for real falco demo
```

## 🏋️ Practice lab workflow (CKAD)

```bash
# 1. Boot cluster
kind create cluster --name ckad

# 2. Set aliases in ~/.bashrc or ~/.zshrc
alias k=kubectl
export do="--dry-run=client -o yaml"
export now="--force --grace-period=0"

# 3. Solve dgkanatsios exercises
git clone https://github.com/dgkanatsios/CKAD-exercises
cd CKAD-exercises
# Follow each section's markdown

# 4. Time yourself — goal < 90 min full pass

# 5. Teardown
kind delete cluster --name ckad
```

## 💾 Snapshot cluster state

```bash
# Export all manifests
k get all,cm,secret,ing,pvc -A -o yaml > cluster-state.yaml

# Restore (new cluster)
k apply -f cluster-state.yaml
```

## 🧪 Quick sanity test

```bash
# Deploy test app
k create deploy hello --image=nginxdemos/hello
k expose deploy hello --port=80
k run tmp --image=curlimages/curl --rm -it --restart=Never -- curl http://hello:80

# Should see nginx welcome page → cluster OK
```

## 🆘 Common issues

| Problem | Fix |
|---------|-----|
| `context not found` | `k config use-context kind-ckad` |
| `connection refused` | Cluster not running → `kind create cluster` |
| `ImagePullBackOff` | Network/firewall → `kind load docker-image <img>` |
| `NodeNotReady` | CNI issue → wait 60s or `kind delete` + recreate |
| `kubectl too old` | `brew upgrade kubectl` |

## 📚 Additional lab environments

- [KodeKloud playground](https://kodekloud.com/playgrounds/) — paid, in-browser
- [Play with Kubernetes](https://labs.play-with-k8s.com/) — free, 4h sessions
- [Katacoda](https://www.katacoda.com/) — free guided labs (check status)
- [Killercoda](https://killercoda.com/) — Katacoda successor, free
