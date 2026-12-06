# Troubleshooting — Metrics Endpoint Redirection

## Problem

The Taskflow Activity microservice exposes metrics at `/metrics/`, while Prometheus uses `/metrics` as its default metrics path.

The two paths may behave differently because of HTTP routing.

## Investigation

Inspect the response headers:

```bash
curl -i http://192.168.49.2:31577/metrics
```

Compare with:

```bash
curl -i http://192.168.49.2:31577/metrics/
```

Follow HTTP redirects:

```bash
curl -iL http://192.168.49.2:31577/metrics
```

## Likely Root Cause

FastAPI uses Starlette for HTTP routing.

When a Prometheus ASGI application is mounted using:

```python
metrics_app = make_asgi_app()
app.mount("/metrics", metrics_app)
```

Starlette may redirect requests from `/metrics` to `/metrics/` because of its default trailing-slash routing behavior.

The exact application implementation and redirect status still require source-code verification.

## Resolution

Explicitly configure the correct metrics path in Prometheus:

```yaml
- job_name: taskflow-activity
  scrape_interval: 15s
  metrics_path: /metrics/
  static_configs:
    - targets:
        - '192.168.49.2:31577'
```

## Verification

The Prometheus targets API confirmed:

```json
{
  "job": "taskflow-activity",
  "url": "http://192.168.49.2:31577/metrics/",
  "health": "up",
  "error": ""
}
```

## Lessons Learned

- HTTP redirects can originate from application routing.
- Prometheus supports custom metrics paths.
- Inspecting HTTP response headers helps identify routing problems.
- Verify monitoring functionality after configuration changes.
