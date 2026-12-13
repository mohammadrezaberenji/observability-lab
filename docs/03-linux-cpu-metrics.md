# 03 — Linux CPU metrics and PromQL

## Objective
Understand cumulative CPU time, utilization, elapsed time and Linux load average using real Taskflow Activity measurements.

## CPU time versus elapsed time
CPU time is time spent executing on a logical CPU, including user and system execution. Elapsed time is wall-clock time. A process using several logical CPUs concurrently can accumulate more CPU seconds than elapsed seconds.

The metric `process_cpu_seconds_total` is a counter. One observed value was `7084.54` CPU seconds. This is cumulative usage, not current utilization. It normally increases during the lifetime of the process and resets on process restart.

## Measure utilization manually

Historical Prometheus samples, spaced approximately 15 seconds apart:

| Relative time | CPU seconds |
|---:|---:|
| 0 s | 7093.85 |
| 15 s | 7093.92 |
| 30 s | 7093.96 |
| 45 s | 7094.01 |

CPU time consumed = 7094.01 - 7093.85 = 0.16 seconds.

Average utilization relative to one logical CPU = (0.16 / 45) × 100 = approximately 0.356%.

## Calculate using PromQL

```promql
rate(process_cpu_seconds_total{job="taskflow-activity"}[1m]) * 100
```

A separate observed query returned approximately 0.40%. This means an average of 0.004 CPU seconds per elapsed second, or 0.24 CPU seconds per minute. The query used a different time window from the manual calculation, so the results need not be identical.

`rate()` estimates the per-second increase of a counter, adjusts for counter resets and extrapolates to the boundaries of the selected range. It converts a range vector into an instant vector. Apply rate before aggregation to preserve reset detection.

```bash
curl -sG http://localhost:9090/api/v1/query \
  --data-urlencode 'query=rate(process_cpu_seconds_total{job="taskflow-activity"}[1m])*100' | jq .
```

## CPU percentages on multicore hosts
100% process CPU means one logical CPU fully occupied. A multithreaded process can exceed 100%. On a four-CPU host, 300% process CPU represents approximately 75% of total CPU capacity, assuming all four CPUs are available to the process. Container quotas can change the relevant capacity denominator.

## Host CPU utilization

```promql
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))
```

This estimates non-idle CPU time across logical CPUs, including modes such as iowait. It is not identical to application process CPU utilization.

## Linux load average

```bash
uptime
nproc
top
```

Linux load averages represent exponentially smoothed counts of runnable tasks and tasks in uninterruptible sleep over approximately 1, 5 and 15 minutes. They are not percentages. A load near four on a four-CPU host can indicate substantial demand, but I/O waits and other factors must be investigated before concluding CPU saturation.

## Counter versus gauge functions

| Function | Typical use |
|---|---|
| rate(counter[5m]) | Average per-second counter increase |
| irate(counter[5m]) | Rate using the last two samples |
| increase(counter[5m]) | Estimated counter increase over the window |
| avg_over_time(gauge[5m]) | Average sampled gauge value over time |
| resets(counter[5m]) | Counter reset count |

For memory, use a gauge such as `process_resident_memory_bytes`; applying rate to a memory gauge is not the appropriate way to calculate average memory usage.

## Operational lesson
Correlate process CPU, host CPU, load average, memory and application latency before diagnosing resource saturation. A high CPU process requires investigation rather than automatic attribution to legitimate workload.

## Status
The application counter and rate query were verified in the historical Kubernetes lab. Host CPU query examples are explanatory and require validation in the rebuilt Compose environment. This is a reconstruction of earlier notes, not an exact copy of the original draft.

