# 02 — Application instrumentation

## Objective
Understand how Taskflow Activity exposes application-process metrics and how Prometheus collects them.

## Historical architecture
Before the server incident, Taskflow Activity and an OpenTelemetry Collector ran in the Minikube namespace `taskflow-observability`. Prometheus and Node Exporter ran outside Kubernetes in Docker Compose.

```mermaid
flowchart LR
 A[FastAPI Activity] -->|metrics endpoint| S[NodePort 31577]
 P[Prometheus] -->|HTTP scrape| S
 P --> D[(Local TSDB)]
 N[Node Exporter] -->|host metrics| P
```

The confirmed metrics path was direct Prometheus scraping, not the OpenTelemetry Collector. Installing OTel libraries or running a collector does not establish that telemetry is exported through it.

## Inspect application dependencies

```bash
kubectl exec -n taskflow-observability deployment/taskflow-activity -- pip list | grep -Ei 'prometheus|opentelemetry|fastapi|uvicorn'
```

Observed dependencies included FastAPI, Uvicorn, prometheus_client, OpenTelemetry API, SDK, OTLP gRPC exporter and FastAPI/ASGI/logging instrumentation. The Prometheus Python client exposes process and runtime metrics; OTel instrumentation and exporters require separate configuration.

## Verify the endpoint

```bash
curl -s http://192.168.49.2:31577/metrics/ | head -40
```

The trailing slash was important because the slashless endpoint redirected. Explicitly configuring `/metrics/` avoids that redirect.

```yaml
scrape_configs:
  - job_name: taskflow-activity
    scrape_interval: 15s
    metrics_path: /metrics/
    static_configs:
      - targets: ['192.168.49.2:31577']
```

## Observed metrics

| Metric | Type | Meaning |
|---|---|---|
| python_gc_objects_collected_total | Counter | Objects collected by garbage collection |
| python_gc_objects_uncollectable_total | Counter | Uncollectable objects |
| python_gc_collections_total | Counter | Garbage collection runs |
| python_info | Gauge | Python runtime information |
| process_virtual_memory_bytes | Gauge | Virtual memory size |
| process_resident_memory_bytes | Gauge | Resident memory size |
| process_start_time_seconds | Gauge | Process start Unix timestamp |
| process_cpu_seconds_total | Counter | Cumulative process CPU time |
| process_open_fds | Gauge | Open file descriptors |
| process_max_fds | Gauge | File descriptor limit |

Counters accumulate until reset; gauges can increase or decrease. Histograms expose bucket counts, sum and count for distributions; summaries expose sum/count and optionally client-side quantiles. Default process metrics do not establish HTTP request rate, error rate or latency instrumentation.

## Verify Prometheus targets

```bash
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, url: .scrapeUrl, health: .health, error: .lastError}'
```

Historically, `prometheus`, `node` and `taskflow-activity` were all UP.

## Failure-domain decision
Running Prometheus outside Minikube allows monitoring to remain available during a Kubernetes-only failure. Historical samples remain queryable and failed scrapes can be detected using `up`. Both deployments still share one host and Docker infrastructure, so this is not host-level high availability.

## Next steps
Instrument request rate, errors and latency; verify OTLP export; add independent metrics storage and correlate metrics, traces and logs.

## Status
Historical direct scraping and default metrics verified before the incident. The new Compose deployment requires fresh validation. This document reconstructs the earlier lab notes rather than reproducing the original draft verbatim.

