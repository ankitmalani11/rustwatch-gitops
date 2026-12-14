# RustWatch Kubernetes Deployment Guide

This guide explains how to deploy RustWatch on a local Kubernetes cluster using **kind, Helm, and Argo CD**.

The deployment uses a GitOps workflow: Argo CD monitors the RustWatch GitOps repository and reconciles the Kubernetes cluster with the configuration stored in Git.

## 1. Deployment architecture

The deployment contains three application tiers:

- **Frontend:** Leptos application served by Nginx.
- **Backend:** Rust API built with Axum.
- **Database:** PostgreSQL 17 with persistent storage.

Additional infrastructure:

- kind: Local Kubernetes cluster.
- Helm: Kubernetes application packaging.
- Argo CD: GitOps continuous delivery.
- GitHub Container Registry (GHCR): Container image registry.
- local-path: Kubernetes persistent volume storage.

## 2. Prerequisites

Complete the [Prerequisites Guide](prerequisites.md) before proceeding.

You should have the following tools installed:

- Docker
- kubectl
- kind
- Helm
- Git
- curl
- OpenSSL

You also need access to the following repositories:

- [RustWatch application](https://github.com/ankitmalani11/rustwatch-app)
- [RustWatch GitOps](https://github.com/ankitmalani11/rustwatch-gitops)

The container images are published to GHCR and are publicly accessible.

## 3. Clone the repositories

Clone the application repository:

```bash
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/ankitmalani11/rustwatch-app.git
```

Clone the GitOps repository:

```bash
git clone https://github.com/ankitmalani11/rustwatch-gitops.git
```

The kind cluster configuration is maintained in the application repository:

```text
rustwatch-app/
└── k8s/
    └── kind-config.yaml
```

The GitOps repository contains the Helm chart and Argo CD application definition:

```text
rustwatch-gitops/
├── apps/
│   └── rustwatch/
│       └── application.yaml
└── charts/
    └── rustwatch/
        ├── Chart.yaml
        ├── values.yaml
        └── templates/
```

## 4. Create the kind Kubernetes cluster

Navigate to the application repository:

```bash
cd ~/projects/rustwatch-app
```

Inspect the cluster configuration:

```bash
cat k8s/kind-config.yaml
```

The configuration creates one control-plane node and one worker node:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: rustwatch-cluster

nodes:
  - role: control-plane
  - role: worker
```

Create the cluster:

```bash
kind create cluster --config k8s/kind-config.yaml
```

Verify the cluster:

```bash
kind get clusters
kubectl cluster-info --context kind-rustwatch-cluster
kubectl get nodes -o wide
```

Expected result: both nodes should be in the `Ready` state.

> If the cluster already exists, do not run the creation command again. Continue using the existing cluster.

## 5. Install local-path storage provisioner

RustWatch PostgreSQL requires persistent storage.

Install the local-path provisioner:

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml
```

Verify the provisioner:

```bash
kubectl get pods -n local-path-storage
kubectl get storageclass
```

The `local-path` StorageClass should be available.

## 6. Install Argo CD

Create the Argo CD namespace:

```bash
kubectl create namespace argocd
```

Install Argo CD using its official installation manifest:

```bash
kubectl apply --server-side --force-conflicts \
  -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for the Argo CD components:

```bash
kubectl wait --for=condition=Available \
  deployment --all \
  -n argocd \
  --timeout=300s
```

Check the pods:

```bash
kubectl get pods -n argocd
```

Wait until the required Argo CD pods are running and ready.

## 7. Create the RustWatch database Secret

The database password must not be committed to Git.

Create the application namespace:

```bash
kubectl create namespace rustwatch
```

Generate a random password:

```bash
DB_PASSWORD=$(openssl rand -hex 24)
```

Create the Kubernetes Secret:

```bash
kubectl create secret generic rustwatch-db-secret \
  --namespace rustwatch \
  --from-literal=POSTGRES_PASSWORD="$DB_PASSWORD" \
  --from-literal=DATABASE_URL="postgres://rustwatch:${DB_PASSWORD}@postgres:5432/rustwatch"
```

Remove the temporary shell variable:

```bash
unset DB_PASSWORD
```

Verify that the Secret exists without displaying its values:

```bash
kubectl get secret rustwatch-db-secret -n rustwatch
```

The Secret contains two keys:

| Key | Purpose |
|---|---|
| `POSTGRES_PASSWORD` | PostgreSQL database password |
| `DATABASE_URL` | Backend database connection string |

Both the PostgreSQL and backend workloads reference this Secret.

**Important:** Create this Secret before deploying the application. The workloads need it when they start.

## 8. Deploy RustWatch through Argo CD

Navigate to the GitOps repository:

```bash
cd ~/projects/rustwatch-gitops
```

Review the Argo CD application definition:

```bash
cat apps/rustwatch/application.yaml
```

The application points to:

- Repository: `rustwatch-gitops`
- Branch: `main`
- Helm chart: `charts/rustwatch`
- Release name: `rustwatch`
- Kubernetes namespace: `rustwatch`

It also enables automatic synchronization, pruning, self-healing, and namespace creation.

Apply the Argo CD application:

```bash
kubectl apply -f apps/rustwatch/application.yaml
```

Check the application:

```bash
kubectl get applications -n argocd
```

Check synchronization and health:

```bash
kubectl get application rustwatch -n argocd
```

Argo CD will retrieve the Helm chart from Git, render the Kubernetes resources, and deploy them into the `rustwatch` namespace.

## 9. Verify the deployment

Check the application pods:

```bash
kubectl get pods -n rustwatch -o wide
```

Expected application components:

- Backend
- Frontend
- PostgreSQL

All should eventually show `Running` and ready containers.

Check services:

```bash
kubectl get services -n rustwatch
```

Check persistent volume claims:

```bash
kubectl get pvc -n rustwatch
```

The PostgreSQL PVC should become `Bound`.

Check deployment status in Argo CD:

```bash
kubectl get application rustwatch -n argocd
```

Expected state:

- Sync status: `Synced`
- Health status: `Healthy`

## 10. Access the RustWatch application

Forward the frontend service to port 3000 on the Ubuntu host:

```bash
kubectl port-forward svc/frontend \
  3000:80 \
  -n rustwatch \
  --address 0.0.0.0
```

Keep this terminal session running.

From another terminal, test the health endpoint:

```bash
curl http://127.0.0.1:3000/healthz
```

Expected response:

```json
{"status":"healthy"}
```

Check the application version:

```bash
curl http://127.0.0.1:3000/api/version
```

Expected response for this deployment:

```json
{"app":"RustWatch","version":"1.2.0"}
```

You can also access the application from another machine using:

```text
http://<UBUNTU_SERVER_IP>:3000
```

Make sure the host firewall allows the required port if remote access is needed.

## 11. Useful Kubernetes troubleshooting commands

Check application pods:

```bash
kubectl get pods -n rustwatch
```

Inspect a pod:

```bash
kubectl describe pod <POD_NAME> -n rustwatch
```

View backend logs:

```bash
kubectl logs deployment/backend -n rustwatch
```

View frontend logs:

```bash
kubectl logs deployment/frontend -n rustwatch
```

View PostgreSQL logs:

```bash
kubectl logs statefulset/postgres -n rustwatch
```

Check events:

```bash
kubectl get events -n rustwatch --sort-by=.lastTimestamp
```

Check Argo CD application details:

```bash
kubectl describe application rustwatch -n argocd
```

For additional troubleshooting, see [Troubleshooting Guide](troubleshooting.md).

## 12. Deployment architecture and GitOps workflow

Once deployed, Argo CD continuously monitors the configured Git repository.

The deployment flow is:

1. A developer updates the RustWatch application.
2. GitHub Actions runs CI checks and builds container images.
3. Images are scanned and published to GHCR.
4. The automation creates a GitOps pull request with the updated image tags.
5. After the pull request is merged, Argo CD detects the updated Git configuration.
6. Argo CD synchronizes the cluster with the new desired state.

This separates application development from Kubernetes deployment configuration.

For more details, see the [CI/CD Guide](ci-cd-guide.md) and [GitOps Guide](gitops-guide.md).

## 13. Cleanup

**Warning:** The following commands delete the local Kubernetes cluster and its resources, including PostgreSQL data stored in the cluster.

If you want to remove the complete learning environment:

```bash
kind delete cluster --name rustwatch-cluster
```

This removes the kind cluster and its Kubernetes resources.

It does not delete your GitHub repositories or published container images.

---

## Deployment completion checklist

- [ ] kind cluster created with control-plane and worker nodes.
- [ ] local-path StorageClass installed.
- [ ] Argo CD installed and running.
- [ ] RustWatch database Secret created.
- [ ] Argo CD application registered.
- [ ] RustWatch application synchronized.
- [ ] Backend, frontend, and PostgreSQL pods ready.
- [ ] PostgreSQL PVC bound.
- [ ] `/healthz` returns healthy.
- [ ] `/api/version` returns the expected application version.

**Result:** RustWatch is deployed on a local Kubernetes cluster using Helm and GitOps with Argo CD.
