# observability-stack

Prometheus + Grafana + k6 — local stack with production patterns. One command to run everything.

## Quick start

```bash
docker compose up --build
```

| Service    | URL                          |
|------------|------------------------------|
| Demo app   | http://localhost:8080/health |
| Metrics    | http://localhost:8080/metrics|
| Prometheus | http://localhost:9090        |
| Grafana    | http://localhost:3000        |

Grafana login: `admin` / `admin`

## Load testing

```bash
# Smoke test (<30s)
docker compose --profile smoke run --rm k6-smoke

# Ramping load test: 0→50→100→0 over 3 minutes
# Writes k6 metrics to Prometheus remote write
docker compose --profile load run --rm k6-load
```

Thresholds: p95 < 500ms, error rate < 1%.

## App endpoints

| Path      | Description                          |
|-----------|--------------------------------------|
| `/health` | Liveness/readiness                   |
| `/metrics`| Prometheus metrics                   |
| `/slow`   | Random delay 50–500ms, 2% error rate |

## Metrics exposed

- `http_requests_total{method, path, status}`
- `http_request_duration_seconds{method, path}`
- `http_errors_total`

## Architecture

```
k6 load test ──→ demo app :8080 ──→ /metrics
                        ↑                ↓
                   /slow endpoint    Prometheus :9090
                                         ↓
                                    Grafana :3000
```

k6 sends its own metrics via Prometheus remote write (`experimental-prometheus-rw`), so Grafana shows both app and load test data.

## Run app locally (without Docker)

```bash
cd app
go mod tidy
go run main.go
```

## License

Apache License 2.0
