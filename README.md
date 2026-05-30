# 🚀 Zero-to-Hero Kubernetes + DevOps Production Guide

**App used throughout:** `docker pull kunalnagarkoti/wanderlust-travel:6`

> A complete bootcamp covering Docker → Kubernetes → AKS Production → CI/CD → GitOps → Advanced Topics, with hands-on labs, YAML templates, troubleshooting playbooks, and interview prep.

---

## Table of Contents

| Part | Topics |
|------|--------|
| **Part 1** | Docker Fundamentals, Containers vs VMs, Volumes, Networking, Dockerfile |
| **Part 2** | K8s Architecture, Pods, ReplicaSets, Deployments, Services, Namespaces |
| **Part 3** | Labels, ConfigMaps, Secrets, Storage/PVC, Resource Limits, Probes, Updates |
| **Part 4** | StatefulSets, DaemonSets, Jobs, CronJobs, Multi-container Pods |
| **Part 5** | Ingress, Helm, Kustomize |
| **Part 6** | AKS Setup, Node Pools, Networking, Private Cluster |
| **Part 7** | HA, RBAC, Network Policies, TLS/SSL, Secrets Mgmt, Autoscaling, Monitoring |
| **Part 8** | Backup/DR, Taints/Tolerations, Affinity, Cost Optimization, Troubleshooting |
| **Part 9** | CI/CD with GitHub Actions, Docker Build Pipelines |
| **Part 10** | GitOps, ArgoCD, Terraform + AKS |
| **Part 11** | CRDs, Operators, Service Mesh (Istio), Security Hardening |
| **Part 12** | Production Labs, Interview Prep, Cheat Sheet |

---

# Zero-to-Hero Kubernetes + DevOps Production Guide
## Using: `docker pull kunalnagarkoti/wanderlust-travel:6`

---

# PART 1: DOCKER FUNDAMENTALS

## 1.1 Containers vs VMs

| Feature | VM | Container |
|---|---|---|
| OS | Full guest OS | Shared host kernel |
| Boot time | Minutes | Seconds |
| Size | GBs | MBs |
| Isolation | Hardware-level | Process-level (namespaces + cgroups) |
| Portability | Less portable | Highly portable |

**How containers work:** Linux namespaces (PID, NET, MNT, UTS, IPC) provide isolation. cgroups limit CPU/memory. Union filesystem layers enable image sharing.

## 1.2 Docker Architecture

```
Docker CLI → Docker Daemon (dockerd) → containerd → runc
                    ↓
             Registry (Docker Hub / ACR / ECR)
```

## 1.3 Core Docker Commands

```bash
# Pull the Wanderlust app
docker pull kunalnagarkoti/wanderlust-travel:6

# Run container
docker run -d -p 3000:3000 --name wanderlust kunalnagarkoti/wanderlust-travel:6

# Inspect running containers
docker ps
docker inspect wanderlust
docker logs wanderlust -f
docker stats wanderlust

# Execute into container
docker exec -it wanderlust /bin/sh

# Stop and remove
docker stop wanderlust && docker rm wanderlust

# Image management
docker images
docker image inspect kunalnagarkoti/wanderlust-travel:6
docker history kunalnagarkoti/wanderlust-travel:6

# Cleanup
docker system prune -af
```

## 1.4 Dockerfile Best Practices

```dockerfile
# Multi-stage build - production pattern
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:18-alpine AS runtime
# Non-root user (security)
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
USER appuser
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "server.js"]
```

**Production rules:**
- Always use specific tags, never `latest`
- Multi-stage builds to minimize image size
- Non-root user always
- `.dockerignore` to exclude node_modules, .git, secrets
- HEALTHCHECK in every production image

## 1.5 Docker Volumes

```bash
# Named volumes (preferred for production data)
docker volume create wanderlust-data
docker run -d -v wanderlust-data:/app/data kunalnagarkoti/wanderlust-travel:6

# Bind mounts (for development)
docker run -d -v $(pwd)/config:/app/config:ro kunalnagarkoti/wanderlust-travel:6

# tmpfs (sensitive/ephemeral data)
docker run -d --tmpfs /app/tmp:rw,size=64m kunalnagarkoti/wanderlust-travel:6

# Inspect and backup volumes
docker volume inspect wanderlust-data
docker run --rm -v wanderlust-data:/data -v $(pwd):/backup alpine \
  tar czf /backup/wanderlust-backup.tar.gz /data
```

## 1.6 Docker Networking

```bash
# Network types
docker network ls  # bridge, host, none, overlay (swarm)

# Create custom bridge network
docker network create --driver bridge wanderlust-net

# Run containers on same network (they resolve by name)
docker run -d --name db --network wanderlust-net mongo:6
docker run -d --name app --network wanderlust-net \
  -e MONGO_URL=mongodb://db:27017 \
  kunalnagarkoti/wanderlust-travel:6

# Inspect network
docker network inspect wanderlust-net
```

## 1.7 Docker Compose (Dev Environment)

```yaml
# docker-compose.yml
version: "3.9"
services:
  app:
    image: kunalnagarkoti/wanderlust-travel:6
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - MONGO_URL=mongodb://mongo:27017/wanderlust
    depends_on:
      mongo:
        condition: service_healthy
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 512M

  mongo:
    image: mongo:6
    volumes:
      - mongo-data:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  mongo-data:
```

```bash
docker-compose up -d
docker-compose logs -f app
docker-compose down -v  # removes volumes too
```

## 1.8 Docker Interview Questions

**Q: What is the difference between CMD and ENTRYPOINT?**
A: ENTRYPOINT defines the executable that always runs; CMD provides default args that can be overridden. Use ENTRYPOINT for the main process, CMD for default arguments. `docker run image arg` replaces CMD but not ENTRYPOINT.

**Q: How do layers work in Docker images?**
A: Each instruction in a Dockerfile creates a read-only layer. Layers are cached and shared across images. Only the final writable layer is container-specific. Changing an early layer invalidates all subsequent cached layers.

**Q: What is Docker BuildKit and why use it?**
A: BuildKit is Docker's next-gen build engine. Benefits: parallel builds, better caching, secret mounting without leaking into layers, SSH forwarding. Enable: `DOCKER_BUILDKIT=1 docker build .`

**Q: How do you reduce Docker image size?**
A: Multi-stage builds, Alpine base images, combine RUN commands with `&&`, use `.dockerignore`, remove cache/temp files in same RUN layer, use `--no-cache` for package managers.

---

# PART 2: KUBERNETES ARCHITECTURE

## 2.1 K8s Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    CONTROL PLANE                        │
│  ┌──────────────┐  ┌──────────┐  ┌───────────────────┐ │
│  │ kube-apiserver│  │   etcd   │  │kube-controller-mgr│ │
│  │  (REST API)  │  │(key-value│  │  (reconciliation) │ │
│  └──────────────┘  │  store)  │  └───────────────────┘ │
│  ┌──────────────┐  └──────────┘  ┌───────────────────┐ │
│  │kube-scheduler│                 │   cloud-controller │ │
│  │(pod→node map)│                 │    (CSI/CCM)       │ │
│  └──────────────┘                 └───────────────────┘ │
└─────────────────────────────────────────────────────────┘
         ↕ HTTPS (kubeconfig)
┌──────────────────────┐  ┌──────────────────────────────┐
│      WORKER NODE 1   │  │       WORKER NODE 2          │
│  ┌────────┐          │  │  ┌────────┐                  │
│  │kubelet │  ┌─────┐ │  │  │kubelet │  ┌─────┐        │
│  │(agent) │  │kube-│ │  │  │(agent) │  │kube-│        │
│  └────────┘  │proxy│ │  │  └────────┘  │proxy│        │
│  ┌─────────────────┐ │  │  ┌────────────────────────┐ │
│  │  CRI (containerd│ │  │  │  CRI (containerd)      │ │
│  │  Pods/Containers│ │  │  │  Pods/Containers       │ │
│  └─────────────────┘ │  │  └────────────────────────┘ │
└──────────────────────┘  └──────────────────────────────┘
```

## 2.2 Component Deep Dive

**kube-apiserver:** Central hub. All communication goes through it. Validates and persists to etcd. Exposes REST API. Authentication → Authorization (RBAC) → Admission Control.

**etcd:** Distributed key-value store. Single source of truth. Raft consensus. **Back this up regularly — it's everything.**

**kube-scheduler:** Watches for unscheduled pods. Scoring: resource requests, affinity/anti-affinity, taints/tolerations, node selectors.

**kube-controller-manager:** Runs controllers: Node, Replication, Endpoint, Service Account. Each controller reconciles desired vs actual state.

**kubelet:** Node agent. Receives PodSpec from API server. Manages pod lifecycle. Reports node/pod status.

**kube-proxy:** Manages iptables/ipvs rules for Service networking. Implements ClusterIP, NodePort, LoadBalancer virtual IPs.

## 2.3 kubectl Setup and Essentials

```bash
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && mv kubectl /usr/local/bin/

# Useful aliases (add to .bashrc/.zshrc)
alias k=kubectl
alias kgp='kubectl get pods'
alias kgd='kubectl get deployments'
alias kgs='kubectl get services'
alias kns='kubectl config set-context --current --namespace'

# Context management
kubectl config get-contexts
kubectl config use-context my-cluster
kubectl config set-context --current --namespace=wanderlust

# Quick info
kubectl cluster-info
kubectl get nodes -o wide
kubectl api-resources
kubectl explain pod.spec.containers

# Output formats
kubectl get pods -o wide              # more columns
kubectl get pods -o yaml              # full YAML
kubectl get pods -o json              # JSON
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get pods --sort-by='.status.startTime'

# Watch resources
kubectl get pods -w
kubectl get events --sort-by='.lastTimestamp' -w
```

## 2.4 K8s Interview Questions

**Q: What happens when you run `kubectl apply -f pod.yaml`?**
A: kubectl sends REST request → kube-apiserver authenticates/authorizes → validates schema → persists to etcd → scheduler finds unscheduled pod → assigns to node → kubelet on that node pulls image → creates container via CRI → reports status back.

**Q: What is the difference between imperative and declarative K8s management?**
A: Imperative: `kubectl run`, `kubectl create` — tell K8s what to do. Declarative: `kubectl apply -f` — tell K8s desired state, it reconciles. Production always uses declarative (GitOps-friendly, idempotent, auditable).

**Q: What is etcd and why is it critical?**
A: Distributed consistent key-value store holding all cluster state (configs, secrets, pod specs, service definitions). If etcd is lost without backup, the entire cluster config is lost. Run with odd-number replicas (3 or 5) for HA.

**Q: Explain the role of kube-proxy.**
A: Maintains network rules (iptables or IPVS) on each node to implement Service VIPs. When a pod sends traffic to a ClusterIP, kube-proxy rules redirect it to an actual pod IP. In modern clusters, Cilium/eBPF can replace kube-proxy entirely.

---

# PART 3: PODS, REPLICASETS, DEPLOYMENTS

## 3.1 Pods — The Atomic Unit

A Pod is one or more containers sharing:
- Network namespace (same IP, ports)
- Storage (shared volumes)
- Lifecycle (co-scheduled, co-located)

```yaml
# pod.yaml — Wanderlust basic pod
apiVersion: v1
kind: Pod
metadata:
  name: wanderlust
  labels:
    app: wanderlust
    version: "6"
    tier: frontend
spec:
  containers:
  - name: app
    image: kunalnagarkoti/wanderlust-travel:6
    ports:
    - containerPort: 3000
      name: http
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "200m"
    env:
    - name: NODE_ENV
      value: "production"
    - name: PORT
      value: "3000"
  restartPolicy: Always
```

```bash
kubectl apply -f pod.yaml
kubectl get pod wanderlust -o wide
kubectl describe pod wanderlust
kubectl logs wanderlust -f
kubectl port-forward pod/wanderlust 8080:3000
kubectl delete pod wanderlust
```

**Pod lifecycle:** Pending → Running → Succeeded/Failed/Unknown

**Pod phases vs container states:**
- Pod phase: Pending, Running, Succeeded, Failed, Unknown
- Container state: Waiting, Running, Terminated

## 3.2 ReplicaSet — Maintain Desired Count

```yaml
# replicaset.yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: wanderlust-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: wanderlust
  template:
    metadata:
      labels:
        app: wanderlust
        version: "6"
    spec:
      containers:
      - name: app
        image: kunalnagarkoti/wanderlust-travel:6
        ports:
        - containerPort: 3000
```

```bash
kubectl apply -f replicaset.yaml
kubectl get rs
kubectl scale rs wanderlust-rs --replicas=5
kubectl describe rs wanderlust-rs
```

> **Note:** Directly use Deployments in production. ReplicaSets are managed by Deployments. Never create ReplicaSets manually.

## 3.3 Deployments — Production Workloads

Deployment manages ReplicaSets, enables rolling updates, rollbacks.

```yaml
# deployment.yaml — Production-grade Wanderlust Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wanderlust
  namespace: default
  labels:
    app: wanderlust
  annotations:
    kubernetes.io/change-cause: "Initial deployment v6"
spec:
  replicas: 3
  selector:
    matchLabels:
      app: wanderlust
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Extra pods during update
      maxUnavailable: 0  # Zero downtime
  template:
    metadata:
      labels:
        app: wanderlust
        version: "6"
    spec:
      terminationGracePeriodSeconds: 30
      containers:
      - name: app
        image: kunalnagarkoti/wanderlust-travel:6
        ports:
        - containerPort: 3000
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
          failureThreshold: 3
        env:
        - name: NODE_ENV
          value: "production"
```

```bash
# Deployment management
kubectl apply -f deployment.yaml
kubectl rollout status deployment/wanderlust
kubectl rollout history deployment/wanderlust
kubectl rollout history deployment/wanderlust --revision=2

# Scale
kubectl scale deployment wanderlust --replicas=5

# Update image (triggers rolling update)
kubectl set image deployment/wanderlust app=kunalnagarkoti/wanderlust-travel:7
kubectl annotate deployment wanderlust kubernetes.io/change-cause="Upgrade to v7"

# Rollback
kubectl rollout undo deployment/wanderlust
kubectl rollout undo deployment/wanderlust --to-revision=1

# Pause/resume (canary-style)
kubectl rollout pause deployment/wanderlust
kubectl rollout resume deployment/wanderlust
```

## 3.4 Services — Network Access

```yaml
# services.yaml
---
# ClusterIP — internal only (default)
apiVersion: v1
kind: Service
metadata:
  name: wanderlust-clusterip
spec:
  selector:
    app: wanderlust
  ports:
  - port: 80
    targetPort: 3000
  type: ClusterIP

---
# NodePort — external via node IP
apiVersion: v1
kind: Service
metadata:
  name: wanderlust-nodeport
spec:
  selector:
    app: wanderlust
  ports:
  - port: 80
    targetPort: 3000
    nodePort: 30080  # 30000-32767
  type: NodePort

---
# LoadBalancer — cloud LB (AKS/GKE/EKS)
apiVersion: v1
kind: Service
metadata:
  name: wanderlust-lb
  annotations:
    service.beta.kubernetes.io/azure-load-balancer-internal: "false"
spec:
  selector:
    app: wanderlust
  ports:
  - port: 80
    targetPort: 3000
  type: LoadBalancer

---
# Headless Service — for StatefulSets / direct pod DNS
apiVersion: v1
kind: Service
metadata:
  name: wanderlust-headless
spec:
  clusterIP: None
  selector:
    app: wanderlust
  ports:
  - port: 3000
```

```bash
kubectl get svc -o wide
kubectl describe svc wanderlust-lb

# DNS resolution inside cluster
# <service>.<namespace>.svc.cluster.local
# wanderlust-clusterip.default.svc.cluster.local
```

**Service types summary:**
- **ClusterIP:** Internal only. Default. Use for inter-service communication.
- **NodePort:** Exposes on every node's IP. Use for dev/testing.
- **LoadBalancer:** Provisions cloud LB. Use for internet-facing production apps.
- **ExternalName:** CNAME alias. Use to map external services into cluster DNS.

## 3.5 Namespaces — Logical Isolation

```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: wanderlust
  labels:
    environment: production
    team: platform
```

```bash
# Create namespace
kubectl create namespace wanderlust
kubectl apply -f namespace.yaml

# Work within namespace
kubectl get all -n wanderlust
kubectl config set-context --current --namespace=wanderlust

# Resource quota for namespace
kubectl create quota wanderlust-quota \
  --hard=cpu=4,memory=8Gi,pods=20 \
  -n wanderlust
```

**Best practice:** One namespace per environment (dev, staging, prod) OR one per team. Use ResourceQuota and LimitRange on every namespace.

## 3.6 Deployment Interview Questions

**Q: Difference between Deployment, ReplicaSet, and StatefulSet?**
A: Deployment manages stateless apps via ReplicaSets, provides rolling updates/rollbacks. ReplicaSet ensures N pod copies but no update strategy. StatefulSet for stateful apps — gives stable network identity, ordered deployment, and persistent storage per pod.

**Q: How does a rolling update work?**
A: Deployment creates a new ReplicaSet. Incrementally increases new RS replicas while decreasing old RS. Controlled by `maxSurge` (extra pods allowed) and `maxUnavailable` (pods that can be down). If new pods fail readiness, rollout stalls — doesn't kill all old pods.

**Q: What is the difference between ClusterIP and NodePort?**
A: ClusterIP creates a virtual IP only reachable inside the cluster, ideal for internal microservice communication. NodePort additionally opens a port on every node (30000-32767) allowing external access via `nodeIP:nodePort`.

**Q: How does Service Discovery work in K8s?**
A: kube-dns/CoreDNS runs in kube-system. Every Service gets a DNS record: `<svc>.<ns>.svc.cluster.local`. Pods resolve this via /etc/resolv.conf pointing to the ClusterIP of the DNS service. No hardcoded IPs needed.

---

# PART 4: LABELS, SELECTORS, CONFIGMAPS, SECRETS

## 4.1 Labels and Selectors

Labels are key/value metadata used for grouping and selection.

```bash
# Apply labels
kubectl label pod wanderlust tier=frontend env=prod
kubectl label node worker-1 disktype=ssd gpu=false

# Remove label
kubectl label pod wanderlust env-

# Select by label
kubectl get pods -l app=wanderlust
kubectl get pods -l 'app in (wanderlust,api)'
kubectl get pods -l 'env=prod,tier=frontend'
kubectl get pods -l 'env notin (dev,test)'
```

**Selector types:**
- **Equality-based:** `app=wanderlust`, `env!=dev`
- **Set-based:** `app in (a,b)`, `env notin (dev)`, `gpu` (exists), `!gpu` (not exists)

## 4.2 ConfigMaps — Non-sensitive Configuration

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: wanderlust-config
  namespace: wanderlust
data:
  NODE_ENV: "production"
  PORT: "3000"
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
  # Multi-line config file
  app.properties: |
    timeout=30
    retry.count=3
    cache.enabled=true
```

```yaml
# Using ConfigMap in Deployment
spec:
  containers:
  - name: app
    image: kunalnagarkoti/wanderlust-travel:6
    # Method 1: env from ConfigMap key
    env:
    - name: NODE_ENV
      valueFrom:
        configMapKeyRef:
          name: wanderlust-config
          key: NODE_ENV
    # Method 2: all keys as env vars
    envFrom:
    - configMapRef:
        name: wanderlust-config
    # Method 3: mount as file
    volumeMounts:
    - name: config-vol
      mountPath: /app/config
  volumes:
  - name: config-vol
    configMap:
      name: wanderlust-config
      items:
      - key: app.properties
        path: app.properties
```

```bash
kubectl create configmap wanderlust-config \
  --from-literal=NODE_ENV=production \
  --from-file=app.properties

kubectl get cm wanderlust-config -o yaml
kubectl describe cm wanderlust-config

# Live update (pods don't auto-restart for env vars, do for mounted files)
kubectl edit cm wanderlust-config
```

## 4.3 Secrets — Sensitive Configuration

```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: wanderlust-secrets
  namespace: wanderlust
type: Opaque
data:
  # Values must be base64 encoded
  MONGO_PASSWORD: bW9uZ29wYXNzd29yZA==   # mongopassword
  JWT_SECRET: c3VwZXJzZWNyZXRrZXkxMjM=
  API_KEY: YXBpa2V5dmFsdWU=
stringData:
  # Plaintext — K8s encodes it
  DB_URL: "mongodb://user:mongopassword@mongo:27017/wanderlust"
```

```bash
# Create secret imperatively
kubectl create secret generic wanderlust-secrets \
  --from-literal=MONGO_PASSWORD=mongopassword \
  --from-env-file=.env

# Docker registry secret (for private images)
kubectl create secret docker-registry regcred \
  --docker-server=myregistry.azurecr.io \
  --docker-username=myuser \
  --docker-password=mypassword

# TLS secret
kubectl create secret tls wanderlust-tls \
  --cert=tls.crt \
  --key=tls.key

kubectl get secret wanderlust-secrets -o jsonpath='{.data.MONGO_PASSWORD}' | base64 -d
```

```yaml
# Using Secrets in pod
spec:
  containers:
  - name: app
    image: kunalnagarkoti/wanderlust-travel:6
    envFrom:
    - secretRef:
        name: wanderlust-secrets
    # Mount as file (more secure — not in env)
    volumeMounts:
    - name: secrets-vol
      mountPath: /app/secrets
      readOnly: true
  volumes:
  - name: secrets-vol
    secret:
      secretName: wanderlust-secrets
```

**⚠️ Production Secret Management:**
- Encrypt secrets at rest: `--encryption-provider-config` in kube-apiserver
- Use External Secrets Operator with Azure Key Vault / AWS Secrets Manager
- Never commit secrets to Git — use Sealed Secrets or ESO
- Rotate secrets regularly; use `secretKeyRef` not `envFrom` for per-key access

## 4.4 Interview Questions

**Q: Difference between ConfigMap and Secret?**
A: ConfigMap stores non-sensitive config (env vars, config files). Secret stores sensitive data (passwords, tokens, certs) — base64 encoded (NOT encrypted by default). Both inject config without baking it into images. Enable etcd encryption-at-rest for Secrets in production.

**Q: How do you update a ConfigMap and make pods pick up changes?**
A: Mounted volumes update automatically (with ~1-2min delay via kubelet sync). Environment variables do NOT update — pods must restart. Use Reloader (open-source) to auto-restart pods on ConfigMap/Secret changes.

**Q: Are Kubernetes Secrets secure?**
A: By default, base64-encoded (not encrypted). Secure them by: 1) Enabling encryption at rest in etcd, 2) Using RBAC to restrict Secret access, 3) Using external secret stores (Vault, Azure Key Vault) via External Secrets Operator, 4) Avoiding `envFrom secretRef` for tightly scoped access.
# PART 5: PERSISTENT VOLUMES & STORAGE

## 5.1 Storage Architecture

```
PersistentVolume (PV)       — Actual storage resource (admin creates)
PersistentVolumeClaim (PVC) — Request for storage (developer creates)
StorageClass                — Dynamic provisioning recipe
```

```
Pod → PVC → StorageClass → Cloud Provider → PV
                                ↓
                        (Azure Disk / NFS / etc.)
```

## 5.2 StorageClass

```yaml
# storageclass.yaml — Azure production
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: wanderlust-ssd
provisioner: disk.csi.azure.com
parameters:
  skuName: Premium_LRS      # SSD
  kind: Managed
  cachingmode: ReadOnly
reclaimPolicy: Retain        # Retain (prod) or Delete
volumeBindingMode: WaitForFirstConsumer  # Better for multi-zone
allowVolumeExpansion: true
```

## 5.3 PersistentVolume & PVC

```yaml
# pv-pvc.yaml — Static provisioning example
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: wanderlust-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
  - ReadWriteOnce        # RWO: one node; RWX: many; ROX: many read-only
  persistentVolumeReclaimPolicy: Retain
  storageClassName: wanderlust-ssd
  azureDisk:
    kind: Managed
    diskName: wanderlust-disk
    diskURI: /subscriptions/.../disks/wanderlust-disk

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: wanderlust-pvc
  namespace: wanderlust
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: wanderlust-ssd  # Triggers dynamic provisioning
  resources:
    requests:
      storage: 10Gi
```

```yaml
# Using PVC in Deployment
spec:
  containers:
  - name: app
    image: kunalnagarkoti/wanderlust-travel:6
    volumeMounts:
    - name: data
      mountPath: /app/uploads
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: wanderlust-pvc
```

```bash
kubectl apply -f pv-pvc.yaml
kubectl get pv,pvc -n wanderlust
kubectl describe pvc wanderlust-pvc

# Check PVC binding status
kubectl get pvc wanderlust-pvc -o jsonpath='{.status.phase}'
# Bound / Pending / Lost

# Expand PVC (StorageClass must allow)
kubectl patch pvc wanderlust-pvc -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'
```

## 5.4 Access Modes

| Mode | Abbreviation | Meaning |
|------|---------|---------|
| ReadWriteOnce | RWO | One node R/W (most common) |
| ReadOnlyMany | ROX | Many nodes read-only |
| ReadWriteMany | RWX | Many nodes R/W (NFS, Azure Files) |
| ReadWriteOncePod | RWOP | One pod R/W (K8s 1.22+) |

## 5.5 Lab — Add Persistent Storage to Wanderlust

```bash
# 1. Create StorageClass (if not default)
kubectl apply -f storageclass.yaml

# 2. Create PVC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: wanderlust-uploads
  namespace: default
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: default
  resources:
    requests:
      storage: 5Gi
EOF

# 3. Update deployment to mount PVC
kubectl patch deployment wanderlust --patch '
spec:
  template:
    spec:
      containers:
      - name: app
        volumeMounts:
        - name: uploads
          mountPath: /app/public/uploads
      volumes:
      - name: uploads
        persistentVolumeClaim:
          claimName: wanderlust-uploads
'

# 4. Verify
kubectl describe deployment wanderlust | grep -A5 Volumes
kubectl exec -it deployment/wanderlust -- df -h /app/public/uploads
```

## 5.6 Storage Interview Questions

**Q: What is the difference between PV and PVC?**
A: PV is the actual storage resource (like a physical disk or NFS share) provisioned by an admin or dynamically by a StorageClass. PVC is a request by a developer for storage (size, access mode). K8s binds PVCs to suitable PVs. This separation decouples storage provisioning from application development.

**Q: What is the reclaimPolicy and which to use in production?**
A: Determines what happens to the PV when the PVC is deleted. `Delete` — removes the underlying storage (use in dev). `Retain` — keeps the storage for manual recovery (use in production). `Recycle` — deprecated.

**Q: What is the difference between emptyDir and hostPath?**
A: `emptyDir` is created when a pod starts and deleted when pod exits — for temp shared storage between containers. `hostPath` mounts a directory from the host node — data persists across pod restarts but is node-specific (anti-pattern in production due to coupling to a node and security risks).

---

# PART 6: RESOURCE LIMITS, REQUESTS, PROBES

## 6.1 Resource Requests vs Limits

```
Requests: What K8s scheduler guarantees (scheduling decision basis)
Limits: Maximum allowed (enforced by cgroups)
```

```yaml
resources:
  requests:
    memory: "128Mi"   # Scheduler reserves this
    cpu: "100m"       # 100 millicores = 0.1 CPU
  limits:
    memory: "256Mi"   # OOMKill if exceeded
    cpu: "500m"       # CPU throttled if exceeded (NOT killed)
```

**CPU:** Requests guarantee, limits throttle (no kill). `1000m = 1 core`.
**Memory:** Requests guarantee, limits OOMKill.

```yaml
# LimitRange — namespace defaults
apiVersion: v1
kind: LimitRange
metadata:
  name: wanderlust-limits
  namespace: wanderlust
spec:
  limits:
  - type: Container
    default:
      memory: "256Mi"
      cpu: "200m"
    defaultRequest:
      memory: "128Mi"
      cpu: "100m"
    max:
      memory: "1Gi"
      cpu: "2"
    min:
      memory: "64Mi"
      cpu: "50m"
  - type: PersistentVolumeClaim
    max:
      storage: "50Gi"
```

```yaml
# ResourceQuota — namespace total
apiVersion: v1
kind: ResourceQuota
metadata:
  name: wanderlust-quota
  namespace: wanderlust
spec:
  hard:
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
    pods: "20"
    services: "10"
    persistentvolumeclaims: "10"
    secrets: "20"
    configmaps: "20"
```

**QoS Classes (important for eviction order):**
- **Guaranteed:** requests == limits for all containers (evicted last)
- **Burstable:** requests < limits (middle priority)
- **BestEffort:** no requests/limits (evicted first)

```bash
kubectl describe pod wanderlust | grep "QoS Class"
```

## 6.2 Health Probes

```yaml
spec:
  containers:
  - name: app
    image: kunalnagarkoti/wanderlust-travel:6

    # Liveness: Is the container alive? Restart if fails.
    livenessProbe:
      httpGet:
        path: /health
        port: 3000
        httpHeaders:
        - name: Custom-Header
          value: Awesome
      initialDelaySeconds: 30  # Wait before first check
      periodSeconds: 10        # Check every 10s
      timeoutSeconds: 5        # Request timeout
      failureThreshold: 3      # Restart after 3 failures
      successThreshold: 1      # 1 success to be live

    # Readiness: Is the container ready for traffic? Remove from Service if fails.
    readinessProbe:
      httpGet:
        path: /ready
        port: 3000
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 3
      successThreshold: 1

    # Startup: For slow-starting apps. Disables liveness until success.
    startupProbe:
      httpGet:
        path: /health
        port: 3000
      failureThreshold: 30    # 30 * 10s = 5 min to start
      periodSeconds: 10

    # TCP probe (for non-HTTP services)
    livenessProbe:
      tcpSocket:
        port: 3000
      initialDelaySeconds: 15
      periodSeconds: 10

    # Exec probe (run command inside container)
    livenessProbe:
      exec:
        command:
        - /bin/sh
        - -c
        - "curl -sf http://localhost:3000/health"
      initialDelaySeconds: 30
      periodSeconds: 10
```

## 6.3 Rolling Updates & Rollbacks — Production Pattern

```yaml
# Production deployment strategy
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # One extra pod during update
      maxUnavailable: 0  # Never reduce below replica count
  minReadySeconds: 10    # Wait 10s after pod ready before proceeding
  revisionHistoryLimit: 5  # Keep 5 old ReplicaSets
```

```bash
# Annotate before each deploy (enables meaningful history)
kubectl annotate deployment wanderlust \
  kubernetes.io/change-cause="Deploy v6 - Add search feature" --overwrite

# Monitor rolling update
kubectl rollout status deployment/wanderlust --timeout=300s

# Rollback options
kubectl rollout undo deployment/wanderlust                    # to previous
kubectl rollout undo deployment/wanderlust --to-revision=2   # to specific

# Canary via multiple deployments
kubectl apply -f deployment-stable.yaml   # 9 replicas, version 6
kubectl apply -f deployment-canary.yaml   # 1 replica, version 7
# 10% traffic goes to canary; monitor, then full rollout

# Pause rolling update (emergency)
kubectl rollout pause deployment/wanderlust
# Check new pods, investigate
kubectl rollout resume deployment/wanderlust
```

## 6.4 Lab: Simulate Failure and Rollback

```bash
# Deploy bad image
kubectl set image deployment/wanderlust app=kunalnagarkoti/wanderlust-travel:bad-tag
kubectl rollout status deployment/wanderlust
# Should show error - new pods will fail ImagePullBackOff

# See what happened
kubectl get pods
kubectl describe pod <new-failing-pod>
kubectl get events --sort-by='.lastTimestamp' | tail -20

# Rollback immediately
kubectl rollout undo deployment/wanderlust
kubectl rollout status deployment/wanderlust

# Verify
kubectl get pods
# Old version pods should be running
```

## 6.5 Interview Questions

**Q: What happens when a pod exceeds its memory limit?**
A: The container is OOMKilled (killed by kernel Out-Of-Memory killer). The pod restarts based on its `restartPolicy`. CPU is throttled (not killed) when it exceeds limits.

**Q: What is the difference between liveness and readiness probes?**
A: Liveness: Is the app alive/healthy? Failure → container restart. Readiness: Is the app ready to serve traffic? Failure → pod removed from Service endpoints (no traffic), but container is NOT restarted. Use readiness during startup and when temporarily overloaded.

**Q: What is a startup probe and when do you need it?**
A: Startup probe disables liveness/readiness until it succeeds. Use for applications that take a long time to initialize (legacy apps, ML models loading). Prevents liveness from killing a slow-starting pod. Set `failureThreshold * periodSeconds` to max startup time.

**Q: Explain QoS classes and their eviction order.**
A: When a node is under memory pressure, K8s evicts pods in this order: 1) BestEffort (no requests/limits), 2) Burstable (requests < limits), 3) Guaranteed (requests == limits). Always set resources in production; aim for Guaranteed QoS for critical workloads.

---

# PART 7: INGRESS, HELM, KUSTOMIZE

## 7.1 Ingress — HTTP/HTTPS Routing

Ingress routes external HTTP/S traffic to Services based on host/path rules.

```
Internet → Ingress Controller (nginx/traefik) → Service → Pods
```

```bash
# Install nginx ingress controller (Helm)
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  --set controller.replicaCount=2 \
  --set controller.nodeSelector."kubernetes\.io/os"=linux
```

```yaml
# ingress.yaml — Production with TLS
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: wanderlust-ingress
  namespace: wanderlust
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
    nginx.ingress.kubernetes.io/rate-limit: "100"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - wanderlust.example.com
    secretName: wanderlust-tls
  rules:
  - host: wanderlust.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: wanderlust
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: wanderlust-api
            port:
              number: 8080
```

```yaml
# cert-manager ClusterIssuer for Let's Encrypt
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
```

## 7.2 Helm — Kubernetes Package Manager

```bash
# Helm concepts:
# Chart = package of K8s manifests
# Release = installed instance of a chart
# Values = configuration overrides
# Repository = chart storage

# Core commands
helm repo add stable https://charts.helm.sh/stable
helm repo update
helm search repo nginx
helm show values ingress-nginx/ingress-nginx

# Install with custom values
helm install wanderlust ./wanderlust-chart \
  --namespace wanderlust \
  --create-namespace \
  --values values-prod.yaml \
  --set image.tag=6 \
  --set replicaCount=3

# Manage releases
helm list -A
helm status wanderlust
helm history wanderlust
helm rollback wanderlust 1
helm upgrade wanderlust ./wanderlust-chart --values values-prod.yaml
helm uninstall wanderlust
```

**Helm Chart Structure:**
```
wanderlust-chart/
├── Chart.yaml              # Metadata
├── values.yaml             # Default values
├── values-prod.yaml        # Production overrides
├── templates/
│   ├── deployment.yaml     # {{ .Values.image.tag }}
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   ├── _helpers.tpl        # Reusable template snippets
│   └── NOTES.txt           # Post-install instructions
└── charts/                 # Chart dependencies
```

```yaml
# templates/deployment.yaml (excerpt)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "wanderlust.fullname" . }}
  labels:
    {{- include "wanderlust.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        resources:
          {{- toYaml .Values.resources | nindent 12 }}
```

```yaml
# values.yaml
replicaCount: 3
image:
  repository: kunalnagarkoti/wanderlust-travel
  tag: "6"
  pullPolicy: IfNotPresent
service:
  type: ClusterIP
  port: 80
ingress:
  enabled: true
  hostname: wanderlust.example.com
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
  limits:
    memory: "256Mi"
    cpu: "500m"
```

## 7.3 Kustomize — Configuration Management

Kustomize patches YAML without templating. Built into kubectl.

```
base/                    # Base manifests
  deployment.yaml
  service.yaml
  kustomization.yaml

overlays/
  dev/
    kustomization.yaml   # Patches for dev
  prod/
    kustomization.yaml   # Patches for prod
```

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- deployment.yaml
- service.yaml
commonLabels:
  app: wanderlust
```

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
bases:
- ../../base
namespace: wanderlust
namePrefix: prod-
patchesStrategicMerge:
- replica-patch.yaml
images:
- name: kunalnagarkoti/wanderlust-travel
  newTag: "6"
configMapGenerator:
- name: wanderlust-config
  literals:
  - NODE_ENV=production
  - LOG_LEVEL=warn
```

```yaml
# overlays/prod/replica-patch.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wanderlust
spec:
  replicas: 5
  template:
    spec:
      containers:
      - name: app
        resources:
          limits:
            memory: "512Mi"
            cpu: "1"
```

```bash
# Preview output
kubectl kustomize overlays/prod/

# Apply
kubectl apply -k overlays/prod/

# Diff before applying
kubectl diff -k overlays/prod/
```

## 7.4 Interview Questions

**Q: Helm vs Kustomize — when to use each?**
A: Helm for complex apps with many configurable parameters, third-party charts, versioned releases, and rollback. Kustomize for environment-specific patches to your own manifests without templating complexity. In practice: use both — Helm for third-party (ingress, cert-manager), Kustomize for your app overlays. ArgoCD supports both natively.

**Q: What is an IngressClass?**
A: IngressClass identifies which Ingress controller should handle an Ingress resource. Multiple controllers can run in one cluster (nginx, traefik, AWS ALB). Set `spec.ingressClassName` in Ingress or annotate with `kubernetes.io/ingress.class`. Allows routing to different controllers per namespace.

---

# PART 8: STATEFULSETS, DAEMONSETS, JOBS, CRONJOBS

## 8.1 StatefulSet — Stateful Applications

StatefulSets provide:
- **Stable network identity:** `pod-0`, `pod-1`, `pod-2` (not random hashes)
- **Ordered deployment/scaling:** 0→1→2, scale-down in reverse
- **Per-pod PVC:** Each pod gets its own volume that persists pod restarts

```yaml
# statefulset.yaml — MongoDB StatefulSet
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongodb
  namespace: wanderlust
spec:
  serviceName: mongodb-headless  # Headless service name
  replicas: 3
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      containers:
      - name: mongodb
        image: mongo:6
        ports:
        - containerPort: 27017
        env:
        - name: MONGO_INITDB_ROOT_USERNAME
          valueFrom:
            secretKeyRef:
              name: mongo-secrets
              key: username
        - name: MONGO_INITDB_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mongo-secrets
              key: password
        volumeMounts:
        - name: data
          mountPath: /data/db
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
  volumeClaimTemplates:             # Per-pod PVC
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: wanderlust-ssd
      resources:
        requests:
          storage: 10Gi

---
# Headless service for StatefulSet DNS
apiVersion: v1
kind: Service
metadata:
  name: mongodb-headless
  namespace: wanderlust
spec:
  clusterIP: None
  selector:
    app: mongodb
  ports:
  - port: 27017
```

```bash
# StatefulSet DNS: <pod>.<svc>.<ns>.svc.cluster.local
# mongodb-0.mongodb-headless.wanderlust.svc.cluster.local
# mongodb-1.mongodb-headless.wanderlust.svc.cluster.local

kubectl get statefulset mongodb
kubectl scale statefulset mongodb --replicas=5
kubectl rollout status statefulset/mongodb
```

## 8.2 DaemonSet — One Pod Per Node

Use cases: Log shippers (Fluentd), monitoring agents (Node Exporter), network plugins (Calico), security agents.

```yaml
# daemonset.yaml — Log shipper on every node
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: fluentd
  template:
    metadata:
      labels:
        app: fluentd
    spec:
      tolerations:
      - key: node-role.kubernetes.io/control-plane
        effect: NoSchedule       # Run on control-plane too
      containers:
      - name: fluentd
        image: fluent/fluentd-kubernetes-daemonset:v1
        resources:
          requests:
            memory: "100Mi"
            cpu: "50m"
          limits:
            memory: "200Mi"
            cpu: "100m"
        volumeMounts:
        - name: varlog
          mountPath: /var/log
        - name: containers
          mountPath: /var/lib/docker/containers
          readOnly: true
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
      - name: containers
        hostPath:
          path: /var/lib/docker/containers
```

## 8.3 Jobs — Run to Completion

```yaml
# job.yaml — Database migration
apiVersion: batch/v1
kind: Job
metadata:
  name: wanderlust-db-migration
spec:
  completions: 1        # Need 1 successful completion
  parallelism: 1        # Run 1 pod at a time
  backoffLimit: 3       # Retry 3 times before failure
  activeDeadlineSeconds: 300  # Kill if not done in 5 min
  ttlSecondsAfterFinished: 3600  # Auto-delete after 1h
  template:
    spec:
      restartPolicy: OnFailure  # Never or OnFailure (not Always)
      containers:
      - name: migration
        image: kunalnagarkoti/wanderlust-travel:6
        command: ["node", "scripts/migrate.js"]
        env:
        - name: DB_URL
          valueFrom:
            secretKeyRef:
              name: wanderlust-secrets
              key: DB_URL
```

## 8.4 CronJobs — Scheduled Tasks

```yaml
# cronjob.yaml — Nightly backup
apiVersion: batch/v1
kind: CronJob
metadata:
  name: wanderlust-backup
  namespace: wanderlust
spec:
  schedule: "0 2 * * *"         # 2 AM daily (cron syntax)
  concurrencyPolicy: Forbid      # Forbid/Allow/Replace
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 5
  startingDeadlineSeconds: 300
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: backup
            image: mongo:6
            command:
            - /bin/sh
            - -c
            - |
              mongodump --host mongodb-headless \
                --username $MONGO_USER \
                --password $MONGO_PASS \
                --out /backup/$(date +%Y%m%d)
            volumeMounts:
            - name: backup-storage
              mountPath: /backup
          volumes:
          - name: backup-storage
            persistentVolumeClaim:
              claimName: backup-pvc
```

```bash
# Manage CronJobs
kubectl get cronjobs
kubectl get jobs
kubectl create job --from=cronjob/wanderlust-backup manual-backup  # Trigger manually
kubectl delete job manual-backup
```

## 8.5 Interview Questions

**Q: When would you use a StatefulSet vs Deployment?**
A: StatefulSet when you need: stable network identity (pod names), ordered operations (primary-replica DB setup), or per-pod persistent volumes. Examples: databases (MongoDB, PostgreSQL, Kafka, Zookeeper, Redis Cluster). Deployments for stateless apps where any pod is interchangeable.

**Q: What is the difference between a Job and a CronJob?**
A: Job runs a task to completion once. CronJob schedules Jobs on a cron schedule. Both use `restartPolicy: OnFailure` or `Never`. Use Jobs for one-time migrations; CronJobs for scheduled tasks (backups, reports, cleanup).

**Q: Can you delete a pod that's part of a StatefulSet and what happens?**
A: Yes, but the StatefulSet controller recreates it with the exact same name and ordinal. The new pod reattaches to the same PVC. This is different from a Deployment where the new pod gets a random suffix and different storage.

---

# PART 9: MULTI-CONTAINER PODS

## 9.1 Sidecar Pattern

Sidecar extends/enhances main container without modifying it.

```yaml
# sidecar.yaml — Log forwarding sidecar
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wanderlust-with-sidecar
spec:
  replicas: 2
  selector:
    matchLabels:
      app: wanderlust
  template:
    metadata:
      labels:
        app: wanderlust
    spec:
      containers:
      # Main application container
      - name: app
        image: kunalnagarkoti/wanderlust-travel:6
        ports:
        - containerPort: 3000
        volumeMounts:
        - name: logs
          mountPath: /app/logs

      # Sidecar: Logs forwarder
      - name: log-shipper
        image: fluent/fluent-bit:latest
        resources:
          requests:
            memory: "32Mi"
            cpu: "25m"
          limits:
            memory: "64Mi"
            cpu: "50m"
        volumeMounts:
        - name: logs
          mountPath: /logs
          readOnly: true
        - name: fluentbit-config
          mountPath: /fluent-bit/etc

      volumes:
      - name: logs
        emptyDir: {}
      - name: fluentbit-config
        configMap:
          name: fluentbit-config
```

## 9.2 Init Containers

Run before main containers start. Used for: dependency checks, config setup, secret fetching, DB migrations.

```yaml
spec:
  initContainers:
  # Init 1: Wait for database
  - name: wait-for-db
    image: busybox:1.35
    command: ['sh', '-c', 
      'until nc -z mongodb-headless 27017; do echo "waiting for mongodb"; sleep 2; done']

  # Init 2: Run migrations
  - name: db-migrate
    image: kunalnagarkoti/wanderlust-travel:6
    command: ["node", "scripts/migrate.js"]
    env:
    - name: DB_URL
      valueFrom:
        secretKeyRef:
          name: wanderlust-secrets
          key: DB_URL

  containers:
  - name: app
    image: kunalnagarkoti/wanderlust-travel:6
    # Main container starts only after all init containers succeed
```

## 9.3 Ambassador Pattern

Proxy for external services. Main container connects to localhost; ambassador handles auth/routing.

```yaml
containers:
- name: app
  image: kunalnagarkoti/wanderlust-travel:6
  env:
  - name: REDIS_URL
    value: "localhost:6379"   # Connect to ambassador locally

- name: redis-ambassador
  image: haproxy:2.6
  ports:
  - containerPort: 6379
  # HAProxy config maps localhost:6379 → external Redis
```

## 9.4 Adapter Pattern

Transforms output of main container for external systems (metrics format, log format).

```yaml
containers:
- name: app
  image: kunalnagarkoti/wanderlust-travel:6

- name: metrics-adapter
  image: prom/statsd-exporter  # Converts StatsD → Prometheus format
  ports:
  - containerPort: 9102
    name: metrics
```

## 9.5 Interview Questions

**Q: What are the different multi-container pod patterns?**
A: Sidecar (extends main - log shipper, istio proxy), Init Container (runs before main - DB migration, config fetch), Ambassador (proxy for external services), Adapter (transform main container output). All containers in a pod share network namespace and can use emptyDir for shared data.

**Q: When do init containers fail?**
A: Init containers retry if they exit with non-zero code (up to `restartPolicy` limit). If an init container fails, the pod restarts (all init containers rerun). This is useful for: waiting for external dependencies, one-time setup tasks. Make init containers idempotent.
# PART 10: AKS SETUP & CLUSTER MANAGEMENT

## 10.1 Azure Kubernetes Service (AKS) Overview

```
AKS manages the control plane (free). You pay for worker nodes only.
Control plane: kube-apiserver, etcd, scheduler, controller-manager — all managed by Azure.
You manage: node pools, workloads, networking, storage.
```

## 10.2 AKS Cluster Creation

```bash
# Prerequisites
az login
az account set --subscription "your-subscription-id"

# Create Resource Group
az group create --name rg-wanderlust --location eastus

# Create AKS cluster — production-grade
az aks create \
  --resource-group rg-wanderlust \
  --name aks-wanderlust-prod \
  --kubernetes-version 1.29.0 \
  --node-count 3 \
  --node-vm-size Standard_D4s_v3 \
  --enable-cluster-autoscaler \
  --min-count 2 \
  --max-count 10 \
  --network-plugin azure \
  --network-policy calico \
  --enable-managed-identity \
  --enable-addons monitoring \
  --workspace-resource-id /subscriptions/.../workspaces/law-wanderlust \
  --generate-ssh-keys \
  --enable-oidc-issuer \
  --enable-workload-identity \
  --tier Standard           # SLA-backed control plane

# Get kubeconfig
az aks get-credentials --resource-group rg-wanderlust --name aks-wanderlust-prod

# Verify
kubectl get nodes -o wide
kubectl cluster-info
```

## 10.3 Node Pools

```bash
# System node pool (control-plane workloads: CoreDNS, metrics-server)
# Already created with cluster. Label: kubernetes.azure.com/mode=system

# Add user node pool for app workloads
az aks nodepool add \
  --resource-group rg-wanderlust \
  --cluster-name aks-wanderlust-prod \
  --name apppool \
  --node-count 3 \
  --node-vm-size Standard_D4s_v3 \
  --enable-cluster-autoscaler \
  --min-count 2 \
  --max-count 20 \
  --mode User \
  --labels workload=app environment=production \
  --node-taints workload=app:NoSchedule    # Only app pods land here

# Add GPU node pool for ML workloads
az aks nodepool add \
  --resource-group rg-wanderlust \
  --cluster-name aks-wanderlust-prod \
  --name gpupool \
  --node-count 1 \
  --node-vm-size Standard_NC6s_v3 \
  --node-taints sku=gpu:NoSchedule \
  --labels sku=gpu

# Scale node pool manually
az aks nodepool scale \
  --resource-group rg-wanderlust \
  --cluster-name aks-wanderlust-prod \
  --name apppool \
  --node-count 5

# Upgrade node pool
az aks nodepool upgrade \
  --resource-group rg-wanderlust \
  --cluster-name aks-wanderlust-prod \
  --name apppool \
  --kubernetes-version 1.29.2

# List node pools
az aks nodepool list --resource-group rg-wanderlust --cluster-name aks-wanderlust-prod -o table
```

## 10.4 AKS Networking

```
Azure CNI (recommended for prod):
- Every pod gets a real Azure VNet IP
- No IP masquerading
- Direct routing, better performance
- Pods accessible directly via VNet

Kubenet (basic):
- Pods get private IPs in pod CIDR
- NAT to node IP
- Less Azure IPs consumed
- Simpler but limited features

Azure CNI Overlay (new — recommended for large clusters):
- Pods get IPs from overlay network (not VNet IPs)
- Unlimited pod scaling
- Better IP utilization
```

```bash
# Check cluster networking
kubectl get nodes -o jsonpath='{.items[*].spec.podCIDR}'
kubectl get pods -A -o wide | awk '{print $7}' | sort -u

# Azure CNI with managed overlay
az aks create \
  --network-plugin azure \
  --network-plugin-mode overlay \
  --pod-cidr 192.168.0.0/16 \
  ...
```

## 10.5 Private AKS Cluster

```bash
# Production: Private cluster (API server not internet-facing)
az aks create \
  --resource-group rg-wanderlust \
  --name aks-wanderlust-prod \
  --enable-private-cluster \
  --private-dns-zone system \
  ...

# Access via Azure Bastion or VPN
az aks command invoke \
  --resource-group rg-wanderlust \
  --name aks-wanderlust-prod \
  --command "kubectl get nodes"
```

## 10.6 AKS Interview Questions

**Q: What is the difference between AKS system and user node pools?**
A: System node pools run critical cluster components (CoreDNS, metrics-server, tunnelfront) and have `kubernetes.azure.com/mode=system` label. User node pools run application workloads. System pools require Linux. Separate them to prevent app workloads from starving system components. At least one system pool is required.

**Q: What is Managed Identity in AKS and why use it?**
A: Managed Identity (MSI) gives AKS and its nodes Azure AD identities without managing service principal credentials. AKS uses it to: pull from ACR, manage Azure Load Balancers, read Key Vault secrets, manage disks/networking. Use Workload Identity for pod-level Azure API access (finer-grained than node MSI).

---

# PART 11: PRODUCTION CONCEPTS

## 11.1 High Availability (HA)

```yaml
# Production HA deployment checklist:

# 1. Multiple replicas across zones
spec:
  replicas: 3
  template:
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: wanderlust
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  app: wanderlust
              topologyKey: kubernetes.io/hostname  # Prefer different nodes
```

```bash
# Verify pods spread across zones
kubectl get pods -o wide -l app=wanderlust
# Should show different zones in NODE column

# Check zone distribution
kubectl get nodes --label-columns topology.kubernetes.io/zone
```

## 11.2 Pod Disruption Budget (PDB)

PDB prevents too many pods from being down during voluntary disruptions (node drain, cluster upgrades).

```yaml
# pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: wanderlust-pdb
  namespace: wanderlust
spec:
  minAvailable: 2           # OR use maxUnavailable: 1
  selector:
    matchLabels:
      app: wanderlust
```

```bash
kubectl apply -f pdb.yaml
kubectl get pdb -n wanderlust
kubectl describe pdb wanderlust-pdb

# During node drain — PDB prevents disruption if it would violate budget
kubectl drain node-1 --ignore-daemonsets --delete-emptydir-data
```

## 11.3 RBAC — Role-Based Access Control

```yaml
# rbac.yaml — Full production RBAC setup

# 1. ServiceAccount for app
apiVersion: v1
kind: ServiceAccount
metadata:
  name: wanderlust-sa
  namespace: wanderlust

---
# 2. Role — namespace-scoped permissions
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: wanderlust-role
  namespace: wanderlust
rules:
- apiGroups: [""]
  resources: ["pods", "services", "configmaps"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch", "update", "patch"]
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get"]         # Only get, no list (prevents bulk read)

---
# 3. RoleBinding — bind role to service account
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: wanderlust-rolebinding
  namespace: wanderlust
subjects:
- kind: ServiceAccount
  name: wanderlust-sa
  namespace: wanderlust
roleRef:
  kind: Role
  apiGroup: rbac.authorization.k8s.io
  name: wanderlust-role

---
# 4. ClusterRole — cluster-wide permissions (read-only for monitoring)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: wanderlust-cluster-reader
rules:
- apiGroups: [""]
  resources: ["nodes", "namespaces", "pods"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["metrics.k8s.io"]
  resources: ["nodes", "pods"]
  verbs: ["get", "list"]

---
# 5. ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: wanderlust-cluster-reader-binding
subjects:
- kind: ServiceAccount
  name: wanderlust-sa
  namespace: wanderlust
roleRef:
  kind: ClusterRole
  apiGroup: rbac.authorization.k8s.io
  name: wanderlust-cluster-reader
```

```bash
# Bind a user (Azure AD user) to a role
kubectl create rolebinding dev-binding \
  --clusterrole=edit \
  --user=developer@company.com \
  --namespace=wanderlust

# Test permissions
kubectl auth can-i get pods --namespace=wanderlust --as=developer@company.com
kubectl auth can-i delete secrets --namespace=wanderlust --as=developer@company.com
kubectl auth can-i "*" "*"  # Am I cluster-admin?

# View role bindings
kubectl get rolebindings,clusterrolebindings -A | grep wanderlust
```

**Built-in ClusterRoles:**
- `cluster-admin` — full access (use sparingly)
- `admin` — full namespace access
- `edit` — read/write most resources (no RBAC)
- `view` — read-only most resources

## 11.4 Network Policies

By default, all pods can talk to all pods. Network Policies restrict traffic.

```yaml
# netpol.yaml — Zero-trust production policy

# Default deny all ingress and egress in namespace
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: wanderlust
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress

---
# Allow wanderlust app to receive traffic from ingress-nginx only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-to-app
  namespace: wanderlust
spec:
  podSelector:
    matchLabels:
      app: wanderlust
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ingress-nginx
      podSelector:
        matchLabels:
          app.kubernetes.io/name: ingress-nginx
    ports:
    - protocol: TCP
      port: 3000

---
# Allow app to talk to MongoDB
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-app-to-mongo
  namespace: wanderlust
spec:
  podSelector:
    matchLabels:
      app: mongodb
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: wanderlust
    ports:
    - protocol: TCP
      port: 27017

---
# Allow DNS egress (critical — without this, DNS breaks)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: wanderlust
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
```

```bash
kubectl apply -f netpol.yaml
kubectl get networkpolicies -n wanderlust
kubectl describe networkpolicy allow-ingress-to-app -n wanderlust

# Test connectivity
kubectl run test --image=busybox --rm -it --restart=Never -- wget -qO- http://wanderlust:3000
```

## 11.5 TLS/SSL — cert-manager

```bash
# Install cert-manager
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true

# Verify
kubectl get pods -n cert-manager
kubectl get crds | grep cert-manager
```

```yaml
# Production: Use Azure DNS for wildcard certs
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@wanderlust.com
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
    - dns01:
        azureDNS:
          resourceGroupName: rg-wanderlust
          subscriptionID: <sub-id>
          hostedZoneName: wanderlust.com
          environment: AzurePublicCloud
          managedIdentity:
            clientID: <managed-identity-client-id>

---
# Request wildcard certificate
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: wanderlust-wildcard-tls
  namespace: wanderlust
spec:
  secretName: wanderlust-tls
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
  - "wanderlust.com"
  - "*.wanderlust.com"
```

```bash
kubectl describe certificate wanderlust-wildcard-tls -n wanderlust
kubectl describe certificaterequest -n wanderlust
kubectl describe order -n wanderlust
```

## 11.6 Secrets Management — External Secrets Operator

```bash
# Install External Secrets Operator
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets \
  --namespace external-secrets --create-namespace
```

```yaml
# Connect to Azure Key Vault
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: azure-keyvault
  namespace: wanderlust
spec:
  provider:
    azurekv:
      vaultUrl: "https://kv-wanderlust.vault.azure.net"
      authType: ManagedIdentity

---
# Sync secrets from Key Vault to K8s
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: wanderlust-secrets
  namespace: wanderlust
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: azure-keyvault
    kind: SecretStore
  target:
    name: wanderlust-secrets    # K8s secret name
    creationPolicy: Owner
  data:
  - secretKey: MONGO_PASSWORD   # K8s secret key
    remoteRef:
      key: wanderlust-mongo-password  # Azure Key Vault secret name
  - secretKey: JWT_SECRET
    remoteRef:
      key: wanderlust-jwt-secret
```

## 11.7 Autoscaling

### Horizontal Pod Autoscaler (HPA)

```yaml
# hpa.yaml — Scale pods based on CPU/memory
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: wanderlust-hpa
  namespace: wanderlust
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: wanderlust
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70    # Scale up when avg CPU > 70%
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second   # Custom metric via KEDA or Prometheus Adapter
      target:
        type: AverageValue
        averageValue: "100"
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300   # Wait 5 min before scaling down
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60              # Max 10% scale-down per minute
    scaleUp:
      stabilizationWindowSeconds: 0    # Scale up immediately
      policies:
      - type: Percent
        value: 100
        periodSeconds: 60
```

```bash
# Requires metrics-server
kubectl top pods -n wanderlust
kubectl top nodes

kubectl get hpa -n wanderlust -w
kubectl describe hpa wanderlust-hpa -n wanderlust

# Load test
kubectl run load-gen --image=busybox --rm -it --restart=Never -- \
  /bin/sh -c "while true; do wget -q -O- http://wanderlust; done"
```

### Vertical Pod Autoscaler (VPA)

```yaml
# vpa.yaml — Auto-adjust resource requests
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: wanderlust-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: wanderlust
  updatePolicy:
    updateMode: "Off"      # Off=recommend only, Auto=restart+update
  resourcePolicy:
    containerPolicies:
    - containerName: app
      minAllowed:
        cpu: 50m
        memory: 64Mi
      maxAllowed:
        cpu: 2
        memory: 1Gi
```

```bash
kubectl describe vpa wanderlust-vpa
# Check recommendations section
```

### Cluster Autoscaler (AKS)

```bash
# Enable on existing AKS
az aks update \
  --resource-group rg-wanderlust \
  --name aks-wanderlust-prod \
  --enable-cluster-autoscaler \
  --min-count 2 \
  --max-count 10

# View autoscaler status
kubectl get configmap cluster-autoscaler-status -n kube-system -o yaml

# Check why pods are pending (triggers scale-out)
kubectl describe pod <pending-pod> | grep -A5 Events
```

### KEDA — Event-Driven Autoscaling

```bash
helm repo add kedacore https://kedacore.github.io/charts
helm install keda kedacore/keda --namespace keda --create-namespace
```

```yaml
# keda-scaledobject.yaml — Scale on queue length
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: wanderlust-keda
  namespace: wanderlust
spec:
  scaleTargetRef:
    name: wanderlust
  minReplicaCount: 1
  maxReplicaCount: 50
  cooldownPeriod: 300
  triggers:
  - type: azure-servicebus
    metadata:
      queueName: wanderlust-jobs
      namespace: wanderlust-servicebus
      messageCount: "5"           # Scale up per 5 messages
```

## 11.8 Production Interview Questions

**Q: How do you achieve zero-downtime deployments?**
A: Set `maxUnavailable: 0` and `maxSurge: 1` in RollingUpdate strategy. Ensure readiness probes are accurate (pod only marked ready when truly serving traffic). Set `minReadySeconds` to detect flapping. Use PDB to prevent forced disruptions. Pre-warm connections during graceful shutdown (`terminationGracePeriodSeconds`).

**Q: What is the difference between HPA and VPA? Can you use both?**
A: HPA scales the number of pod replicas horizontally based on metrics. VPA scales resource requests/limits vertically. Don't use both on CPU/memory simultaneously — they conflict. Use HPA for scaling pods, VPA in `Off` mode for recommendations, then tune requests manually. KEDA can complement HPA with custom/event metrics.

**Q: How do you implement zero-trust networking in Kubernetes?**
A: Default-deny NetworkPolicy for all ingress/egress per namespace. Explicitly allow only required paths. Use Cilium or Calico for L7 policy. Enable mTLS with Istio service mesh. Use RBAC to control who can manage NetworkPolicies. Audit traffic with Hubble (Cilium) or Kiali (Istio).

**Q: Explain RBAC Role vs ClusterRole.**
A: Role is namespace-scoped (only applies within one namespace). ClusterRole is cluster-wide. Both are bound via RoleBinding (namespace-scoped) or ClusterRoleBinding (cluster-wide). You can bind a ClusterRole with a RoleBinding to restrict it to one namespace — common pattern for reusable roles across namespaces.

---

# PART 12: MONITORING & LOGGING

## 12.1 Prometheus + Grafana Stack

```bash
# Install kube-prometheus-stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kube-prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set grafana.adminPassword=admin123 \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=50Gi

# Access Grafana
kubectl port-forward svc/kube-prometheus-grafana 3000:80 -n monitoring
# Default: admin/admin123
```

```yaml
# ServiceMonitor — tell Prometheus to scrape wanderlust app
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: wanderlust-monitor
  namespace: wanderlust
  labels:
    release: kube-prometheus    # Must match Prometheus selector
spec:
  selector:
    matchLabels:
      app: wanderlust
  endpoints:
  - port: http
    path: /metrics
    interval: 30s
    scrapeTimeout: 10s
```

```yaml
# PrometheusRule — alerting rules
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: wanderlust-alerts
  namespace: wanderlust
  labels:
    release: kube-prometheus
spec:
  groups:
  - name: wanderlust.rules
    rules:
    - alert: WanderlustHighErrorRate
      expr: |
        rate(http_requests_total{app="wanderlust",status=~"5.."}[5m]) > 0.05
      for: 5m
      labels:
        severity: critical
        team: platform
      annotations:
        summary: "High error rate on Wanderlust"
        description: "Error rate is {{ $value | humanizePercentage }}"

    - alert: WanderlustPodCrashLooping
      expr: rate(kube_pod_container_status_restarts_total{namespace="wanderlust"}[15m]) > 0
      for: 1m
      labels:
        severity: critical
    
    - alert: WanderlustHighMemory
      expr: |
        container_memory_working_set_bytes{namespace="wanderlust"}
        / container_spec_memory_limit_bytes{namespace="wanderlust"} > 0.9
      for: 5m
      labels:
        severity: warning
```

```bash
# Useful Prometheus queries
# CPU usage by pod
rate(container_cpu_usage_seconds_total{namespace="wanderlust"}[5m])

# Memory usage
container_memory_working_set_bytes{namespace="wanderlust"}

# HTTP error rate
rate(nginx_ingress_controller_requests{status=~"5.."}[5m])

# Pod restart count
kube_pod_container_status_restarts_total{namespace="wanderlust"}
```

## 12.2 Centralized Logging — EFK/Loki Stack

```bash
# Option A: Loki + Grafana (lightweight, recommended)
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set grafana.enabled=false \    # Use existing Grafana
  --set promtail.enabled=true \
  --set loki.persistence.enabled=true \
  --set loki.persistence.size=50Gi

# Promtail is a DaemonSet that ships node logs to Loki
kubectl get daemonset promtail -n monitoring
```

```yaml
# Option B: Custom Fluent Bit DaemonSet
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluent-bit-config
  namespace: kube-system
data:
  fluent-bit.conf: |
    [SERVICE]
        Flush         5
        Log_Level     info
    [INPUT]
        Name          tail
        Path          /var/log/containers/*.log
        Parser        docker
        Tag           kube.*
        Refresh_Interval 5
    [FILTER]
        Name          kubernetes
        Match         kube.*
        Kube_URL      https://kubernetes.default.svc:443
        Merge_Log     On
    [OUTPUT]
        Name          azure
        Match         *
        Customer_ID   ${WORKSPACE_ID}
        Shared_Key    ${WORKSPACE_KEY}
```

## 12.3 Key Metrics to Monitor

```bash
# Node health
kubectl top nodes
kubectl describe node <node> | grep -A10 "Conditions:"
kubectl describe node <node> | grep -A10 "Allocated resources:"

# Pod health
kubectl top pods -A --sort-by=cpu
kubectl top pods -A --sort-by=memory

# Events (cluster-wide issues)
kubectl get events -A --sort-by='.lastTimestamp' | grep -i warning | tail -30
```

**Production Dashboards to maintain:**
- Cluster overview (node CPU, memory, disk)
- Namespace resource usage
- Pod restart heatmap
- HTTP error rates and latency (P50, P95, P99)
- PVC utilization
- Ingress request rates

## 12.4 Monitoring Interview Questions

**Q: What is a ServiceMonitor in kube-prometheus-stack?**
A: ServiceMonitor is a CRD that tells the Prometheus Operator which Services to scrape for metrics. It uses label selectors to find Services and configures scrape endpoints, intervals, and paths. The Prometheus Operator watches ServiceMonitors and generates Prometheus scrape configs automatically.

**Q: How do you debug a pod that's crashing?**
A: 1) `kubectl describe pod <pod>` — check Events section. 2) `kubectl logs <pod> --previous` — logs before crash. 3) Check exit code and OOMKilled. 4) `kubectl get events` — node-level events. 5) Increase `initialDelaySeconds` if startup probe too aggressive. 6) Check resource limits — OOMKill means memory limit too low.

---

# PART 13: BACKUP & DISASTER RECOVERY

## 13.1 Velero — Cluster Backup

```bash
# Install Velero with Azure Blob Storage
velero install \
  --provider azure \
  --plugins velero/velero-plugin-for-microsoft-azure:v1.7.0 \
  --bucket velero-wanderlust \
  --secret-file ./credentials-velero \
  --backup-location-config resourceGroup=rg-wanderlust,storageAccount=stvelero,subscriptionId=<id> \
  --snapshot-location-config apiTimeout=5m,resourceGroup=rg-wanderlust

# Create backup
velero backup create wanderlust-backup-$(date +%Y%m%d) \
  --include-namespaces wanderlust \
  --wait

# Schedule daily backups
velero schedule create daily-backup \
  --schedule="0 1 * * *" \
  --include-namespaces wanderlust \
  --ttl 720h

# List backups
velero backup get

# Describe backup (check for errors)
velero backup describe wanderlust-backup-20240101 --details

# Restore
velero restore create --from-backup wanderlust-backup-20240101

# Simulate DR: restore to different namespace
velero restore create --from-backup wanderlust-backup-20240101 \
  --namespace-mappings wanderlust:wanderlust-restored
```

## 13.2 etcd Backup

```bash
# For self-managed clusters (not AKS — Azure manages etcd for AKS)
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-$(date +%Y%m%d).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Verify snapshot
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-20240101.db

# Restore
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-20240101.db \
  --data-dir=/var/lib/etcd-restored
```

## 13.3 Lab — Backup and Restore Wanderlust

```bash
# 1. Backup the wanderlust namespace
velero backup create wanderlust-backup-$(date +%Y%m%d%H%M) \
  --include-namespaces wanderlust --wait

# 2. Simulate disaster — delete namespace
kubectl delete namespace wanderlust

# 3. Verify gone
kubectl get all -n wanderlust

# 4. Restore
velero restore create wanderlust-restore-1 \
  --from-backup wanderlust-backup-$(date +%Y%m%d) \
  --wait

# 5. Verify restored
kubectl get all -n wanderlust
kubectl get pvc -n wanderlust
```

---

# PART 14: TAINTS, TOLERATIONS, AFFINITY

## 14.1 Taints and Tolerations

Taints repel pods from nodes. Tolerations allow pods to be scheduled on tainted nodes.

```bash
# Add taint to node
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule
kubectl taint nodes worker-1 maintenance=true:NoExecute   # Evicts existing pods too
kubectl taint nodes worker-1 spot=true:PreferNoSchedule   # Soft repel

# Remove taint
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule-

# View taints
kubectl describe node worker-1 | grep Taints
```

```yaml
# Pod toleration — allows scheduling on tainted node
spec:
  tolerations:
  - key: "dedicated"
    operator: "Equal"       # Equal or Exists
    value: "gpu"
    effect: "NoSchedule"   # NoSchedule, PreferNoSchedule, NoExecute
  - key: "spot"
    operator: "Exists"     # Match any value
    effect: "PreferNoSchedule"
  containers:
  - name: gpu-workload
    image: ...
```

**Effects:**
- `NoSchedule` — new pods without toleration won't be scheduled
- `PreferNoSchedule` — soft NoSchedule, schedule elsewhere if possible
- `NoExecute` — evicts existing pods that don't tolerate the taint

## 14.2 Node Affinity

```yaml
spec:
  affinity:
    nodeAffinity:
      # HARD requirement — pod not scheduled if no matching node
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: kubernetes.io/os
            operator: In
            values: ["linux"]
          - key: node.kubernetes.io/instance-type
            operator: In
            values: ["Standard_D4s_v3", "Standard_D8s_v3"]
      # SOFT preference — try to schedule here
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 80
        preference:
          matchExpressions:
          - key: disktype
            operator: In
            values: ["ssd"]
      - weight: 20
        preference:
          matchExpressions:
          - key: topology.kubernetes.io/zone
            operator: In
            values: ["eastus-1"]
```

## 14.3 Pod Affinity/Anti-Affinity

```yaml
spec:
  affinity:
    # Co-locate wanderlust pods with cache pods (latency optimization)
    podAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: redis-cache
          topologyKey: kubernetes.io/hostname

    # Spread wanderlust pods across different nodes (HA)
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: wanderlust
        topologyKey: kubernetes.io/hostname   # Hard: one per node
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: wanderlust
          topologyKey: topology.kubernetes.io/zone  # Soft: spread zones
```

## 14.4 Interview Questions

**Q: What is the difference between taint/toleration and node affinity?**
A: Taints/tolerations: nodes repel pods unless pods explicitly tolerate the taint (push model — node pushes away pods). Node affinity: pods attract/prefer certain nodes based on node labels (pull model — pod pulls toward nodes). Use taints to dedicate nodes to specific workloads; use affinity to express pod preferences.

**Q: When would you use `NoExecute` vs `NoSchedule` taint?**
A: `NoSchedule` only affects future scheduling — existing pods stay. `NoExecute` additionally evicts existing pods that don't tolerate it. Use `NoExecute` for maintenance (drain equivalent) or emergency isolation. Add toleration with `tolerationSeconds` for graceful eviction delay.

---

# PART 15: COST OPTIMIZATION

## 15.1 Resource Right-Sizing

```bash
# Find pods without resource requests (waste/risk)
kubectl get pods -A -o json | jq -r '
  .items[] |
  select(.spec.containers[].resources.requests == null) |
  "\(.metadata.namespace)/\(.metadata.name)"
'

# VPA recommendations
kubectl describe vpa -A | grep -A5 "Recommendation"

# Check actual vs requested
kubectl top pods -A --sort-by=memory
kubectl get pods -A -o json | jq -r '.items[] | 
  "\(.metadata.name): req=\(.spec.containers[0].resources.requests.memory // "none") 
  limit=\(.spec.containers[0].resources.limits.memory // "none")"'
```

## 15.2 Spot/Preemptible Nodes

```bash
# Add spot node pool to AKS
az aks nodepool add \
  --resource-group rg-wanderlust \
  --cluster-name aks-wanderlust-prod \
  --name spotpool \
  --priority Spot \
  --eviction-policy Delete \
  --spot-max-price -1 \
  --enable-cluster-autoscaler \
  --min-count 0 \
  --max-count 20 \
  --node-taints kubernetes.azure.com/scalesetpriority=spot:NoSchedule \
  --labels kubernetes.azure.com/scalesetpriority=spot

# Tolerate spot taint for non-critical workloads
spec:
  tolerations:
  - key: "kubernetes.azure.com/scalesetpriority"
    operator: "Equal"
    value: "spot"
    effect: "NoSchedule"
```

## 15.3 Cost Tools

```bash
# Kubecost (open source)
helm install kubecost cost-analyzer \
  --repo https://kubecost.github.io/cost-analyzer/ \
  --namespace kubecost --create-namespace

kubectl port-forward svc/kubecost-cost-analyzer 9090 -n kubecost

# Goldilocks — VPA-based right-sizing UI
helm install goldilocks fairwinds-stable/goldilocks \
  --namespace goldilocks --create-namespace
kubectl label namespace wanderlust goldilocks.fairwinds.com/enabled=true
```

---

# PART 16: TROUBLESHOOTING GUIDE

## 16.1 Pod Troubleshooting Decision Tree

```
Pod not running?
├── kubectl get pod → Status?
│   ├── Pending
│   │   ├── kubectl describe pod → Events?
│   │   │   ├── Insufficient cpu/memory → Scale nodes or reduce requests
│   │   │   ├── No nodes available → Check taints/tolerations/affinity
│   │   │   └── PVC not bound → Check StorageClass, PV availability
│   ├── ImagePullBackOff / ErrImagePull
│   │   ├── Check image name/tag spelling
│   │   ├── Check registry credentials (imagePullSecrets)
│   │   └── Check network access to registry
│   ├── CrashLoopBackOff
│   │   ├── kubectl logs <pod> --previous
│   │   ├── Check exit code (kubectl describe pod)
│   │   │   ├── 137 = OOMKilled → increase memory limit
│   │   │   ├── 1 = app error → check app logs
│   │   │   └── 126/127 = cmd not found → check command/entrypoint
│   │   └── Reduce initialDelaySeconds if probe too aggressive
│   └── Running but not accessible?
│       ├── kubectl get endpoints <svc> → Empty? → Label selector mismatch
│       ├── kubectl exec -it <pod> -- curl localhost:<port> → App responding?
│       └── Check NetworkPolicy blocking traffic
```

## 16.2 Common Issues and Fixes

```bash
# Issue: Pod stuck in Terminating
kubectl delete pod <pod> --force --grace-period=0

# Issue: Namespace stuck in Terminating
kubectl get namespace wanderlust -o json | \
  jq '.spec.finalizers = []' | \
  kubectl replace --raw /api/v1/namespaces/wanderlust/finalize -f -

# Issue: Node NotReady
kubectl describe node <node> | grep -A10 Conditions
kubectl get pods -n kube-system | grep <node-name>
# Check: disk pressure, memory pressure, PID pressure
ssh <node>
journalctl -u kubelet --no-pager -n 100
systemctl status kubelet

# Issue: DNS not resolving
kubectl run debug --image=busybox --rm -it --restart=Never -- nslookup kubernetes.default
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns

# Issue: Can't connect to Service
# Step 1: Check endpoints
kubectl get endpoints wanderlust
# Step 2: Check selector match
kubectl get svc wanderlust -o jsonpath='{.spec.selector}'
kubectl get pods --show-labels | grep wanderlust
# Step 3: Direct pod test
kubectl exec -it <pod> -- curl http://<pod-ip>:3000

# Issue: Ingress 502/504
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx
kubectl describe ingress wanderlust-ingress
# Check backend service health

# Issue: PVC Pending
kubectl describe pvc wanderlust-pvc
kubectl get storageclass
# Check if StorageClass exists and has provisioner

# Issue: OOMKilled
kubectl describe pod <pod> | grep -A5 "Last State"
# Increase memory limit
kubectl set resources deployment wanderlust --limits=memory=512Mi

# Issue: etcd slow (self-managed)
ETCDCTL_API=3 etcdctl endpoint status --cluster -w table
ETCDCTL_API=3 etcdctl defrag --cluster  # Defragment
```

## 16.3 Essential Debug Commands

```bash
# Debug pod — run a debug container
kubectl debug -it <pod> --image=busybox --target=app

# Ephemeral container (K8s 1.23+)
kubectl debug -it <pod> --image=nicolaka/netshoot --share-processes

# Network debug from inside cluster
kubectl run netdebug --image=nicolaka/netshoot --rm -it --restart=Never -- bash
# Inside: ping, curl, nslookup, traceroute, tcpdump all available

# View actual resource usage vs limits
kubectl top pods -n wanderlust --containers

# API server audit
kubectl get events -n wanderlust --sort-by='.lastTimestamp' | tail -50

# Check admission webhook issues
kubectl get validatingwebhookconfigurations
kubectl get mutatingwebhookconfigurations

# Port forward for direct access
kubectl port-forward svc/wanderlust 8080:80 -n wanderlust
kubectl port-forward pod/wanderlust-xxx 8080:3000 -n wanderlust
```

## 16.4 Troubleshooting Interview Questions

**Q: A pod is in CrashLoopBackOff. How do you debug it?**
A: 1) `kubectl logs <pod> --previous` for last crash logs. 2) `kubectl describe pod <pod>` for exit code — 137=OOM, 1=app error. 3) Check readiness/liveness probe config — too aggressive triggers restarts. 4) Check startup command/args. 5) `kubectl exec` if pod briefly runs. 6) Check environment variables and secrets mounted correctly.

**Q: How do you debug network connectivity between two pods?**
A: 1) Verify pods are Running and have IPs. 2) `kubectl get endpoints <service>` — check endpoints exist. 3) `kubectl exec -it <pod> -- curl http://<svc>:<port>` from source pod. 4) Check NetworkPolicy — `kubectl get netpol` — default-deny could block. 5) Try with pod IPs directly to isolate Service vs pod issue. 6) Run `nicolaka/netshoot` debug pod for tcpdump.
# PART 17: CI/CD WITH GITHUB ACTIONS

## 17.1 CI/CD Pipeline Architecture

```
Developer pushes code
        ↓
GitHub Actions triggered
        ↓
1. Build & Test (unit tests, lint)
        ↓
2. Docker Build & Push to ACR
        ↓
3. Update Kubernetes manifests (image tag)
        ↓
4. kubectl apply OR ArgoCD sync
        ↓
5. Smoke test / health check
        ↓
6. Notify Slack/Teams
```

## 17.2 Docker Build & Push Pipeline

```yaml
# .github/workflows/ci.yml
name: CI — Build and Push

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: myregistry.azurecr.io
  IMAGE_NAME: wanderlust-travel

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write    # For OIDC auth
    
    steps:
    - name: Checkout
      uses: actions/checkout@v4

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: Azure Login (OIDC — no stored secrets)
      uses: azure/login@v1
      with:
        client-id: ${{ secrets.AZURE_CLIENT_ID }}
        tenant-id: ${{ secrets.AZURE_TENANT_ID }}
        subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

    - name: Login to ACR
      run: az acr login --name myregistry

    - name: Extract metadata
      id: meta
      uses: docker/metadata-action@v5
      with:
        images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
        tags: |
          type=ref,event=branch
          type=semver,pattern={{version}}
          type=sha,prefix=,suffix=,format=short
          type=raw,value=latest,enable={{is_default_branch}}

    - name: Run tests
      run: |
        docker build --target test -t wanderlust-test .
        docker run --rm wanderlust-test npm test

    - name: Security scan (Trivy)
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
        format: table
        exit-code: 1          # Fail on HIGH/CRITICAL CVEs
        severity: HIGH,CRITICAL

    - name: Build and Push
      uses: docker/build-push-action@v5
      with:
        context: .
        push: ${{ github.ref == 'refs/heads/main' }}
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
        platforms: linux/amd64,linux/arm64

    outputs:
      image-tag: ${{ github.sha }}
```

## 17.3 CD Pipeline — Deploy to AKS

```yaml
# .github/workflows/cd.yml
name: CD — Deploy to AKS

on:
  workflow_run:
    workflows: ["CI — Build and Push"]
    types: [completed]
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    environment: production    # Requires manual approval in GitHub

    steps:
    - name: Checkout
      uses: actions/checkout@v4

    - name: Azure Login
      uses: azure/login@v1
      with:
        client-id: ${{ secrets.AZURE_CLIENT_ID }}
        tenant-id: ${{ secrets.AZURE_TENANT_ID }}
        subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

    - name: Get AKS credentials
      uses: azure/aks-set-context@v3
      with:
        resource-group: rg-wanderlust
        cluster-name: aks-wanderlust-prod

    - name: Update image tag
      run: |
        kubectl set image deployment/wanderlust \
          app=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }} \
          -n wanderlust
        kubectl annotate deployment wanderlust \
          kubernetes.io/change-cause="GitHub Actions deploy SHA:${{ github.sha }}" \
          --overwrite -n wanderlust

    - name: Wait for rollout
      run: kubectl rollout status deployment/wanderlust -n wanderlust --timeout=300s

    - name: Smoke test
      run: |
        INGRESS_IP=$(kubectl get svc -n ingress-nginx ingress-nginx-controller \
          -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
        curl -sf http://$INGRESS_IP/health || exit 1

    - name: Rollback on failure
      if: failure()
      run: |
        kubectl rollout undo deployment/wanderlust -n wanderlust
        echo "::error::Deployment failed, rolled back"

    - name: Notify Slack
      if: always()
      uses: slackapi/slack-github-action@v1.24.0
      with:
        payload: |
          {
            "text": "Deploy ${{ job.status }}: wanderlust @ ${{ github.sha }}"
          }
      env:
        SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

## 17.4 Kustomize-based GitOps CD

```yaml
# .github/workflows/gitops-cd.yml
name: CD — GitOps Update

on:
  workflow_run:
    workflows: ["CI — Build and Push"]
    types: [completed]
    branches: [main]

jobs:
  update-manifest:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout GitOps repo
      uses: actions/checkout@v4
      with:
        repository: myorg/wanderlust-gitops
        token: ${{ secrets.GITOPS_PAT }}

    - name: Update image tag in Kustomize overlay
      run: |
        cd overlays/prod
        kustomize edit set image \
          kunalnagarkoti/wanderlust-travel=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}

    - name: Commit and push
      run: |
        git config user.email "ci@wanderlust.com"
        git config user.name "GitHub Actions"
        git add .
        git commit -m "chore: update wanderlust to ${{ github.sha }}"
        git push
    # ArgoCD auto-detects the change and syncs
```

---

# PART 18: GITOPS & ARGOCD

## 18.1 GitOps Principles

```
1. Declarative: Everything defined as code in Git
2. Versioned: Git history = audit trail + rollback
3. Automated: Changes applied automatically on Git push
4. Reconciled: Operator continuously ensures cluster matches Git
```

## 18.2 ArgoCD Setup

```bash
# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for pods
kubectl wait --for=condition=available deployment -l app.kubernetes.io/name=argocd-server \
  -n argocd --timeout=120s

# Access UI
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Get initial password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d

# Login via CLI
argocd login localhost:8080 --username admin --password <password> --insecure
```

## 18.3 ArgoCD Application

```yaml
# argocd-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: wanderlust
  namespace: argocd
  finalizers:
  - resources-finalizer.argocd.argoproj.io    # Cascade delete
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/wanderlust-gitops
    targetRevision: main
    path: overlays/prod                        # Kustomize overlay
  destination:
    server: https://kubernetes.default.svc
    namespace: wanderlust
  syncPolicy:
    automated:
      prune: true         # Remove resources deleted from Git
      selfHeal: true      # Revert manual changes to cluster
      allowEmpty: false
    syncOptions:
    - CreateNamespace=true
    - PrunePropagationPolicy=foreground
    - RespectIgnoreDifferences=true
    retry:
      limit: 3
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
  ignoreDifferences:
  - group: apps
    kind: Deployment
    jsonPointers:
    - /spec/replicas   # Ignore HPA-managed replica count
```

```bash
# ArgoCD CLI operations
argocd app list
argocd app get wanderlust
argocd app sync wanderlust
argocd app sync wanderlust --force    # Hard reset to Git state
argocd app rollback wanderlust 5     # Roll back to revision 5
argocd app history wanderlust

# Create app via CLI
argocd app create wanderlust \
  --repo https://github.com/myorg/wanderlust-gitops \
  --path overlays/prod \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace wanderlust \
  --sync-policy automated
```

## 18.4 ArgoCD RBAC and Projects

```yaml
# ArgoCD Project — restrict what can be deployed where
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: wanderlust-project
  namespace: argocd
spec:
  description: Wanderlust Travel App
  sourceRepos:
  - "https://github.com/myorg/wanderlust-gitops"
  destinations:
  - namespace: wanderlust
    server: https://kubernetes.default.svc
  clusterResourceWhitelist:
  - group: ""
    kind: Namespace
  namespaceResourceBlacklist:
  - group: ""
    kind: ResourceQuota      # Don't allow apps to set their own quotas
  roles:
  - name: developer
    policies:
    - p, proj:wanderlust-project:developer, applications, get, wanderlust/*, allow
    - p, proj:wanderlust-project:developer, applications, sync, wanderlust/*, allow
```

## 18.5 GitOps Interview Questions

**Q: What is GitOps and how does ArgoCD implement it?**
A: GitOps uses Git as the single source of truth for infrastructure and app config. ArgoCD implements it by continuously polling a Git repo for the desired state and reconciling the cluster to match. Any drift (manual `kubectl` changes) is detected and reverted with `selfHeal: true`. Git history provides full audit trail and any `git revert` is a cluster rollback.

**Q: How do you handle secrets in GitOps?**
A: Never store plaintext secrets in Git. Options: 1) Sealed Secrets (encrypt in Git, decrypt in cluster), 2) External Secrets Operator (store in Key Vault/Secrets Manager, reference in Git), 3) ArgoCD Vault Plugin (inject at sync time). ESO is the production standard — secrets live in Azure Key Vault, only references in Git.

---

# PART 19: TERRAFORM + AKS

## 19.1 AKS with Terraform

```hcl
# main.tf
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.80"
    }
  }
  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "sttfstatewanderlust"
    container_name       = "tfstate"
    key                  = "aks-wanderlust.tfstate"
  }
}

provider "azurerm" {
  features {}
}

# variables.tf
variable "environment" {
  default = "production"
}
variable "location" {
  default = "eastus"
}
variable "kubernetes_version" {
  default = "1.29.0"
}

# Resource Group
resource "azurerm_resource_group" "wanderlust" {
  name     = "rg-wanderlust-${var.environment}"
  location = var.location
}

# AKS Cluster
resource "azurerm_kubernetes_cluster" "wanderlust" {
  name                = "aks-wanderlust-${var.environment}"
  location            = azurerm_resource_group.wanderlust.location
  resource_group_name = azurerm_resource_group.wanderlust.name
  dns_prefix          = "wanderlust-${var.environment}"
  kubernetes_version  = var.kubernetes_version
  sku_tier            = "Standard"    # SLA

  default_node_pool {
    name                = "system"
    node_count          = 2
    vm_size             = "Standard_D4s_v3"
    type                = "VirtualMachineScaleSets"
    enable_auto_scaling = true
    min_count           = 2
    max_count           = 5
    os_disk_size_gb     = 128
    os_disk_type        = "Managed"
    only_critical_addons_enabled = true   # System pool: system workloads only
    zones               = ["1", "2", "3"]
  }

  identity {
    type = "SystemAssigned"
  }

  network_profile {
    network_plugin    = "azure"
    network_policy    = "calico"
    load_balancer_sku = "standard"
    outbound_type     = "loadBalancer"
  }

  oms_agent {
    log_analytics_workspace_id = azurerm_log_analytics_workspace.wanderlust.id
  }

  key_vault_secrets_provider {
    secret_rotation_enabled = true
  }

  lifecycle {
    ignore_changes = [default_node_pool[0].node_count]
  }

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

# User node pool
resource "azurerm_kubernetes_cluster_node_pool" "app" {
  name                  = "apppool"
  kubernetes_cluster_id = azurerm_kubernetes_cluster.wanderlust.id
  vm_size               = "Standard_D4s_v3"
  enable_auto_scaling   = true
  min_count             = 2
  max_count             = 20
  zones                 = ["1", "2", "3"]
  mode                  = "User"

  node_labels = {
    workload    = "app"
    environment = var.environment
  }

  node_taints = ["workload=app:NoSchedule"]
}

# Log Analytics
resource "azurerm_log_analytics_workspace" "wanderlust" {
  name                = "law-wanderlust-${var.environment}"
  location            = azurerm_resource_group.wanderlust.location
  resource_group_name = azurerm_resource_group.wanderlust.name
  sku                 = "PerGB2018"
  retention_in_days   = 30
}

# ACR
resource "azurerm_container_registry" "wanderlust" {
  name                = "acrwanderlust${var.environment}"
  resource_group_name = azurerm_resource_group.wanderlust.name
  location            = azurerm_resource_group.wanderlust.location
  sku                 = "Premium"
  admin_enabled       = false
  georeplications {
    location = "westus"
  }
}

# ACR pull permission for AKS
resource "azurerm_role_assignment" "aks_acr_pull" {
  scope                = azurerm_container_registry.wanderlust.id
  role_definition_name = "AcrPull"
  principal_id         = azurerm_kubernetes_cluster.wanderlust.kubelet_identity[0].object_id
}

# outputs.tf
output "kube_config" {
  value     = azurerm_kubernetes_cluster.wanderlust.kube_config_raw
  sensitive = true
}
output "cluster_name" {
  value = azurerm_kubernetes_cluster.wanderlust.name
}
```

```bash
terraform init
terraform plan -out=tfplan
terraform apply tfplan

# Get kubeconfig
terraform output -raw kube_config > ~/.kube/config

# Destroy
terraform destroy
```

---

# PART 20: CRDs, OPERATORS, SERVICE MESH

## 20.1 Custom Resource Definitions (CRDs)

```yaml
# crd.yaml — Custom resource for WanderlustApp
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: wanderlustapps.travel.io
spec:
  group: travel.io
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            required: ["replicas", "version"]
            properties:
              replicas:
                type: integer
                minimum: 1
                maximum: 100
              version:
                type: string
              environment:
                type: string
                enum: ["dev", "staging", "production"]
          status:
            type: object
            properties:
              availableReplicas:
                type: integer
              phase:
                type: string
  scope: Namespaced
  names:
    plural: wanderlustapps
    singular: wanderlustapp
    kind: WanderlustApp
    shortNames:
    - wapp
```

```yaml
# Custom resource instance
apiVersion: travel.io/v1
kind: WanderlustApp
metadata:
  name: wanderlust-prod
  namespace: wanderlust
spec:
  replicas: 5
  version: "6"
  environment: production
```

```bash
kubectl apply -f crd.yaml
kubectl get crds
kubectl get wanderlustapps -A
kubectl get wapp  # short name
```

## 20.2 Operator Pattern

An Operator = CRD + Controller that watches the CRD and manages Kubernetes resources.

```
WanderlustApp CR created
        ↓
Operator controller detects (watches CRD)
        ↓
Creates: Deployment, Service, HPA, PDB, Ingress
        ↓
Monitors status, reconciles drift
        ↓
Updates WanderlustApp.status
```

```bash
# Build operator with operator-sdk
operator-sdk init --domain travel.io --repo github.com/myorg/wanderlust-operator
operator-sdk create api --group travel --version v1 --kind WanderlustApp --resource --controller

# Popular production operators
kubectl get pods -n cert-manager           # cert-manager operator
kubectl get pods -n monitoring             # Prometheus Operator
kubectl get pods -n external-secrets       # External Secrets Operator

# Install a community operator via OLM
kubectl create -f https://operatorhub.io/install/mongodb.yaml
kubectl get csv -n operators
```

## 20.3 Service Mesh — Istio Basics

```bash
# Install Istio
curl -L https://istio.io/downloadIstio | sh -
istioctl install --set profile=production -y

# Enable sidecar injection for namespace
kubectl label namespace wanderlust istio-injection=enabled

# Verify
kubectl get pods -n wanderlust    # Should show 2/2 (app + envoy proxy)
kubectl describe pod wanderlust-xxx | grep "istio-proxy"
```

```yaml
# Virtual Service — traffic routing
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: wanderlust
  namespace: wanderlust
spec:
  hosts:
  - wanderlust
  http:
  - match:
    - headers:
        x-canary:
          exact: "true"
    route:
    - destination:
        host: wanderlust-v7
        port:
          number: 80
  - route:
    - destination:
        host: wanderlust-v6
        port:
          number: 80
      weight: 90
    - destination:
        host: wanderlust-v7
        port:
          number: 80
      weight: 10   # 10% canary traffic

---
# Destination Rule — circuit breaking, load balancing
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: wanderlust
  namespace: wanderlust
spec:
  host: wanderlust
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        http2MaxRequests: 100
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 30s   # Circuit breaker
```

```yaml
# PeerAuthentication — enforce mTLS
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: wanderlust
spec:
  mtls:
    mode: STRICT    # All traffic must be mTLS
```

```bash
# Istio observability
istioctl dashboard kiali    # Service mesh topology
istioctl dashboard grafana  # Istio metrics
istioctl dashboard jaeger   # Distributed tracing

# Traffic analysis
kubectl exec -it <pod> -c istio-proxy -- pilot-agent request GET stats | grep upstream
istioctl analyze -n wanderlust  # Check for misconfigurations
```

## 20.4 Security Hardening

```yaml
# Security Context — pod level
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1001
    runAsGroup: 1001
    fsGroup: 1001
    seccompProfile:
      type: RuntimeDefault

  containers:
  - name: app
    image: kunalnagarkoti/wanderlust-travel:6
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true       # Immutable container FS
      capabilities:
        drop: ["ALL"]                    # Drop all Linux capabilities
        add: ["NET_BIND_SERVICE"]        # Add only what's needed
    volumeMounts:
    - name: tmp
      mountPath: /tmp                   # writable temp dir
    - name: cache
      mountPath: /app/.cache

  volumes:
  - name: tmp
    emptyDir: {}
  - name: cache
    emptyDir: {}
```

```yaml
# OPA Gatekeeper — policy enforcement
# Require all containers to have resource limits
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredResources
metadata:
  name: require-resource-limits
spec:
  match:
    kinds:
    - apiGroups: ["apps"]
      kinds: ["Deployment"]
    excludedNamespaces: ["kube-system"]
  parameters:
    limits: ["cpu", "memory"]
    requests: ["cpu", "memory"]
```

```bash
# Install OPA Gatekeeper
helm install gatekeeper gatekeeper/gatekeeper \
  --namespace gatekeeper-system --create-namespace

# Falco — runtime security (detects unexpected behavior)
helm install falco falcosecurity/falco \
  --namespace falco --create-namespace \
  --set falco.grpc.enabled=true \
  --set falco.grpcOutput.enabled=true

# Check pod security admission
kubectl label namespace wanderlust \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/warn=baseline
```

---

# PART 21: COMPLETE WANDERLUST PRODUCTION LABS

## Lab 1: Full Production Deployment

```bash
# 1. Create namespace and RBAC
kubectl create namespace wanderlust
kubectl apply -f rbac.yaml

# 2. Create secrets (from Azure Key Vault in prod)
kubectl create secret generic wanderlust-secrets \
  --from-literal=MONGO_PASSWORD=secretpassword \
  --from-literal=JWT_SECRET=jwtsecretkey123 \
  -n wanderlust

# 3. Create ConfigMap
kubectl create configmap wanderlust-config \
  --from-literal=NODE_ENV=production \
  --from-literal=PORT=3000 \
  --from-literal=LOG_LEVEL=info \
  -n wanderlust

# 4. Create PVC for uploads
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: wanderlust-uploads
  namespace: wanderlust
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 10Gi
EOF

# 5. Deploy the app
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wanderlust
  namespace: wanderlust
  annotations:
    kubernetes.io/change-cause: "Initial production deployment v6"
spec:
  replicas: 3
  selector:
    matchLabels:
      app: wanderlust
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: wanderlust
        version: "6"
    spec:
      serviceAccountName: wanderlust-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001
      containers:
      - name: app
        image: kunalnagarkoti/wanderlust-travel:6
        ports:
        - containerPort: 3000
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        envFrom:
        - configMapRef:
            name: wanderlust-config
        - secretRef:
            name: wanderlust-secrets
        volumeMounts:
        - name: uploads
          mountPath: /app/public/uploads
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
      volumes:
      - name: uploads
        persistentVolumeClaim:
          claimName: wanderlust-uploads
EOF

# 6. Expose with Service
kubectl expose deployment wanderlust \
  --port=80 --target-port=3000 \
  --type=ClusterIP --name=wanderlust \
  -n wanderlust

# 7. Apply PDB
cat <<EOF | kubectl apply -f -
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: wanderlust-pdb
  namespace: wanderlust
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: wanderlust
EOF

# 8. Apply HPA
cat <<EOF | kubectl apply -f -
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: wanderlust-hpa
  namespace: wanderlust
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: wanderlust
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
EOF

# 9. Verify everything
kubectl get all -n wanderlust
kubectl rollout status deployment/wanderlust -n wanderlust
```

## Lab 2: Scale and Load Test

```bash
# Check current replicas
kubectl get hpa -n wanderlust -w &

# Generate load
kubectl run load-gen \
  --image=busybox \
  --restart=Never \
  --rm -it \
  -n wanderlust \
  -- /bin/sh -c "while true; do wget -q -O- http://wanderlust; done"

# Watch HPA scale up
kubectl get hpa wanderlust-hpa -n wanderlust -w

# Manual scale
kubectl scale deployment wanderlust --replicas=10 -n wanderlust
kubectl rollout status deployment/wanderlust -n wanderlust
```

## Lab 3: Rolling Update and Rollback

```bash
# Simulate update (use same image, different annotation)
kubectl set image deployment/wanderlust app=kunalnagarkoti/wanderlust-travel:6 -n wanderlust
kubectl annotate deployment wanderlust \
  kubernetes.io/change-cause="v6 - performance improvements" \
  --overwrite -n wanderlust

# Watch rolling update
kubectl rollout status deployment/wanderlust -n wanderlust
kubectl get pods -n wanderlust -w

# View history
kubectl rollout history deployment/wanderlust -n wanderlust

# Rollback
kubectl rollout undo deployment/wanderlust -n wanderlust
kubectl rollout status deployment/wanderlust -n wanderlust
```

## Lab 4: Simulate Node Failure and Recovery

```bash
# Identify a node running wanderlust pods
kubectl get pods -n wanderlust -o wide

# Cordon node (stop new pods scheduling)
kubectl cordon <node-name>

# Drain node (evict pods)
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

# Observe pods reschedule to other nodes
kubectl get pods -n wanderlust -o wide -w

# Restore node
kubectl uncordon <node-name>
```

## Lab 5: Debug a Broken Deployment

```bash
# Break the deployment intentionally
kubectl set image deployment/wanderlust app=nginx:latest -n wanderlust
# App will now 404 on /health probe → readiness fails → old pods stay

# Observe the problem
kubectl get pods -n wanderlust
kubectl rollout status deployment/wanderlust -n wanderlust
kubectl describe pod $(kubectl get pods -n wanderlust -l app=wanderlust -o name | head -1) -n wanderlust

# Check events
kubectl get events -n wanderlust --sort-by='.lastTimestamp' | tail -20

# Fix by rollback
kubectl rollout undo deployment/wanderlust -n wanderlust
kubectl rollout status deployment/wanderlust -n wanderlust
```

---

# PART 22: COMPREHENSIVE INTERVIEW PREP

## Architecture & Core Concepts

**Q: Explain the Kubernetes control loop / reconciliation loop.**
A: Each controller watches the API server for its resource type. It compares desired state (spec) with actual state (status). If they differ, it takes action to reconcile them. This is idempotent — it will keep retrying until desired == actual. Example: Deployment controller sees desired=3 replicas, actual=2, creates 1 more pod.

**Q: What happens when you delete a pod managed by a Deployment?**
A: The ReplicaSet controller (watching pod count) immediately detects one fewer pod than desired. It creates a replacement pod. The deleted pod goes through graceful termination (SIGTERM → terminationGracePeriodSeconds → SIGKILL). The new pod starts in parallel.

**Q: How does kube-proxy implement Services?**
A: kube-proxy watches Services and Endpoints. In iptables mode: creates PREROUTING/OUTPUT rules that DNAT traffic to ClusterIP → random backend pod IP. In IPVS mode: uses Linux virtual server for better performance at scale. In Cilium mode: eBPF programs replace kube-proxy entirely.

**Q: What is the difference between `kubectl apply` and `kubectl create`?**
A: `create` fails if resource already exists. `apply` creates if not exists, updates if exists (merge patch). `apply` stores the applied config in an annotation (`kubectl.kubernetes.io/last-applied-configuration`) for 3-way merge. Always use `apply` in CI/CD pipelines.

**Q: What is a finalizer in Kubernetes?**
A: Finalizer is metadata on a resource that prevents deletion until cleanup is done. When you `kubectl delete` a resource with finalizers, it gets a `deletionTimestamp` but stays until all finalizers are removed. Controllers watch for `deletionTimestamp`, perform cleanup, then remove their finalizer. Use case: PV finalizer prevents deletion before volumes are unmounted.

**Q: Explain Pod scheduling process end-to-end.**
A: 1) Pod created → stored in etcd as Pending. 2) Scheduler watches for unscheduled pods. 3) Filtering: eliminates nodes that don't meet pod requirements (resources, taints, affinity, node selector). 4) Scoring: ranks remaining nodes (resource utilization, affinity weights, spread). 5) Scheduler patches pod with `nodeName`. 6) Kubelet on that node pulls image, starts container.

## Networking

**Q: How does DNS work in Kubernetes?**
A: CoreDNS runs as a Deployment in `kube-system`. Every pod's `/etc/resolv.conf` points to CoreDNS ClusterIP. Each Service gets `<svc>.<ns>.svc.cluster.local` DNS record. Pods can use short names within same namespace: `wanderlust` → CoreDNS resolves to ClusterIP. Headless Services return pod IPs directly.

**Q: What is the difference between Ingress and Gateway API?**
A: Ingress is the legacy HTTP routing standard — limited to HTTP/S, host/path routing. Gateway API is the successor — more expressive, supports HTTP/TCP/TLS routes, multi-tenancy (separate HTTPRoute from GatewayClass), portable across providers. Gateway API is in GA for HTTP in K8s 1.24+. Most new deployments should prefer Gateway API.

## Storage

**Q: What is CSI (Container Storage Interface)?**
A: CSI is a standard interface between container orchestrators (K8s) and storage providers (Azure Disk, AWS EBS, NFS). Storage vendors write CSI drivers instead of in-tree K8s code. K8s ships with CSI sidecars (external-provisioner, external-attacher) that handle the K8s side. Enables storage features: volume snapshots, volume expansion, topology-aware provisioning.

## Security

**Q: What is Pod Security Admission (PSA)?**
A: PSA replaced PodSecurityPolicy in K8s 1.25. It enforces three built-in profiles per namespace: `privileged` (no restrictions), `baseline` (minimal security — blocks privileged containers, host namespaces), `restricted` (strong security — requires non-root, read-only FS, no capabilities). Set via namespace labels: `pod-security.kubernetes.io/enforce=restricted`.

**Q: How do you prevent a container from running as root?**
A: 1) Set `securityContext.runAsNonRoot: true` and `runAsUser: 1001` in pod spec. 2) Set in Dockerfile: `USER 1001`. 3) Enforce via PSA with `restricted` profile. 4) OPA Gatekeeper policy. 5) Container runtime (gVisor, Kata containers) for stronger isolation.

## Production Operations

**Q: How do you perform a zero-downtime cluster upgrade on AKS?**
A: 1) Check upgrade path: `az aks get-upgrades`. 2) Upgrade control plane first: `az aks upgrade --kubernetes-version`. 3) AKS upgrades nodes in batches: cordons node, drains pods (respects PDB), upgrades OS+kubelet, uncordons. 4) PDB ensures minAvailable pods stay running. 5) maxSurge on node pool controls how many extra nodes AKS provisions during upgrade.

**Q: How do you handle database migrations in Kubernetes?**
A: Use Init Containers or pre-upgrade Jobs. Init Container approach: migration runs before app container starts, ensures DB schema is ready. Job approach: deploy migration Job, wait for completion, then deploy new app version. Use `kubectl rollout pause` to hold deployment while migration runs. Store migration state in DB to make idempotent.

**Q: What is the difference between Deployment rollback and ArgoCD rollback?**
A: `kubectl rollout undo` reverts the K8s Deployment to previous ReplicaSet — but this doesn't update Git. Next ArgoCD sync will push Git state back (overriding your rollback). Always rollback via Git (revert the commit) so Git stays the source of truth. ArgoCD rollback rolls back the application to a previous synced Git state.

## Advanced

**Q: What is a service mesh and when do you need one?**
A: Service mesh (Istio, Linkerd, Cilium) adds a sidecar proxy to every pod and provides: mTLS between all services (zero-trust), circuit breaking, retries, timeouts, traffic splitting (canary), distributed tracing, rich telemetry. You need it when: you have 10+ microservices, need mTLS without code changes, want canary releases at service level, or need distributed tracing.

**Q: What are CRDs and Operators? Give an example.**
A: CRD extends K8s API with custom resources. Operator = CRD + controller that manages real-world state. Example: cert-manager defines `Certificate` CRD. Its controller watches Certificate objects, talks to Let's Encrypt ACME API, stores TLS cert as K8s Secret, auto-renews before expiry. The operator encodes the operational knowledge of managing TLS certs.

**Q: How does Cluster Autoscaler decide to scale out vs in?**
A: Scale out: a pod is Pending because no node has enough resources. CA simulates scheduling on existing node types — if none work, adds a node. Scale in: a node's pods can all fit on other nodes AND the node has been underutilized (< 50%) for `scale-down-delay-after-add` (10 min default). CA won't scale in if it would violate PDB or if pods have `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` annotation.

---

# QUICK REFERENCE CHEAT SHEET

## Must-Know kubectl Commands

```bash
# Contexts
kubectl config get-contexts && kubectl config use-context <name>

# Resources
kubectl get all -n <ns>
kubectl get events -n <ns> --sort-by='.lastTimestamp'
kubectl top pods -A --sort-by=cpu

# Describe / Logs
kubectl describe pod/deploy/svc <name> -n <ns>
kubectl logs <pod> -c <container> -f --previous
kubectl logs -l app=wanderlust --all-containers -f

# Exec
kubectl exec -it <pod> -- /bin/sh
kubectl exec -it <pod> -c <container> -- bash

# Copy
kubectl cp <pod>:/app/logs/app.log ./app.log -c app

# Apply / Delete
kubectl apply -f <file> --dry-run=client   # Preview changes
kubectl diff -f <file>                     # Diff vs cluster
kubectl delete -f <file>
kubectl apply -k <overlay-dir>

# Rollout
kubectl rollout status deploy/<name>
kubectl rollout history deploy/<name>
kubectl rollout undo deploy/<name>

# Scale
kubectl scale deploy/<name> --replicas=5
kubectl autoscale deploy/<name> --min=3 --max=10 --cpu-percent=70

# Port forward
kubectl port-forward svc/<name> 8080:80

# Labels / Annotations
kubectl label pod <name> env=prod
kubectl annotate deploy <name> kubernetes.io/change-cause="v2 release"

# Auth
kubectl auth can-i <verb> <resource> --as=<user>

# Debug
kubectl run debug --image=busybox --rm -it --restart=Never -- sh
kubectl debug <pod> -it --image=busybox --copy-to=debug-pod
```

## YAML Skeleton Templates

```yaml
# Pod
apiVersion: v1
kind: Pod
metadata:
  name: X
  namespace: X
  labels: {}
spec:
  containers:
  - name: X
    image: X
    ports: []
    resources: {}
    env: []

# Deployment (production)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: X
spec:
  replicas: 3
  selector:
    matchLabels:
      app: X
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: X
    spec:
      containers:
      - name: X
        image: X
        resources:
          requests: {memory: 128Mi, cpu: 100m}
          limits: {memory: 256Mi, cpu: 500m}

# Service (ClusterIP)
apiVersion: v1
kind: Service
metadata:
  name: X
spec:
  selector:
    app: X
  ports:
  - port: 80
    targetPort: 3000

# HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: X
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: X
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

## Production Deployment Checklist

```
✅ Resources requests and limits set on all containers
✅ Liveness and readiness probes configured
✅ Startup probe for slow-starting apps
✅ minReadySeconds set (prevent flapping)
✅ PodDisruptionBudget applied
✅ HPA configured
✅ Anti-affinity for spreading across nodes/zones
✅ Non-root user in securityContext
✅ readOnlyRootFilesystem: true (add emptyDir for writable paths)
✅ Secrets from external store (not hardcoded)
✅ Network Policies (default deny + explicit allows)
✅ RBAC with least privilege
✅ Container image pinned to SHA or specific tag (never latest)
✅ Image scanned for CVEs in CI
✅ Velero backup scheduled
✅ Monitoring alerts for: high error rate, OOM, restart loops
✅ Ingress with TLS (cert-manager)
✅ Namespace ResourceQuota and LimitRange
✅ Pod Security Admission labels on namespace
✅ ArgoCD app with selfHeal and prune
✅ CI/CD pipeline with rollback on failure
```
