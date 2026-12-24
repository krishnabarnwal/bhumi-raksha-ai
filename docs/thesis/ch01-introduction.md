# Chapter 1 — Introduction

> **Reading note.** Inline evidence labels ([Implemented], [Proposed], [To Be Validated], [Literature-Derived], [Assumption], [Source verification required], …) are defined in the [master document](../03-thesis.md#evidence-labeling-conventions-used-throughout). Numeric regional statistics in §1.1–1.2 are cross-referenced to the verified inventory in [Chapter 3](ch03-regional-and-data.md); any figure still marked **[Source verification required]** must be confirmed before submission.

---

## 1.1 Background

The North-Eastern Region (NER) of India — the eight states served by the Ministry of Development of the North Eastern Region (MDoNER) — lies largely within the young, tectonically active Eastern Himalaya and its sub-Himalayan ranges. The combination of **steep slopes, rapidly uplifting and fractured lithology, high seismicity, and one of the most intense summer-monsoon rainfall regimes on Earth** makes rainfall- and earthquake-triggered **landslides** a recurring, high-consequence hazard. Landslides in this region routinely sever the few arterial roads (national highways and hill roads) that connect districts, isolate communities for days, damage hydropower and other lifeline infrastructure, and cause loss of life.

The Geological Survey of India (GSI) is the nodal agency for landslide hazard in India and has mapped landslide susceptibility at national and regional scales; the India Meteorological Department (IMD) issues rainfall forecasts and warnings; the National Remote Sensing Centre (NRSC/ISRO) publishes landslide inventories and atlases; and the National Disaster Management Authority (NDMA) sets national policy. The precise figures for landslide-prone area, event frequency, and losses in the NER are drawn from these authoritative sources and are consolidated, with citations and verification status, in [§3.1](ch03-regional-and-data.md#31-the-north-eastern-region). *(Load-bearing statistics — e.g., the share of India's land area classified as landslide-prone, and the flagging of Himalayan/NER districts as high-hazard — are cited there rather than asserted here.)* **[Verified in [§3.1](ch03-regional-and-data.md#31-the-north-eastern-region) — the ≈ 0.42 M km² / 12.6% figure is GSI-attributed via peer-reviewed sources; the primary GSI/NDMA portals remain [Source verification required]]**

Two structural realities shape any warning system for this region:

1. **Hazard information already exists, but it is fragmented and largely static.** Susceptibility maps, rainfall forecasts, and post-event inventories are produced by different agencies, in different formats, at different cadences, and are rarely fused into a single, continuously-updated, *location-specific* operational picture that a district control room or a field responder can act on in minutes.
2. **The "last mile" is weak.** Mountainous NER terrain suffers from intermittent mobile/data connectivity, and the flow of information *from* the field (what actually happened, where, how severe) back into the decision system is slow and manual — precisely when roads are cut and time matters most.

**Bhumi-Raksha-AI** ("bhumi rakṣā" — *protection of the land*) is conceived as an **intelligence and coordination layer over this existing infrastructure**, not a replacement for it: it ingests hazard-relevant data, computes an explainable, location-specific risk assessment, presents it on a GIS command interface, and closes the loop with a citizen/field channel that works even when connectivity does not.

## 1.2 Problem statement

> **How can a resource-constrained authority in the North-Eastern Region obtain a continuously-updated, location-specific, *explainable* landslide-risk picture, and act on it through a coordinated citizen-and-field response workflow, under conditions of intermittent connectivity and incomplete data?**

Decomposing this into the concrete deficiencies the project targets:

- **Fusion gap.** Static susceptibility (slope, geology, land cover, historical density) and dynamic triggers (rainfall intensity, cumulative and antecedent rainfall, soil moisture) are seldom combined into one risk value per location. *(The scientific distinction between susceptibility and triggering is developed in [§2.1–2.3](ch02-literature-review.md) and [§4.3–4.4](ch04-methodology.md).)*
- **Explainability gap.** Where predictive tools exist, they often output an opaque number. Emergency managers need to know *why* a location is high-risk (which factors dominate) to justify evacuations, allocate scarce teams, and defend decisions after the fact.
- **Threshold-defensibility gap.** Operational rules of the form "*X* mm ⇒ extreme risk" are common but scientifically fragile; the literature shows landslide-triggering thresholds are strongly **regional** and depend on rainfall duration/intensity and antecedent moisture ([§2.3](ch02-literature-review.md), [§8.6](ch08-results-and-evaluation.md)).
- **Last-mile / connectivity gap.** Citizen distress signals and field verifications must be capturable **offline** and synchronized without duplication when connectivity returns.
- **Coordination gap.** A risk score is not an outcome; it must drive **triage, prioritization, dispatch recommendation, and field verification** in one auditable workflow.

## 1.3 Motivation

The motivation is both humanitarian and operational. Recurrent monsoon-season landslides and compound events in the NER — including the October 2023 South Lhonak Lake glacial-lake-outburst flood (GLOF) and Teesta-river disaster in Sikkim *(event details, with dates and as-of-date casualty figures, cited in [§3.2](ch03-regional-and-data.md#32-environmental-conditions-demonstration-region-sikkim))* **[Verified — secondary source; see §3.2]** — repeatedly demonstrate that (a) hazard is high and increasing under land-use and climate pressure, and (b) the bottleneck is frequently not the *existence* of data but its **timely fusion, interpretation, and translation into coordinated action at the district and community level**. A system that measurably shortens the time from "conditions became dangerous" to "the right responders were tasked to the right place, with a defensible reason" has direct life-safety value.

A secondary motivation is **scientific honesty in disaster AI**. Over-claimed "AI predicts landslides with 99% accuracy" narratives are damaging: they erode trust, and they collapse under expert scrutiny. This project deliberately foregrounds uncertainty, calibration, and the limits of what the current data allow — treating the risk product as **decision support requiring authorized human oversight**, never an autonomous life-critical decision-maker ([§8.7](ch08-results-and-evaluation.md), Ethics).

## 1.4 Objectives

The project's objectives, separated by status:

**Implemented objectives (achieved in the current prototype):**

1. **[Implemented]** Provide a **deterministic, explainable, weighted risk-scoring engine** that fuses susceptibility and trigger factors into a per-zone score, level, confidence, and ranked contributing-factor breakdown — with all demonstration data explicitly labeled **DEMO/SIMULATED**.
2. **[Implemented]** Present risk on an interactive **GIS command interface** (risk-colored zones, roads, villages, infrastructure) with an early-warning panel and incident queue.
3. **[Implemented]** Provide a **citizen SOS and hazard-report channel** with deterministic, transparent **triage/prioritization** and a capability-matched response-team **recommendation**, and an operational **responder lifecycle** (assigned → acknowledged → en-route → on-site → resolved).
4. **[Implemented]** Guarantee **offline-first** SOS capture with **server-side idempotent** synchronization (no duplicate incidents on reconnect).

**Proposed / to-be-validated objectives (roadmap):**

5. **[Proposed] [To Be Validated]** Replace the demonstration risk inputs with **real geospatial datasets** (DEM-derived terrain, satellite/gauge rainfall, soil moisture, land cover) via the existing provider-adapter seam.
6. **[Proposed] [To Be Validated]** Train and rigorously validate a **machine-learning landslide-susceptibility model** on a real, quality-controlled regional inventory, with spatial/temporal validation, probability calibration, and SHAP-based explanations ([Chapter 6](ch06-machine-learning.md)).
7. **[Proposed]** Integrate **regionally-calibrated rainfall thresholds** rather than universal ones ([§2.3](ch02-literature-review.md)).

## 1.5 Scope

**In scope.** A working prototype covering the end-to-end loop *risk → warning → citizen/field report → triage → prioritized response → lifecycle → (simulated) escalation*, with a GIS front end, a FastAPI/PostGIS back end, offline-first SOS sync, and a documented, honest methodology and roadmap for the machine-learning and real-data components. Demonstration region: **Sikkim**.

**Explicitly out of scope (for the current prototype).**

- **[Simulated / DEMO]** All served hazard data are demonstration data; the system is **not** connected to live GSI/IMD/ISRO feeds in the prototype.
- The external **emergency-response network** (NDRF/SDRF/108/Fire/Police/NGO/field-team dispatch) is a **simulated future integration**; the prototype **never contacts a real agency** and labels every such action as simulated.
- No trained ML model on real data, no physically-based slope-stability simulation, no real-time satellite ingestion pipeline — these are **[Proposed]**.
- Not an autonomous decision system: all life-critical actions require **authorized human oversight**.

## 1.6 Research questions

- **RQ1.** How should *static susceptibility* and *dynamic triggering* factors be combined into a single, per-location risk value that is both operationally useful and **explainable**? ([§4.3–4.5](ch04-methodology.md))
- **RQ2.** What is the scientific basis for landslide risk **thresholds and factor ranges**, and to what extent are they transferable across regions? ([§2.3](ch02-literature-review.md), [Ch. 3](ch03-regional-and-data.md))
- **RQ3.** Which modelling approach — rule-based, weighted-scoring, supervised ML probability, or hybrid — is **most defensible** given the data realities of the NER, and how must it be **validated** to avoid spatial/temporal/label leakage? ([§4, §6](ch06-machine-learning.md))
- **RQ4.** How can a warning-and-response workflow remain functional under **intermittent connectivity** (offline-first capture, idempotent sync)? ([§5.6](ch05-system-design.md))
- **RQ5.** What would make such a system **adoptable** by government (interoperability, cost, auditability, measurable outcomes) rather than merely technically impressive? ([Ch. 9](ch09-adoption-and-business.md))

## 1.7 Contributions

1. **An integrated, single-platform loop** — risk assessment, GIS visualization, citizen SOS, transparent triage, response recommendation, responder lifecycle, and offline-first field capture — where comparable operational systems typically address only a subset (the system-by-system comparative analysis is in [§2.7](ch02-literature-review.md)). *(Claims of novelty are stated conservatively and compared against real systems, not strawmen.)*
2. **A threshold-honesty framework** ([§2.3](ch02-literature-review.md), "Scientific Basis and Calibration of Risk Thresholds") that documents, for every numeric range, its value, unit, variable, geographic/temporal applicability, source, derivation type, limitations, and whether regional recalibration is required — and that explicitly refuses to manufacture unsupported numbers.
3. **A deliberately transparent risk engine now, with a rigorous ML roadmap** — arguing that a deterministic, explainable weighted model is the *defensible* choice while a validated regional inventory is unavailable, and specifying exactly how and when to transition to a calibrated ML susceptibility model ([Ch. 4, 6](ch06-machine-learning.md)).
4. **An offline-first, idempotent field/citizen data path** designed for real NER connectivity conditions ([§5.6](ch05-system-design.md)).
5. **A working, honestly-scoped prototype** with clearly separated implemented/simulated/proposed boundaries, suitable for evaluation without overclaiming.

---

_Next: [Chapter 2 — Literature Review](ch02-literature-review.md)._
