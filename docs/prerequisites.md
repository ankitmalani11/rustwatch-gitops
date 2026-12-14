# RustWatch – Prerequisites

This guide describes the hardware, software, tools, and access requirements needed to deploy the RustWatch 3-tier application on a local Kubernetes cluster using kind.

## 1. Project Overview

RustWatch is a 3-tier application deployed on Kubernetes using Helm and managed through Argo CD.

The project uses:

- Rust and Leptos for application development.
- PostgreSQL for persistent data storage.
- Docker for containerization.
- GitHub Actions for CI/CD automation.
- GitHub Container Registry (GHCR) for container images.
- Kubernetes (kind) for orchestration.
- Helm for Kubernetes application packaging.
- Argo CD for GitOps-based deployment.
- Prometheus and Grafana for monitoring.

## 2. Hardware Requirements

Recommended resources for running the complete environment locally:

| Resource | Minimum | Recommended |
|---|---:|---:|
| CPU | 4 cores | 8 cores or more |
| RAM | 8 GB | 16 GB or more |
| Disk | 40 GB | 60 GB or more |
| Network | Internet access | Stable broadband |

The Kubernetes cluster, application containers, PostgreSQL, Argo CD, Prometheus, and Grafana all share the host machine's resources.

Additional resources may be required when running builds and monitoring workloads simultaneously.

## 3. Operating System

Recommended operating system:

- Ubuntu Server 22.04 LTS or newer.
- 64-bit Linux environment.

The commands in this documentation are written for Ubuntu Linux.

## 4. Required Software

Install the following tools before starting the deployment.

| Tool | Purpose |
|---|---|
| Docker | Build and run containers |
| kubectl | Manage Kubernetes resources |
| kind | Run a local Kubernetes cluster |
| Helm | Install and manage Kubernetes charts |
| Git | Version control |
| GitHub CLI | Interact with GitHub from the terminal |
| curl | Test application endpoints |

### Recommended versions

The following versions were used in the RustWatch development environment:

| Tool | Tested version |
|---|---|
| Docker | 29.10.1 |
| kubectl | 1.37.4 |
| kind | 0.33.0 |
| Helm | 4.3.3 |
| GitHub CLI | Version should be checked locally |

Other compatible versions may work, but the versions listed above reflect the development environment used for this project.

## 5. GitHub Requirements

You need a GitHub account and access to the following repositories:

**Application repository**

https://github.com/ankitmalani11/rustwatch-app

Contains:
- Rust backend source code.
- Leptos frontend source code.
- Dockerfiles.
- GitHub Actions CI/CD workflow.

**GitOps repository**

https://github.com/ankitmalani11/rustwatch-gitops

Contains:
- Argo CD application configuration.
- Helm chart.
- Kubernetes deployment templates.
- GitOps deployment values.
- Project documentation.

## 6. GitHub Actions and Registry Requirements

The project uses GitHub Actions to automate:

- Rust code validation.
- Backend testing.
- Frontend WebAssembly builds.
- Docker image builds.
- Trivy vulnerability scanning.
- Publishing container images to GHCR.
- Updating the GitOps repository through an automated pull request.

For automated GitOps updates, configure a GitHub Actions repository secret named:

`GITOPS_TOKEN`

The token must have the required access to create and update pull requests in the GitOps repository.

Never commit personal access tokens, passwords, or other credentials into Git.

## 7. Kubernetes Requirements

The project uses kind to create a local Kubernetes cluster.

Required Kubernetes components:

- Kubernetes control-plane node.
- Kubernetes worker node.
- kubectl CLI.
- Local-path storage provisioner.
- Helm.

The cluster must support persistent volume provisioning for PostgreSQL, Prometheus, Grafana, and Alertmanager.

## 8. Network and Port Requirements

The following ports are used during the demonstration:

| Port | Service | Purpose |
|---|---|---|
| 3000 | RustWatch frontend | Application access |
| 3001 | Grafana | Monitoring dashboard |
| 3000 | Prometheus | Default Prometheus web UI, if port-forwarded |

Note: The RustWatch frontend and Prometheus may use the same host port in different port-forward sessions. Use an alternative host port if necessary.

Argo CD UI is also accessed through port forwarding. Its host port should be selected according to the deployment configuration.

For remote access, ensure the relevant host firewall rules permit access to the selected ports.

## 9. Internet Connectivity

Internet access is required for:

- Downloading software packages.
- Pulling Docker images.
- Accessing GitHub repositories.
- Publishing images to GHCR.
- Downloading Helm charts.
- Installing Kubernetes components.

## 10. Security Considerations

Follow these practices throughout the deployment:

- Do not commit database passwords to Git.
- Store credentials in Kubernetes Secrets.
- Store GitHub tokens in GitHub Actions repository secrets.
- Use non-root containers wherever possible.
- Review Trivy vulnerability scan results.
- Avoid exposing internal backend and database services unnecessarily.
- Do not publish Grafana or Argo CD administrative credentials.

## 11. Pre-Deployment Checklist

Before starting the deployment guide, verify that:

- [ ] Ubuntu Server is installed and accessible.
- [ ] Docker is installed and running.
- [ ] kubectl is installed.
- [ ] kind is installed.
- [ ] Helm is installed.
- [ ] Git is installed.
- [ ] GitHub CLI is installed and authenticated.
- [ ] GitHub application repository is accessible.
- [ ] GitHub GitOps repository is accessible.
- [ ] Sufficient CPU, RAM, and disk space are available.
- [ ] Internet connectivity is working.

Once all prerequisites are satisfied, proceed to the Kubernetes cluster setup and deployment guide.

## Next Step

Continue with:

**[Kubernetes Deployment Guide](deployment-guide.md)**

This guide will cover the complete process of preparing the kind cluster and deploying RustWatch through Argo CD.
