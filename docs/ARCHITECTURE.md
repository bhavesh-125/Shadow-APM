# ShadowAPM — Architecture Notes

## Design principle: the production path never depends on the sandbox

The single most important property of this system is enforced structurally,
not just by convention:

- `proxy/app/main.py` calls the production service (`sample-api`) and
  returns that response to the caller **before** the sandbox mirror is even
  started (`asyncio.create_task(...)` is called after the response object is
  already built). Any exception, timeout, or slowness in the sandbox path
  cannot propagate back to the caller.
- `sandbox-api` is the *only* service where `common/db.ChaosExperiment` rows
  are ever read and applied. `sample-api` has no chaos hooks and no
  dependency on the chaos-engine or the database at all.

## Data flow for one request

1. A client calls `POST /orders` on the **proxy** (port 8000).
2. Proxy forwards synchronously to `sample-api`, returns the real response.
3. Proxy sanitises the request body/headers (`common/pii.py`) and fires an
   async mirror call to `sandbox-api`, tagging it with a shared
   `request_id` so the two legs can be correlated later.
4. `sandbox-api` checks `chaos_experiments` for anything matching the
   request path. If a fault is active, it's injected (extra latency, a
   forced 5xx, a forced timeout, or a simulated dependency failure) instead
   of / before the normal business logic runs.
5. Both legs write a row to `telemetry_events` (`source="production"` /
   `source="sandbox"`).
6. `anomaly-detector` periodically retrains an Isolation Forest on sandbox
   telemetry (features: latency, status bucket, error flag) and scores new
   rows, writing `anomaly_scores`.
7. `rca-agent`, given a `request_id`, gathers the telemetry row, any
   matching chaos experiment, the anomaly score, and a small baseline
   sample of normal traffic on the same path — then asks a local LLM (or
   falls back to a deterministic explanation) to summarise the root cause,
   strictly grounded in that evidence. The evidence is stored alongside the
   explanation so it's independently verifiable.

## Why Isolation Forest (not a deep model)

The problem is unsupervised outlier detection on a handful of numeric
features (latency, status bucket, error flag) — a classical algorithm is
both sufficient and appropriate here, and (per Section 9 of the feasibility
document) runs comfortably on a laptop CPU with no GPU, keeping the whole
project free-tier.

## Why Ollama with a rule-based fallback (not only a hosted LLM)

Per the Review-II risk register (Section 12.2, risks #1 and #5): a hosted
LLM API can rate-limit, go down, or produce a hallucinated explanation. The
RCA agent always tries the local, free Ollama model first, and — critically
— **never** returns a hallucinated-looking result silently. If Ollama is
unreachable, it falls back to a fully deterministic explanation built only
from the same evidence dict, so the output is always at least as
trustworthy as the raw telemetry itself.

## Extending this project

- Swap the Isolation Forest for a supervised model once you have labelled
  incident data.
- Add more fault types to `sandbox-api/app/main.py` (`apply_chaos`) and
  `chaos-engine` (`VALID_FAULTS`).
- Add authentication to the proxy before pointing it at anything beyond a
  local demo service.
- Convert `telemetry_events` into a proper TimescaleDB hypertable (see
  `scripts/init_hypertable.sh`) once data volume grows.
