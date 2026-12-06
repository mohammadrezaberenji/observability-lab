# Taskflow Observability Lab

A hands-on DevOps and Site Reliability Engineering (SRE) project focused on designing, implementing, and troubleshooting an observability platform for a microservice-based application.

## Objectives

- Understand application instrumentation and metric collection.
- Monitor containerized and Kubernetes-based applications.
- Implement pull-based and push-based metric pipelines.
- Explore Prometheus, VictoriaMetrics, and OpenTelemetry.
- Practice production-oriented monitoring and troubleshooting.
- Implement alerting and incident response workflows.

## Technology Stack

| Technology | Purpose |
|---|---|
| Docker | Container runtime |
| Kubernetes / Minikube | Container orchestration |
| FastAPI | Sample microservice |
| Prometheus | Metric collection and storage |
| Node Exporter | System-level metrics |
| OpenTelemetry | Vendor-neutral telemetry collection |
| VictoriaMetrics | Planned metrics storage and querying |
| Grafana | Planned visualization |

## Project Roadmap

- [ ] Stage 1: Prometheus and application monitoring
- [ ] Stage 2: VictoriaMetrics integration
- [ ] Stage 3: OpenTelemetry instrumentation and collection
- [ ] Stage 4: Alerting and dashboards
- [ ] Stage 5: Failure simulation and incident response

## Documentation

- [Stage 1 — Prometheus](docs/01-prometheus.md)
- [Troubleshooting — Metrics endpoint redirection](docs/troubleshooting/metrics-trailing-slash.md)

## Current Progress

Prometheus is successfully scraping three targets:

- Prometheus itself
- Node Exporter
- Taskflow Activity microservice running inside Kubernetes

All three targets have been verified as UP.
