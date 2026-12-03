# lab14-observability

Practice 14 — Observability, Track B (Docker Compose).

A small Flask app with RED metrics and JSON logs, monitored by Prometheus, Alertmanager, Grafana, Loki and Alloy.

| Service | URL |
|---|---|
| App | http://localhost:8000 |
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |
| Grafana | http://localhost:3000 |
| Loki | http://localhost:3100 |

## Run
    echo "GRAFANA_PASSWORD=$(openssl rand -hex 12)" > .env
    docker compose up -d --build
    docker compose ps
