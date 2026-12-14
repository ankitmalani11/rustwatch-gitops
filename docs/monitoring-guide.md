# RustWatch Monitoring Guide

This guide explains how to install and configure a Kubernetes monitoring stack for RustWatch using **Prometheus, Grafana, and kube-prometheus-stack**.

The monitoring stack collects Kubernetes infrastructure and workload metrics, allowing us to observe pod readiness, CPU consumption, and memory usage.

## 1. Monitoring architecture

The monitoring stack includes:

| Component | Purpose |
|---|---|
| Prometheus | Collects and stores metrics |
| Grafana | Visualizes metrics through dashboards |
| Alertmanager | Handles alert notifications |
| Node Exporter | Collects node-level metrics |
| kube-state-metrics | Exposes Kubernetes object state metrics |
| Prometheus Operator | Manages Prometheus-related Kubernetes resources |

The monitoring stack runs in the `monitoring` namespace.

RustWatch application workloads run separately in the `rustwatch` namespace.

## 2. Add the Prometheus Community Helm repository

Add the Helm repository:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

Update the repository index:

```bash
helm repo update
```

Verify:

```bash
helm repo list
```

Expected repository:

```text
prometheus-community
https://prometheus-community.github.io/helm-charts
```

## 3. Download the kube-prometheus-stack chart

Create a monitoring directory:

```bash
mkdir -p ~/projects/rustwatch/monitoring
cd ~/projects/rustwatch/monitoring
```

Download the chart:

```bash
helm pull prometheus-community/kube-prometheus-stack \
  --version 96.2.1 \
  --untar
```

The chart is extracted into:

```text
~/projects/rustwatch/monitoring/kube-prometheus-stack
```

## 4. Configure monitoring resources and persistence

Create the custom Helm values file:

```bash
nano values.yaml
```

Use the following configuration:

```yaml
grafana:
  enabled: true
  persistence:
    enabled: true
    storageClassName: local-path
    size: 2Gi
  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 512Mi

prometheus:
  enabled: true
  prometheusSpec:
    retention: 7d
    retentionSize: 6GB
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: local-path
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 8Gi
    resources:
      requests:
        cpu: 250m
        memory: 512Mi
      limits:
        cpu: 1000m
        memory: 2Gi

alertmanager:
  enabled: true
  alertmanagerSpec:
    storage:
      volumeClaimTemplate:
        spec:
          storageClassName: local-path
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 2Gi

nodeExporter:
  enabled: true

kubeStateMetrics:
  enabled: true
```

### Configuration explanation

| Component | Storage | CPU request | Memory request |
|---|---:|---:|---:|
| Grafana | 2Gi | 100m | 256Mi |
| Prometheus | 8Gi | 250m | 512Mi |
| Alertmanager | 2Gi | Not explicitly configured | Not explicitly configured |

Prometheus retains metrics for seven days, subject to the configured retention-size limit.

All persistent volumes use the `local-path` StorageClass.

## 5. Validate the Helm chart

Navigate to the monitoring directory:

```bash
cd ~/projects/rustwatch/monitoring
```

Lint the chart:

```bash
helm lint ./kube-prometheus-stack -f values.yaml
```

Render the Kubernetes manifests:

```bash
helm template monitoring ./kube-prometheus-stack \
  --namespace monitoring \
  -f values.yaml > rendered-monitoring.yaml
```

Inspect the generated manifest:

```bash
less rendered-monitoring.yaml
```

## 6. Install the monitoring stack

Create the monitoring namespace:

```bash
kubectl create namespace monitoring
```

Install the chart:

```bash
helm install monitoring ./kube-prometheus-stack \
  --namespace monitoring \
  -f values.yaml \
  --wait \
  --timeout 10m
```

If the namespace already exists, continue without recreating it.

Check the Helm release:

```bash
helm list -n monitoring
```

The installed release should show:

- Release: `monitoring`
- Chart: `kube-prometheus-stack-96.2.1`
- App version: `v0.95.2`
- Status: `deployed`

## 7. Verify monitoring components

Check pods:

```bash
kubectl get pods -n monitoring
```

Check services:

```bash
kubectl get services -n monitoring
```

Check persistent volume claims:

```bash
kubectl get pvc -n monitoring
```

Expected persistent storage:

| Component | Expected storage |
|---|---:|
| Grafana | 2Gi |
| Prometheus | 8Gi |
| Alertmanager | 2Gi |

The PVCs should show `Bound`.

Wait until the monitoring pods are ready before proceeding.

## 8. Access Grafana

Grafana is exposed internally through a Kubernetes ClusterIP service.

Service:

```text
monitoring-grafana
```

Service port:

```text
80
```

Forward the service to the Ubuntu host:

```bash
kubectl port-forward svc/monitoring-grafana 3001:80 \
  -n monitoring --address 0.0.0.0
```

Keep this terminal running.

Open Grafana from a browser:

```text
http://<UBUNTU_SERVER_IP>:3001
```

Grafana redirects unauthenticated users to its login page.

Log in using the Grafana administrator credentials configured during installation.

## 9. Configure the Prometheus datasource

The kube-prometheus-stack installation automatically provisions a Prometheus datasource in Grafana.

Open:

**Grafana → Connections → Data sources**

Select Prometheus.

The internal service URL is:

```text
http://monitoring-kube-prometheus-prometheus.monitoring:9090/
```

Use the Grafana **Save & test** action to verify connectivity.

A successful test confirms Grafana can communicate with Prometheus inside the Kubernetes cluster.

## 10. Verify Prometheus metrics

Open Grafana Explore and select the Prometheus datasource.

Run the following queries.

### Check scrape targets

```promql
up
```

Expected result: available monitoring targets should return `1`.

### Check RustWatch pods

```promql
kube_pod_info{namespace="rustwatch"}
```

Expected result: the RustWatch backend, frontend, and PostgreSQL pods should appear.

### Check RustWatch pod readiness

```promql
kube_pod_status_ready{
  namespace="rustwatch",
  condition="true"
}
```

Expected result: ready RustWatch pods should return `1`.

### Check container CPU usage

```promql
rate(container_cpu_usage_seconds_total{
  namespace="rustwatch"
}[5m])
```

Expected result: CPU usage metrics for containers in the RustWatch namespace.

## 11. Create the RustWatch Grafana dashboard

Create a dashboard in Grafana:

1. Open **Dashboards**.
2. Select **New → New dashboard**.
3. Add a visualization.
4. Select Prometheus as the datasource.
5. Add the queries below.
6. Configure the panel titles and visualization options.
7. Save the dashboard as `RustWatch`.

### Panel 1: RustWatch Pod Readiness

Panel title:

```text
RustWatch Pod Readiness
```

PromQL:

```promql
sum by (pod) (
  kube_pod_status_ready{
    namespace="rustwatch",
    condition="true"
  }
)
```

Recommended visualization: Bar gauge.

This panel displays readiness values for RustWatch pods.

- `1`: Pod is ready.
- `0`: Pod is not ready.

The current deployment has three application pods: backend, frontend, and PostgreSQL.

### Panel 2: RustWatch Pod CPU Usage

Panel title:

```text
RustWatch Pod CPU Usage
```

PromQL:

```promql
sum by (pod) (
  rate(container_cpu_usage_seconds_total{
    namespace="rustwatch",
    container!="",
    image!=""
  }[5m])
)
```

Recommended visualization: Time series.

Unit: CPU cores.

This query calculates CPU consumption per pod using a five-minute rate window.

For example:

- `0.1` = 100 millicores.
- `0.25` = 250 millicores.
- `1.0` = one CPU core.

### Panel 3: RustWatch Pod Memory Usage

Panel title:

```text
RustWatch Pod Memory Usage
```

PromQL:

```promql
sum by (pod) (
  container_memory_working_set_bytes{
    namespace="rustwatch",
    container!="",
    image!=""
  }
)
```

Recommended visualization: Time series.

Unit: Data → bytes (IEC).

This panel displays working-set memory usage per RustWatch pod.

The values are returned in bytes and can be displayed in MiB or GiB through Grafana's unit configuration.

## 12. Monitoring dashboard interpretation

The dashboard provides an overview of Kubernetes workload health and resource consumption.

| Panel | What it helps identify |
|---|---|
| Pod Readiness | Pods that are not ready |
| Pod CPU Usage | CPU consumption by each pod |
| Pod Memory Usage | Memory consumption by each pod |

These metrics help identify unhealthy workloads and resource usage changes.

**Scope:** This dashboard monitors Kubernetes infrastructure and RustWatch workload metrics. It does not include custom application-level Prometheus instrumentation.

## 13. Troubleshooting

### Check monitoring pods

```bash
kubectl get pods -n monitoring
```

### Check Prometheus logs

```bash
kubectl logs statefulset/prometheus-monitoring-kube-prometheus-prometheus \
  -n monitoring -c prometheus
```

### Check Grafana logs

```bash
kubectl logs deployment/monitoring-grafana -n monitoring
```

### Check monitoring events

```bash
kubectl get events -n monitoring --sort-by=.lastTimestamp
```

### Check persistent volumes

```bash
kubectl get pvc -n monitoring
```

### Check Prometheus service

```bash
kubectl get svc monitoring-kube-prometheus-prometheus -n monitoring
```

### Check Grafana service

```bash
kubectl get svc monitoring-grafana -n monitoring
```

## 14. Cleanup

To uninstall the monitoring Helm release:

```bash
helm uninstall monitoring -n monitoring
```

To remove the monitoring namespace:

```bash
kubectl delete namespace monitoring
```

**Warning:** Deleting the namespace removes the monitoring resources and their PVCs. Any locally stored Grafana dashboards and Prometheus history may be lost.

## Monitoring completion checklist

- [ ] Prometheus Community Helm repository added.
- [ ] kube-prometheus-stack chart downloaded.
- [ ] Custom values file configured.
- [ ] Helm chart lint successful.
- [ ] Monitoring release installed.
- [ ] Prometheus pods ready.
- [ ] Grafana pods ready.
- [ ] Alertmanager pods ready.
- [ ] Persistent volume claims bound.
- [ ] Grafana accessible through port-forward.
- [ ] Prometheus datasource test successful.
- [ ] Prometheus queries return metrics.
- [ ] RustWatch dashboard created with three panels.

**Result:** RustWatch Kubernetes workloads are monitored through Prometheus and visualized in Grafana.
