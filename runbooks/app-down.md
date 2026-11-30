# Runbook: AppDown

**Alert:** `AppDown` · **severity:** page
**Condition:** `up{job="lab14-app"} == 0 or absent(up{job="lab14-app"})` for 30s

## What it means
Prometheus cannot scrape `lab14-app:8000/metrics` — the container is stopped, crashed,
or not reachable on the network. `absent(...)` covers the case where there is no target at all.
While this fires, `HighErrorRate` and `HighLatencyP95` are inhibited (they are symptoms).

## Impact
The service is fully unavailable: every request fails. Highest priority.

## What to check, in this order
1. Prometheus → Status → Target health: is `lab14-app` DOWN? What is the error text
   (`connection refused`, `no such host`, timeout)?
2. Is the container running? `docker compose ps lab14-app`
3. Why did it stop? `docker compose ps -a lab14-app` (status and exit code),
   `docker compose logs --tail 50 lab14-app` (look for a traceback, OOM), or in Loki:
   `{service="lab14-app"}` — the last lines before it stopped.
4. Does it answer directly? `curl -s localhost:8000/healthz` and `curl -s localhost:8000/metrics | head`
5. Alertmanager (http://localhost:9093): the alert is there, `HighErrorRate` is shown as inhibited.

## How to fix
- Start it again: `docker compose start lab14-app` (or `docker compose up -d lab14-app`).
- If it crashes on start — roll back to the previous image / config and `docker compose up -d --build lab14-app`.
- Check `up{job="lab14-app"} == 1` and wait for `[RESOLVED] AppDown` in the webhook output.

## Escalation
If not back in 10 min → the team lead / owner of `lab14-app` (Renata Akhmetshina, GitHub `RenataAkhmetshina`),
then the platform / infrastructure owner if Docker itself is the problem.
