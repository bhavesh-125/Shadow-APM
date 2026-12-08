# ShadowAPM — API Reference

All services expose interactive Swagger docs at `/docs` when running
(e.g. http://localhost:8003/docs for chaos-engine).

## proxy (port 8000)
- `ANY /{path}` — mirrors the request. Send your real traffic here, not
  directly to `sample-api`.

## chaos-engine (port 8003)
- `GET /experiments` — list all configured experiments
- `POST /experiments` — create one:
  ```json
  {"name": "latency spike", "target_path": "/orders", "fault_type": "latency", "params": {"delay_ms": 700}, "active": true}
  ```
  `fault_type` ∈ `latency | error_5xx | timeout | dependency_failure`
- `PATCH /experiments/{id}` — `{"active": false}` or update `params`
- `DELETE /experiments/{id}`

## anomaly-detector (port 8004)
- `POST /train?contamination=0.1` — retrain Isolation Forest on all sandbox telemetry
- `POST /score?limit=200` — score the most recent N sandbox telemetry rows
- `GET /model` — current model status

## rca-agent (port 8005)
- `POST /rca` — `{"request_id": "..."}` → generates and stores a root-cause report
- `GET /rca?limit=50` — list recent reports

## Telemetry (read directly from Postgres/TimescaleDB, or add a read endpoint)
Table `telemetry_events`: `request_id, source (production|sandbox), path,
method, status_code, latency_ms, is_chaos, fault_type, error, timestamp`
