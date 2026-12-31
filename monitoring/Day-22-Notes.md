# Day 22 — Monitoring & Observability

## Concepts Learned

- Prometheus: Collects and stores time-series metrics.
- Grafana: Visualizes metrics through dashboards.
- Node Exporter: Collects node-level resource metrics.
- Kube State Metrics: Exposes Kubernetes object states.
- cAdvisor: Provides container resource usage metrics.
- Prometheus Operator: Manages Prometheus configuration and lifecycle.
- Alertmanager: Handles alert grouping and notifications.
- Metrics Server: Provides resource metrics for HPA and kubectl top.

## Hands-on Completed

- Installed kube-prometheus-stack using Helm.
- Configured monitoring namespace and Helm values.
- Verified all 16 Prometheus targets were UP.
- Verified Grafana and Prometheus connectivity.
- Explored pre-built Kubernetes dashboards.
- Created a custom Grafana dashboard with seven panels.
- Performed live CRUD operations and observed resource metrics.
- Exported dashboard JSON for backup.

## PromQL Concepts

- `up`: Target scrape status.
- Labels: Filter and identify metrics.
- `sum()`: Aggregates values.
- `sum by (pod)`: Groups values by Pod.
- `rate()`: Average per-second counter increase.
- Instant: Value at a specific time.
- Range: Values over a time range.

## Custom Dashboard Panels

1. Running Pods
2. Container Restarts
3. Node CPU Utilization
4. Node Memory Utilization
5. Node Disk Utilization
6. Pod CPU Usage
7. Pod Memory Usage

## Troubleshooting

- Issue: Argo CD ApplicationSet Controller CrashLoopBackOff.
- Evidence: Controller logs reported missing ApplicationSet resource mapping.
- Root cause: Missing ApplicationSet CRD.
- Fix: Applied the matching CRD and restarted the controller.
- Verification: All Argo CD Pods returned to Running state.
- Prevention: Verify required CRDs and use pinned installation versions.

## Current Limitations

- Grafana persistence is disabled.
- Dashboard JSON backup requires manual import or future provisioning.
- Monitoring is installed through Helm CLI, not managed by Argo CD.
- Application-level API metrics and alerting practical are pending.

## Future Enhancements

- API request rate, error rate and P95 latency.
- Backend instrumentation using prom-client.
- Alerting and controlled failure testing.
- Dashboard as Code.