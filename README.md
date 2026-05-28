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
