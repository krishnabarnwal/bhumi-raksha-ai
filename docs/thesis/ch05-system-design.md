# Chapter 5 — System Design

> **Reading note.** This chapter explains the **design decisions and their rationale** — *why* the system is shaped the way it is. The concrete as-built detail (files, endpoints, line references) is in [Chapter 7](ch07-implementation.md); this chapter should be read alongside it. Design choices that are pragmatic rather than scientific are labeled **[Engineering heuristic]**; explicit assumptions are labeled **[Assumption]**.

---

## 5.0 Design goals and constraints

The architecture is driven by five goals, in priority order, reflecting the operational reality of the North-Eastern Region ([§1.1](ch01-introduction.md)):

1. **Explainability and auditability** over predictive sophistication — an emergency manager must be able to see *why* a location is high-risk and defend that decision afterwards.
2. **Reliability under adverse conditions** — intermittent connectivity, unreliable venue Wi-Fi, and low-spec client devices.
3. **A clean seam for real data** — the prototype runs on simulated data, but swapping in real GSI/IMD/satellite feeds must not require rewriting the application.
4. **Honesty by construction** — provenance (`is_simulated`, `source`) travels with every datum, and no code path can silently present simulated output as real.
5. **Interoperability** — standard, open formats (GeoJSON, OGC/PostGIS) so the system can exchange data with existing government GIS stacks ([Chapter 9](ch09-adoption-and-business.md)).

## 5.1 Backend architecture

**Framework and shape.** A stateless FastAPI (ASGI/uvicorn) service exposing a REST API ([§7.2](ch07-implementation.md)). Statelessness is deliberate: it makes horizontal scaling and restart-tolerance trivial ([§9.5](ch09-adoption-and-business.md)), which matters for a service that may run on a modest managed host.

**The provider-seam pattern (central design decision).** Data sources sit behind an adapter interface (`app/providers/`) that emits a uniform DTO carrying `source` + `is_simulated`. The default `mock` provider is deterministic and clearly simulated; an `open_meteo` adapter implements the *same* interface against a real API. This is the mechanism by which real feeds are intended to replace demo data **without touching the risk engine or the API layer**.
> **Honest limitation.** The seam is real and unit-tested, but it is **not yet wired into the live risk path** — the risk read path currently rebuilds inputs from seeded values ([§7.5](ch07-implementation.md)). The design is sound; the integration is [Proposed]. This is stated plainly rather than implied to be complete.

**Why a deterministic risk engine (not ML) *by design, for now*.** The engine is a transparent weighted-sum model ([§4.5](ch04-methodology.md), [§7.2](ch07-implementation.md)). This is a considered design position, not a shortcut: (i) there is, as yet, **no validated regional landslide inventory** integrated to train a supervised model honestly ([§6.2](ch06-machine-learning.md)); (ii) a deterministic model is fully auditable and its every output traceable to inputs and weights; (iii) it provides a working, explainable baseline against which a future ML model must prove itself ([§6.1](ch06-machine-learning.md)). The transition path to a calibrated ML susceptibility model is specified in [Chapter 6](ch06-machine-learning.md).

**Session and transaction handling.** A dependency-injected DB session is used per request; endpoints manage their own commit boundary (the dependency does not auto-commit). A lazy engine with `pool_pre_ping` tolerates idle-connection drops on managed Postgres.

## 5.2 Database design

**PostGIS as the spatial backbone.** All geometry is stored as GeoAlchemy2 `Geometry(SRID 4326)` in PostgreSQL/PostGIS ([§7.3](ch07-implementation.md)). WGS-84 (EPSG:4326) is chosen as the storage CRS because it is the lingua franca of GeoJSON and web mapping; area/distance operations that need a metric CRS use PostGIS geography casts or on-the-fly computation rather than storing a second projection. **[Assumption]** For the demonstration extent (Sikkim), geography-based distance is accurate enough for triage ordering; a projected CRS (e.g., a UTM zone) would be preferable for rigorous area statistics in an operational deployment — noted in [§8.6](ch08-results-and-evaluation.md).

**Frozen single migration.** The schema is one hand-authored Alembic migration (`0001`, `down_revision = None`) creating 18 tables, the PostGIS extension, GiST spatial indexes, and the idempotency unique constraint. Freezing the schema for the prototype avoids migration drift during rapid iteration.

**Additive-enum design [Engineering heuristic].** Enum columns are VARCHAR-backed (`native_enum=False`, no DB `CHECK`), so new categories/statuses were added without a migration ([§7.3](ch07-implementation.md)). The trade-off — weaker DB-level enforcement in exchange for schema stability — is explicitly acknowledged as prototype debt ([§8.6](ch08-results-and-evaluation.md)); an operational build should promote these to enforced enums or reference tables.

**JSONB for evolving attributes [Engineering heuristic].** `RiskPrediction.contributing_factors` (the explainability breakdown, plus a stored `inputs` blob) and `FieldReport.cv_classification` (reused to hold SOS triage/lifecycle/escalation state) are JSONB. This gave schema-free flexibility during prototyping but **overloads a column named for an unimplemented CV feature** to carry SOS state — a design compromise flagged honestly for refactoring ([§7.3](ch07-implementation.md), [§8.6](ch08-results-and-evaluation.md)).

## 5.3 GIS architecture

**Server-side geometry, thin client.** The backend converts geometry to GeoJSON in-query via `ST_AsGeoJSON` and ships `FeatureCollection`s; the client (MapLibre GL) renders them. This keeps the client light and avoids shipping a geometry library to the browser ([§7.4](ch07-implementation.md)).

**Offline-tolerant cartography [Engineering heuristic].** The map uses OpenStreetMap raster base tiles, but the risk zones, roads, villages, infrastructure, and incident overlays are driven by the API and render **even if base tiles fail to load** — a deliberate hedge against unreliable venue/field connectivity ([§5.6](#56-offline-architecture)).

**Spatial operations.** Point-to-zone resolution uses `ST_Contains` with a nearest-zone fallback bounded at 25 km (out-of-region points are handled explicitly); exposure analysis uses `ST_Intersects`/`ST_DWithin` to list roads/villages/infrastructure at risk. GiST indexes back these queries ([§7.3–7.4](ch07-implementation.md)).

## 5.4 API design

- **GeoJSON as the interchange contract.** Every spatial layer is a standards-compliant GeoJSON `FeatureCollection`, so the API is directly consumable by QGIS, ArcGIS, Leaflet, or any OGC-aware client — an interoperability decision aimed at government adoption ([§9.1](ch09-adoption-and-business.md)).
- **Scenario override for demonstration.** `/api/zones` and the per-zone endpoint accept a `scenario`/`rainfall_24h` parameter that re-runs the engine live, so the *rain → risk → recolor* story is demonstrable deterministically ([§7.2](ch07-implementation.md)). This is a demo affordance, clearly distinct from a real forecast feed.
- **Derived vs persisted, stated honestly.** `/api/alerts` and `/api/priorities` are **computed on the fly** and persist no rows; the `Alert`/`EmergencyPriority` tables exist but are not written ([§7.7](ch07-implementation.md)). The API surface therefore does not imply a durable alerting record that does not exist.
- **Idempotency as an API contract.** SOS and field-report creation are idempotent on a client-supplied `client_uuid` (see [§5.6](#56-offline-architecture)).

## 5.5 Security design

Security is scoped honestly to a **prototype**; production controls are named as future work rather than claimed.

**Implemented controls:**
- **File-upload validation** ([§7.6](ch07-implementation.md)): an allow-list (jpeg/png/webp), **magic-byte sniffing** (not just extension/content-type trust), and an 8 MB size cap — mitigating malicious-upload and content-type-spoofing risks.
- **CORS allow-list** rather than a wildcard, configured per deployment.
- **Parameterized access** via the ORM (no string-built SQL), mitigating SQL injection.
- **No secrets in source control**; `.env` is git-ignored and only `.env.example` templates are committed; the demo requires no secret to run.
- **Non-destructive data operations**: no destructive migration and no "reset/delete" HTTP endpoint; the seed `--reset` affects only the demo rows it created and can never remove a real citizen submission.

**Explicitly *not* production-grade (stated, not hidden):**
- **Responder identity is a demo-grade `X-Responder-Id` header**, used for a basic ownership (IDOR) check on lifecycle transitions — it is a prototype affordance, **not authentication** ([§7.2](ch07-implementation.md)).
- **No user accounts / RBAC** — `User`/`Role` tables exist but no auth logic is implemented ([§7.7](ch07-implementation.md)).
- A threat model and the required production controls (real authN/authZ, rate-limiting, audit-log persistence, secrets management, TLS termination policy) are enumerated as pre-deployment work in [§8.5](ch08-results-and-evaluation.md) and [§20 (failure modes)](ch08-results-and-evaluation.md).

## 5.6 Offline architecture

The single most operationally important design decision for the NER: **the citizen SOS path is offline-first**, because a distress signal must survive exactly the conditions (a landslide cutting connectivity) in which it is most needed.

**Client outbox.** SOS submissions are written to an IndexedDB store (`bhumi-raksha` / `sos_outbox`, keyed by `client_uuid`) *before* any network attempt ([§7.1](ch07-implementation.md)). A retry loop (15 s) and `online`/`offline` event listeners flush the outbox when connectivity returns; an item is removed **only after the server confirms** — i.e., at-least-once delivery from the client.

**Idempotency as the correctness guarantee.** At-least-once delivery would create duplicate incidents on retry without a server-side guard. The design makes the **client-generated `client_uuid`** the idempotency key, enforced by:
1. a **unique constraint** on `field_reports.client_uuid` (DB-level), and
2. a **pre-insert lookup** returning the existing row if present, plus
3. an **`IntegrityError` catch-and-rollback** that returns the existing row if two replays race ([§7.2](ch07-implementation.md)).

Together these turn at-least-once client delivery into an **exactly-once effect** on the server — the same submission replayed any number of times yields one incident. This is the property validated by the `test_sos_idempotency` suite ([§8.1](ch08-results-and-evaluation.md)).

**Design boundary.** Offline support covers the life-critical *write* path (SOS/report capture). Full offline map/data caching and background sync via a service worker are [Proposed], not implemented ([§7.7](ch07-implementation.md)).

---

_Next: [Chapter 6 — Machine Learning](ch06-machine-learning.md)._
