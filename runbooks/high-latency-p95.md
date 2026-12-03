# Runbook: HighLatencyP95 (severity: ticket)

p95 latency of lab14-app is above 0.5 s for 1 minute.
Check: the Grafana panel "p95 by route"; Loki `{service="lab14-app"} | json | duration_ms > 500`.
Fix: `curl -s -X POST "http://localhost:8000/chaos?slow_ms=0"`, roll back a slow release, or fix the slow dependency.
