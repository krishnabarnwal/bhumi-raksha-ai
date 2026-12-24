# Chapter 4 — Methodology

> **Reading note.** This chapter defines *how the system reasons about risk*. It separates the **[Implemented]** deterministic method (what runs today) from the **[Proposed]** scientific method (what a validated system should do). Numeric factor ranges and rainfall thresholds are **not asserted here** — their scientific basis and calibration status live in [§2.3](ch02-literature-review.md) ("Scientific Basis and Calibration of Risk Thresholds"); this chapter cites them and marks any not-yet-verified value **[Source verification required]**.

---

## 4.1 System architecture (data flow)

The methodological pipeline, independent of the software packaging ([Chapter 5](ch05-system-design.md)):

```
   STATIC susceptibility factors            DYNAMIC trigger factors
   (slope, aspect, curvature, elevation,    (rainfall: intensity /
    lithology, soil, land cover,            cumulative / antecedent;
    distance-to-drainage/faults/roads,      soil moisture)
    historical landslide density)
            │                                        │
            └───────────────┬────────────────────────┘
                            ▼
              FEATURE ENGINEERING  (§4.2)  → per-spatial-unit feature vector
                            ▼
      SUSCEPTIBILITY (§4.3)  ⊕  TRIGGER (§4.4)
                            ▼
                 RISK SCORING (§4.5)  → score(0–100), level, confidence
                            ▼
              EXPLAINABILITY (§4.6)  → ranked contributing factors
                            ▼
   GIS visualization ─► early warning ─► citizen/field report ─► triage/response
                            ▲                                        │
                            └────── FIELD VERIFICATION (§4.7) ◄───────┘
```

The **spatial unit** in the current prototype is the **risk zone** (a mapped polygon); a future model may operate on pixels or slope units ([§6.2](ch06-machine-learning.md)).

## 4.2 Feature engineering

**Conceptual feature set** (the variables landslide science treats as relevant — sources and dataset provenance in [§2.4](ch02-literature-review.md), [§3.3](ch03-regional-and-data.md)):

- **Terrain (from a DEM):** slope, aspect, plan/profile curvature, elevation, and derived indices (e.g., Topographic Wetness Index). **[Proposed]** — to be computed from a real DEM ([§3.3](ch03-regional-and-data.md)); the current engine consumes a *pre-computed static terrain score per zone*, not raw DEM derivatives.
- **Geology / soil / land cover:** lithology, soil type, land-cover class. **[Proposed]**.
- **Proximity:** distance to drainage, faults, roads. **[Proposed]**.
- **Historical:** landslide density from an inventory. **[Implemented as a per-zone susceptibility input]**, but on DEMO incidents ([§7.5](ch07-implementation.md)).
- **Triggers:** rainfall (24 h intensity, multi-day cumulative, antecedent index) and soil-moisture proxy. **[Implemented as engine inputs]** but from seeded values, not live feeds.

**What the current engine actually consumes** ([§4.5](#45-risk-scoring)): six normalized factors — rainfall, slope, historical, soil, terrain, exposure. This is a deliberately compact subset; the full feature stack above is the target once real data are wired ([§6.7](ch06-machine-learning.md)).

> **Honesty note.** The gap between the *conceptual* feature set and the *implemented* six factors is real and intentional — the prototype demonstrates the fusion method on a tractable factor set; it does not claim to ingest the full geospatial stack yet.

## 4.3 Susceptibility modelling (static)

**Definition (Master Prompt §3).** *Susceptibility* answers "how prone is this location to landsliding, given its intrinsic, slowly-changing properties?" — independent of any particular storm. It is governed by **static** factors: slope, lithology, soil, land cover, terrain form, proximity to structural features, and historical failure density ([§2.2](ch02-literature-review.md)).

- **Current method [Implemented]:** susceptibility enters the risk score through three of the six factors — **slope**, **historical** (incident-density-derived), and **terrain** (a pre-computed static score) — each normalized to 0–100 ([§4.5](#45-risk-scoring)).
- **Proposed method [Proposed]:** a supervised, calibrated **susceptibility probability** from a tree-ensemble model trained on a real inventory, replacing the hand-set static-factor contributions — the subject of [Chapter 6](ch06-machine-learning.md). The transition is staged so the deterministic susceptibility remains until ML beats it on held-out data ([§6.7](ch06-machine-learning.md)).

## 4.4 Trigger detection (dynamic)

**Definition (Master Prompt §3).** *Triggering* answers "what changing condition could push a susceptible slope to fail *now?*" — dominated in the NER by **rainfall** (short-duration intensity, multi-day cumulative, and **antecedent** wetness) and the resulting **soil moisture** ([§2.3](ch02-literature-review.md)).

- **Why combine susceptibility *and* triggering.** A high-susceptibility slope is not dangerous without a trigger; a heavy storm is not dangerous on stable ground. Landslide *hazard* is the conjunction. Bhumi-Raksha-AI therefore fuses both rather than mapping susceptibility alone (the common static-map limitation, [§2.7](ch02-literature-review.md)) — this is the core methodological stance ([RQ1](ch01-introduction.md)).
- **Current method [Implemented]:** rainfall enters as a factor normalized `rainfall_mm_24h / 1.5` (clamped 0–100), soil as `antecedent_index / 0.9`; scenario rainfall uses fixed constants (normal 20 / heavy 90 / extreme 160 mm) for demonstration ([§7.2](ch07-implementation.md), [§7.5](ch07-implementation.md)).
- **Scientific status of these numbers — read carefully.** The `/1.5` normalization and the scenario constants are **[Engineering heuristic]s for demonstration**, *not* calibrated triggering thresholds. The defensible science of rainfall thresholds (Intensity–Duration, cumulative, antecedent; their strong **regional** dependence and false-alarm/missed-event trade-offs) is developed in [§2.3](ch02-literature-review.md). **Any operational trigger threshold must be regionally calibrated; the prototype's constants must not be read as such.** [Source verification required — §2.3 populates the literature-derived values.]

## 4.5 Risk scoring (the implemented engine)

This is the methodological core that actually runs ([§7.2](ch07-implementation.md)). It is a **deterministic, explainable, weighted-scoring model — not ML, not an LLM.**

**Step 1 — Normalize each factor to 0–100** (monotonic, documented):

| Factor | Normalization | Type |
|---|---|---|
| Rainfall | `min(100, mm₂₄ / 1.5)` | trigger |
| Slope | `min(100, slope° / 45 × 100)` | susceptibility |
| Soil moisture | `min(100, antecedent / 0.9)` | trigger |
| Historical | pass-through (already 0–100, from incident density) | susceptibility |
| Terrain | pass-through (pre-computed static score) | susceptibility |
| Exposure | pass-through (population + nearby critical infrastructure) | consequence |

**Step 2 — Weighted sum.** `score = Σ (factorₙ × weightₙ)`, with default weights **rainfall 0.30, slope 0.25, historical 0.20, soil 0.10, terrain 0.05, exposure 0.10**, normalized to sum 1.0 at use time. Weights are configurable (`RISK_W_*`) and explicitly labeled *"PROTOTYPE demo weights — NOT government-standard."*

**Step 3 — Map score → level** (and display label):

| Score | Level (stored) | Display |
|---|---|---|
| ≥ 75 | red | CRITICAL |
| 50–74 | orange | HIGH |
| 25–49 | yellow | MODERATE |
| < 25 | green | LOW |

**Step 4 — Confidence** (deterministic heuristic, **never 1.0**): base 0.9, ×0.7 if inputs are simulated, minus a per-missing-signal penalty, capped at 0.99 — so the system structurally cannot claim certainty ([§8.7](ch08-results-and-evaluation.md)).

**Design rationale.** A weighted sum is chosen (over a rule tree or an un-validatable ML model) because it is monotone, auditable, and every output traces to inputs × weights — the defensible baseline while no validated inventory exists ([§5.1](ch05-system-design.md), [§6.1](ch06-machine-learning.md)). Its weakness — the weights are not empirically derived — is stated openly ([§8.6](ch08-results-and-evaluation.md)) and is precisely what the ML roadmap addresses.

> **Note on "exposure."** Including exposure (population + critical infrastructure) makes the score a blend of *hazard* and *consequence* — closer to a risk-prioritization index than a pure hazard probability. This is intentional for a **response-prioritization** tool, but it is called out so the score is not mistaken for a calibrated failure probability. A future design may separate hazard probability from a consequence/priority layer.

## 4.6 Explainability

- **Implemented:** every risk result carries a **ranked contributing-factor breakdown** — each factor's normalized value, weight, contribution, and an impact bucket — plus a `recommended_action` and an explicit `disclaimer` ([§7.2](ch07-implementation.md)). Because the model is a weighted sum, these attributions are **exact**, not approximate.
- **Proposed:** when an ML model is introduced, per-prediction **SHAP** attributions, **partial-dependence** sanity checks, and **permutation importance** replace/augment the deterministic breakdown, preserving the "always show why" principle ([§6.5](ch06-machine-learning.md)).

## 4.7 Field verification (closing the loop)

Risk assessment is not the end state; the methodology closes the loop with ground truth ([RQ4](ch01-introduction.md)):

1. **Citizen/field report** — a geo-tagged hazard report or SOS, capturable **offline** and idempotently synced ([§5.6](ch05-system-design.md)).
2. **Deterministic triage** — a report/SOS is scored (risk level + SOS severity signals) into a **P1–P4** priority with a floor of P3 so nothing is dropped ([§7.2](ch07-implementation.md)).
3. **Capability-matched recommendation** — the (simulated) response teams are ranked by capability coverage then straight-line distance ([§7.2](ch07-implementation.md)); distances are honest estimates, not routed ETAs.
4. **Responder lifecycle** — forward-only ASSIGNED→…→RESOLVED with server timestamps, providing an auditable operational record.
5. **Feedback to intelligence [partly Proposed]** — verified field observations are the raw material for (a) validating/adjusting risk output and (b) building the labeled inventory a future ML model needs ([§6.2](ch06-machine-learning.md)). The data path exists (reports are stored); the systematic *use* of verified reports to update risk is [Proposed].

---

_Next: [Chapter 5 — System Design](ch05-system-design.md). The scientific basis for the factor ranges and thresholds referenced above is in [§2.3](ch02-literature-review.md)._
