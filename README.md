# Smart-Vehicle-Data-Platform-
Companies operating large vehicle fleets lose money and risk lives due to unexpected breakdowns. Although vehicle components gradually degrade, warning signs often exist in vehicle data long before failure. Without intelligent monitoring, these signs go unnoticed, leading to costly repairs, delays, stranded drivers and potential safety incidents.
# Smart Vehicle Data Platform

**Early-warning condition monitoring for EV fleets.** It ingests vehicle telemetry, learns what *normal* looks like for each individual vehicle, flags developing faults hours before a simple limit alarm would, and turns them into a short, explained, actionable maintenance list.


## The problem

Fleet operators (delivery, ride-hailing, public transport, logistics) lose money and safety margin to **unplanned breakdowns**. Two things make this hard to prevent:

1. **Fixed thresholds are blunt.** A "battery > 45 °C" alarm fires only once the fault is advanced, and it also fires on harmless one-off spikes, so people learn to ignore it (*alert fatigue*).
2. **Every vehicle is different.** 40 °C may be normal for one vehicle at speed on a hot day and alarming for another.

This platform addresses both: it compares each vehicle to **its own baseline at the same load**, ignores transient spikes, and delivers a **plain-English reason and recommended next step** for each incident, with an acknowledge/resolve workflow so nothing gets lost.

> **Decision support only.** Limits are illustrative defaults; real limits come from the manufacturer. Never use this as the sole basis for deciding a vehicle is safe to drive.

## Results (synthetic fleets with known, injected faults)

`python -m scripts.evaluate --seeds 40` → 80 fault cases and 80 healthy-vehicle runs:

| Metric | This platform | Naive "reading > limit" rule |
|---|---|---|
| Faults detected | **80 / 80** | n/a (fires late) |
| Alarm timing | median **6.5 h earlier** than the naive rule (range 0.2–14.2 h) | baseline |
| False alarms on healthy vehicles | **0 / 80** runs | 40 / 80 runs (a harmless spike trips it) |

Median detection delay after true fault onset: 5.8 h. **Honest caveat:** these numbers prove the *logic* on simulated data. Real-world accuracy requires real fleet data with verified repair outcomes (see Roadmap).

## How it works

```mermaid
flowchart LR
  A[Telemetry: CSV / API / simulator] --> B[Validate + de-duplicate]
  B --> C[(SQLite)]
  C --> D[Per-vehicle baseline<br/>signal = f(load)]
  D --> E[Risk score<br/>limits + drift + Isolation Forest]
  E --> F[Incident engine<br/>persistence + clear rules]
  F --> G[FastAPI]
  G --> H[Streamlit dashboard]
```

1. **Own normal.** Each vehicle's earliest readings fit `signal = a + b × load` (speed for temperatures/vibration, state of charge for voltage).
2. **Drift.** A rolling median of the deviation, measured in that vehicle's own noise units, is robust to spikes but follows real ramps.
3. **Limits.** Median-filtered readings beyond warning/critical limits add risk irrespective of history.
4. **Pattern check.** An Isolation Forest trained only on early baseline behaviour (no fabricated labels) adds *supporting* evidence for unusual combinations; it cannot open an incident alone.
5. **Incidents.** Opens after 4 consecutive elevated readings, closes after 6 normal ones; offline vehicles (no data for 2 h) get their own incident. Each carries an explanation and a recommended action; a trend projection estimates hours until a warning limit.

## Quick start (Python 3.10+)

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1          # Windows PowerShell   (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt

python -m src.ingest --demo         # load synthetic fleet, train, score
uvicorn api.main:app --reload       # terminal 1  -> http://127.0.0.1:8000/docs
streamlit run dashboard/app.py      # terminal 2  -> http://localhost:8501
python -m pytest                    # 26 tests
```

## Using your own data

Send a CSV (dashboard sidebar, or `python -m src.ingest --csv file.csv`) with columns:

`vehicle_id, timestamp, speed_kmh, battery_temp_c, battery_voltage_v, state_of_charge_pct, motor_temp_c, vibration_mm_s, odometer_km`

Timestamps without a zone are treated as UTC. Impossible values are rejected, duplicates ignored, missing sensor values tolerated. A vehicle needs roughly 60 readings before its own baseline is trusted (until then the fleet average is used). `data/sample_telemetry.csv` is an example (historical, so its vehicles correctly show as *Offline*). Live systems can `POST /telemetry` with `{"readings": [...]}`.

## API

| Endpoint | Purpose |
|---|---|
| `GET /vehicles`, `/fleet/summary` | Fleet status, KPIs |
| `GET /vehicles/{id}/history` | Readings with scores and explanations |
| `GET /incidents` | Incidents (`status`, `active_only` filters) |
| `POST /incidents/{id}/acknowledge` · `/resolve` | Maintenance workflow (optional note) |
| `POST /telemetry` | Ingest real readings (validated, de-duplicated, re-scored) |
| `POST /demo/reset` · `POST /train` | Reload demo fleet · refit anomaly model |
| `GET /model/info`, `/health` | Transparency: limits, rules, version |

Set `API_KEY` to require an `X-API-Key` header on write endpoints.

## Project layout

```text
api/main.py          FastAPI service
dashboard/app.py     Streamlit UI (action list, vehicle detail, data health, how it works)
ml/config.py         Limits, windows, wording: the single source of truth
ml/features.py       Per-vehicle baselines and drift features
ml/risk_model.py     Hybrid explainable risk scoring
src/alerts.py        Incident rules (persistence, clearing, offline)
src/pipeline.py      ingest -> score -> incidents -> fleet status
src/database.py      SQLite schema
src/models.py        Input validation
src/simulator.py     Fleet simulator with gradual faults
scripts/evaluate.py  Ground-truth evaluation
tests/               26 tests
```

## Limitations and roadmap

- **Synthetic data only so far.** Next: a permissioned telematics source (OBD-II logger or an OEM/telematics API) and service-history labels to measure precision/recall on a held-out period.
- Scoring recomputes the whole fleet each time: fine for hundreds of vehicles; at scale, make it incremental per vehicle.
- SQLite → PostgreSQL for multi-user deployment; add per-user authentication and audit logs.
- Containerise (Docker) and deploy; add notifications (email/WhatsApp/Slack) for new High incidents.
- Add cost modelling (breakdown cost avoided vs. inspection cost) to tune thresholds per operator.

MIT licence.
