# Runbook: HighErrorRate

**Alert:** `HighErrorRate` · **severity:** page
**Condition:** `job:http_errors:ratio_rate1m > 0.02 and job:http_requests:rate1m > 0.5` for 1m

## What it means
More than 2 % of requests to `lab14-app` return 5xx, while the app gets real traffic (> 0.5 req/s).

## Impact
Users get errors on `/api/orders` — orders fail to load. Every minute of this burns the error budget.

## What to check, in this order
1. Is the app up at all? Prometheus: `up{job="lab14-app"}`. If 0 → see `app-down.md`.
2. How bad and since when? Grafana → "lab14 — RED" → "Errors — 5xx ratio", or in Prometheus:
   `sum(rate(http_requests_total{job="lab14-app", status=~"5.."}[1m])) / sum(rate(http_requests_total{job="lab14-app"}[1m]))`
3. Which route and which status? `sum by (route, status) (rate(http_requests_total{job="lab14-app", status=~"5.."}[1m]))`
4. What do the logs say? Grafana → Explore → Loki:
   `{service="lab14-app"} | json | status >= 500` and `{service="lab14-app"} | json | level="ERROR"`
   (e.g. `database timeout`). Take one `request_id` and search `{service="lab14-app"} |= "<request_id>"`.
5. Was something changed recently? `docker compose ps`, recent deploys / config changes,
   the current fault switch: `docker compose logs lab14-app | grep "chaos changed" | tail -1`.

## How to fix
- Roll back the last change (config, image version).
- In the lab: `curl -s -X POST "http://localhost:8000/chaos?error_rate=0"`.
- If a dependency (database) is down — fix / restart it: `docker compose restart <service>`.
- Wait for `[RESOLVED] HighErrorRate` in `docker compose logs -f webhook`.

## Escalation
If not fixed in 15 min → the team lead / owner of `lab14-app` (Renata Akhmetshina, GitHub `RenataAkhmetshina`).
