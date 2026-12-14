# RustWatch – Kubernetes, GitOps and DevOps Project

RustWatch is a Rust-based monitoring application deployed on Kubernetes using GitOps principles.

This project demonstrates an end-to-end DevOps workflow, including containerization, automated CI/CD, vulnerability scanning, GitOps-based deployments, and Kubernetes monitoring with Prometheus and Grafana.

**Current application version:** `1.2.0`

## Project Overview

RustWatch is a three-tier application consisting of:

- **Frontend:** Leptos-based Rust WebAssembly application served through Nginx.
- **Backend:** Rust application built with Axum and Tokio.
- **Database:** PostgreSQL for persistent application data.

The frontend communicates with the backend through an Nginx reverse proxy.

## Architecture

```mermaid
flowchart TD
    U[User / Browser]
    F[Frontend - Leptos + Nginx]
    B[Backend - Rust + Axum]
    DB[(PostgreSQL)]

    U --> F
    F --> B
    B --> DB

    subgraph Kubernetes
        F
        B
        DB
    end

    G[GitHub Actions CI/CD]
    R[GitHub Container Registry]
    A[Argo CD]
    H[GitOps Repository]

    G --> R
    G --> H
    H --> A
    A --> Kubernetes
```

## Technology Stack

| Area | Technology |
|---|---|
| Backend | Rust, Axum, Tokio, SQLx |
| Frontend | Rust, Leptos, WebAssembly |
| Database | PostgreSQL |
| Containerization | Docker |
| Container Registry | GitHub Container Registry |
| CI/CD | GitHub Actions |
| Security Scanning | Trivy |
| Orchestration | Kubernetes |
| Local Cluster | kind |
| Package Management | Helm |
| GitOps | Argo CD |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Storage | Kubernetes Persistent Volumes, local-path |

## Repositories

- **Application repository:** https://github.com/ankitmalani11/rustwatch-app
- **GitOps repository:** https://github.com/ankitmalani11/rustwatch-gitops

## CI/CD Pipeline

GitHub Actions automates the application build and release process.

The pipeline performs:

1. Rust formatting checks.
2. Backend Clippy checks and tests.
3. Frontend WebAssembly compilation.
4. Backend and frontend Docker image builds.
5. Trivy vulnerability scans.
6. Publishing versioned images to GHCR.
7. Automatic GitOps pull request creation for version releases.

A Git tag such as `v1.2.0` triggers the release workflow.

## GitOps Deployment

Argo CD continuously monitors the GitOps repository.

When a release pull request is merged:

1. Helm image versions are updated in Git.
2. Argo CD detects the repository change.
3. Argo CD synchronizes the desired state.
4. Kubernetes performs the application rollout.

The deployment uses a Helm chart and an Argo CD Application with automated synchronization and self-healing.

## Kubernetes Deployment

The project runs locally on a two-node kind cluster.

Application workloads:

- Backend Deployment
- Frontend Deployment
- PostgreSQL StatefulSet
- Kubernetes Services
- Persistent Volume Claim for PostgreSQL

The PostgreSQL credentials are stored in a Kubernetes Secret and are not committed to Git.

## Monitoring and Observability

The monitoring stack is installed using the Prometheus Community `kube-prometheus-stack` Helm chart.

Prometheus collects Kubernetes metrics, while Grafana provides dashboards for:

- RustWatch pod readiness.
- Pod CPU utilization.
- Pod memory consumption.

The monitoring setup focuses on Kubernetes infrastructure and workload health. Custom RustWatch application-level Prometheus instrumentation is not included.

## Security Practices

- Non-root containers.
- Distroless backend runtime image.
- Trivy image vulnerability scanning.
- GitHub Actions job-level permissions.
- Secrets managed outside Git.
- Versioned container image tags.

## Documentation

Detailed implementation guides:

| Guide | Description |
|---|---|
| [Prerequisites](docs/prerequisites.md) | Required tools, versions and environment setup |
| [Deployment Guide](docs/deployment-guide.md) | kind cluster, Argo CD, secrets and application deployment |
| [CI/CD Guide](docs/ci-cd-guide.md) | GitHub Actions, Trivy, GHCR and release automation |
| [GitOps Guide](docs/gitops-guide.md) | Helm, Argo CD, automated synchronization and GitOps releases |
| [Monitoring Guide](docs/monitoring-guide.md) | Prometheus, Grafana, queries and dashboards |

## Project Screenshots

### 1. Grafana – Kubernetes Monitoring Dashboard

The Grafana dashboard provides visibility into RustWatch Kubernetes workloads, including pod readiness, CPU utilization, and memory consumption.

![RustWatch Grafana Dashboard](docs/screenshots/grafana-dashboard.png)

### 2. Argo CD – Application Health and Resource Status

Argo CD provides a visual representation of the deployed Kubernetes resources and their health and synchronization status.

![Argo CD Application Details](docs/screenshots/argocd-application-details.png)

### 3. Argo CD – GitOps Application Overview

The Argo CD application overview confirms that RustWatch is Healthy and Synced with the GitOps repository.

![Argo CD Applications](docs/screenshots/argocd-applications.png)

## Key DevOps Concepts Demonstrated

- CI/CD automation.
- Container image security scanning.
- Kubernetes orchestration.
- Helm-based deployments.
- GitOps principles.
- Automated deployment updates.
- Infrastructure monitoring.
- Persistent storage.
- Container security.

## Environment

This project is implemented as a local Kubernetes learning and portfolio environment using Ubuntu Server, Docker, kind, and Helm. It is not presented as a production cloud deployment.
