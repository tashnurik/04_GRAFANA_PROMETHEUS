# 04_GRAFANA_PROMETHEUS
## Monitoring & Observability

This project implements full monitoring for a Kubernetes application using Prometheus and Grafana.

### Monitoring Stack
- Prometheus deployed via kube-prometheus-stack
- Grafana dashboards for visualization
- ServiceMonitor for automatic target discovery
- nginx-prometheus-exporter for application metrics

### Metrics Collected
- Active Nginx connections
- Per-pod metrics
- Cluster and namespace-level observability

### Key Outcomes
- End-to-end observability from application to cluster
- Metrics automatically discovered via Kubernetes labels
- Production-style monitoring setup used in real environments

![Grafana Dashboard](./screenshots/grafana-dashboard.png)

