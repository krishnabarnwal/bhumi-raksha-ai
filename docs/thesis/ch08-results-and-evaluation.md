# Chapter 8 — Results and Evaluation

> **Reading note.** This chapter reports what has actually been **measured and verified**, and is scrupulous about what has **not**. Where a result does not exist (e.g., ML performance, formal load tests), that is stated plainly rather than filled with plausible-sounding numbers — consistent with the project rule that *accuracy outranks appearing complete*. Manufactured benchmark figures would be the easiest thing for a jury to expose, so none appear here.

---

## 8.1 Functional testing

The prototype is covered by an automated test suite that is **the primary evidence for the [Implemented] claims** in [§7.7](ch07-implementation.md).

**Backend — 100 test functions across 10 files (pytest):**

| Suite | Tests | What it verifies |
|---|---:|---|
| `test_config` | 5 | Settings/weight loading and normalization |
| `test_health` | 3 | Liveness/readiness (incl. DB-down → 503) |
| `test_models` | 3 | ORM model/enum integrity |
| `test_providers` | 9 | Weather-provider seam (mock + Open-Meteo adapter) |
| `test_response_dispatch` | 16 | **Simulated** dispatch contract (SIM references, `is_simulated`) |
| `test_risk_engine` | 12 | Determinism, **monotonicity in rainfall**, threshold→level mapping, confidence behavior |
| `test_sos_idempotency` | 4 | Duplicate `client_uuid` → one incident (offline-replay safety) |
| `test_sos_lifecycle` | 14 | Forward-only state machine + ownership check |
| `test_sos_triage` | 20 | Deterministic P1–P4 tiering and recommendation |
| `test_storage_priorities` | 14 | Upload validation + derived priorities |

**Frontend — 62 test cases across 7 files (Vitest):** `reportLog` (6), `i18n` (10), `sosOutbox` (7), `sosSync` (9), `lifecycle` (13), `metrics` (12), `theme` (5).

**Key correctness properties established by these tests:**
- The risk engine is **deterministic** and **monotone in rainfall** (more rain never lowers the score) — a minimal sanity guarantee for a risk product.
- The threshold→level mapping and weight normalization behave exactly as specified ([§4.5](ch04-methodology.md)).
- **Offline replay is idempotent** — the property that makes the offline-first SOS path safe ([§5.6](ch05-system-design.md)).
- The responder lifecycle admits only forward transitions and enforces the (demo-grade) ownership check.

**What functional testing does *not* establish:** that the *risk numbers are correct in reality*. The tests verify the engine computes what it is defined to compute; they say nothing about whether the weights/thresholds match real NER landslide behavior — that is [§8.2](#82-machine-learning-evaluation) and [§8.6](#86-limitations).

## 8.2 Machine-learning evaluation

**There is no ML model, therefore there are no ML performance results to report.** This is stated directly to avoid any implication otherwise. [Chapter 6](ch06-machine-learning.md) specifies the *proposed* evaluation protocol that a future model **must** pass before it can be adopted:

- Spatial block CV + temporal hold-out (Roberts et al. 2017; Ploton et al. 2020), a leakage audit (Kapoor & Narayanan 2023), **PR-AUC** as the headline metric on the rare positive class (Saito & Rehmsmeier 2015), an explicit false-alarm/missed-event operating point, and calibration via reliability diagrams (Niculescu-Mizil & Caruana 2005).

Until those numbers exist on a real, validated NER inventory, any accuracy claim would be fabricated. **[To Be Validated].**

## 8.3 GIS evaluation

- **Correctness of spatial operations** is exercised functionally: point→zone resolution (`ST_Contains` + 25 km nearest-fallback), exposure queries (`ST_Intersects`/`ST_DWithin`), and GeoJSON emission (`ST_AsGeoJSON`) all run against the seeded Sikkim geography and render correctly in both the Command-Center and Citizen maps ([§7.4](ch07-implementation.md)).
- **Offline-tolerant rendering** is a design property ([§5.3](ch05-system-design.md)): overlays render from the API even when base tiles are unavailable — verified by inspection during development.
- **Not evaluated:** positional/geometric accuracy against authoritative survey data (the geometry is demo data over real coordinates, not survey-grade), and CRS-related area/distance error (WGS-84 storage; see [§8.6](#86-limitations)).

## 8.4 Performance

**No formal load or latency benchmark has been conducted.** Rather than invent numbers, we state the qualitative posture and what must be measured:

- The service is stateless and I/O-bound on PostGIS; the heavy paths are the GeoJSON layer endpoints. Expected bottlenecks are geometry serialization volume and unindexed spatial predicates — both mitigated by GiST indexes and by simplifying geometry for the web layer.
- **To be measured before operational use [To Be Validated]:** p50/p95 latency for each layer endpoint under representative concurrency; recompute latency across all zones; client cold-load time on a low-end device over a slow link. These belong in a load-test harness that does not yet exist.

## 8.5 Security evaluation and threat model

**Implemented and verified** ([§5.5](ch05-system-design.md)): file-upload allow-list + **magic-byte** validation + size cap (tested in `test_storage_priorities`); CORS allow-list; ORM-parameterized queries (no string SQL); no secrets in source; non-destructive data operations.

**Threat model — known gaps, stated honestly (must be closed before any real deployment):**

| Asset / threat | Current state | Required before operational use |
|---|---|---|
| Responder actions (assign/lifecycle) | Demo-grade `X-Responder-Id` header, basic ownership check | Real authentication + RBAC (`User`/`Role` tables exist, no logic) |
| Citizen PII (SOS location, phone) | Stored in DB; demo data only | Encryption at rest, access control, retention policy, consent ([§8.7](#87-ethics-and-safety)) |
| Abuse / spam of public SOS endpoint | No rate limiting | Rate limiting + abuse detection |
| Audit trail | `AuditLog` table exists; **not written** | Persist security-relevant events |
| Transport | Depends on host TLS | Enforce TLS; HSTS |

None of these gaps is hidden behind a claim of production-readiness; the system is presented as a **prototype**.

## 8.6 Limitations

The material honesty of this thesis rests on this section. The principal limitations:

1. **All data is DEMO/SIMULATED.** No live GSI/IMD/ISRO/satellite feed is connected; risk inputs are seeded values, and scenario rainfall is hard-coded ([§7.5](ch07-implementation.md)). The provider seam is built but **unused by the live risk path** — real-data wiring is [Proposed].
2. **The risk weights and thresholds are not scientifically calibrated.** They are prototype demo weights explicitly labeled *"NOT government-standard"* ([§7.2](ch07-implementation.md)); their scientific basis and the case for regional recalibration are in [§2.3](ch02-literature-review.md) and [§4.5](ch04-methodology.md). They must not be used operationally without calibration and validation.
3. **No ML model / no validated performance** ([§8.2](#82-machine-learning-evaluation)).
4. **The response network is simulated** — no real agency is ever contacted ([§7.7](ch07-implementation.md)).
5. **Distances are straight-line (haversine), not routed ETAs** — triage ordering is approximate ([§7.2](ch07-implementation.md)).
6. **Prototype data-model debt** — additive VARCHAR enums (no DB-level `CHECK`) and SOS state overloaded into the `cv_classification` JSONB column ([§5.2](ch05-system-design.md)).
7. **WGS-84 storage CRS** — adequate for demo-extent triage ordering, but a projected CRS is needed for rigorous area/distance statistics ([§5.2](ch05-system-design.md)).
8. **No authentication/RBAC, no persisted alerts/audit, no rate limiting** ([§8.5](#85-security-evaluation-and-threat-model)).
9. **Not evaluated:** performance under load, geometric accuracy vs survey data, real-user field trials.

## 8.7 Ethics and safety

- **Decision support, not autonomous decision-making.** Every life-critical action requires **authorized human oversight**; the system recommends and informs, it does not autonomously evacuate or dispatch. The risk output is explicitly a *"decision-support score, NOT a guaranteed prediction."*
- **False alarms and missed events both cause harm.** Over-warning erodes trust and wastes scarce teams; under-warning costs lives. The system therefore never claims certainty (confidence is capped below 1.0), and any future ML operating point must make this trade-off explicit and accountable ([§6.4](ch06-machine-learning.md)).
- **Privacy.** SOS carries sensitive PII (location, possibly phone, "trapped"/"medical" flags). A production system needs consent, minimization, encryption, retention limits, and access control ([§8.5](#85-security-evaluation-and-threat-model)) — currently unmet (demo data only).
- **Equity.** A citizen-report channel can bias attention toward the digitally-connected. Offline-first capture and multilingual UI (EN/HI implemented) partially mitigate this, but reaching low-connectivity, low-literacy populations is an open design responsibility, not a solved problem.
- **Honesty toward the public.** The `DEMO / SIMULATED DATA` labeling is itself an ethical control: the system must never let a simulated warning be mistaken for a real one.

## 8.8 Failure modes and effects (FMEA)

| # | Failure mode | Cause | Effect | Mitigation (state) |
|---|---|---|---|---|
| 1 | **Missed event** (no warning before a real landslide) | Uncalibrated thresholds; no live data; no ML | Loss of life — worst case | Human oversight; roadmap to calibrated ML + real feeds; conservative operating point ([§6.4](ch06-machine-learning.md)) — **[Proposed]** |
| 2 | **False alarm** | Over-sensitive thresholds | Wasted teams, alert fatigue, lost trust | Confidence + contributing-factor transparency; tunable operating point — **partial** |
| 3 | **Connectivity loss during SOS** | NER terrain / disaster cuts link | Distress signal lost | **Offline-first outbox + retry + idempotent sync — [Implemented]** ([§5.6](ch05-system-design.md)) |
| 4 | **Duplicate incidents on reconnect** | At-least-once client retries | Responder confusion, double-dispatch | **`client_uuid` idempotency (unique + pre-insert + rollback) — [Implemented]** |
| 5 | **DB unavailable** | Managed Postgres outage | API cannot serve | `/health/ready` → 503 so orchestrator can react; `pool_pre_ping`; stateless restart — **[Implemented]** |
| 6 | **Base map tiles fail** | Venue/field network | Operator loses context | Overlays render without base tiles — **[Implemented]** ([§5.3](ch05-system-design.md)) |
| 7 | **Simulated output mistaken for real** | Missing labeling | Dangerous misinformation | `is_simulated` in API + `DEMO/SIMULATED` UI badge everywhere — **[Implemented]** |
| 8 | **Malicious upload** | Public report endpoint | RCE/storage abuse | Magic-byte + allow-list + size cap — **[Implemented]** |
| 9 | **Unauthorized responder action** | No real auth | Tampering with incidents | Demo header only — **gap; real authN/RBAC [Proposed]** ([§8.5](#85-security-evaluation-and-threat-model)) |
| 10 | **Stale risk** (inputs not refreshed) | No live ingestion loop | Wrong picture | Recompute endpoint exists; scheduled real-data ingestion — **[Proposed]** |

---

_Next: [Chapter 9 — Deployment, Adoption and Business Model](ch09-adoption-and-business.md)._
