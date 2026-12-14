# RustWatch GitOps Guide

## 1. Objective

This guide explains how RustWatch uses GitOps with Helm and Argo CD to manage Kubernetes deployments.

The GitOps repository acts as the source of truth for the desired application deployment configuration.

Argo CD continuously monitors the repository and reconciles the Kubernetes cluster with the configuration stored in Git.

## 2. GitOps Architecture

RustWatch uses two GitHub repositories:

| Repository | Responsibility |
|---|---|
| `rustwatch-app` | Application source code, Dockerfiles and CI/CD workflow |
| `rustwatch-gitops` | Helm chart and Argo CD deployment configuration |

The deployment process:

1. A developer creates and pushes a version tag in the application repository.
2. GitHub Actions builds and scans the Docker images.
3. The images are published to GitHub Container Registry (GHCR).
4. GitHub Actions updates the Helm chart versions in the GitOps repository.
5. An automated pull request is created.
6. The pull request is reviewed and merged.
7. Argo CD detects the Git change and synchronizes the application.
8. Kubernetes rolls out the updated application.

## 3. GitOps Repository Structure

The repository uses the following structure:

```text
rustwatch-gitops/
├── apps/
│   └── rustwatch/
│       └── application.yaml
├── charts/
│   └── rustwatch/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── backend.yaml
│           ├── frontend.yaml
│           └── postgres.yaml
├── docs/
└── README.md
```

### Important directories

- `apps/rustwatch/`: Argo CD Application definition.
- `charts/rustwatch/`: Helm chart used to deploy RustWatch.
- `charts/rustwatch/templates/`: Kubernetes resource templates.
- `charts/rustwatch/values.yaml`: Deployment configuration and image versions.

## 4. Helm Chart Configuration

The Helm chart is located at:

```text
charts/rustwatch/
```

### Chart metadata

File:

```text
charts/rustwatch/Chart.yaml
```

The chart defines:

- Chart name: `rustwatch`
- Chart version: `0.1.0`
- Application version: `1.2.0`

The `appVersion` represents the application release version.

### Deployment values

File:

```text
charts/rustwatch/values.yaml
```

The values file defines:

- Backend image repository and tag.
- Frontend image repository and tag.
- Replica counts.
- Container ports.
- Resource requests and limits.
- PostgreSQL image and persistent storage configuration.

Example image configuration:

```yaml
backend:
  replicaCount: 1
  image:
    repository: ghcr.io/ankitmalani11/rustwatch-backend
    tag: "1.2.0"
    pullPolicy: Always

frontend:
  replicaCount: 1
  image:
    repository: ghcr.io/ankitmalani11/rustwatch-frontend
    tag: "1.2.0"
    pullPolicy: Always
```

The backend and frontend use matching release versions.

## 5. Kubernetes Resources Managed by Helm

The Helm chart deploys the following resources:

| Resource | Purpose |
|---|---|
| Backend Deployment | Runs the Rust API |
| Backend Service | Exposes the backend inside Kubernetes |
| Frontend Deployment | Runs the Nginx frontend |
| Frontend Service | Exposes the frontend |
| PostgreSQL StatefulSet | Runs the database |
| PostgreSQL Service | Provides database network access |
| PersistentVolumeClaim | Provides persistent database storage |

The PostgreSQL credentials are stored in a Kubernetes Secret named `rustwatch-db-secret`.

This Secret is created separately and is not committed to the GitOps repository.

## 6. Argo CD Application

File:

```text
apps/rustwatch/application.yaml
```

The Application tells Argo CD which Git repository, branch, Helm chart and Kubernetes namespace to manage.

Important configuration:

```yaml
spec:
  source:
    repoURL: https://github.com/ankitmalani11/rustwatch-gitops.git
    targetRevision: main
    path: charts/rustwatch
    helm:
      releaseName: rustwatch

  destination:
    server: https://kubernetes.default.svc
    namespace: rustwatch
```

### Automated synchronization

The Application enables automated synchronization:

```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
  syncOptions:
    - CreateNamespace=true
```

This provides:

- **Automated sync:** Argo CD applies changes from Git.
- **Prune:** Resources removed from the desired configuration can be removed from the cluster.
- **Self-heal:** Argo CD corrects supported configuration drift.
- **CreateNamespace:** Argo CD can create the destination namespace when needed.

The database Secret is an exception to the Helm-managed resources: it must be created separately before the workloads that reference it start successfully.

## 7. GitHub Actions to GitOps Integration

The application repository contains:

```text
.github/workflows/ci.yml
```

The `update-gitops` job runs for version tags beginning with `v`.

For example:

```text
v1.2.0
```

The workflow removes the leading `v`:

```bash
VERSION="${RELEASE_TAG#v}"
```

It updates:

```text
charts/rustwatch/values.yaml
charts/rustwatch/Chart.yaml
```

The workflow then creates a pull request in the GitOps repository.

Example:

```text
Branch: deploy/rustwatch-v1.2.0
Title: Deploy RustWatch v1.2.0
```

The GitHub Actions secret `GITOPS_TOKEN` provides access to the GitOps repository. Its value is not stored in source control.

## 8. Deploying a New Version

For example, to release RustWatch `1.3.0`:

### Step 1: Update application version

Update the backend and frontend Cargo package versions to:

```toml
version = "1.3.0"
```

Commit and push the application changes.

### Step 2: Create a release tag

In the application repository:

```bash
git tag v1.3.0
git push origin v1.3.0
```

### Step 3: Wait for GitHub Actions

The workflow validates the code, builds and scans both images, publishes them to GHCR, and creates a GitOps pull request.

### Step 4: Review and merge the GitOps pull request

Open:

https://github.com/ankitmalani11/rustwatch-gitops/pulls

Review the changes and merge the automated pull request.

### Step 5: Verify Argo CD

```bash
kubectl get applications -n argocd
```

Expected state:

```text
NAME       SYNC STATUS   HEALTH STATUS
rustwatch  Synced        Healthy
```

### Step 6: Verify workloads

```bash
kubectl get pods -n rustwatch
```

Confirm that the backend, frontend and PostgreSQL pods are ready.

### Step 7: Verify application version

```bash
kubectl port-forward svc/frontend 3000:80 -n rustwatch
```

In another terminal:

```bash
curl http://127.0.0.1:3000/api/version
```

Expected response for version `1.3.0`:

```json
{"app":"RustWatch","version":"1.3.0"}
```

## 9. Useful GitOps Commands

Check Argo CD applications:

```bash
kubectl get applications -n argocd
```

Inspect the RustWatch Application:

```bash
kubectl describe application rustwatch -n argocd
```

Check deployed resources:

```bash
kubectl get all -n rustwatch
```

Check image versions:

```bash
kubectl get deployments -n rustwatch \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.template.spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

Check Helm release:

```bash
helm list -n rustwatch
```

## 10. Troubleshooting

### Argo CD application is OutOfSync

Inspect the application:

```bash
kubectl describe application rustwatch -n argocd
```

Check whether the GitOps repository contains the expected Helm configuration and whether synchronization has encountered an error.

### Application is not Healthy

Check workload status:

```bash
kubectl get pods -n rustwatch
kubectl get events -n rustwatch --sort-by=.lastTimestamp
```

Inspect the affected workload logs.

### PostgreSQL Secret is missing

Check:

```bash
kubectl get secret rustwatch-db-secret -n rustwatch
```

If missing, recreate it using the procedure in the Deployment Guide. Do not commit its credentials to Git.

### New application version is not deployed

Verify:

1. The version tag was pushed to the application repository.
2. GitHub Actions completed successfully.
3. The GitOps pull request was created and merged.
4. Helm image tags were updated.
5. Argo CD reports the application as Synced and Healthy.

## 11. Conclusion

RustWatch demonstrates GitOps-based Kubernetes deployment using Helm and Argo CD.

Application releases are built and published through GitHub Actions. Deployment configuration is updated through an automated GitOps pull request, and Argo CD reconciles the Kubernetes cluster after the change is merged.

This provides a version-controlled, auditable deployment workflow with automated synchronization and self-healing.
