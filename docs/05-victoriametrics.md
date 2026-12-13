# Prometheus and VictoriaMetrics Integration

## 1. Objective

Implement a hybrid metrics architecture that separates metrics collection from long-term storage while retaining Prometheus for local querying and monitoring.

This implementation is part of a banking-oriented observability simulation using Docker Compose.

## 2. Architecture

```text
Node Exporter
      |
      | HTTP scraping
      v
  Prometheus
      |
      +----> Local TSDB (3 days)
      |
      | remote_write
      v
VictoriaMetrics (30 days)
```

Prometheus collects metrics from Node Exporter, itself and VictoriaMetrics.

Collected samples are stored locally and forwarded to VictoriaMetrics through the Prometheus remote write protocol.

## 3. Why VictoriaMetrics?

VictoriaMetrics provides an alternative time-series storage and query engine designed for efficient metrics ingestion, compression and long-term retention.

Its potential advantages include:

- Efficient time-series compression.
- Reduced storage requirements for suitable workloads.
- Independent metrics storage.
- Prometheus-compatible query APIs.
- MetricsQL query language.
- Support for distributed storage architectures.
- Integration with Grafana and vmagent.

Performance and resource consumption depend on the workload and require benchmarking.

## 4. Network Architecture

Two Docker networks are used.

### monitoring_default

The default network created by the monitoring Compose project.

It provides internal communication between:

- Prometheus
- Node Exporter
- VictoriaMetrics

Docker DNS allows services to communicate using service names instead of hardcoded IP addresses.

### observability-network

An external shared Docker bridge network created independently of the Compose project.

Prometheus is attached to this network to support future communication with Taskflow and OpenTelemetry.

The network is separated from Taskflow's private backend network because monitoring services do not require direct access to PostgreSQL and Redis for this implementation.

Benefits include:

- Network segmentation.
- Reduced unnecessary database exposure.
- Independent Compose project lifecycles.
- DNS-based service discovery.
- Reduced need for publicly published ports.

Docker bridge networks provide network-level segmentation but do not replace authentication, encryption or granular access policies.

## 5. Deployment Configuration

Implementation files:

- `monitoring/compose.yml`
- `monitoring/prometheus/prometheus.yml`

Container images:

| Component | Image version |
|---|---|
| Prometheus | v3.15.1 |
| Node Exporter | v1.12.1 |
| VictoriaMetrics | v1.115.0 |

The versions are pinned for reproducibility. Their latest patch and security status have not been independently verified.

## 6. Persistent Storage

Two independent Docker named volumes are configured:

- `prometheus_data`
- `victoriametrics_data`

Prometheus retention:

```yaml
--storage.tsdb.retention.time=3d
```

VictoriaMetrics retention:

```yaml
-retentionPeriod=30d
```

These are initial lab retention policies selected according to available server resources.

Time-based retention alone does not guarantee a maximum disk usage.

## 7. Remote Write Configuration

The following configuration is added to Prometheus:

```yaml
remote_write:
  - url: http://victoriametrics:8428/api/v1/write
```

Prometheus forwards newly ingested metrics to VictoriaMetrics.

VictoriaMetrics stores these samples independently and makes them available through its query API.

## 8. Deployment and Verification

Validate Docker Compose:

```bash
sudo docker compose config --quiet
```

Deploy the monitoring stack:

```bash
sudo docker compose up -d
sudo docker compose ps
```

All three containers successfully started.

### Verify Prometheus targets

```bash
curl -s http://127.0.0.1:9090/api/v1/targets \
  | jq '.data.activeTargets[] | {
      job: .labels.job,
      url: .scrapeUrl,
      health: .health,
      error: .lastError
    }'
```

Observed results:

| Job | Health | Error |
|---|---|---|
| node | up | None |
| prometheus | up | None |
| victoriametrics | up | None |

### Verify VictoriaMetrics ingestion

```bash
curl -sG http://127.0.0.1:8428/api/v1/query \
  --data-urlencode 'query=up' | jq
```

Observed results:

| Time series | Value |
|---|---|
| up{job="node"} | 1 |
| up{job="prometheus"} | 1 |
| up{job="victoriametrics"} | 1 |

Additional query response information:

- Status: success
- Result type: vector
- Series fetched: 3
- Execution time: 4 ms

This confirms successful metrics collection, remote write ingestion and querying.

## 9. Security Considerations

Prometheus and VictoriaMetrics are published only on localhost.

Node Exporter is accessible through the internal monitoring network.

The monitoring services are not directly exposed to the public internet.

Node Exporter requires access to host filesystem and process information. Its host mounts should remain read-only, and access to its metrics endpoint should be restricted.

## 10. Failure Scenarios

| Failure | Expected behavior |
|---|---|
| Prometheus unavailable | New scraping stops; previously forwarded metrics remain in VictoriaMetrics |
| VictoriaMetrics unavailable | Prometheus continues local collection and attempts remote write retries within buffering limits |
| Node Exporter unavailable | Prometheus records a failed scrape |
| Prometheus volume lost | Previously forwarded metrics remain in VictoriaMetrics |
| Host unavailable | Both storage systems become unavailable |

These scenarios describe expected behavior and have not yet been experimentally validated.

## 11. Banking-Oriented Production Considerations

A production financial system should separate telemetry collection from storage and visualization.

Additional requirements include:

- Independent failure domains.
- Redundant telemetry collectors.
- Secure telemetry transport.
- Role-based access control.
- Backup and disaster recovery.
- Monitoring of telemetry ingestion failures.
- Sensitive data filtering.
- Business transaction monitoring.

The current single-server implementation demonstrates architectural principles but does not provide production-grade high availability or banking compliance.

## 12. Next Steps

- Compare Prometheus and VictoriaMetrics query results.
- Introduce vmagent as a dedicated metrics collection agent.
- Test persistent buffering during storage outages.
- Integrate OpenTelemetry for application telemetry.
- Deploy Grafana for visualization.
- Introduce distributed tracing, centralized logging and alerting.

## 13. Implementation Status

- Docker Compose deployment: Verified.
- Network configuration: Applied.
- Prometheus scraping: Verified.
- VictoriaMetrics ingestion: Verified.
- VictoriaMetrics querying: Verified.
- Failure simulation: Pending.
- Taskflow application metrics: Pending.
- vmagent integration: Pending.
