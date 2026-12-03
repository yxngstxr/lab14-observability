# Runbook: HighLatencyP95

**What it means:** p95 latency is above 0.5 s for 1 minute. Severity: ticket (no wake-up, fix during work hours).

## What to check
1. Grafana: panels "Duration - p50 / p95" and "p95 by route": which route is slow?
2. Slow requests in Loki: `{service="lab14-app"} | json | duration_ms > 500`
3. Recent changes: `chaos changed` lines with `slow_ms` in the logs.

## How to fix
- `curl -s -X POST "localhost:8000/chaos?slow_ms=0"`, or roll back the last change.
