# Stage 1 — Prometheus Monitoring

## Objective

Implement and verify a pull-based monitoring architecture for a microservice running inside Kubernetes.

## Architecture

Prometheus runs as a Docker container outside the Kubernetes cluster. The Taskflow Activity microservice runs inside Minikube and exposes its metrics through a Kubernetes NodePort Service.

```mermaid
flowchart LR
    P[Prometheus] -->|HTTP Scrape| N[Node Exporter]
    P -->|HTTP Scrape| S[Kubernetes NodePort]
    S --> A[Taskflow Activity]
    P --> DB[(Prometheus TSDB)]
```

## Environment

- Kubernetes namespace: `taskflow-observability`
- Minikube profile: `observability-lab`
- Application service port: `8080`
- NodePort: `31577`
- Metrics endpoint: `/metrics/`
- Scrape interval: `15s`
- Scrape timeout: `10s`

The Minikube IP and NodePort may differ in other environments.

## Prometheus Configuration

The configuration is available at:

`prometheus/prometheus.yml`

Three scrape jobs are configured:

1. Prometheus self-monitoring
2. Node Exporter
3. Taskflow Activity

## Verification

Inspect Kubernetes resources:

```bash
kubectl get deployments,pods,svc -n taskflow-observability -o wide
```

Verify the application metrics endpoint:

```bash
curl -i http://192.168.49.2:31577/metrics/
```

Check Prometheus scrape targets:

```bash
curl -s http://localhost:9090/api/v1/targets \
  | jq '.data.activeTargets[] | {
      job: .labels.job,
      url: .scrapeUrl,
      health: .health,
      error: .lastError
    }'
```

## Verified Results

| Target | Health | Last Error |
|---|---|---|
| prometheus | UP | None |
| node | UP | None |
| taskflow-activity | UP | None |

All three targets are successfully scraped.

## Lessons Learned

- Prometheus uses a pull-based metric collection model.
- Applications expose metrics through HTTP endpoints.
- Exporters provide metrics for infrastructure and external systems.
- Kubernetes Services provide stable access to application pods.
- A running application does not necessarily mean its metrics are accessible.
- HTTP routing and redirects can affect scrape requests.

## Next Steps

- Investigate application instrumentation.
- Explore Counter, Gauge, Histogram, and Summary metrics.
- Practice PromQL.
- Integrate Redis and PostgreSQL exporters.
- Simulate failures and investigate monitoring results.
