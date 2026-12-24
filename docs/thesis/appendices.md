# Appendices

> **Reading note.** Everything in Appendices A–D and F is an **[Implemented]** fact of the current prototype and is **Internal** — verifiable directly from the repository (source files, the single Alembic migration, and the test suite) rather than from external literature. Appendix E (the real-data inventory) is the **[Proposed]** data-integration roadmap: those datasets are **not ingested by the prototype**; each row's provenance, DOI, and verification status live in [References §C](references.md#c-datasets-and-data-products) and every *unconfirmed* Indian-portal specification stays flagged **[Source verification required]**. No planned capability is described here as if it were working.

Cross-references: implementation narrative in [Chapter 7](ch07-implementation.md); methodology in [Chapter 4](ch04-methodology.md); system design in [Chapter 5](ch05-system-design.md).

---

## Appendix A — API Reference

The backend (FastAPI) mounts **seven routers** — `health`, `risk`, `layers`, `alerts`, `field_reports`, `priorities`, `sos` (`backend/app/main.py:44-50`) — exposing **22 HTTP endpoints**. `CORSMiddleware` is configured from `settings.CORS_ORIGINS` (default `http://localhost:5173`, `http://127.0.0.1:5173`; env-overridable, `config.py:82-85`), and `StaticFiles` serves uploaded media at `/media`. Read endpoints return GeoJSON `FeatureCollection`s produced in-database by `ST_AsGeoJSON` (no server-side geometry library). Write endpoints manage their own transaction (`get_db` does not auto-commit).

| # | Method | Path | Router | Purpose | Notes |
|---|---|---|---|---|---|
| 1 | GET | `/health` | health | Liveness `{"status":"ok"}` | Unauthenticated |
| 2 | GET | `/health/ready` | health | Readiness: DB `SELECT 1` | `503` if DB unreachable |
| 3 | GET | `/api/zones` | risk | Risk-zone `FeatureCollection` | `scenario` / `rainfall_24h` query params recolor |
| 4 | GET | `/api/zones/{zone_id}/risk` | risk | Per-zone risk detail | Score, level, confidence, factor breakdown |
| 5 | GET | `/api/zones/recompute` | risk | Recompute + persist `current_risk_level` | Headline demo; `scenario` param |
| 6 | GET | `/api/risk-at` | risk | Risk at a lat/lon point | Point→zone via `ST_Contains` + 25 km fallback |
| 7 | GET | `/api/districts` | layers | Districts `FeatureCollection` | |
| 8 | GET | `/api/roads` | layers | Roads `FeatureCollection` | MULTILINESTRING |
| 9 | GET | `/api/villages` | layers | Villages `FeatureCollection` | POINT + population |
| 10 | GET | `/api/infrastructure` | layers | Infrastructure `FeatureCollection` | Hospitals/bridges/schools/shelters |
| 11 | GET | `/api/incidents` | layers | Historical-incident `FeatureCollection` | Seeded landslide history |
| 12 | GET | `/api/alerts` | alerts | Early-warning list | Derived from orange/red zones |
| 13 | GET | `/api/field-reports` | field_reports | List field reports | |
| 14 | POST | `/api/field-reports` | field_reports | Create field report | **Idempotent** on `client_uuid` |
| 15 | POST | `/api/field-reports/{id}/media` | field_reports | Validated image upload | Allow-list + magic-byte + 8 MB cap |
| 16 | GET | `/api/priorities` | priorities | P1–P4 emergency priorities | Derived, deterministic |
| 17 | GET | `/api/response-resources` | priorities | Simulated response teams | Every row `is_simulated: true` |
| 18 | GET | `/api/sos` | sos | List SOS incidents | |
| 19 | POST | `/api/sos` | sos | Raise SOS | **Idempotent** on `client_uuid` (offline-first) |
| 20 | POST | `/api/sos/{id}/assign` | sos | Assign a response team | |
| 21 | PATCH | `/api/sos/{id}/status` | sos | Advance responder lifecycle | Forward-only state machine |
| 22 | POST | `/api/sos/{id}/escalate` | sos | Escalate | **Simulated** dispatch — never contacts a real agency |

**Idempotency contract (endpoints 14, 19).** A client-generated `client_uuid` is stored under a **unique constraint** (`field_reports.client_uuid`, created in migration `0001`). A retried submission after reconnection returns the *existing* record instead of creating a duplicate — the server-side guarantee behind offline-first SOS ([§5.6](ch05-system-design.md)).

---

## Appendix B — Database Schema

**18 tables; 9 geometry columns (all SRID 4326 / WGS 84); one hand-authored Alembic migration** `0001_initial.py` (`down_revision = None`). The migration runs `CREATE EXTENSION IF NOT EXISTS postgis`, creates GiST spatial indexes, and adds the `field_reports.client_uuid` unique constraint. **No second migration exists** — the schema is frozen; all subsequent capability was added *additively* (see the enum note below).

### B.1 Tables by module

| Table | Model module | Geometry | Role |
|---|---|---|---|
| `roles` | `organization.py` | — | RBAC roles |
| `users` | `organization.py` | — | Users |
| `audit_logs` | `audit.py` | — | Audit trail |
| `districts` | `geo.py` | **MULTIPOLYGON** | Administrative districts |
| `villages` | `geo.py` | **POINT** | Villages + population (exposure) |
| `roads` | `geo.py` | **MULTILINESTRING** | Road network (e.g. NH10 corridor) |
| `infrastructure` | `geo.py` | **POINT** | Hospitals, bridges, schools, shelters |
| `locations` | `geo.py` | **POINT** (NOT NULL) | Generic named locations |
| `risk_zones` | `hazard.py` | **MULTIPOLYGON** | Risk-assessment zones (map polygons) |
| `risk_predictions` | `hazard.py` | — | Per-zone risk output + `contributing_factors` JSONB |
| `weather_observations` | `hazard.py` | — | Weather records (provider seam target) |
| `terrain_data` | `hazard.py` | — | Static per-zone terrain factor |
| `sensor_readings` | `hazard.py` | — | Sensor time-series (schema present) |
| `landslide_incidents` | `hazard.py` | **POINT** (NOT NULL) | Historical inventory / training labels |
| `field_reports` | `field.py` | **POINT** | Citizen/field reports **and SOS** (see B.3) |
| `media_assets` | `field.py` | **POINT** | Uploaded media (geo-taggable) |
| `alerts` | `alert.py` | — | Derived early-warning alerts |
| `emergency_priorities` | `alert.py` | — | P1–P4 prioritization records |

The **9 geometry columns** are: `districts.geom`, `villages.geom`, `roads.geom`, `infrastructure.geom`, `locations.geom`, `risk_zones.geom`, `landslide_incidents.geom`, `field_reports.geom`, `media_assets.geom`.

### B.2 Additive-by-design enums *(honest limitation)*

Enum-typed columns use `native_enum=False` — VARCHAR(32)-backed, with **no database `CHECK` constraint** (`backend/app/models/base.py:25-47`). New enum values (e.g. the added `sos` / `flood` report categories, and `pending` / `assigned` SOS statuses) were therefore introduced **without a migration**. This is an **[Engineering heuristic]** that traded strict DB-level enum enforcement for schema stability during rapid prototyping — flagged as prototype debt in [§8.6](ch08-results-and-evaluation.md).

### B.3 JSONB reuse for the SOS slice *(honest limitation)*

An **SOS is a `field_reports` row with `category = sos`** — there are **no dedicated SOS or response-team tables**. Triage score, tier, team assignment, and escalation state are written into the nullable `cv_classification` JSONB column. This kept the entire SOS lifecycle **migration-free**, but overloads a column named for a different (unimplemented computer-vision) purpose — honest prototype debt, flagged in [§8.6](ch08-results-and-evaluation.md). The five response teams are **in code, not in the database** (Appendix D).

---

## Appendix C — Risk-Engine Specification

Source: `backend/app/services/risk_engine.py`; scientific framing in [§4.5](ch04-methodology.md) and [Chapter 6](ch06-machine-learning.md). The module docstring declares it *"a deterministic, fully explainable, weighted scoring model — **not** a machine-learning predictor and **not** an LLM"* (`risk_engine.py:1-19`). `MODEL_VERSION = "risk-proto-0.1.0"`.

### C.1 Factors, weights, normalization

Default weights are commented in source as *"PROTOTYPE demo weights — NOT government-standard"* (`config.py:90-95`) and are normalized to sum 1.0 at use time by `risk_weights()`:

| Factor | Default weight | Normalization to 0–100 | Type |
|---|---|---|---|
| Rainfall (24 h) | 0.30 | `min(100, mm / 1.5)` | Dynamic trigger |
| Slope | 0.25 | `min(100, deg / 45 × 100)` | Static susceptibility |
| Historical | 0.20 | pass-through (0–100) | Static susceptibility |
| Soil / antecedent moisture | 0.10 | `antecedent / 0.9` | Dynamic trigger |
| Terrain | 0.05 | pass-through (0–100) | Static susceptibility |
| Exposure | 0.10 | pass-through (0–100) | Consequence |

> **Scientific-honesty cross-reference.** These weights and normalizations are transparent **engineering heuristics for the demonstration**, *not* calibrated coefficients. The single-number rainfall term in particular does **not** represent the intensity–duration / antecedent-moisture science; the contradiction and the required modification (regional I–D thresholds + hold-out validation) are documented in [§2.3.3](ch02-literature-review.md).

### C.2 Score → level → display mapping

```
score = Σ  normalize(factorₙ) × weightₙ        # plain weighted sum, six factors

level   = red     if score ≥ 75
          orange  if score ≥ 50
          yellow  if score ≥ 25
          green   otherwise                     # stored RiskLevel enum (green|yellow|orange|red)

display = { green→LOW, yellow→MODERATE, orange→HIGH, red→CRITICAL }   # UI label only, no schema change
```

### C.3 Confidence *(deterministic, heuristic — never claims certainty)*

```
confidence  = 0.9                     # base
            × 0.7        if is_simulated
            − missing_signal_penalty  # for absent inputs
confidence  = min(confidence, 0.99)   # capped: never 1.0
```

### C.4 Output object

`compute_risk()` returns: `risk_score` (0–100), `risk_level` (enum), `display_level`, `confidence` (0–1), `factors: [{name, value, weight, contribution = value × weight, impact}]`, `is_simulated`, `model_version`, `recommended_action`, and an explicit `disclaimer` (*"a decision-support score, NOT a guaranteed prediction"*). This satisfies the standing rule that the engine emits score/level/factors/confidence and **never** a "guaranteed"/"100%" claim.

### C.5 Scenario constants *(demo only)*

Scenario rainfall is **hard-coded** (`risk_engine.py:44-48`): `normal 20 mm`, `heavy 90 mm`, `extreme 160 mm`. The read path rebuilds rainfall and other inputs from the **seeded** `RiskPrediction.contributing_factors["inputs"]` (`risk_state.py:46-67`). The Open-Meteo provider adapter is a tested, ready seam that **no live code path currently consumes** — so *"live weather feeding risk scores"* is **[Proposed]**, not **[Implemented]** ([§7.5](ch07-implementation.md)).

---

## Appendix D — Triage, Response and Lifecycle Specification

Deterministic and fully transparent; sources `backend/app/services/sos_triage.py`, `response_resources.py`, `backend/app/api/sos.py`. Framing in [§4.7](ch04-methodology.md), [§5.4](ch05-system-design.md).

### D.1 Triage score (`sos_triage.py`)

| Signal | Points |
|---|---|
| Zone risk = CRITICAL / HIGH / MODERATE / LOW / unknown | 40 / 30 / 15 / 5 / 10 |
| SOS base | +10 |
| Trapped | +30 |
| Medical need | +20 |
| Per person affected | +2 (capped at 20) |

### D.2 Priority tiers

```
P1  if score ≥ 70
P2  if score ≥ 45
P3  if score ≥ 25
P3  otherwise            # explicit FLOOR — no SOS is ever silently dropped to "no priority"
```

### D.3 Response recommendation *(simulated)*

- **Five teams `team-a … team-e`** (`team-e` marked **unavailable**), defined **in code, not in the database**; every team emits `is_simulated: true`.
- `recommend_response` sorts by **capability coverage, then distance**.
- Distances are **haversine straight-line estimates**, explicitly **not** routed ETAs (`sos_triage.py:55-66`) — an honest limitation, since no routing engine is integrated.

### D.4 Responder lifecycle (`sos.py`)

Forward-only state machine `RESPONDER_FLOW` (`sos.py:114`):

```
ASSIGNED → ACKNOWLEDGED → EN_ROUTE → ON_SITE → RESOLVED
```

Transition timestamps are server-stamped (`sos.py:493-495`). Ownership is checked with a **demo-grade** `X-Responder-Id` header (`sos.py:475-478`) — a prototype affordance, explicitly **not** production authentication. Escalation (endpoint 22) is a **simulated** dispatch and is labeled as such.

---

## Appendix E — Geospatial Dataset Inventory (Proposed real-data path)

> **Status: [Proposed] / [To Be Validated].** These are the candidate open datasets for the real-data integration described in objective 5 ([§1.4](ch01-introduction.md)) and evaluated in [§3.3–3.4](ch03-regional-and-data.md). **None is ingested by the prototype**, which runs entirely on seeded DEMO/SIMULATED data. Full provenance, DOIs, and reference citations are in [References §C](references.md#c-datasets-and-data-products). Indian-government-portal rows whose specifications could not be confirmed from an authoritative page remain **[Source verification required] (SVR)** and their specifics are **not** asserted. Per-dataset limitations for steep, cloud-prone NER/Sikkim terrain are in [§3.4](ch03-regional-and-data.md).

| Category | Dataset | Provider | Resolution | Cadence / epoch | Access | Status |
|---|---|---|---|---|---|---|
| DEM | SRTM (SRTMGL1 v003) | NASA JPL / LP DAAC | ~30 m | static (Feb 2000) | open | Verified |
| DEM | Copernicus DEM (GLO-30/90) | ESA/EU (Airbus) | ~30 / ~90 m DSM | static (2011–2015) | free (registered) | Verified |
| DEM | ASTER GDEM v3 (ASTGTM) | NASA/METI / LP DAAC | ~30 m | composite 2000–2013 | open | Verified |
| DEM | CartoDEM | NRSC/ISRO (Cartosat-1) | SVR | SVR | SVR | Citation verified; specs **SVR** |
| Rainfall | IMD gridded daily | IMD (Pune) | 0.25° (~25 km) | daily, 1901–2024 | free | Verified |
| Rainfall | GPM IMERG | NASA GPM | 0.1° (~10 km) | half-hourly | open | Verified (product DOI SVR) |
| Rainfall | ERA5-Land | ECMWF / Copernicus C3S | 0.1° (~9 km) | hourly, 1950– | free/open | Verified |
| Soil moisture | SMAP L3 (SPL3SMP v9) | NASA / NSIDC DAAC | 36 km | daily, 2015– | open | Verified |
| Soil moisture | ESA CCI Soil Moisture | ESA CCI | 0.25° (~25 km) | daily, 1978– | free/open | Verified |
| Optical/SAR | Sentinel-1 (C-SAR) | ESA/Copernicus | 5×20 m (IW) | 6–12-day repeat | free/open | Verified |
| Optical/SAR | Sentinel-2 (MSI) | ESA/Copernicus | 10/20/60 m | 5-day | free/open | Verified |
| Optical/SAR | Landsat 8/9 (OLI/TIRS) | USGS/NASA | 30 m | 16-day (8-day combined) | free/open | Verified |
| Land cover | ESA WorldCover | ESA (VITO-led) | 10 m | 2020 & 2021 epochs | CC-BY-4.0 | Verified |
| Land cover | NRSC / Bhuvan LULC | NRSC/ISRO | SVR | SVR | SVR | Existence confirmed; specs **SVR** |
| Soil/geology | FAO HWSD v2.0 | FAO & IIASA | ~1 km (30 arc-sec) | static (2023) | FAO portal | Verified (license SVR) |
| Soil/geology | NBSS&LUP soil maps | ICAR-NBSS&LUP | SVR | SVR | SVR | **SVR** (portals down) |
| Soil/geology | GSI Bhukosh / NLSM | GSI | 1:50,000 (macro NLSM) SVR | SVR | SVR | **SVR** (geoblocked) |
| Inventory | NASA GLC / COOLR | NASA GSFC | point events | 2007–2019 / ongoing | open | Verified |
| Inventory | India national inventory / Landslide Atlas 2023 | NRSC/ISRO | SVR | 1998–2022 (SVR) | SVR | Martha 2021 verified; Atlas specifics **SVR** |

---

## Appendix F — Configuration and Reproduction

### F.1 Key configuration (`backend/app/core/config.py`)

| Setting | Default | Purpose |
|---|---|---|
| `CORS_ORIGINS` | `http://localhost:5173`, `http://127.0.0.1:5173` | Frontend origins (env-overridable) |
| `RISK_W_RAINFALL` … `RISK_W_EXPOSURE` | 0.30 / 0.25 / 0.20 / 0.10 / 0.05 / 0.10 | Risk-engine weights (auto-normalized) |
| `WEATHER_PROVIDER` | `mock` | `mock` (DEMO/SIMULATED) or `open_meteo` (keyless, ready but unused) |
| `IN_REGION_MAX_KM` | 25 | Point→nearest-zone fallback radius (`risk_state.py`) |

No paid API key is required: the default weather provider is the simulated `mock`, and the real alternative (Open-Meteo) is keyless.

### F.2 Local run

```bash
cd backend
alembic upgrade head            # applies migration 0001 (already the head)
python -m app.seed.seed_sikkim  # idempotent Sikkim demo data
python -m app.seed.demo_incidents   # command-center board (4 SOS + 1 hazard report)
uvicorn app.main:app --reload   # API on :8000
```

```bash
cd frontend && npm install && npm run dev   # SPA on http://localhost:5173
```

```bash
cd backend && pytest -q          # 100 backend tests
cd frontend && npm run test      # 62 frontend (Vitest) cases
```

### F.3 Container / deployment

`backend/Dockerfile` (`python:3.12-slim`) sets `CMD ["/app/start.sh"]`; the entrypoint `backend/start.sh` (`set -e`) runs `alembic upgrade head` → `seed_sikkim` → `demo_incidents` → `exec uvicorn … --port ${PORT:-10000}`. The `render.yaml` blueprint provisions managed PostgreSQL 16 + a Docker backend (`healthCheckPath: /health/ready`) + a static frontend, setting `CORS_ORIGINS` and `WEATHER_PROVIDER=mock`. Local development uses `infra/docker-compose.yml` (`postgis/postgis:16-3.4`, MinIO, API). Only `LocalStorage` is implemented for media; MinIO/S3 is documented but **unimplemented**.

---

## Appendix G — Glossary and Acronyms

### G.1 Institutions and programmes

| Term | Meaning |
|---|---|
| MDoNER | Ministry of Development of the North Eastern Region (SIH 2026 PS 26001 owner) |
| NER | North-Eastern Region of India |
| GSI | Geological Survey of India — national nodal agency for landslides *(mandate cross-referenced to [§3.1](ch03-regional-and-data.md))* |
| IMD | India Meteorological Department |
| ISRO / NRSC | Indian Space Research Organisation / National Remote Sensing Centre |
| NDMA / SDMA | National / State Disaster Management Authority |
| NDRF / SDRF | National / State Disaster Response Force |
| SIH | Smart India Hackathon |

### G.2 Hazard science and systems

| Term | Meaning |
|---|---|
| LSM | Landslide Susceptibility Mapping |
| (L)EWS | (Landslide) Early-Warning System |
| I–D threshold | Rainfall Intensity–Duration triggering threshold (§2.3) |
| Antecedent rainfall/moisture | Rain/soil-water accumulated *before* a triggering event |
| GLOF | Glacial Lake Outburst Flood (e.g. South Lhonak, Oct 2023 — cross-ref [§3.2](ch03-regional-and-data.md)) |
| LHASA | NASA's Landslide Hazard Assessment for Situational Awareness |
| TWI | Topographic Wetness Index |

### G.3 Data and geospatial

| Term | Meaning |
|---|---|
| DEM / DSM | Digital Elevation / Surface Model |
| SAR / InSAR | Synthetic-Aperture Radar / Interferometric SAR (deformation) |
| LULC | Land Use / Land Cover |
| GeoJSON | JSON geospatial interchange format (all layer endpoints emit it) |
| PostGIS | Spatial extension of PostgreSQL |
| SRID 4326 | WGS 84 lat/lon coordinate reference system |
| WKT | Well-Known Text geometry representation |
| `ST_*` | PostGIS spatial SQL functions (`ST_AsGeoJSON`, `ST_Contains`, `ST_DWithin`, …) |

### G.4 Machine learning (roadmap — Chapter 6)

| Term | Meaning |
|---|---|
| RF / XGBoost | Random Forest / gradient-boosted trees (defensible LSM default) |
| PR-AUC / ROC-AUC | Precision–Recall / Receiver-Operating-Characteristic Area Under Curve |
| SHAP / PDP | SHapley Additive exPlanations / Partial Dependence Plot (explainability) |
| Spatial-block CV | Cross-validation with spatially separated folds (leakage control) |

### G.5 Prototype-specific

| Term | Meaning |
|---|---|
| SOS | Citizen distress signal (a `field_reports` row with `category = sos`) |
| P1–P4 | Emergency priority tiers (Appendix D) |
| `client_uuid` | Client-generated key enforcing idempotent offline-first sync |
| DEMO/SIMULATED | Mandatory label on every non-real record ([§1.5](ch01-introduction.md)) |
| `risk-proto-0.1.0` | `MODEL_VERSION` of the deterministic risk engine |

---

_Related: [References](references.md) · [Research Quality-Control Audit](research-audit.md) · [Jury Defense](jury-defense.md)._
