# AKS Deployment with CI/CD Pipeline

End-to-end CI/CD pipeline that builds, scans, and deploys a containerized Python microservice to Azure Kubernetes Service (AKS) using Azure DevOps. Includes container vulnerability scanning with Trivy, code quality gates via SonarQube, rolling deployments, and horizontal pod autoscaling.

## Architecture

```
aks-cicd-pipeline/
├── app/
│   ├── app.py               # Python Flask microservice
│   └── requirements.txt
├── docker/
│   └── Dockerfile           # Multi-stage build (builder + production)
├── k8s/
│   └── base/
│       ├── deployment.yaml  # Rolling update, liveness/readiness probes, HPA
│       └── service.yaml     # ClusterIP service, Ingress, ConfigMap, HPA
├── pipeline/
│   └── azure-pipelines.yml  # 4-stage CI/CD pipeline
└── scripts/
```

## Pipeline Stages

```
Build & Test  →  Code Quality  →  Docker Build & Scan  →  Deploy to AKS
     │                │                    │                      │
  flake8            SonarQube           Trivy scan          kubectl rollout
  pytest           quality gate       push to ACR           health check
```

### Stage 1 — Build & Test
- Python linting with flake8
- Unit tests with pytest
- Test results published to Azure DevOps

### Stage 2 — Code Quality
- SonarQube static analysis
- Quality gate enforcement — pipeline fails if gate not passed

### Stage 3 — Docker Build & Scan
- Multi-stage Docker build (lean production image, non-root user)
- Trivy scans for HIGH and CRITICAL CVEs — pipeline fails if found
- Image pushed to Azure Container Registry

### Stage 4 — Deploy to AKS
- Rolling update with zero downtime (`maxUnavailable: 0`)
- `kubectl rollout status` waits for successful rollout
- Only runs on `main` branch merges

## Kubernetes Features

- **Rolling updates** — maxSurge 1, maxUnavailable 0 ensures zero downtime
- **HPA** — scales pods from 2 to 10 based on CPU (70%) and memory (80%)
- **Liveness & Readiness probes** — `/health` and `/ready` endpoints
- **Resource limits** — CPU and memory requests/limits defined
- **Security context** — non-root user, read-only filesystem, all capabilities dropped
- **ConfigMap** — environment config separated from application code

## Prerequisites

- Azure DevOps project with service connections:
  - `Azure-ServiceConnection` — for ACR and AKS access
  - `SonarQube-ServiceConnection` — for SonarQube
- Azure Container Registry
- AKS cluster with kubectl access
- SonarQube instance (self-hosted or cloud)

## Setup

### 1. Connect your pipeline
In Azure DevOps → Pipelines → New Pipeline → point to `pipeline/azure-pipelines.yml`

### 2. Update variables
Edit these in `pipeline/azure-pipelines.yml`:
```yaml
ACR_NAME: "your-acr-name"
AKS_CLUSTER: "your-aks-cluster"
AKS_RESOURCE_GROUP: "your-rg"
```

### 3. Update image name in deployment
```yaml
# k8s/base/deployment.yaml
image: yourACR.azurecr.io/demo-app:latest
```

### 4. Apply K8s manifests
```bash
kubectl apply -f k8s/base/
```

## Tech Stack

`Azure DevOps` `AKS` `Docker` `Kubernetes` `Trivy` `SonarQube` `Python` `Flask` `Azure Container Registry`
