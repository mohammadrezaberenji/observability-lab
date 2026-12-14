# vmagent Integration and Metrics Pipeline Resilience

## 1. Objective

Separate metrics collection from long-term storage by replacing Prometheus with vmagent as the primary infrastructure metrics collector.

The objectives are:

- Reduce unnecessary local database overhead.
- Separate collection and storage responsibilities.
- Introduce configurable persistent buffering.
- Improve resilience against temporary storage outages.
- Demonstrate controlled failure injection and recovery.

## 2. Architecture Evolution

Previous architecture:

```text
Node Exporter
      |
  Prometheus
      |
  Local TSDB + Remote Write
      |
VictoriaMetrics
```

New architecture:

```text
Node Exporter
      |
    vmagent
      |
Persistent Queue + Remote Write
      |
VictoriaMetrics
```

Prometheus is stopped, but its persistent volume is preserved for historical analysis and rollback.

## 3. Why vmagent?

vmagent is a dedicated metrics collection and forwarding agent.

Unlike full Prometheus, vmagent does not maintain a local queryable time-series database, perform TSDB compaction or evaluate alerting rules.

| Feature | Prometheus | vmagent |
|---|---|---|
| Scraping | Yes | Yes |
| Remote write | Yes | Yes |
| Local TSDB | Yes | No |
| Query engine | Yes | No |
| Buffering | WAL-based | Persistent disk queue |
| Dedicated queue capacity | No equivalent | Configurable |

Lower resource consumption is an expected architectural advantage, but it has not yet been benchmarked in this lab.

## 4. WAL vs. Persistent Queue

Prometheus uses a Write-Ahead Log (WAL) to protect recently ingested samples and support database recovery.

Incoming samples become queryable through the Head block and are later compacted into persistent TSDB blocks.

Prometheus remote write reads samples from the WAL. During prolonged remote storage outages, unsent samples may be lost when older WAL segments are truncated.

vmagent instead uses a dedicated persistent queue for metrics delivery.

Buffered batches are forwarded when the destination becomes available and are normally removed following successful delivery. Older queued data may be discarded when the configured capacity is exceeded.

The fundamental difference is database recovery versus delivery resilience.

## 5. Network Architecture

vmagent, Node Exporter and VictoriaMetrics communicate through the `monitoring_default` Docker network.

A separate external network, `observability-network`, was created to support future communication between Taskflow and the observability infrastructure.

This design avoids unnecessarily attaching monitoring services to Taskflow's private PostgreSQL and Redis network.

The benefits are:

- Network segmentation.
- Independent Compose project lifecycles.
- Docker DNS-based service discovery.
- Reduced unnecessary network exposure.

vmagent currently does not require access to the external observability network.

## 6. Implementation

Configuration files:

- `monitoring/compose.yml`
- `monitoring/vmagent/scrape.yml`

The vmagent service uses the following parameters:

```yaml
command:
  - -promscrape.config=/etc/vmagent/scrape.yml
  - -remoteWrite.url=http://victoriametrics:8428/api/v1/write
  - -remoteWrite.tmpDataPath=/vmagent-data
  - -remoteWrite.maxDiskUsagePerURL=1GB
```

The persistent queue is mounted using a Docker named volume:

```yaml
volumes:
  - vmagent_data:/vmagent-data
```

The 1 GB limit is an initial lab configuration, not a measured production capacity requirement.

## 7. Controlled Migration

The vmagent image was downloaded before stopping Prometheus to minimize the collection interruption.

```bash
sudo docker compose pull vmagent
sudo docker compose stop prometheus
sudo docker compose up -d --no-deps vmagent
```

Stopping Prometheus prevents duplicate scraping and remote write ingestion.

Its existing database volume is preserved.

## 8. Troubleshooting

During migration, Docker Compose returned:

`no configuration file provided: not found`

The configuration was subsequently inspected using an absolute path:

```bash
sudo docker compose \
  -f /opt/observability-lab/monitoring/compose.yml \
  config --services
```

The initial service list did not contain vmagent.

After updating the correct Compose file, all four services were detected successfully.

The exact reason for the original missing configuration was not established.

## 9. Scraping Verification

```bash
curl -fsS http://127.0.0.1:8429/targets
```

Observed results:

| Target | Health | Samples | Duration |
|---|---|---:|---:|
| Node Exporter | UP | 864 | 40 ms |
| VictoriaMetrics | UP | 942 | 4 ms |
| vmagent | UP | 821 | 3 ms |

All three targets reported zero failed scrapes at inspection time.

Approximately 2,627 samples were collected per complete scrape cycle.

## 10. Remote Write Verification

```bash
curl -fsSG http://127.0.0.1:8428/api/v1/query \
  --data-urlencode 'query=up{job="vmagent"}' | jq
```

Observed result:

- Status: success
- Result type: vector
- Metric value: 1
- Series fetched: 1
- Execution time: 9 ms

The newly introduced vmagent metric confirms successful collection, forwarding, storage and querying.

## 11. Failure Injection and Recovery Testing

### Hypothesis

vmagent should continue collecting metrics from available targets and buffer data when VictoriaMetrics becomes unavailable.

### Baseline

Inspect the pending disk queue:

```bash
curl -fsS http://127.0.0.1:8429/metrics \
  | grep '^vmagent_remotewrite_pending_data_bytes'
```

Initial pending data: 0 bytes.

### Failure Injection

Stop VictoriaMetrics:

```bash
sudo docker compose stop victoriametrics
```

After the simulated outage, inspect the queue again.

Observed pending data:

```text
72074 bytes
```

Approximately 70.38 KiB of pending data accumulated.

### Recovery

Restore VictoriaMetrics:

```bash
sudo docker compose start victoriametrics
```

Inspect the queue again using the same metric.

Recovery was reported successful.

### Experiment Results

| Phase | Pending data |
|---|---:|
| Normal operation | 0 bytes |
| Storage outage | 72,074 bytes |
| Recovery | Successful, exact final queue value not recorded |

### Conclusion

The experiment demonstrated that vmagent accumulates pending metrics in its persistent disk queue during remote storage unavailability.

Successful recovery was reported after VictoriaMetrics restarted.

Historical sample continuity and complete delivery of every buffered sample have not yet been independently verified.

## 12. Production Considerations

A banking-oriented production architecture should additionally monitor:

- Remote write failures.
- Pending queue size.
- Queue utilization.
- Dropped samples.
- Available disk space.
- Telemetry delivery latency.
- Collector availability.

Persistent buffering does not guarantee zero data loss. Queue exhaustion, physical disk failure and collector failure remain possible.

The current implementation uses a single host and does not provide independent host-level failure domains or production-grade high availability.

## 13. Implementation Status

- vmagent deployment: Verified.
- Scrape targets: Verified.
- Remote write: Verified.
- Persistent disk buffering: Verified.
- Controlled storage outage: Completed.
- Storage recovery: Reported successful.
- Historical sample continuity: Pending.
- Resource efficiency benchmark: Pending.
- OpenTelemetry integration: Pending.
