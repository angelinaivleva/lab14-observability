# Runbook: HighErrorRate (severity: page)

## What it means
More than 2% of requests to lab14-app returned 5xx for at least 1 minute (with more than 0.5 req/s).

## Impact
Users get failed requests (503 "database timeout" on /api/orders).

## What to check, in order
1. Is the app up? `up{job="lab14-app"}`. If AppDown fires, use app-down.md.
2. How bad, since when? `job:http_errors:ratio_rate1m{job="lab14-app"}` and the Grafana panel "Errors — 5xx ratio".
3. Which route? `sum by (route, status) (rate(http_requests_total{job="lab14-app", status=~"5.."}[1m]))`
4. Logs in Loki: `{service="lab14-app"} | json | status >= 500`, then pick a request_id: `{service="lab14-app"} |= "<request_id>"`
5. Recent changes: `docker compose logs --since 15m lab14-app | grep -i chaos`

## How to fix
- Chaos/config switched on: `curl -s -X POST "http://localhost:8000/chaos?error_rate=0"`
- Bad release: roll back to the previous image, `docker compose up -d lab14-app`
- Database down: fix the database, then check that the ratio goes back to 0.
- Wait for [RESOLVED] HighErrorRate in the webhook output.

## Escalation
1. On-call developer of lab14-app  2. DevOps on-call (database/infra)  3. Team lead after 30 min
