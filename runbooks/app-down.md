# Runbook: AppDown (severity: page)

## What it means
Prometheus can't scrape lab14-app for 30 s (`up == 0`), or there is no target at all (`absent(up)`).

## Impact
The whole service is unavailable. HighErrorRate and HighLatencyP95 are inhibited while this fires.

## What to check, in order
1. Prometheus → Status → Target health → lab14-app: read the error. Query: `up{job="lab14-app"}`
2. Is the container running? `docker compose ps lab14-app`
3. Why did it stop? `docker compose logs --tail 50 lab14-app`
4. Does it answer? `curl -s localhost:8000/healthz`

## How to fix
- Stopped: `docker compose start lab14-app`
- Crashes on start: roll back to the last good image, `docker compose up -d lab14-app`
- OOM killed: raise the memory limit or find the leak.
- Wait for [RESOLVED] AppDown in the webhook output.

## Escalation
1. On-call developer of lab14-app  2. DevOps on-call (host/Docker broken)  3. Team lead after 15 min
