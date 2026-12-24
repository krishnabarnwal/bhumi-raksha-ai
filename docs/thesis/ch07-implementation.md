# Chapter 7 — Implementation

> **Reading note.** This chapter documents the system **as actually built**. Every capability claim is grounded in the source tree (`file:line` references), and the boundary between what is **[Implemented]**, what runs on **[Simulated / DEMO]** data, and what is **[Proposed]** / stub-only is stated explicitly. The authoritative status matrix is [§7.7](#77-implementation-status-implemented--under-validation--planned). Design rationale (the *why*) is in [Chapter 5](ch05-system-design.md); this chapter is the *what and where*.

---

## 7.0 Summary of the as-built system

Bhumi-Raksha-AI is, today, a **working prototype**: a FastAPI + PostgreSQL/PostGIS backend, a deterministic explainable risk-scoring service, a full citizen-SOS lifecycle with offline-first idempotent synchronization, and a bilingual React + MapLibre frontend with a Command-Center and a Citizen view. **All served hazard data are demonstration/simulated data, labeled as such in the API (`is_simulated`) and the UI (`DEMO / SIMULATED DATA` badge).** Several capabilities are deliberately *seam-only or stubbed* and are **not** presented as real: live weather feeding risk scores, any real-agency dispatch (explicitly simulated), computer-vision classification, CAP/SMS alert dissemination, MinIO/S3 object storage, and user authentication/RBAC. These are enumerated in [§7.7](#77-implementation-status-implemented--under-validation--planned).

## 7.1 Frontend

**Stack** (`frontend/package.json`): React 19.2, `maplibre-gl` 5.24, Vite 8.2, TypeScript 6.0, Vitest 3.2, oxlint. The API base URL is build-time configuration `VITE_API_BASE` (default `http://localhost:8000`, `frontend/.env`).

- **Two views** (`frontend/src/App.tsx`): a `View = "command" | "citizen"` switch. The app loads all map layers in parallel, polls SOS incidents every 5 s, and renders a persistent `DEMO / SIMULATED DATA` header badge (`App.tsx:336`). It wires the assign / advance-lifecycle / escalate handlers to the backend.
- **Typed API layer** (`frontend/src/api.ts`): fetch wrappers for every endpoint, including the full SOS set.
- **Command-Center map** (`frontend/src/MapView.tsx`): a MapLibre map with layers for districts, risk zones (fill / outline / selected), roads, historical incidents, infrastructure, villages (with labels), field reports, and SOS incidents (halo / selected / circle / label, colored by priority P1–P4), plus a draft location pin. It uses OpenStreetMap raster base tiles (chosen to be offline-tolerant — the vector overlays render even if base tiles fail to load), initial center `[88.5, 27.55]`, zoom 8.2.
- **Citizen App** (`frontend/src/CitizenApp.tsx`): pages *home / report / my-reports / info*; an always-visible SOS button; location presets (including a deliberately out-of-region Guwahati case to demonstrate the in-region guard); hazard reporting; a "My Reports" list persisted in `localStorage`; a Safety/112 dialer; and offline submission through the `useOfflineSos` hook.
- **Internationalization** (`frontend/src/i18n/`): an `I18nProvider` / `useT` pair; `LANGS = ["en","hi"]`; the Hindi bundle (`hi.ts`) is genuine Devanagari and is **type-locked** to the English `TranslationKey` union, so a missing translation key fails the TypeScript build rather than silently falling back.
- **Theme** (`frontend/src/theme/theme.ts`): dark/light, default dark.
- **Offline lifecycle mirror** (`frontend/src/sos/lifecycle.ts`): mirrors the backend responder state machine with `nextAction` / `lifecycleSteps` / `timeline` helpers so the UI can render the correct next action without a round-trip.

## 7.2 Backend

**App factory and wiring** (`backend/app/main.py`): a `create_app()` factory builds the FastAPI app. `CORSMiddleware` is configured from `settings.CORS_ORIGINS` (default `http://localhost:5173`, `http://127.0.0.1:5173`; env-overridable — `backend/app/core/config.py:82-85`). Seven routers are mounted — `health`, `risk`, `layers`, `alerts`, `field_reports`, `priorities`, `sos` (`main.py:44-50`) — and `StaticFiles` serves uploaded media at `/media` (`main.py:54-60`).

**Endpoint inventory — 22 HTTP endpoints across 7 routers:**

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Liveness `{"status":"ok"}` |
| GET | `/health/ready` | Readiness: DB `SELECT 1`, `503` if unreachable |
| GET | `/api/zones` | Risk-zone `FeatureCollection`; `scenario` / `rainfall_24h` recolor |
| GET | `/api/zones/{zone_id}/risk` | Per-zone risk detail (score, level, factors) |
| GET | `/api/zones/recompute` | Recompute and persist `current_risk_level` |
| GET | `/api/districts` | Districts `FeatureCollection` |
| GET | `/api/roads` | Roads `FeatureCollection` |
| GET | `/api/villages` | Villages `FeatureCollection` |
| GET | `/api/infrastructure` | Infrastructure `FeatureCollection` |
| GET | `/api/incidents` | Historical-incident `FeatureCollection` |
| GET | `/api/alerts` | Early-warning list (derived from orange/red zones) |
| GET | `/api/field-reports` | List field reports |
| POST | `/api/field-reports` | Create report (idempotent on `client_uuid`) |
| POST | `/api/field-reports/{id}/media` | Validated image upload |
| GET | `/api/priorities` | P1–P4 emergency priorities (derived) |
| GET | `/api/response-resources` | Simulated response teams |
| GET | `/api/risk-at` | Risk at a lat/lon point |
| GET | `/api/sos` | List SOS incidents |
| POST | `/api/sos` | Raise SOS (idempotent on `client_uuid`) |
| POST | `/api/sos/{id}/assign` | Assign a response team |
| PATCH | `/api/sos/{id}/status` | Advance responder lifecycle |
| POST | `/api/sos/{id}/escalate` | Escalate (**simulated** dispatch) |

**Risk engine** (`backend/app/services/risk_engine.py`) — see [§4.5](ch04-methodology.md) and [Chapter 6](ch06-machine-learning.md) for the scientific framing. The module docstring states it is *"A deterministic, fully explainable, weighted scoring model — **not** a machine-learning predictor and **not** an LLM"* (`risk_engine.py:1-19`); `MODEL_VERSION = "risk-proto-0.1.0"`. Six factors with default weights (`config.py:90-95`, commented *"PROTOTYPE demo weights — NOT government-standard"*): rainfall 0.30, slope 0.25, historical 0.20, soil 0.10, terrain 0.05, exposure 0.10, normalized to sum 1.0 at use time by `risk_weights()`. Per-factor normalization to 0–100 is explicit and monotonic (rainfall `mm/1.5`; slope `deg/45×100`; soil `antecedent/0.9`; historical/terrain/exposure pass-through). Score is a plain weighted sum `Σ(factorₙ × weightₙ)`; the level thresholds are `≥75 red, ≥50 orange, ≥25 yellow, else green` with a display map `green→LOW, yellow→MODERATE, orange→HIGH, red→CRITICAL`. The `confidence` value is itself **deterministic and heuristic** (`base 0.9`, `×0.7` if simulated, a missing-signal penalty, capped at `0.99` so it never claims certainty). Output carries `recommended_action` and an explicit `disclaimer` (*"a decision-support score, NOT a guaranteed prediction"*).

**SOS triage and response** (deterministic; [§4.7](ch04-methodology.md), [§5.4](ch05-system-design.md)):
- `sos_triage.py` scores an incident from risk level (CRITICAL 40 / HIGH 30 / MODERATE 15 / LOW 5 / unknown 10), SOS base 10, trapped +30, medical +20, and per-person +2 (capped 20); tiers P1 ≥ 70, P2 ≥ 45, P3 ≥ 25, with a **floor tier of P3** so no SOS is ever silently dropped to "no priority."
- `response_resources.py` provides five **simulated** teams (`team-a`…`team-e`, `team-e` unavailable), *in code, not in the database*, each emitting `is_simulated: true`; `recommend_response` sorts by capability coverage then distance.
- Distances are **haversine straight-line estimates**, explicitly *not* routed ETAs (`sos_triage.py:55-66`) — an honest limitation given no routing engine is integrated.

**Responder lifecycle** (`backend/app/api/sos.py`): a forward-only state machine `ASSIGNED → ACKNOWLEDGED → EN_ROUTE → ON_SITE → RESOLVED` (`RESPONDER_FLOW`, `sos.py:114`) with server-stamped transition timestamps (`:493-495`) and a **demo-grade** `X-Responder-Id` header ownership check (`:475-478`) — a prototype affordance, explicitly *not* production authentication.

## 7.3 Database

- **18 tables, 9 geometry columns (SRID 4326)**, defined with SQLAlchemy + GeoAlchemy2; one hand-authored Alembic migration `0001_initial.py` (`down_revision = None`) creates the schema and runs `CREATE EXTENSION IF NOT EXISTS postgis`, GiST spatial indexes, and the `field_reports.client_uuid` **unique** constraint. **No second migration exists** — the prototype's schema is frozen.
- **Additive-by-design enums**: enum columns use `native_enum=False` (VARCHAR(32)-backed, no DB `CHECK`), so new enum values (e.g., the added `sos`/`flood` report categories, `pending`/`assigned` statuses) were introduced **without a migration** (`backend/app/models/base.py:25-47`). This is an [Engineering heuristic] that traded strict DB-level enum enforcement for schema stability during rapid prototyping — a limitation noted in [§8.6](ch08-results-and-evaluation.md).
- **JSONB reuse for the SOS slice**: an SOS *is* a `FieldReport` with `category = sos`; there are **no dedicated SOS or response-team tables**. Triage/assignment/escalation state is written into the nullable `cv_classification` JSONB column. This kept the SOS lifecycle migration-free but overloads a column named for a different (unimplemented) purpose — an honest piece of prototype debt, flagged in [§8.6](ch08-results-and-evaluation.md).

## 7.4 GIS implementation

- Read endpoints emit GeoJSON directly from PostGIS via `ST_AsGeoJSON` (no server-side geometry library needed).
- Spatial logic uses `ST_Contains`, `ST_Intersects`, `ST_DWithin`, `ST_Distance`, and `ST_MakePoint`/`ST_SetSRID`.
- **Point → zone resolution** (`backend/app/services/risk_state.py:97-143`): a lat/lon is resolved to a risk zone by `ST_Contains`, falling back to the nearest zone by geography within `IN_REGION_MAX_KM = 25 km`; beyond that the point is treated as out-of-region (the Citizen App's Guwahati preset exercises this path).
- **Exposure** (`backend/app/services/exposure.py`): roads/villages/infrastructure intersecting or within range of a zone are found with `ST_Intersects` / `ST_DWithin`, feeding the alert "affected assets" list.

## 7.5 Data pipeline and the provider seam

- A **weather-provider seam** exists (`backend/app/providers/`): a factory selects `mock` (default; `name = "DEMO/SIMULATED"`, deterministic SHA-256-seeded pseudo-values) or `open_meteo` (a real, keyless forecast+archive HTTP adapter, `is_simulated = false`). All provider DTOs carry `source` + `is_simulated` provenance.
- **Honest caveat (important).** The Open-Meteo adapter is a **tested, ready seam that no live code path currently consumes.** `get_weather_provider` is referenced only inside the `providers/` package, the models, and tests — it is **not** imported or called by any endpoint or service. The risk read path rebuilds rainfall and other inputs from the **seeded** `RiskPrediction.contributing_factors["inputs"]` (`risk_state.py:46-67`), and scenario rainfall comes from **hard-coded constants** (`normal 20 / heavy 90 / extreme 160 mm`, `risk_engine.py:44-48`). Therefore **"live weather feeding risk scores" is [Proposed], not [Implemented]** — the seam is built and unit-tested, but wiring it into the risk path is future work ([§7.7](#77-implementation-status-implemented--under-validation--planned)).
- **Seeds** (idempotent, all rows tagged DEMO/SIMULATED): `seed_sikkim.py` lays demo data over *real Sikkim geography* — 4 districts, 12 risk zones (e.g., Chungthang CRITICAL), 12 villages, 10 infrastructure points, 3 roads, 8 historical incidents — storing engine inputs into `RiskPrediction.contributing_factors["inputs"]`. `demo_incidents.py` seeds the command-center board: 4 SOS incidents (A pending/CRITICAL, B acknowledged, C en-route, D resolved) plus 1 HIGH hazard report (E), each with a `demo-incident-*` `client_uuid` and a `[DEMO]`-prefixed description; its `--reset`/`--purge` touch *only* the demo rows they created and can never remove a real citizen submission.

## 7.6 Deployment

- **Container**: `backend/Dockerfile` (`python:3.12-slim`) installs the package and sets `CMD ["/app/start.sh"]`. The entrypoint `backend/start.sh` (`set -e`) runs `alembic upgrade head` → `seed_sikkim` → `demo_incidents` → `exec uvicorn … --port ${PORT:-10000}`. (The move from a `render.yaml` `dockerCommand` string to this executable entrypoint fixed a prior Render exit-127; see [Deployment Guide §4](../02-deployment.md).)
- **Blueprint**: `render.yaml` provisions managed PostgreSQL 16 + a Docker backend (`healthCheckPath: /health/ready`) + a static frontend, and sets `CORS_ORIGINS` and `WEATHER_PROVIDER=mock`.
- **Local dev**: `infra/docker-compose.yml` brings up `postgis/postgis:16-3.4`, MinIO, and the API.
- **Object storage**: only `LocalStorage` is implemented; `validate_image` enforces an allow-list (jpeg/png/webp), magic-byte sniffing, and an 8 MB cap ([§5.5](ch05-system-design.md), security). MinIO/S3 is documented but **unimplemented**.

## 7.7 Implementation status: Implemented / Under validation / Planned

> This is the §25 honesty core. **Nothing below the "Implemented" band may be presented as a working capability.**

**Implemented (runs today, on DEMO/SIMULATED data):**

- FastAPI app factory, CORS, media mount; **22 REST endpoints / 7 routers**.
- Deterministic, explainable **weighted risk engine** (not ML, not an LLM) with configurable normalized weights and a heuristic confidence that never reaches 1.0.
- **PostGIS spatial model** — 18 tables / 9 geometry columns; single Alembic migration.
- **SOS lifecycle** — submission, deterministic triage (P1–P4), simulated team recommendation, forward-only responder state machine with server timestamps.
- **Offline-first SOS** — IndexedDB outbox + retry sync + **server-side idempotency** (`client_uuid` unique + pre-insert lookup + `IntegrityError` rollback).
- **Bilingual React/MapLibre frontend** (Command Center + Citizen App), EN/HI, dark/light.
- **Validated local photo upload**; deploy artifacts (Docker, `start.sh`, `render.yaml`, compose).
- **100 backend test functions** (10 files, pytest) and **62 frontend test cases** (7 files, Vitest).

**Under validation / seam-only (built but not wired to real data, or needs empirical validation before use):**

- **Weather-provider seam** — Open-Meteo adapter is real and unit-tested but **consumed by no live path**; wiring it in is the first real-data step.
- **Risk weights and thresholds** — labeled *"NOT government-standard"*; require regional calibration and validation ([§2.3](ch02-literature-review.md), [§4.5](ch04-methodology.md)) before any operational use.

**Planned / not implemented (must not be shown as real):**

- **Live weather → risk score** wiring; ingestion of real DEM/satellite/soil-moisture datasets.
- **Any real-agency dispatch** — dispatch is *simulated* (`DemoResponseDispatcher` returns `reference: "SIM-…"`, `is_simulated: true`, *"no real agency was contacted"*; provider labels suffixed *"(SIMULATED)"*).
- **Computer-vision classification** — no CV code or libraries in the repo; the `cv_classification` column is (currently) reused for SOS metadata.
- **CAP/SACHET alert dissemination** — `Alert.cap_xml` is defined but never populated; `/api/alerts` derives warnings on the fly and persists no rows.
- **User authentication / RBAC** — `User`/`Role` tables exist; no auth logic (responder identity is a demo header).
- **MinIO/S3** object storage; **trained ML susceptibility model** ([Chapter 6](ch06-machine-learning.md)).

---

_Next: [Chapter 8 — Results and Evaluation](ch08-results-and-evaluation.md). Design rationale for the above is in [Chapter 5 — System Design](ch05-system-design.md)._
