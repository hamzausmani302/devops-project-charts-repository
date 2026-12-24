# GenStore — Charts Repository

![Helm](https://img.shields.io/badge/Helm-3-0F1689?logo=helm)
![ECR](https://img.shields.io/badge/registry-AWS%20ECR%20OCI-FF9900?logo=amazon-aws)
![ArgoCD](https://img.shields.io/badge/GitOps-ArgoCD-EF7B4D?logo=argo)
![Argo Rollouts](https://img.shields.io/badge/delivery-Argo%20Rollouts-orange)
![Istio](https://img.shields.io/badge/mesh-Istio-466BB0?logo=istio)

This repository contains all Helm charts for the GenStore platform. Charts are versioned independently, linted and packaged by CI, and distributed via AWS ECR as OCI artifacts. ArgoCD pulls the umbrella chart from the [infra-repository](../infra-repository/) to drive production deployments.

---

## Table of Contents

- [Repository Structure](#repository-structure)
- [Chart Inventory](#chart-inventory)
- [Charts Lifecycle](#charts-lifecycle)
- [Helm Values Reference](#helm-values-reference)
- [Deployment Strategies](#deployment-strategies)
- [Traffic Routing Modes](#traffic-routing-modes)
- [Working with Charts Locally](#working-with-charts-locally)
- [Pulling Charts from ECR](#pulling-charts-from-ecr)
- [CI/CD Pipeline](#cicd-pipeline)
- [Adding or Modifying a Chart](#adding-or-modifying-a-chart)

---

## Repository Structure

```
charts-repository/
├── .github/workflows/
│   ├── detect-change.yaml     # Detects Chart.yaml version bumps and triggers push
│   └── push-chart.yml         # Lints, packages, and pushes chart to ECR OCI
│
├── Chart.yaml                 # Umbrella chart (app-umbrella) — aggregates all services
├── values.yaml                # Default umbrella values
├── template.yaml              # Shared template helpers
│
├── auth-service/              # Auth Service Helm chart
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       ├── rollout.yaml           # Argo Rollouts definition (blue-green / canary)
│       ├── service.yaml           # Stable + Preview services
│       ├── ingress.yaml
│       ├── httproute.yaml         # Kubernetes Gateway API HTTPRoute
│       ├── virtualservice-internal.yaml  # Istio VirtualService
│       └── _helpers.tpl
│
├── catalog-service/           # Catalog Service Helm chart (same structure)
├── frontend-service/          # Frontend Helm chart (includes ConfigMap for env.js)
├── inference-service/         # Inference Service Helm chart (no ingress/httproute)
│
├── misc/                      # Shared infrastructure chart
│   └── templates/
│       ├── gateway.yaml           # Istio Gateway or Gateway API Gateway
│       ├── gatewayclass.yaml      # GatewayClass definition
│       └── telemetry.yaml         # Istio Telemetry resource
│
└── rabbitmq/                  # RabbitMQ Helm chart
    └── templates/
        ├── deployment.yaml
        └── service.yaml
```

---

## Chart Inventory

| Chart | Current Version | Image | Notes |
|-------|----------------|-------|-------|
| `auth-service` | 1.2.0 | `hamzausmani021/auth-service` | Blue-green default |
| `catalog-service` | 1.2.0 | `hamzausmani021/catalog-service` | Blue-green default |
| `frontend-service` | 1.2.0 | `hamzausmani021/frontend-service` | ConfigMap for env injection |
| `inference-service` | 1.2.0 | `hamzausmani021/inference-service` | No external ingress |
| `rabbitmq` | 1.1.0 | `rabbitmq:4.2.9-management-alpine` | AMQP + Management UI |
| `misc` | 0.1.3 | — | Gateway, GatewayClass, Telemetry |
| `app-umbrella` | 0.1.0 | — | Umbrella chart (this repo root) |

---

## Charts Lifecycle

```
  Developer bumps Chart.yaml version
           │
           ▼
  git push → GitHub Actions: detect-change.yaml
           │   Compares Chart.yaml version vs previous commit
           │   Extracts: service name + new version
           │   Creates git tag: {service}/{version}
           │   Triggers: push-chart.yml via workflow_dispatch
           │
           ▼
  GitHub Actions: push-chart.yml
           │   helm lint charts-repository/{service}/
           │   helm package charts-repository/{service}/
           │   aws ecr get-login-password | helm registry login
           │   helm push oci://168836624397.dkr.ecr.us-east-1.amazonaws.com/helm
           │
           ▼
  ECR OCI Registry
  168836624397.dkr.ecr.us-east-1.amazonaws.com/helm/{service}:{version}
           │
           ▼
  infra-repository: update Chart dependencies → ArgoCD syncs → Argo Rollout
```

> **On CI failure:** The git tag is automatically deleted to keep the tag-to-artifact mapping clean (controlled by `skip_deletion_tag` input).

---

## Helm Values Reference

All service charts share a common values schema. Below are the key fields.

### Common Values (all service charts)

```yaml
replicaCount: 1

image:
  repository: hamzausmani021/auth-service
  tag: "1.0.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 8081

env: {}                     # Key-value pairs injected as container env vars

additionalEnv: []           # Standard Kubernetes env list, can read Secrets and ConfigMaps:
#  - name: API_KEY          # (also available in the rabbitmq chart)
#    valueFrom:
#      secretKeyRef:
#        name: my-secret
#        key: api-key

global:
  imagePullSecrets: []      # List of Kubernetes Secret names for image pull

# Traffic routing mode: ingress | gatewayapi | virtualservice
trafficMode: ingress

previewServiceEnabled: true # Creates a preview Service for blue-green/canary

rollout:
  strategy: blueGreen       # blueGreen | canary
  autoPromotionEnabled: false

  canary:
    maxSurge: "25%"
    maxUnavailable: 0
    steps:
      - setWeight: 20
      - pause:
          duration: 30s
      - setWeight: 50
      - pause: {}            # Manual gate — requires `kubectl argo rollouts promote`

virtualservice:
  gateways:
    - app-gateway
```

### misc Chart Values

```yaml
# Controls which gateway resource type is created
trafficMode: ingress         # ingress | gatewayapi | virtualservice

createGateway: false         # Set true to create the Gateway resource
enableGatewayApi: false

gateway:
  class: istio               # GatewayClass name

hostName: localhost.localdomain

telemetry:
  logging:
    enabled: false
  namespace: default
```

### rabbitmq Chart Values

```yaml
replicaCount: 1

image:
  repository: rabbitmq
  tag: "4.2.9-management-alpine"

service:
  type: ClusterIP
  amqpPort: 5672
  managementPort: 15672
```

### Database Values (auth, catalog and inference)

```yaml
database:
  enabled: false                   # true adds the DB_* variables and a migration init container
  host: postgres-rw                # created by the CloudNativePG cluster in infra-repository
  port: 5432
  name: auth_db
  user: auth_service
  existingSecret: auth-service-db  # must exist, password under the key "password"
  seedDemoUsers: false             # auth-service only: adds a seed init container (logins with public passwords)
```

Enable it together with an image that uses the database: auth-service 1.3.0, catalog-service 1.4.0, inference-service 1.3.0 or newer. Those images do not start without it.

### Production Overrides (infra-repository)

In production, `infra-repository/helm/prod/values.yaml` overrides defaults:

```yaml
global:
  imagePullSecrets:
    - dockerhub-secret

frontend-service:
  replicaCount: 5            # Scaled for production load
  rollout:
    strategy: canary         # Canary in prod, blue-green in staging

auth-service:
  trafficMode: virtualservice

catalog-service:
  trafficMode: virtualservice
  env:
    AUTH_SERVICE_URL: "http://auth-service-stable:8081"  # Routes to stable service

misc:
  createGateway: true
  trafficMode: virtualservice
  telemetry:
    logging:
      enabled: true
    namespace: istio-system
```

---

## Deployment Strategies

Each service chart supports both **Blue-Green** and **Canary** strategies, controlled by `rollout.strategy`.

### Blue-Green

```
  ┌──────────────────┐         ┌──────────────────┐
  │   Active (Blue)  │         │  Preview (Green) │
  │  {svc}-stable    │         │  {svc}-preview   │
  │  100% traffic    │         │  0% traffic      │
  └──────────────────┘         └──────────────────┘
                  \                     /
                   Argo Rollout manages
                   promotion on approval
```

- Two Kubernetes Services are always created: `{service}-stable` and `{service}-preview`
- The Rollout controller keeps the preview environment warm
- Promotion is instant — the controller flips the selector

### Canary

```
  Traffic split controlled by Istio VirtualService or HTTPRoute weights:

  Canary (20%)  ──► {svc}-preview
  Stable (80%)  ──► {svc}-stable

  Steps:  20% → [30s pause] → 50% → [manual gate] → 100% (promote)
```

- Weighted routing is managed by Argo Rollouts in coordination with the traffic provider (Istio or Gateway API)
- Manual gates require: `kubectl argo rollouts promote {service} -n default`

---

## Traffic Routing Modes

The `trafficMode` value controls which routing resources are rendered:

| Mode | Resources Created | Use Case |
|------|------------------|----------|
| `ingress` | `Ingress` (Nginx) | Simple local/staging setup |
| `gatewayapi` | `HTTPRoute` | Kubernetes-native Gateway API |
| `virtualservice` | `VirtualService` (Istio) | Full service mesh — production |

The `misc` chart creates the shared `Gateway` or `Istio Gateway` resource when `createGateway: true`.

---

## Working with Charts Locally

### Prerequisites

- Helm 3.x
- `kubectl` connected to a cluster
- AWS CLI (for ECR access)

### Render Templates (dry-run)

```bash
# Render the auth-service chart with default values
helm template auth-service ./auth-service/

# Render with production value overrides
helm template auth-service ./auth-service/ \
  --set rollout.strategy=canary \
  --set trafficMode=virtualservice
```

### Install Locally (umbrella)

```bash
helm install genstore . \
  --namespace default \
  -f values.yaml
```

### Lint Before Pushing

```bash
helm lint ./auth-service/
helm lint ./catalog-service/
helm lint ./frontend-service/
helm lint ./inference-service/
```

---

## Pulling Charts from ECR

### Authenticate

```bash
aws ecr get-login-password --region us-east-1 \
  | helm registry login \
      --username AWS \
      --password-stdin \
      168836624397.dkr.ecr.us-east-1.amazonaws.com
```

### Pull a Chart

```bash
helm pull oci://168836624397.dkr.ecr.us-east-1.amazonaws.com/helm/{SERVICE_NAME} \
  --version {VERSION}
```

**Example:**
```bash
helm pull oci://168836624397.dkr.ecr.us-east-1.amazonaws.com/helm/auth-service \
  --version 1.1.8
```

### Use as Umbrella Dependency (in infra-repository)

```yaml
# infra-repository/helm/prod/Chart.yaml
dependencies:
  - name: auth-service
    version: "1.1.8"
    repository: "oci://168836624397.dkr.ecr.us-east-1.amazonaws.com/helm"
```

---

## CI/CD Pipeline

### Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `detect-change.yaml` | Push to any branch | Detects `Chart.yaml` version bumps, creates git tag, triggers push |
| `push-chart.yml` | Git tag push (`*/*`) or `workflow_dispatch` | Lints, packages, and pushes the chart to ECR |

### Required Secrets (GitHub Repository Secrets)

| Secret | Description |
|--------|-------------|
| `AWS_ACCESS_KEY_ID` | AWS IAM key with ECR push permissions |
| `AWS_SECRET_ACCESS_KEY` | Corresponding secret |
| `AWS_ACCOUNT_ID` | AWS account ID (for ECR URI construction) |
| `GH_PAT` | GitHub PAT for triggering cross-workflow dispatches |

---

## Adding or Modifying a Chart

### Add a New Service Chart
1. Create an ECR Repositor for the given service
```bash
aws ecr get-login-password --region <REGION> | helm registry login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com
```

2. Copy an existing service chart directory as a template:
   ```bash
   cp -r auth-service my-new-service
   ```
3. Update `my-new-service/Chart.yaml` with the correct name and version `0.1.0`
4. Update `my-new-service/values.yaml` with the service's defaults
5. Add the new chart as a dependency in the root `Chart.yaml` (umbrella)
6. Run `helm lint ./my-new-service/` to validate
7. Commit and push — CI will detect the new `Chart.yaml` and publish to ECR

### Releasing a Chart Update

1. Update the `version` field in `{service}/Chart.yaml` (semver bump)
2. Commit and push — CI handles everything automatically
3. Update the chart version reference in `infra-repository/helm/prod/Chart.yaml`

### Shared Templates

The `_helpers.tpl` in each chart defines the `chart.name` helper used throughout templates. Keep template logic minimal and rely on values for configuration.
