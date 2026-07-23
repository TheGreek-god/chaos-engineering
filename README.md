# Chaos Engineering on Kubernetes with LitmusChaos

A hands-on chaos engineering project that deploys a microservices-based travel booking platform on Kubernetes and uses **LitmusChaos** to systematically inject failures, validate resilience, and validate that the platform recovers from real-world fault scenarios.

The goal: **break things on purpose** — kill pods, drain resources, disrupt networks — and prove that a distributed system can survive.

## Why This Project

Distributed systems fail. Pods crash. Nodes go down. Databases become unreachable. Chaos engineering is the discipline of experimenting on a system to build confidence in its ability to withstand turbulent conditions in production.

This project demonstrates:

- Deploying a realistic microservices application on Kubernetes
- Installing and operating **LitmusChaos** as the chaos engineering platform
- Creating and executing chaos experiments against live workloads
- Observing system behavior under failure conditions
- Validating self-healing capabilities (restarts, rescheduling, replication)

**Chaos flow:** LitmusChaos Server → targets pods in `travelbooking` namespace → subscriber agent executes fault injection → system behavior observed via health probes, logs, and metrics.

## Target Application

The travel booking platform is the **system under test** — a polyglot microservices application designed with enough complexity to make chaos experiments meaningful.

| Service | Port | Purpose |
|---|---|---|
| user-service | 3001 | Registration, login, JWT auth |
| search-service | 3002 | Flight & hotel search with Redis cache |
| booking-service | 3003 | Booking lifecycle management |
| payment-service | 3004 | Mock payment gateway (90% success rate) |
| notification-service | 3005 | Async notifications via Asynq + Redis |
| frontend | 80 | React SPA |
| nginx | 80 | Reverse proxy / API gateway |
| postgres | 5432 | PostgreSQL 16 (5 databases) |
| redis | 6379 | Caching + task queue |

All services include health check endpoints (`/health`), readiness/liveness probes, and Prometheus `/metrics` instrumentation — critical for observing behavior during chaos experiments.

### Inter-service Dependencies

```
booking-service ──HTTP──► user-service (auth verification)
booking-service ──HTTP──► notification-service (booking events)
payment-service ──HTTP──► booking-service (status updates)
payment-service ──HTTP──► notification-service (payment events)
search-service ──Redis──► cache layer (10min TTL)
notification-service ──Asynq/Redis──► async task queue
all services ──TCP──────► PostgreSQL
```

These dependencies create **realistic failure propagation paths** for chaos experiments. Killing `user-service` will break booking creation. Disrupting Redis will affect search caching and notification delivery.

## Tech Stack

| Layer | Technology |
|---|---|
| **Chaos Engineering** | **LitmusChaos v3.30.0** |
| Backend services | Go 1.21 + Gin v1.9.1 |
| Frontend | React 18 + Tailwind CSS |
| Database | PostgreSQL 16 (StatefulSet) |
| Cache / Queue | Redis 7 |
| API Gateway | Nginx reverse proxy |
| Orchestration | Kubernetes (Kustomize) |


## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [minikube](https://minikube.sigs.k8s.io/docs/start/) (4 CPUs, 8 GB RAM minimum)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Helm 3](https://helm.sh/docs/intro/install/)

## Setup

### 1. Start minikube

```bash
minikube start --cpus=4 --memory=8192
```

### 2. Build and load container images

```bash
# Build all services
docker build -t travelbooking-user-service ./user-service
docker build -t travelbooking-search-service ./search-service
docker build -t travelbooking-booking-service ./booking-service
docker build -t travelbooking-payment-service ./payment-service
docker build -t travelbooking-notification-service ./notification-service
docker build -t travelbooking-frontend ./frontend

# Load into minikube
minikube image load travelbooking-user-service
minikube image load travelbooking-search-service
minikube image load travelbooking-booking-service
minikube image load travelbooking-payment-service
minikube image load travelbooking-notification-service
minikube image load travelbooking-frontend
```

### 3. Deploy the target application

```bash
kubectl apply -k k8s/
```

Verify all 9 pods are Running:

```bash
kubectl get pods -n travelbooking
```

### 4. Install LitmusChaos

```bash
helm repo add litmuschaos https://litmuschaos.github.io/litmus-helm
helm repo update

helm install chaos litmuschaos/litmus -n litmus --create-namespace \
  -f litmus-values.yaml --wait
```

The `litmus-values.yaml` configures a 3-replica MongoDB replicaset with parallel pod management and extended probe timeouts to handle minikube resource constraints.

### 5. Set up RBAC for cross-namespace targeting

LitmusChaos needs cluster-wide permissions to inject faults into the `travelbooking` namespace:

```bash
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: litmus-default-infra-binding
subjects:
  - kind: ServiceAccount
    name: litmus
    namespace: litmus
roleRef:
  kind: ClusterRole
  name: infra-cluster-role
  apiGroup: rbac.authorization.k8s.io
EOF
```

### 6. Verify the setup

```bash
# All pods across both namespaces
kubectl get pods -A

# Expected: litmus namespace (7 pods) + travelbooking namespace (9 pods)
```

## Accessing the LitmusChaos UI

```bash
minikube service chaos-litmus-frontend-service -n litmus --url
```

Or access directly via NodePort: `http://<minikube-ip>:30208`

Default credentials are configured during Helm install. If you get a `permission_denied` error, log out and log back in to refresh the JWT token.

## Chaos Experiments

### Experiment Workflow

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Select      │     │  Configure   │     │  Run         │
│  Experiment  │────►│  Target App  │────►│  Experiment  │
│  (ChaosHub)  │     │              │     │              │
└──────────────┘     └──────────────┘     └──────────────┘
                                                │
                                                ▼
                                         ┌──────────────┐
                                         │  Observe     │
                                         │  Results     │
                                         └──────────────┘
```

1. **Log in** to the LitmusChaos UI
2. **Browse ChaosHub** for available fault experiments
3. **Configure the target** application:
   - Namespace: `travelbooking`
   - App Kind: `deployment`
   - App Label: select the target service (e.g., `app=booking-service`)
4. **Save and execute** the experiment
5. **Monitor results** in the LitmusChaos dashboard

### Recommended Experiments

| Experiment | Fault Type | Target | What It Tests |
|---|---|---|---|
| **pod-delete** | Pod disruption | Any service | Kubernetes self-healing, liveness probe recovery |
| **pod-network-loss** | Network fault | user-service | Inter-service timeout handling, graceful degradation |
| **pod-network-latency** | Network fault | postgres | Database connection resilience, retry logic |
| **cpu-hog** | Resource stress | booking-service | Resource limits, OOMKill behavior, request throttling |
| **memory-hog** | Resource stress | search-service | Memory limits, cache eviction under pressure |
| **disk-fill** | Disk stress | postgres | Storage pressure handling, PVC behavior |
| **pod-drain** | Node disruption | nginx | LoadBalancer failover, service mesh resilience |

### Example: pod-delete Against booking-service

This experiment deletes the booking-service pod and validates that Kubernetes reschedules it:

1. In LitmusChaos UI, select **pod-delete** from ChaosHub
2. Target: `namespace=travelbooking`, `kind=deployment`, `appLabel=booking-service`
3. Run the experiment
4. Observe:
   - Pod termination and recreation via `kubectl get pods -n travelbooking -w`
   - Booking API returns errors during the disruption window
   - Service recovers automatically after pod restart
   - Health probes detect the new pod is ready

### Example: cpu-hog Against search-service

1. Select **cpu-hog** from ChaosHub
2. Target: `namespace=travelbooking`, `kind=deployment`, `appLabel=search-service`
3. Run the experiment
4. Observe:
   - CPU usage spikes via `kubectl top pods -n travelbooking`
   - Search requests slow down or timeout
   - Kubernetes resource limits enforce caps
   - Service recovers after chaos engine completes

## Resilience Probes

LitmusChaos supports resilience probes — automated checks that validate system behavior during and after chaos experiments. This project's services expose `/health` endpoints suitable for HTTP-based probes.

To set up a resilience probe via port-forward:

```bash
kubectl port-forward svc/nginx -n travelbooking 8080:80
```

Then in LitmusChaos UI, configure a probe targeting `http://localhost:8080/health` through the forwarded port.

## Observing System Behavior

### During chaos experiments

```bash
# Watch pods in real-time
kubectl get pods -n travelbooking -w

# Check logs of affected service
kubectl logs -n travelbooking -l app=booking-service -f --tail=50

# Monitor resource usage
kubectl top pods -n travelbooking

# Check events for OOMKill, restarts, scheduling failures
kubectl get events -n travelbooking --sort-by='.lastTimestamp'
```

### Key indicators to watch

| Indicator | What to Look For |
|---|---|
| **Pod restart count** | `RESTARTS` column in `kubectl get pods` — high counts indicate probe failures |
| **Pod status** | `CrashLoopBackOff`, `OOMKilled`, `Error` states during fault injection |
| **Recovery time** | Time from fault injection to pod returning to `Running` + `Ready` |
| **Error propagation** | Which upstream services fail when a dependency is disrupted |
| **Resource utilization** | CPU/memory spikes during resource chaos experiments |

## Monitoring (Optional)

Prometheus and Grafana can be deployed to capture metrics during chaos experiments (see `monitoring-values.yaml`):

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  -f monitoring-values.yaml --wait
```

| Service | URL |
|---|---|
| Prometheus | `http://<minikube-ip>:30090` |
| Grafana | `http://<minikube-ip>:31000` (admin / admin) |

All backend services expose Prometheus metrics including request counts, latencies, active connections, and business metrics — useful for correlating chaos injection with system performance degradation.

## Configuration Reference

### LitmusChaos Helm Values (`litmus-values.yaml`)

| Setting | Value | Why |
|---|---|---|
| `mongodb.replicaCount` | 3 | LitmusChaos requires a working MongoDB replicaset |
| `mongodb.podManagementPolicy` | `Parallel` | Prevents deadlock during 3-replica + arbiter startup |
| `mongodb.livenessProbe.initialDelaySeconds` | 120 | MongoDB replicaset election takes >60s on minikube |
| `mongodb.readinessProbe.failureThreshold` | 30 | Tolerates slow startup without crash-looping |

### Kubernetes ConfigMap (`k8s/configmap.yaml`)

| Key | Value |
|---|---|
| `DB_HOST` | `postgres` |
| `REDIS_HOST` | `redis` |
| `USER_SERVICE_URL` | `http://user-service:3001` |
| `SEARCH_SERVICE_URL` | `http://search-service:3002` |
| `BOOKING_SERVICE_URL` | `http://booking-service:3003` |
| `PAYMENT_SERVICE_URL` | `http://payment-service:3004` |
| `NOTIFICATION_SERVICE_URL` | `http://notification-service:3005` |

### Secrets (`k8s/secret.yaml`)

| Key | Default Value |
|---|---|
| `DB_PASSWORD` | `postgres` |
| `JWT_SECRET` | `your-super-secret-jwt-key-change-in-production` |

## Project Structure

```
travelbooking/
├── k8s/                          # Kubernetes manifests (Kustomize)
│   ├── kustomization.yaml
│   ├── namespace.yaml            # travelbooking namespace
│   ├── configmap.yaml            # Service config (DB hosts, URLs)
│   ├── secret.yaml               # DB password, JWT secret
│   ├── postgres.yaml             # StatefulSet + init script (5 DBs)
│   ├── redis.yaml                # Cache + Asynq task queue
│   ├── nginx.yaml                # Reverse proxy (LoadBalancer)
│   ├── user-service.yaml         # Deployment + Service
│   ├── search-service.yaml
│   ├── booking-service.yaml
│   ├── payment-service.yaml
│   └── notification-service.yaml
├── user-service/                 # Go — JWT auth, user management
├── search-service/               # Go — flight/hotel search, Redis cache
├── booking-service/              # Go — booking lifecycle
├── payment-service/              # Go — mock payment gateway
├── notification-service/         # Go — async notifications (Asynq)
├── frontend/                     # React SPA (Tailwind CSS)
├── litmus-values.yaml            # LitmusChaos Helm chart values
└── README.md
```

## Cleanup

```bash
# Delete the target application
kubectl delete -k k8s/

# Uninstall LitmusChaos
helm uninstall chaos -n litmus
kubectl delete namespace litmus

# Uninstall monitoring (if installed)
helm uninstall monitoring -n monitoring
kubectl delete namespace monitoring

# Stop minikube
minikube stop

# Full cleanup
minikube delete --all --purge
```

## Lessons Learned

- **MongoDB replicaset on minikube**: Bitnami's Helm chart creates 3 data replicas + 1 arbiter (4 voting members). With sequential pod creation, only 2 pods are online initially — not enough for majority election. Solution: `podManagementPolicy: Parallel`.
- **Probe timing matters**: MongoDB replicaset initialization takes 60-90s on minikube. Default `initialDelaySeconds: 30` kills pods before they can elect a primary. Extended to 120s with `failureThreshold: 30`.
- **Registry access**: `quay.io` and `registry.k8s.io` may be blocked in restricted environments. Ensure container images are available from accessible registries (Docker Hub, GHCR).
- **Cross-namespace RBAC**: LitmusChaos runs in its own namespace but must target workloads in other namespaces. A `ClusterRoleBinding` for the `litmus:default` service account is required.
- **Pod labels for chaos targeting**: LitmusChaos discovers target applications via Kubernetes label selectors. Deployment resources must have `metadata.labels` set (not just `spec.selector.matchLabels`) for the UI label dropdown to populate.
