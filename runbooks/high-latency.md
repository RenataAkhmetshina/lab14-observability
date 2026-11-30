# Runbook: HighLatencyP95

**Alert:** `HighLatencyP95` · **severity:** ticket
**Condition:** `job:http_request_duration_seconds:p95_1m > 0.5` for 1m

## What it means
5 % of requests take longer than 0.5 s. Not an outage — a ticket to look at during working hours.

## What to check
1. Grafana → "lab14 — RED" → "Duration — p50 / p95" and "p95 by route": which route is slow?
2. Prometheus: `histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="lab14-app"}[1m])))`
3. Loki: `{service="lab14-app"} | json | duration_ms > 500 | line_format "{{.duration_ms}}ms {{.path}} {{.request_id}}"`

## How to fix
Roll back the last change; in the lab: `curl -s -X POST "http://localhost:8000/chaos?slow_ms=0"`.

## Escalation
Owner of `lab14-app` (Renata Akhmetshina), next working day.
