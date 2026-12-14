# RustWatch CI/CD Guide

## 1. Objective

This guide explains the continuous integration and continuous delivery pipeline implemented for RustWatch.

The pipeline automates:

- Rust code formatting and quality checks.
- Backend tests.
- Frontend WebAssembly compilation.
- Docker image builds.
- Container vulnerability scanning with Trivy.
- Publishing Docker images to GitHub Container Registry (GHCR).
- Creating automated GitOps pull requests for version releases.
- Deploying approved releases through Argo CD.

The project uses GitHub Actions for CI/CD and Argo CD for Kubernetes deployment automation.

## 2. CI/CD Architecture

The release workflow follows this sequence:

```mermaid
flowchart TD
    A[Developer pushes code or version tag] --> B[GitHub Actions]
    B --> C[Rust formatting]
    C --> D[Clippy]
    D --> E[Backend tests]
    E --> F[Frontend WASM build]
    F --> G[Build Docker images]
    G --> H[Trivy vulnerability scans]
    H --> I[Publish images to GHCR]
    I --> J{Version tag?}
    J -->|No| K[Pipeline complete]
    J -->|Yes| L[Update GitOps Helm versions]
    L --> M[Create GitOps pull request]
    M --> N[Review and merge PR]
    N --> O[Argo CD detects Git change]
    O --> P[Deploy to Kubernetes]
    P --> Q[Verify application version]
```

## 3. GitHub Actions Workflow

Workflow location in the application repository:

```text
.github/workflows/ci.yml
```

Workflow name:

```yaml
name: RustWatch CI
```

### Workflow triggers

The workflow runs on:

- Pushes to the `main` branch.
- Git tags matching `v*`.
- Pull requests targeting `main`.

```yaml
on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
    branches: [main]
```

This allows code validation during pull requests and automated image publishing when code or release tags are pushed.

## 4. Job 1: Rust Checks

Job name:

```yaml
rust-checks:
```

Runs on:

```yaml
runs-on: ubuntu-latest
```

### Steps performed

**1. Checkout repository**

Uses `actions/checkout@v4` to retrieve the source code.

**2. Install Rust toolchain**

Uses `dtolnay/rust-toolchain@stable`.

Installs:

- Rust stable toolchain.
- rustfmt.
- Clippy.
- `wasm32-unknown-unknown` compilation target.

**3. Cache Rust dependencies**

Uses `Swatinem/rust-cache@v2` to reduce repeated dependency downloads and build time.

**4. Check code formatting**

```bash
cargo fmt --all -- --check
```

Checks formatting without modifying source files.

**5. Run Clippy**

```bash
cargo clippy --locked -p rustwatch-api --all-targets -- -D warnings
```

Checks backend code for common mistakes and warnings.

The `-D warnings` option treats warnings as errors.

**6. Run backend tests**

```bash
cargo test --locked -p rustwatch-api
```

Executes backend tests using the locked dependency versions.

**7. Build frontend**

```bash
cargo build --locked --release \
  -p rustwatch-frontend \
  --target wasm32-unknown-unknown
```

Verifies that the Leptos frontend compiles to WebAssembly.

The Docker publishing job depends on this job succeeding.

## 5. Job 2: Build, Scan and Publish Docker Images

Job name:

```yaml
docker-publish:
```

Dependency:

```yaml
needs: rust-checks
```

Condition:

```yaml
if: github.event_name == 'push'
```

This means Docker images are published for push events, but not for pull request events.

### Docker images

The pipeline builds two images:

| Component | Image |
|---|---|
| Backend | `ghcr.io/ankitmalani11/rustwatch-backend` |
| Frontend | `ghcr.io/ankitmalani11/rustwatch-frontend` |

### Image tagging

The workflow uses `docker/metadata-action@v5`.

It generates tags for:

- Branch names.
- Git references.
- Semantic versions.
- Git commit SHA.
- `latest` on the default branch.

Example tags for a release include:

```text
rustwatch-backend:1.2.0
rustwatch-backend:v1.2.0
rustwatch-backend:sha-<commit>
```

The frontend image receives corresponding tags.

The GitOps Helm chart uses the semantic version tag, such as `1.2.0`.

### Build backend image

```yaml
file: backend/Dockerfile
```

The image is built locally in the GitHub Actions runner using Docker Buildx.

### Scan backend image

Uses:

```yaml
aquasecurity/trivy-action@v0.36.0
```

Scan configuration:

```yaml
format: table
exit-code: '1'
ignore-unfixed: true
vuln-type: os,library
severity: CRITICAL,HIGH
```

The scan checks operating-system packages and application libraries.

A detected HIGH or CRITICAL vulnerability causes the scan step to fail. Unfixed vulnerabilities are ignored.

### Build and scan frontend image

The frontend image is built using:

```yaml
file: frontend/Dockerfile
```

It is scanned using the same Trivy policy.

### Publish images to GHCR

The workflow authenticates to GitHub Container Registry using:

```yaml
registry: ghcr.io
username: ${{ github.actor }}
password: ${{ secrets.GITHUB_TOKEN }}
```

The workflow pushes the generated tags for both backend and frontend images.

The job has `packages: write` permission to publish container packages.

## 6. Job 3: Automatic GitOps Pull Request

Job name:

```yaml
update-gitops:
```

Dependency:

```yaml
needs: docker-publish
```

Condition:

```yaml
if: startsWith(github.ref, 'refs/tags/v')
```

This job runs only for version tags beginning with `v`.

For example:

```text
v1.2.0
```

### GitOps repository checkout

The workflow checks out:

```text
ankitmalani11/rustwatch-gitops
```

It authenticates using the application repository secret:

```text
GITOPS_TOKEN
```

The token is stored in GitHub Actions Secrets and is never committed to the repository.

### Update Helm image versions

The workflow removes the leading `v` from the Git tag:

```bash
VERSION="${RELEASE_TAG#v}"
```

For example:

```text
v1.2.0 -> 1.2.0
```

It updates the image tags in:

```text
charts/rustwatch/values.yaml
```

It also updates:

```text
charts/rustwatch/Chart.yaml
```

The Helm chart `appVersion` is updated to the same release version.

### Create pull request

Uses:

```yaml
peter-evans/create-pull-request@v7
```

The workflow creates a branch and pull request in the GitOps repository.

Example:

```text
Branch: deploy/rustwatch-v1.2.0
Title: Deploy RustWatch v1.2.0
```

The pull request contains the updated backend and frontend image tags and Helm application version.

## 7. GitOps Deployment Through Argo CD

After the GitOps pull request is reviewed and merged:

1. The `main` branch of the GitOps repository is updated.
2. Argo CD detects the repository change.
3. Argo CD compares the desired Helm configuration with the Kubernetes cluster.
4. Automated synchronization applies the updated manifests.
5. Kubernetes performs the rolling update.
6. The new RustWatch version becomes available.

The Argo CD Application watches:

```text
Repository: https://github.com/ankitmalani11/rustwatch-gitops.git
Branch: main
Path: charts/rustwatch
```

Automated synchronization and self-healing are enabled.

## 8. Releasing a New Version

The following example demonstrates how to release RustWatch `v1.3.0`.

### Step 1: Update application versions

Update the version in the backend and frontend Cargo manifests.

Example:

```toml
version = "1.3.0"
```

Commit and push the changes:

```bash
git add .
git commit -m "Prepare RustWatch v1.3.0 release"
git push origin main
```

### Step 2: Create and push the Git tag

```bash
git tag v1.3.0
git push origin v1.3.0
```

### Step 3: GitHub Actions execution

GitHub Actions automatically:

- Runs Rust checks.
- Builds backend and frontend Docker images.
- Scans both images using Trivy.
- Publishes the versioned images to GHCR.
- Updates the GitOps Helm chart.
- Creates a GitOps pull request.

### Step 4: Review and merge GitOps PR

Open:

https://github.com/ankitmalani11/rustwatch-gitops/pulls

Review the generated version changes and merge the pull request.

### Step 5: Verify Argo CD synchronization

Check the application:

```bash
kubectl get applications -n argocd
```

Expected state:

```text
NAME       SYNC STATUS   HEALTH STATUS
rustwatch  Synced        Healthy
```

### Step 6: Verify Kubernetes workloads

```bash
kubectl get pods -n rustwatch
```

Confirm the backend, frontend, and PostgreSQL workloads are running and ready.

### Step 7: Verify application version

Start port forwarding:

```bash
kubectl port-forward svc/frontend 3000:80 \
  -n rustwatch --address 0.0.0.0
```

In another terminal:

```bash
curl http://127.0.0.1:3000/api/version
```

Expected response for version 1.3.0:

```json
{"app":"RustWatch","version":"1.3.0"}
```

## 9. Current Demonstrated Release

The project has successfully demonstrated the `v1.2.0` release.

| Stage | Result |
|---|---|
| Git release tag | `v1.2.0` |
| GitHub Actions | Successful |
| Docker image publishing | Successful |
| GitOps pull request | Created automatically |
| GitOps pull request merge | Completed |
| Argo CD synchronization | Synced |
| Kubernetes deployment | Healthy |
| Application version endpoint | `1.2.0` |

## 10. Important Security Practices

The pipeline follows several security practices:

- GitHub Actions uses restricted job-level permissions.
- GHCR publishing uses the workflow's `GITHUB_TOKEN`.
- GitOps access uses a GitHub Actions secret.
- Secrets are not stored in Git repositories.
- Trivy scans both container images.
- Backend and frontend containers run as non-root users.
- The backend runtime uses a distroless image.
- Container image tags are versioned for release traceability.

## 11. Troubleshooting

### GitHub Actions workflow fails

Open the application repository:

https://github.com/ankitmalani11/rustwatch-app/actions

Inspect the failed job and its logs.

### GHCR image not found

Verify that the expected version tag exists in the GitHub Packages interface.

Check the image:

```bash
docker pull ghcr.io/ankitmalani11/rustwatch-backend:1.2.0
docker pull ghcr.io/ankitmalani11/rustwatch-frontend:1.2.0
```

### GitOps pull request is not created

Verify:

- The release tag starts with `v`.
- The Docker publishing job succeeded.
- The `GITOPS_TOKEN` secret exists.
- The token has sufficient permissions for the GitOps repository.

Never print or share the token value.

### Argo CD does not deploy the new version

Check application status:

```bash
kubectl get applications -n argocd
```

Inspect application details:

```bash
kubectl describe application rustwatch -n argocd
```

Check workload status:

```bash
kubectl get pods -n rustwatch
```

## 12. Conclusion

RustWatch demonstrates an end-to-end CI/CD and GitOps workflow.

A version tag initiates automated validation, container building, security scanning, image publishing, and GitOps pull request creation.

After the pull request is merged, Argo CD reconciles the desired state and deploys the updated application to Kubernetes.

This demonstrates practical experience with GitHub Actions, Docker, Trivy, GHCR, Helm, Argo CD, and Kubernetes deployment automation.
