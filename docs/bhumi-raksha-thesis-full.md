# BHUMI-RAKSHA-AI
## An AI-Assisted Geospatial Landslide Risk-Assessment and Early-Warning System for the North-Eastern Region of India

**Project thesis / technical documentation**
**Event context:** Smart India Hackathon (SIH) 2026 · Problem Statement **26001** (Ministry of Development of the North Eastern Region, MDoNER)
**Demonstration region:** Sikkim Himalaya, North-Eastern Region (NER), India
**Document version:** 0.1 (draft — under active authoring)
**Last updated:** 2026-08-25

> **Authorship / institution:** _to be completed by the team_ (lead developer: Krishna Kumar Barnwal). Team members, guide, and institution should be filled in on the title page before submission.

---

## Abstract

Rainfall-triggered landslides are a recurring, high-consequence hazard across the North-Eastern Region (NER) of India, where steep young-Himalayan terrain, an intense summer-monsoon regime, complex geology, high seismicity, and rapid anthropogenic slope modification combine with sparse instrumentation and unreliable connectivity. This thesis documents **Bhumi-Raksha-AI**, an integrated decision-support platform that couples (i) a geospatial landslide **risk-assessment engine**, (ii) a **GIS** command interface, (iii) a **citizen SOS / field-report** channel, and (iv) an **offline-first** synchronization layer, into a single operational workflow: *risk → early warning → citizen/field report → triage → prioritized response → field verification → updated intelligence.*

The thesis is written to be **defensible under technical questioning**, not merely persuasive. It therefore maintains a strict separation between what is **implemented today**, what is **under validation**, and what is **proposed**. Critically and honestly: the *currently implemented* risk engine is a **deterministic, explainable, weighted scoring model operating on clearly-labeled DEMO/SIMULATED data** — it is **not** a machine-learning model trained on a real landslide inventory, and the external emergency-response network it depicts is a **simulated future integration**, never a live government dispatch. The machine-learning methodology described here (susceptibility modelling with tree-ensemble classifiers, spatial/temporal validation, calibration, and SHAP-based explanation) is presented as a **scientifically-grounded, literature-anchored roadmap** to be executed once a validated regional landslide inventory and the requisite geospatial datasets are integrated.

A central scientific contribution is an explicit treatment of **why single, universal numeric thresholds** (e.g., "*X* mm of rain ⇒ extreme risk") are scientifically indefensible, and how the literature instead supports **regionally-calibrated rainfall thresholds combined with static susceptibility and antecedent soil-moisture conditions**, with quantified false-alarm and missed-event trade-offs. Every load-bearing scientific claim, dataset specification, and numeric threshold is accompanied by a citation and a verification status; unverifiable items are explicitly flagged **"Source verification required."**

---

## How to read this document

This thesis is authored as a set of Markdown chapter files under [`docs/thesis/`](thesis/), indexed by this master document. It can be concatenated into a single file or exported to Word/PDF on request (see [§ Building a single file](#building-a-single-file-or-word--pdf)).

### Evidence-labeling conventions (used throughout)

To keep claims honest and auditable, the following inline labels are used consistently:

| Label | Meaning |
|---|---|
| **[Implemented]** | Exists in the current codebase and runs. |
| **[Simulated / DEMO]** | Runs on demonstration/simulated data, labeled as such in-app; not a live feed. |
| **[Proposed]** | Designed and specified here, but **not** built. |
| **[To Be Validated]** | Requires empirical validation before any operational use. |
| **[Literature-Derived]** | Value/method taken from a cited scientific source. |
| **[Empirically-Derived]** | Would require our own data/experiment; **not** yet performed. |
| **[Engineering heuristic]** | A pragmatic design choice, not a scientific result. |
| **[Assumption]** | An explicit assumption stated so it can be challenged. |
| **[Source verification required]** | A claim we could not confirm against an authoritative source; must be verified before submission. |

Every citation is given as **Author/Agency (Year) — Title — venue — DOI/URL — what it supports**, and consolidated in [References](thesis/references.md). A machine-checkable [Research Audit](thesis/research-audit.md) table lists each load-bearing claim, its source, verification status, and confidence.

---

## Table of contents

**Front matter** — Abstract · Conventions · this ToC

**[Chapter 1 — Introduction](thesis/ch01-introduction.md)**
1.1 Background · 1.2 Problem Statement · 1.3 Motivation · 1.4 Objectives · 1.5 Scope · 1.6 Research Questions · 1.7 Contributions

**[Chapter 2 — Literature Review](thesis/ch02-literature-review.md)**
2.1 Landslide Science · 2.2 Landslide Susceptibility · 2.3 Rainfall Thresholds · 2.4 Remote Sensing · 2.5 GIS · 2.6 Machine Learning · 2.7 Existing Systems · 2.8 Research Gap

**[Chapter 3 — Regional and Data Analysis](thesis/ch03-regional-and-data.md)**
3.1 North-Eastern Region · 3.2 Environmental Conditions · 3.3 Dataset Sources · 3.4 Data Quality · 3.5 Data Preprocessing

**[Chapter 4 — Methodology](thesis/ch04-methodology.md)**
4.1 System Architecture · 4.2 Feature Engineering · 4.3 Susceptibility Modelling · 4.4 Trigger Detection · 4.5 Risk Scoring · 4.6 Explainability · 4.7 Field Verification

**[Chapter 5 — System Design](thesis/ch05-system-design.md)**
5.1 Backend · 5.2 Database · 5.3 GIS · 5.4 APIs · 5.5 Security · 5.6 Offline Architecture

**[Chapter 6 — Machine Learning](thesis/ch06-machine-learning.md)**
6.1 Model Selection · 6.2 Training · 6.3 Validation · 6.4 Metrics · 6.5 Explainability · 6.6 Uncertainty

**[Chapter 7 — Implementation](thesis/ch07-implementation.md)**
7.1 Frontend · 7.2 Backend · 7.3 Database · 7.4 GIS · 7.5 Data Pipeline · 7.6 Deployment

**[Chapter 8 — Results and Evaluation](thesis/ch08-results-and-evaluation.md)**
8.1 Functional Testing · 8.2 ML Evaluation · 8.3 GIS Evaluation · 8.4 Performance · 8.5 Security · 8.6 Limitations

**[Chapter 9 — Deployment, Adoption and Business Model](thesis/ch09-adoption-and-business.md)**
9.1 Government Adoption · 9.2 B2G Model · 9.3 Enterprise Applications · 9.4 Cost · 9.5 Scalability

**[Chapter 10 — Conclusion and Future Work](thesis/ch10-conclusion.md)**

**[References](thesis/references.md)** · **[Appendices](thesis/appendices.md)** · **[Jury Defense — 50+ Q&A](thesis/jury-defense.md)** · **[Research Audit](thesis/research-audit.md)**

---

## Building a single file (or Word / PDF)

To produce one combined Markdown file:

```bash
cd docs
cat 03-thesis.md thesis/ch0*.md thesis/ch10-conclusion.md thesis/references.md thesis/appendices.md thesis/jury-defense.md thesis/research-audit.md > bhumi-raksha-thesis-full.md
```

A Word/PDF export (e.g., via Pandoc, or the repo's document tooling) can be generated on request once the content is finalized.

---

_This master document and its linked chapters have been populated from verified-citation research conducted during authoring; the residual items still marked **[Source verification required]** (paywalled full texts and non-fetchable Indian-government-portal specifics) are tracked in the [Research Audit](thesis/research-audit.md) and must be checked before formal submission._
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
# Chapter 2 — Literature Review

> **Reading note.** This chapter establishes the scientific ground the project stands on, and — per the governing rule that *accuracy outranks appearing impressive* — it is candid about where the **implemented** prototype departs from that ground. The most important section, [§2.3](#23-scientific-basis-and-calibration-of-risk-thresholds), shows that the engine's current rainfall handling is a **demonstration heuristic**, not a calibrated threshold, and states exactly how the science says it must be corrected. Every load-bearing number is either **[Verified]** against an opened source or explicitly marked **[Source verification required]**; no coefficient is quoted from a paper whose full text could not be opened.

---

## 2.1 Landslide processes and terminology

A precise vocabulary is a prerequisite for a defensible risk product, because the four terms below are routinely — and dangerously — conflated:

- **Susceptibility** — the spatial likelihood that a location *could* fail given its intrinsic, slowly-changing properties (slope, lithology, soil, land cover, terrain form, structural setting, historical failure density). It is a *where*, not a *when*, and carries no time dimension ([§2.2](#22-landslide-susceptibility-mapping)).
- **Triggering** — the dynamic condition that pushes a susceptible slope to fail *now*, dominated in the North-Eastern Region (NER) by **rainfall** (short-duration intensity, multi-day cumulative amount, and **antecedent** wetness) and the resulting soil-moisture state ([§2.3](#23-scientific-basis-and-calibration-of-risk-thresholds)).
- **Hazard** — the probability of a damaging landslide of a given magnitude in a given period; conceptually the *conjunction* of susceptibility and triggering over time.
- **Risk** — hazard combined with **exposure** and **vulnerability** (people, assets, and their fragility). Risk is what a decision-maker acts on.

**Why this matters for Bhumi-Raksha-AI.** The project's core methodological claim ([RQ1](ch01-introduction.md)) is that a static susceptibility map alone is insufficient for early warning: it tells you *where* slopes are weak but not *when* a storm has made them dangerous. Fusing a (slow) susceptibility component with a (fast) rainfall trigger is the scientifically-motivated stance — and it is exactly what the strongest operational precedent, NASA's LHASA, does (Kirschbaum & Stanley 2018; Stanley et al. 2021) [Verified]. It is also worth stating plainly that the implemented engine's output blends hazard factors with an **exposure** factor, making it a *risk-prioritization index* rather than a pure hazard probability — a deliberate design choice, flagged so it is not misread ([§4.5](ch04-methodology.md)).

Rainfall is the trigger this thesis models. **Earthquake (co-seismic) triggering** — highly relevant in the seismically active NER — is acknowledged as out of scope for the trigger model and is treated only insofar as static seismic setting (proximity to faults) enters susceptibility; a co-seismic triggering model is future work ([Chapter 10](ch10-conclusion.md)).

## 2.2 Landslide susceptibility mapping

The authoritative synthesis of the field is **Reichenbach et al. (2018)** [Verified], a review of **565 susceptibility studies (1983–2016)**. Its findings frame our design decisions:

- The field has shifted from knowledge-driven/heuristic and simple statistical models (e.g., logistic regression) toward **machine-learning** classifiers, but performance is often reported inconsistently and with weak validation.
- The binding constraint is usually the **inventory** — small, incomplete, or spatially-biased landslide records — not the choice of algorithm.
- Model quality depends heavily on the **evaluation protocol**; over-optimistic accuracies are common where spatial structure is ignored ([§2.6](#26-machine-learning-for-landslide-prediction)).

The conventional predictor set (slope, aspect, plan/profile curvature, elevation, lithology, soil, land cover, distance to drainage/faults/roads, and historical density) is well established. **Implementation honesty:** the running engine consumes a compact susceptibility proxy — slope, a pre-computed static terrain score, and an incident-density-derived historical factor — not the full predictor stack ([§4.2](ch04-methodology.md)). The full stack is the target once real geospatial layers are ingested ([§3.3](ch03-regional-and-data.md), [§6.7](ch06-machine-learning.md)); the prototype demonstrates the *fusion method* on a tractable subset and does not claim otherwise.

## 2.3 Scientific basis and calibration of risk thresholds

This section is the scientific crux of the thesis (Master Prompt §2, §8). It answers the single most likely jury question — *"where did your thresholds come from?"* ([Q9](jury-defense.md)) — and it does so by first stating what the implemented engine actually does, then what the science requires, and finally the **contradiction** between them and how the project must change.

### 2.3.1 What the implemented engine does today

The running engine treats rainfall as a single factor normalized `min(100, rainfall_mm_24h / 1.5)`, with demonstration scenarios using fixed 24-hour totals (normal 20 mm / heavy 90 mm / extreme 160 mm), and soil moisture as `antecedent_index / 0.9` ([§4.4](ch04-methodology.md), [§7.2](ch07-implementation.md)). **These constants are [Engineering heuristic]s for demonstration — they are not calibrated triggering thresholds, and the code and thesis label them as such.**

### 2.3.2 What the science actually uses — verified findings

The literature is unambiguous that rainfall triggering is **not** captured by a single "X mm = danger" number:

1. **Triggering is a power-law relation between rainfall intensity/amount and duration, not a single total.** The foundational global envelope is **Caine (1980)** [Verified]: `I = 14.82 · D^−0.39`, "best defined for rainfall durations between 10 minutes and 10 days" (by convention *I* in mm h⁻¹, *D* in h). Guzzetti et al. (2007, 2008) [Verified — metadata] updated and expanded this to global and regional Intensity–Duration (I–D) thresholds of the same power-law form `I = c·D^β` (exact coefficients **[Source verification required]** — not quoted here). Segoni, Piciullo & Gariano (2018) [Verified — metadata] is the canonical review of this literature.

2. **The exponent itself varies, and purely meteorological I–D thresholds over-warn.** **Bogaard & Greco (2018)** [Verified, open access] report landslide-initiation exponents in the general law `I = A·D^B` ranging **≈ −0.2 to −0.6**, and show that I–D thresholds described by rainfall alone "suffer from many false positives" because they "neglect the role of the hydrological processes occurring along slopes." They propose **hydro-meteorological thresholds** that add an antecedent-wetness state variable (soil water content, storage, groundwater, water balance) — a slow "cause" plus a fast rainfall "trigger."

3. **Antecedent wetness lowers the rainfall needed to trigger failure.** **Naidu et al. (2018)** [Verified] derive, for Amboori (Kerala, Western Ghats), `y = 80.7 − 0.1981x` where *x* is 5-day antecedent rainfall (mm) and *y* is the triggering daily rainfall (mm) — i.e., ~**80.7 mm** of daily rain is needed at zero antecedent, and less as the slope is pre-wetted — and they pair the threshold with PISA-m slope-stability mapping. **Abraham et al. (2021)** [Verified — metadata] show that adding antecedent **soil moisture** measurably improves threshold skill in Kalimpong.

4. **Thresholds are strongly regional and must be locally calibrated.** **Brunetti et al. (2010)** [Verified — abstract] catalogue **753 rainfall events** in Italy and find that **regional (Abruzzo) thresholds are lower than the national threshold** — a direct demonstration that a threshold calibrated for one area can badly under- or over-warn in another. This is the most important single fact in this section for a *regional* NER system.

5. **Himalayan / Indian thresholds are region-specific and are validated on hold-out data.** For the Darjeeling Himalaya (the nearest well-studied analogue to Sikkim), **Teja et al. (2019)** [Verified] report that "a rainfall event of 48 hours with a cumulated event rainfall of **36.7 mm** can cause landslides in the study area" (Kalimpong; data 2010–2016). The **SIGMA** model (**Abraham et al. 2020** [Verified]) defines thresholds as multiples of the standard deviation of cumulative rainfall and, calibrated on 2010–2015 and validated on 2016–2017, reports **92% efficiency and a likelihood ratio of 11.28**. Mathew et al. (2014) [Verified — metadata] combine an I–D threshold with an antecedent-rainfall probability estimate for the Garhwal Himalaya (specific values **[Source verification required]**).

6. **Operational warning is tiered/probabilistic, not a single deterministic cutoff.** India's IMD issues graded, impact-based warnings across four levels — **"No Warning / Watch / Alert / Warning"** [Verified] — built on QPF, nowcasts, and bulletins ([§A](references.md)). (The common Green/Yellow/Orange/Red colour mapping and action phrasing were not confirmed on the fetched pages and are **[Source verification required]**.)

### 2.3.3 The contradiction, stated honestly — and how the project must change

Placing §2.3.1 against §2.3.2 exposes a genuine scientific gap in the *current* prototype, which this thesis reports rather than hides:

| Aspect | Implemented engine (today) | What the verified science requires |
|---|---|---|
| Rainfall representation | Single 24-h total, normalized `/1.5` | Intensity **and** duration (I–D power law); cumulative-event rainfall (Caine 1980; Guzzetti 2007/08) |
| Antecedent conditions | A soil factor from an antecedent index | Explicit antecedent-wetness state variable; triggering rainfall falls as antecedent rises (Naidu 2018; Bogaard & Greco 2018) |
| Regional validity | Fixed demo constants (20/90/160 mm), region-agnostic | Region-specific calibration; regional thresholds differ from national (Brunetti 2010; Teja 2019) |
| Validation | None (heuristic) | Calibrate on one period, validate on an independent hold-out; report efficiency/likelihood ratio (SIGMA: 92%, LR 11.28) |
| Warning form | Deterministic score→level cutoff | Tiered/probabilistic warning at defined exceedance probability (IMD; Teja 2019) |

**Required modification (the project's own roadmap).** An operational Bhumi-Raksha-AI must replace the single-number rainfall heuristic with (a) an **I–D / cumulative-event** formulation, (b) an explicit **antecedent-wetness** term, (c) **regionally calibrated** coefficients for Sikkim/NER derived against a local inventory, and (d) reporting of **efficiency, false-alarm and missed-event rates** on an independent hold-out period. This is precisely the transition specified in [§6.7](ch06-machine-learning.md) and named as the project's principal limitation in [§8.6](ch08-results-and-evaluation.md). The demo constants must never be read as operational thresholds.

## 2.4 Remote sensing and geospatial data for landslide assessment

Landslide susceptibility and triggering are both derived largely from remotely-sensed and gridded geospatial data; this section covers the *scientific role* of each data family. The concrete dataset inventory — provider, resolution, temporal cadence, coverage, format, and licence — is given in [§3.3](ch03-regional-and-data.md) and [Appendix E](appendices.md#appendix-e--geospatial-dataset-inventory-proposed-real-data-path), with full provenance and per-source verification status in [References §C](references.md#c-datasets-and-data-products): globally-available products are **[Verified]** and only the Indian-government-portal specifics remain **[Source verification required]**. Specifics are not repeated here.

- **Digital Elevation Models (DEMs)** supply slope, aspect, curvature, elevation, and derived indices (e.g., Topographic Wetness Index) — the backbone of susceptibility. DEM choice and void-handling materially affect derived attributes in high-relief Himalayan terrain ([§3.4](ch03-regional-and-data.md)).
- **Satellite and gridded rainfall** provide the trigger signal at regional scale. NASA's LHASA uses **GPM IMERG** rainfall (Stanley et al. 2021) [Verified]; India's IMD provides operational QPF/nowcast products and gridded rainfall [Verified — products]. A recognized limitation is that satellite rainfall pixels (~10 km) average over terrain and are best blended with gauge networks and treated as a regional trigger, with fine spatial detail coming from static susceptibility ([§3.4](ch03-regional-and-data.md), [Q29](jury-defense.md)).
- **Soil moisture** (e.g., SMAP, as used operationally in LHASA v2) [Verified] and hydrological state variables are the antecedent-wetness signal the threshold science calls for (Bogaard & Greco 2018) [Verified].
- **Optical/SAR imagery** (change detection, InSAR deformation) supports landslide **inventory** construction and slow-deformation monitoring — the raw material for the labeled dataset any ML model needs ([§2.6](#26-machine-learning-for-landslide-prediction), [§6.2](ch06-machine-learning.md)).

**Implementation honesty:** none of these feeds is connected in the prototype; risk inputs are seeded DEMO values and the provider seam, though built and unit-tested, is unused by the live risk path ([§7.5](ch07-implementation.md), [§8.6](ch08-results-and-evaluation.md)).

## 2.5 Geographic Information Systems in landslide hazard management

GIS is the substrate that turns risk numbers into decisions: overlaying hazard with exposure (population, roads, critical infrastructure), spatial querying (which assets a zone intersects), and cartographic communication to responders. The engineering-relevant point for adoption is **interoperability**: using open standards (OGC/PostGIS, GeoJSON) lets existing government GIS (QGIS/ArcGIS) consume the platform's outputs directly rather than through a proprietary format ([§5.4](ch05-system-design.md), [§9.1](ch09-adoption-and-business.md)). Bhumi-Raksha-AI implements this: PostGIS spatial operations (`ST_Contains`, `ST_Intersects`, `ST_DWithin`, `ST_AsGeoJSON`) drive point→zone resolution and exposure analysis ([§7.4](ch07-implementation.md)). A candid limitation is the WGS-84 storage CRS, adequate for demo-extent triage ordering but not for rigorous area/distance statistics, for which a projected CRS is needed ([§8.6](ch08-results-and-evaluation.md)).

## 2.6 Machine learning for landslide prediction

The proposed ML approach ([Chapter 6](ch06-machine-learning.md)) rests on verified literature; this section summarizes the state of the art that justifies it.

- **Algorithm choice.** **Merghadi et al. (2020)** [Verified] — a comparative overview — find **tree-based ensembles (especially Random Forest) are the top, most robust performers** for landslide susceptibility, needing minimal tuning. This, with Reichenbach et al. (2018) [Verified], is the basis for choosing a calibrated tree ensemble as the defensible default. NASA's operational **LHASA v2 uses XGBoost** (Stanley et al. 2021) [Verified], a strong real-world endorsement.
- **The honest counter-case for deep learning.** **Liu et al. (2022)** [Verified] show a CNN can achieve the highest performance on **richer, larger, multi-area** datasets, while **Fang et al. (2020)** [Verified] use a CNN as a feature extractor to improve conventional classifiers. The evidence for deep learning is therefore *mixed and data-dependent*: it is hard to justify on the small inventories typical of a single region (Reichenbach 2018), so the recommendation is contingent, not absolute ([§6.1](ch06-machine-learning.md)).
- **Validation is where landslide ML most often fails.** **Roberts et al. (2017)** [Verified] show random cross-validation underestimates error under spatial/temporal structure and that block CV is "nearly universally more appropriate"; **Ploton et al. (2020)** [Verified] show a Random Forest that explained >50% of variance under conventional CV had **"quasi-null" skill under spatial validation**. **Kapoor & Narayanan (2023)** [Verified] give the taxonomy of **data leakage** driving a reproducibility crisis. Hence the mandated spatial-block + temporal-hold-out protocol and leakage audit ([§6.3](ch06-machine-learning.md)).
- **Metrics, calibration, explainability.** Under the severe class imbalance of landslide pixels, **PR-AUC** is more informative than ROC-AUC (**Saito & Rehmsmeier 2015** [Verified]); tree/boosted scores need **calibration** (Platt/isotonic) checked with reliability diagrams (**Niculescu-Mizil & Caruana 2005** [Verified]); and per-prediction explanation uses **SHAP** (Lundberg & Lee 2017), partial-dependence (Friedman 2001), and permutation importance (Breiman 2001) [all Verified] ([§6.4–6.6](ch06-machine-learning.md)).

**Implementation honesty:** no ML model exists in the prototype; this entire body of work is the *proposed* roadmap, and adoption is gated on beating the current deterministic engine on held-out PR-AUC with good calibration ([§6.7](ch06-machine-learning.md), [§8.2](ch08-results-and-evaluation.md)).

## 2.7 Existing early-warning systems and comparative analysis

This section surveys operational and research landslide EWS and positions Bhumi-Raksha-AI honestly against them (Master Prompt §23). It is deliberately **fair**: where a comparator already provides a capability, that is stated. Every entry was verified by fetching a live page or an authoritative bibliographic record; feature claims are made only where the source supports them.

**Framing fact.** Guzzetti et al. (2020) [Verified] reviewed **26 regional/national/global LEWS (1977–Aug 2019)** and found that only **five nations, 13 regions, and four metropolitan areas** operated a LEWS, and that "there is no accepted standard to check the performance and forecasting skills of a LEWS." Operational landslide EWS are therefore *sparse* and *unstandardized* — the backdrop against which our contribution is defined.

| System (operator) | Method | Granularity | Predictive | Explainable | Citizen SOS | Field verification | Offline-first capture |
|---|---|---|---|---|---|---|---|
| **NASA LHASA v2** (NASA GSFC) | XGBoost, IMERG+SMAP; probabilistic | ~1 km, daily, 60°N–60°S | Yes | Partial (variable importance) | No | No | No |
| **SANF / regional** (CNR-IRPI, Italy) | Rainfall I–D thresholds; DL variant (2024) | Regional/national, daily | Yes | Yes (thresholds) | No | No | No |
| **Landslip Warning** (HKO+GEO, HK) | Rainfall + >100 gauges/radar | Territory-wide | Yes | Yes | No | No | No |
| **NVE / varsom + Regobs** (Norway) | Obs + forecasts; 4-level colour scale | Regional, daily | Yes | Partial | No | **Yes (Regobs crowd obs)** | Not stated |
| **BGS** (UK) | Database + GeoSure + daily hazard | National (GB) | Yes | Yes | No | Monitoring sites | Not stated |
| **USGS post-fire** (USGS+NWS) | Spatial rainfall I–D thresholds | Basin/segment | Yes (event) | Yes | No | No | No |
| **GSI / LANDSLIP** (India) — *prototype, ended Jun 2022* | Rainfall thresholds/forecast; dashboard bulletins | Regional (Nilgiris, Darjeeling), daily | Yes (prototype) | Via dashboard | No | **Yes (community partners)** | Not stated |
| **Kalimpong SIGMA / tilt** (academic, India) | SD-of-cumulative thresholds; tilt sensors | Town/slope | Yes | Yes | No | **Yes (in-situ)** | Not stated |
| **Amrita WSN** (India) | Wireless deep-earth sensors + ML | **Site-specific** (Kerala; Sikkim 2019) | Yes (real-time) | Partial | No | **Yes (in-situ)** | Not stated |
| **NDMA SACHET** (India) | CAP alert **dissemination** | Geo-targeted | **No (dissemination only)** | n/a | No | No | SMS reach only |
| **ISRO Bhuvan** (India) | Geoportal / data layers | National | Not evidenced | n/a | No | No | No |
| **Bhumi-Raksha-AI** (this work) | Deterministic fusion now → calibrated ML roadmap | Zone (Sikkim demo) | Prototype (uncalibrated) | **Yes (exact factor breakdown)** | **Yes (offline SOS)** | **Yes (field reports)** | **Yes (idempotent sync)** |

**Fair gap analysis (evidence-based):**

1. **Operational prediction is mostly regional/situational, not slope-local.** NASA frames LHASA explicitly as situational awareness "to facilitate disaster planning… at regional to global scales." *Fairness caveat:* Amrita's WSN and the Kalimpong tilt/SIGMA work **do** operate at site/town scale — so the real gap is **integrating regional prediction with local granularity and a citizen feedback loop**, not the absence of local systems.
2. **Two-way citizen SOS is essentially absent from operational systems.** Hong Kong's announcements and India's SACHET are **one-way**; SACHET is explicitly not a forecasting engine. Norway's Regobs and LANDSLIP's community partners show crowd-sourced *observation* emerging, but a **bidirectional citizen SOS** integrated with the prediction/GIS layer is not documented in the surveyed sources.
3. **Offline-first field verification is unaddressed** in the surveyed operational systems (SACHET's SMS is alert *delivery*, not field capture). This is one of the clearest genuine gaps and is where the implemented [§5.6](ch05-system-design.md) offline-first idempotent SOS is a real, tested contribution.
4. **India's capabilities are fragmented across three stacks** — prediction (GSI/LANDSLIP prototype + academic systems), dissemination (SACHET), and geodata (Bhuvan) — run by different agencies and not integrated into one predictive + explainable + GIS + citizen-SOS + offline platform. Notably, LANDSLIP's prototype **ended June 2022** and no fetched source confirms a fully operational **national** GSI daily landslide forecast succeeding it (**[Source verification required]**).
5. **Explainability is strong for threshold systems but weakens as models go ML.** We must **not** claim competitors lack explainability — threshold systems are inherently interpretable and LHASA exposes variable importance. Our contribution is *user-facing, per-location* explanation of *why* risk is elevated.
6. **No accepted performance standard exists** (Guzzetti et al. 2020). A platform that logs predictions, citizen SOS, and field-verified outcomes together generates exactly the auditable evidence base the field lacks.

**Honest positioning.** No single surveyed system combines *predictive regional risk + user-facing explainability + GIS + two-way citizen SOS + offline-first field verification* in one platform. The individual capabilities all exist — probabilistic prediction (NASA, Italy, Norway, GSI-prototype), crowd-sourced observation (Regobs, LANDSLIP), site-specific sensing (Amrita), and alert dissemination (SACHET). **Bhumi-Raksha-AI's contribution is therefore integration and the offline citizen-verification loop — not the invention of prediction or dissemination**, both of which are well established. Even that integration is, today, a prototype on simulated data with an uncalibrated engine; the comparison describes the *design*, and the honest status of each piece is in [§7.7](ch07-implementation.md).

## 2.8 Research gap

Synthesizing the above, the gap this project addresses is **not** algorithmic novelty but **integration under real regional constraints**:

1. **Fusion gap** — static susceptibility maps (widely available) are not routinely fused with dynamic, regionally-calibrated rainfall triggers into an explainable per-location risk for the NER ([§2.2](#22-landslide-susceptibility-mapping), [§2.3](#23-scientific-basis-and-calibration-of-risk-thresholds)).
2. **Last-mile gap** — operational systems lack an offline-first, two-way citizen SOS and field-verification loop suited to low-connectivity Himalayan terrain ([§2.7](#27-existing-early-warning-systems-and-comparative-analysis)).
3. **Integration/fragmentation gap** — in India, prediction, dissemination, and geodata are siloed across agencies ([§2.7](#27-existing-early-warning-systems-and-comparative-analysis)).
4. **Evidence/standardization gap** — there is no accepted LEWS performance standard; a system that co-logs predictions and verified outcomes could help build one (Guzzetti et al. 2020) [Verified].

The thesis is honest that Bhumi-Raksha-AI, in its current form, is a **prototype that demonstrates the integration** and specifies — but has not yet delivered — the calibrated science ([§2.3.3](#233-the-contradiction-stated-honestly--and-how-the-project-must-change)) needed to close the fusion gap operationally.

---

_Next: [Chapter 3 — Regional Context and Data](ch03-regional-and-data.md). The scientific-threshold findings above are applied to the engine's methodology in [§4.4–4.5](ch04-methodology.md) and to the ML roadmap in [Chapter 6](ch06-machine-learning.md)._
# Chapter 3 — Regional Context and Data

> **Reading note.** §3.1–§3.2 state facts about the North-Eastern Region and Sikkim (hazard prevalence, notable events, institutional setting, environmental regime). Per the project's anti-fabrication rule, **every regional statistic, event detail, and policy reference in these two sections must be a verified citation or explicitly flagged [Source verification required]** — no figure is asserted from memory. §3.3 (dataset inventory) and §3.4 (limitations) are built from the verified data-product survey in [References §C](references.md#c-datasets-and-data-products) and mirror the operational table in [Appendix E](appendices.md#appendix-e--geospatial-dataset-inventory-proposed-real-data-path). §3.5 is the **[Proposed]** preprocessing methodology — none of it is implemented in the prototype, which runs on seeded DEMO/SIMULATED data.

---

## 3.1 The North-Eastern Region

**Geological setting.** The NER lies largely within the young, tectonically active Eastern Himalaya and its sub-Himalayan ranges. Steep relief, rapidly uplifting and fractured lithology, and high seismicity combine with one of the most intense summer-monsoon regimes on Earth to make rainfall- and earthquake-triggered landslides a recurring, high-consequence hazard — routinely severing the few arterial hill roads, isolating communities, and damaging lifeline infrastructure.

**Institutional framework.**

- **GSI (Geological Survey of India)** is the national **nodal agency** for landslides — responsible for landslide susceptibility/hazard mapping, the national inventory, and the National Landslide Susceptibility Map (NLSM). Peer-reviewed national-scale studies state and attribute this to GSI (Khan et al. 2025; Bee et al. 2022). *GSI's own portal could not be machine-fetched during authoring (a JavaScript shell), so the designation is confirmed via these peer-reviewed attributions rather than the primary GSI page.* **[Verified — peer-reviewed attribution; primary GSI page [Source verification required]]**
- **IMD (India Meteorological Department, Ministry of Earth Sciences)** is the national rainfall forecasting-and-warning agency, issuing a **tiered, impact-based warning framework** of four levels — **"No Warning / Watch / Alert / Warning"** (confirmed on IMD's district-wise-warning portal during an earlier authoring pass). *The common Green/Yellow/Orange/Red colour mapping and its "No action / Be prepared / …" action phrasing were not present on the fetched pages and remain* **[Source verification required]** *([References §A](references.md#a-government--official-india)).* **[Verified — four-level wording]**
- **NDMA (National Disaster Management Authority)** sets national policy and published the **"Guidelines on Management of Landslides and Snow Avalanches" (June 2009)**. *Confirmed from NDMA's own guidelines index; the PDF itself was not retrievable during authoring (content-filter block).* **[Verified]**
- **ISRO / NRSC** publish national landslide inventories and satellite products (the national geospatial inventory and the "Landslide Atlas of India"; see [§3.3](#33-dataset-inventory-proposed-real-data-path) and [References §C–D](references.md#c-datasets-and-data-products)).
- **MDoNER (Ministry of Development of the North Eastern Region)** is the union ministry for the NER — which comprises **eight states: Arunachal Pradesh, Assam, Manipur, Meghalaya, Mizoram, Nagaland, Tripura, and Sikkim** (Sikkim included) — and is the owner of SIH 2026 Problem Statement 26001. *Composition confirmed via a reputable secondary source; the primary MDoNER portal was not fetched.* **[Verified — secondary source]**

**National landslide-prone extent.** Peer-reviewed national-scale studies attribute to GSI the figure that **≈ 0.42 million km² (~12.6%) of India's land area is landslide-prone** (Khan et al. 2025; Ajin, Segoni & Fanti 2024). *The original GSI/NDMA phrasing commonly appends the qualifier "excluding the area under snow cover"; that exact qualifier traces to the GSI/NDMA primary document, which could not be fetched here, so the qualifier wording is* **[Source verification required]** *while the figure itself is* **[Verified]** *and GSI-attributed.*

**Existing Indian landslide-EWS activity.** India already has regional landslide-early-warning research and prototypes — most relevantly the **LANDSLIP** project ("Landslide Multi-Hazard Risk Assessment, Preparedness and Early Warning in South Asia"): a King's College London / British Geological Survey-led, GSI-partnered, FCDO + NERC-funded (SHEAR programme) effort whose Indian pilots were **Darjeeling (including Kalimpong)** and the Nilgiris, and which **finished in June 2022** (landslip.org). A **GSI-anchored prototype regional landslide-forecast bulletin** for those pilots is described by Bee et al. (2022). This reinforces the project's honest positioning — its contribution is **integration + the offline last-mile loop, not the invention of regional forecasting** (system-by-system comparison in [§2.7](ch02-literature-review.md)). **[Verified]** *(whether GSI itself signs the operational bulletin vs. the LANDSLIP prototype warrants a one-line hedge, noted here.)*

> **Sourcing honesty.** Several primary Indian-government portals (GSI, IMD's forecast portal, MDoNER, Sikkim SDMA) were not machine-fetchable during authoring (JavaScript shells or unreachable), and the NDMA guidelines PDF was blocked by a content filter. Where a claim rests on a peer-reviewed attribution or a reputable secondary source rather than the primary government page, it is labeled as such above and tracked as a Category-1 row in the [Research Audit](research-audit.md). No figure is asserted that a fetched source did not state.

## 3.2 Environmental conditions (demonstration region: Sikkim)

**Administrative geography.** Sikkim is a small Himalayan state in the NER with **six districts — Gangtok, Mangan, Namchi, Pakyong, Gyalshing (Geyzing), and Soreng** (Pakyong and Soreng among the newer districts). *District count and names confirmed via a reputable secondary source; the exact 2021 reorganisation date is* **[Source verification required]**. **[Verified — count/names]**

**Terrain.** Steep, high-relief Eastern-Himalayan topography — the terrain that dominates static susceptibility ([§2.2](ch02-literature-review.md)) and severely constrains connectivity and access.

**Seismicity.** Sikkim is classified in **Seismic Zone IV** (the "High Damage Risk Zone," MSK VIII, zone factor 0.24) under the Bureau of Indian Standards code IS 1893; broader NE India includes Zone V. *Via a secondary compilation of BIS IS 1893; the primary BIS source should be cited directly before submission —* **[Source verification required]** *for the primary.* **[Verified — secondary]** High seismicity co-produces earthquake-triggered slope failure alongside rainfall triggering.

**Rainfall regime.** Sikkim has a **very-high-rainfall** monsoon climate: Gangtok's annual normal is **≈ 3,574 mm** (IMD normals), and studies of the Darjeeling–Sikkim Himalaya report **> 2,500 mm/yr with 70–80% falling in the monsoon** (Sarkar et al. 2026). This is precisely the regime in which intensity–duration and antecedent-moisture thresholds ([§2.3](ch02-literature-review.md)) govern landslide initiation.

**Regional rainfall-threshold context.** A published regional statement for the Darjeeling–Sikkim Himalaya associates **single-day rainfall > 120–150 mm** and **prolonged multi-day rainfall > 300–400 mm** with widespread shallow landsliding (Sarkar et al. 2026, which attributes the range to IMD Pune / regional studies). *This is a secondary, attributed range — not an independently derived operational threshold. The rigorously derived regional thresholds are the Kalimpong/Darjeeling studies (Teja et al. 2019: 36.7 mm cumulated over 48 h; Abraham et al. 2020, SIGMA), and precise operational values remain* **[Source verification required]** *where full texts were not openable ([§2.3.2](ch02-literature-review.md)).*

**Compound-hazard reality — the October 2023 South Lhonak GLOF.** On the night of **3–4 October 2023**, a **glacial-lake-outburst flood (GLOF)** from **South Lhonak Lake** sent a catastrophic flood down the **Teesta river** in Sikkim, **destroying the Teesta-III dam at Chungthang** (part of the 1,200 MW hydroelectric project) and devastating downstream areas. Casualty figures were revised over time: **at least 55 killed with ~75 missing as of 6 October 2023**, rising to **≥ 92 confirmed dead by 18 October 2023** (23 Indian Army personnel were among those initially missing). *Event facts confirmed via a news-aggregated secondary source ("2023 Sikkim flash floods"); authoritative Sikkim-SDMA/NDMA figures were not machine-fetchable, and tolls are as-of-date figures — cited here with their dates rather than as a single settled number.* **[Verified — secondary; qualitative facts high-confidence, toll as-of-date]** This cascade (GLOF → flood → infrastructure loss → isolation) exemplifies exactly the multi-hazard, connectivity-severing conditions the platform's offline-first last-mile loop ([§5.6](ch05-system-design.md)) is designed for.

---

## 3.3 Dataset inventory (proposed real-data path)

**Status: [Proposed] / [To Be Validated].** The prototype ingests **none** of these; it runs on seeded demonstration data ([§7.5](ch07-implementation.md)). This inventory is the candidate open-data foundation for objective 5 ([§1.4](ch01-introduction.md)) — deliberately biased toward **free, well-documented, globally-available** products so the system is reproducible and low-cost ([§9.4](ch09-adoption-and-business.md)). Full provenance (providers, DOIs, reference citations, verification status) is in [References §C](references.md#c-datasets-and-data-products); the compact operational table is [Appendix E](appendices.md#appendix-e--geospatial-dataset-inventory-proposed-real-data-path). What follows is the *rationale* for each data family against the susceptibility/triggering framework of [§2.1–2.3](ch02-literature-review.md).

**Static susceptibility inputs.**

- **Terrain (DEM).** Slope, aspect, curvature, relief and derived hydrology (e.g. TWI) are the backbone susceptibility predictors ([§2.2](ch02-literature-review.md)). Candidate open DEMs — **SRTM** (~30 m), **Copernicus DEM GLO-30/90**, **ASTER GDEM v3** (~30 m) — are all **[Verified]** as to provider and resolution; the Indian **CartoDEM** (NRSC/ISRO) is citation-verified but its resolution/accuracy specification is **[Source verification required]** (portal not openable).
- **Land cover.** **ESA WorldCover** (10 m, 2020/2021, CC-BY-4.0) is the verified global option; India-specific **NRSC/Bhuvan LULC** exists but its scales/classes/cadence are **[Source verification required]**.
- **Soil and geology.** **FAO HWSD v2.0** (~1 km) is verified for existence/specs (license text SVR). The authoritative Indian sources — **NBSS&LUP** soil maps and, critically, **GSI Bhukosh** geology + the **National Landslide Susceptibility Map (NLSM)** — are **[Source verification required]** (portals geoblocked/down); these are nonetheless the *correct* national sources to integrate once accessible.

**Dynamic triggering inputs.**

- **Rainfall.** The trigger factor ([§2.3](ch02-literature-review.md)). **IMD gridded daily** (0.25°, 1901–2024) is verified (Pai et al. 2014 + portal); **GPM IMERG** (0.1°, half-hourly) and **ERA5-Land** (0.1°, hourly, Muñoz-Sabater et al. 2021) are verified and provide the sub-daily intensity and long antecedent records that an I–D + antecedent scheme needs.
- **Soil moisture.** Antecedent-wetness proxy ([§2.3.2](ch02-literature-review.md)). **SMAP L3** (36 km, daily) and **ESA CCI Soil Moisture** (0.25°) are verified; NASA's SMAP L4 (9 km, modelled root-zone) is the product **LHASA v2** consumes.

**Observation / change detection.**

- **Optical & SAR.** **Sentinel-2** (10–60 m, 5-day) and **Landsat 8/9** (30 m) support land-cover change and post-event mapping; **Sentinel-1** (C-band SAR, 6–12-day) supports all-weather deformation/inventory work via InSAR. All three are **[Verified]** and free/open.

**Training labels (for the proposed ML model).**

- **Landslide inventories.** **NASA GLC / COOLR** is verified and globally available; the **India national inventory** (Martha et al. 2021, verified bibliographically) and the distinct **"Landslide Atlas of India" (NRSC/ISRO, 2023)** are the authoritative national inventories, though the Atlas's specific coverage/contents are **[Source verification required]**. Inventory quality is the single greatest determinant of a defensible ML model ([§6.2](ch06-machine-learning.md)) — and its biases (below) are the most important caveat in this chapter.

## 3.4 Data quality and limitations

This section is deliberately adversarial toward our own data plan: the datasets above are real and free, but each carries limitations that are **amplified in the steep, cloud-prone, sparsely-instrumented NER**, and that directly constrain what any model — deterministic or ML — can honestly claim.

**Terrain / DEM.**
- **Vertical accuracy degrades on steep slopes.** SRTM/ASTER accuracy is specified for gentle terrain; in high-relief Himalaya, slope/curvature derivatives inherit larger error, and SRTM contains voids in mountains.
- **DSM vs DTM.** Copernicus DEM is a *surface* model (includes canopy/buildings); over forested NER slopes this biases derived slope/elevation unless corrected.
- **Temporal staleness.** SRTM dates to Feb 2000; landslides, road-cutting and construction change the very slopes of interest, so a static DEM ages against a dynamic landscape.

**Rainfall.**
- **Resolution mismatch.** IMD gridded rainfall at 0.25° (~25 km) is far coarser than a hillslope; a single grid cell spans many zones of differing risk. Downscaling **does not create information** it did not measure.
- **Orographic underestimation & latency.** Satellite products (IMERG) can underestimate extreme orographic rainfall — precisely the events that trigger landslides — and the low-latency products trade accuracy for timeliness; the gauge-corrected Final product lags by months.
- **Gauge sparsity.** NER mountain gauge networks are sparse and unevenly distributed, weakening both bias-correction and any locally-fitted threshold.

**Soil moisture.**
- **Far too coarse for slope scale.** SMAP (36 km) and ESA CCI (0.25°) cannot resolve hillslope wetness; they are regional-trend proxies at best.
- **Sensing limitations.** Passive-microwave retrievals are degraded by dense vegetation and complex terrain, and represent only the **surface** layer (0–5 cm), not the root-zone water that governs slope stability.

**Optical / SAR.**
- **Monsoon cloud cover.** Optical sensors (Sentinel-2, Landsat) are heavily obstructed by cloud during the monsoon — exactly when landslides occur — producing data gaps at the worst time. SAR (Sentinel-1) mitigates this but suffers **layover/shadow** in steep terrain and **decorrelation** over dense vegetation, limiting InSAR over vegetated NER slopes.

**Land cover / soil / geology.**
- **Class-scheme and resolution generality** (WorldCover, HWSD) may not capture locally decisive lithology/soil transitions; the higher-authority Indian sources (NBSS&LUP, GSI NLSM) are the right fix but were **[Source verification required]** during authoring.

**Landslide inventories (label quality — the critical constraint).**
- **Reporting bias.** The NASA GLC over-represents events near roads and settlements and large/fatal events, and under-represents remote, small, or non-fatal slides — a *spatial and severity bias* that, if used naively as ML labels, teaches the model reporting patterns rather than physical susceptibility.
- **Incompleteness & positional/temporal uncertainty.** Event locations and dates carry uncertainty that blurs the link to a triggering rainfall window.
- **No true "non-landslide" labels.** Inventories record presences, not absences; constructing negative samples is a modelling decision that can inject **spatial leakage** if done carelessly ([§6.3](ch06-machine-learning.md)).

**Cross-cutting.**
- **Multi-resolution fusion (10 m ↔ 25 km).** Combining features spanning three orders of magnitude in resolution forces resampling that introduces error and can manufacture spurious spatial correlation.
- **Temporal alignment.** Triggering features must be aligned to each inventory event's date/window; misalignment corrupts any I–D or ML relationship.
- **Severe class imbalance.** Landslide pixels are rare — motivating PR-AUC over ROC-AUC and calibration ([§6.4](ch06-machine-learning.md)).
- **The honest consequence.** These limitations are *why* the thesis treats real-data risk output as **[To Be Validated]** and refuses accuracy claims until spatial/temporal-hold-out validation on a quality-controlled regional inventory is done ([§6.3, §6.7](ch06-machine-learning.md)).

## 3.5 Preprocessing methodology (proposed)

**Status: [Proposed] / [To Be Validated] — not implemented.** This is the pipeline that would turn the §3.3 datasets into a model-ready stack while respecting the §3.4 limitations and the leakage controls of [§6.3](ch06-machine-learning.md). It is specified so the transition from the current heuristic engine ([Appendix C](appendices.md#appendix-c--risk-engine-specification)) to a validated model is concrete, not hand-waved.

1. **AOI definition & harmonization.** Clip all layers to the NER/Sikkim AOI; reproject to a common metric CRS (so slope/distance are computed in metres, not degrees); define a target analysis grid. **Resampling is documented and conservative** — coarse rainfall/soil-moisture layers are *not* presented as if they carry fine-scale information (§3.4).
2. **DEM conditioning & derivatives.** Void-fill and hydrologically condition the DEM; derive slope, aspect, plan/profile curvature, relief and TWI; where a DSM is used, account for canopy bias.
3. **Rainfall feature engineering.** Build the trigger features the science requires ([§2.3](ch02-literature-review.md)): sub-daily intensity, cumulative windows (e.g. 24 h/48 h), and **antecedent** accumulation; align every feature to inventory event dates; bias-correct against gauges where available.
4. **Inventory QC & sampling.** Deduplicate and quality-filter inventory points; attach positional/temporal uncertainty; design a **defensible non-landslide sampling strategy** (spatial exclusion buffers, environmentally representative negatives) to avoid the label biases and leakage of §3.4/[§6.3](ch06-machine-learning.md).
5. **Feature stack assembly.** Co-register all predictors onto the analysis grid with explicit provenance and resolution metadata per layer.
6. **Leakage-safe splitting.** Define **spatial-block + temporal hold-out** splits **before** any fitting, scaling, or feature selection ([§6.3](ch06-machine-learning.md)) — the single most important step for an honest error estimate.

Every step above is **[Proposed]**; the prototype implements none of it, and this thesis does not report any result derived from it.

---

_Next: [Chapter 4 — Methodology](ch04-methodology.md). Data-product provenance: [References §C](references.md#c-datasets-and-data-products); operational table: [Appendix E](appendices.md#appendix-e--geospatial-dataset-inventory-proposed-real-data-path)._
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
# Chapter 6 — Machine Learning (Proposed Methodology and Roadmap)

> **Status banner (read first).** **No machine-learning model is implemented in the current system.** The deployed risk engine is a deterministic, explainable weighted-scoring model ([§4.5](ch04-methodology.md), [§7.2](ch07-implementation.md)). This entire chapter is a **[Proposed]** methodology and roadmap: it specifies *how* a landslide-susceptibility ML model **should** be built, validated, calibrated, and explained *once a validated regional inventory and the requisite geospatial datasets are integrated* ([§3.3](ch03-regional-and-data.md)). Every quantitative performance figure here is **[To Be Validated]** — none is a result we have obtained. The chapter's purpose is to demonstrate that the team knows *how the model must be done to be defensible*, and to bind any future model to that standard.

All citations in this chapter were verified against primary sources during authoring (DOIs resolved; where publisher HTML was blocked, metadata confirmed via CrossRef and abstracts via Semantic Scholar). See [References §B, §E](references.md).

---

## 6.1 Model selection

### 6.1.1 The problem type

Landslide **susceptibility** modelling is framed as supervised **binary classification** over spatial units (pixels or slope units): given static predictors (and, for a spatio-temporal *hazard/nowcast* model, dynamic triggers), estimate the probability of landslide presence. The output must be a **calibrated probability**, not a hard label, so that an operational threshold can be tuned against the false-alarm/missed-event trade-off ([§6.6](#66-uncertainty-and-calibration)).

### 6.1.2 Candidate model families and comparison

The following table compares the standard candidate families for tabular landslide susceptibility. Rankings are **literature-derived**, not our own benchmark ([To Be Validated] on NER data).

| Model | Handles non-linearity / interactions | Data appetite | Interpretability | Calibration | Evidence for LSM | Verdict for this project |
|---|---|---|---|---|---|---|
| **Logistic Regression** | Low (linear in log-odds) | Low | High (coefficients) | Naturally well-calibrated | Classic LSM baseline; in every comparative review | Keep as **transparent baseline** |
| **SVM** | Medium–High (kernels) | Medium | Low | Poor (needs scaling) | Compared baseline in Fang 2020 / Liu 2022 | Not preferred; limited interpretability |
| **Random Forest** | High | Low–Medium | Medium (importance, SHAP) | Fair; improves with calibration | **Top/most-robust performer, minimal tuning** (Merghadi 2020) | **Recommended default** |
| **XGBoost** | High | Medium | Medium (SHAP) | Needs calibration | **Chosen by NASA LHASA v2** operationally (Stanley 2021) | **Recommended** (with calibration) |
| **LightGBM** | High | Medium | Medium (SHAP) | Needs calibration | Efficient GBDT (GOSS/EFB), ~faster training (Ke 2017) | Strong efficient alternative to XGBoost |
| **Neural network (MLP)** | High | High | Low | Poor | Weak fit for small tabular inventories | Not preferred at current data scale |
| **CNN** | High (spatial context) | **High** | Low | Poor | **Mixed**: wins on rich multi-area data (Liu 2022), but often used only as a feature extractor for conventional classifiers (Fang 2020) | **Deferred**; revisit only with large data |

### 6.1.3 Recommendation and justification

**Recommended: a tree-ensemble (Random Forest or XGBoost) with probability calibration, benchmarked against a Logistic-Regression baseline.** The justification is threefold and evidence-based:

1. **Comparative reviews favour tree ensembles for tabular LSM.** Merghadi et al. (2020) find tree-based ensembles — Random Forest in particular — are the top and most robust performers across ML methods for landslide susceptibility, needing minimal tuning.
2. **Real inventories are small, heterogeneous, and biased — the wrong regime for data-hungry deep learning.** Reichenbach et al. (2018), reviewing 565 studies (1983–2016), document exactly these data limitations and weak evaluation practices; data-hungry CNNs are hard to justify honestly at this scale, and the CNN evidence is genuinely mixed (Liu et al. 2022 vs Fang et al. 2020).
3. **The strongest operational precedent chose gradient-boosted trees, not deep learning.** NASA's global operational nowcasting system **LHASA v2** uses **XGBoost** on static + dynamic tabular predictors and emits a **probability** (Stanley et al. 2021). Aligning with a validated operational system is more defensible than adopting a more complex model for novelty.

> **Contradiction reported honestly (Master Prompt §32).** If a large, high-quality NER inventory with rich imagery *were* assembled, Liu et al. (2022) show a CNN can outperform conventional models. In that case the recommendation should be revisited — the choice above is conditional on the *small-inventory* regime we actually expect, not a universal claim that "trees beat deep learning."

## 6.2 Training (proposed)

- **Label source.** A quality-controlled landslide **inventory** (positives) — e.g., GSI/NRSC/COOLR records for the NER ([§3.3](ch03-regional-and-data.md)) — with rigorous provenance and date stamps. **[To Be Validated]:** no such inventory is yet integrated; the current `LandslideIncident` rows are DEMO/SIMULATED ([§7.5](ch07-implementation.md)).
- **Negative/absence sampling.** Landslide presence is a **rare class**; non-landslide samples must be drawn carefully (e.g., away from mapped scars, respecting terrain strata) to avoid biasing the model — a known LSM pitfall (Reichenbach et al. 2018).
- **Features.** Static susceptibility factors (slope, aspect, curvature, elevation, lithology, soil, land cover, distance-to-drainage/faults/roads) and, for a hazard model, dynamic triggers (current + antecedent rainfall, soil moisture) — see [§4.2](ch04-methodology.md). LHASA v2's design of forcing predictors to *interact with rainfall* (Stanley et al. 2021) is a template worth adopting.
- **Class imbalance** handled via class weighting / threshold tuning evaluated on PR curves ([§6.4](#64-evaluation-metrics)), not blind resampling that can leak.

## 6.3 Validation (proposed) — the part most likely to be attacked

**Random cross-validation is invalid here** because landslide data are spatially and temporally autocorrelated. Two independent, high-authority findings mandate a stricter protocol:

- Roberts et al. (2017): with spatial/temporal/hierarchical structure, random CV **underestimates predictive error and rewards non-causal predictors**; **block (spatial/temporal) cross-validation is "nearly universally more appropriate"** when predicting to new locations or times.
- Ploton et al. (2020): a random forest that explained **>50% of variance under conventional CV had "quasi-null" predictive power under spatial validation** — a concrete demonstration that spatial-autocorrelation leakage is real and large.

**Proposed protocol:**
1. **Spatial block cross-validation** (contiguous spatial blocks held out) to estimate skill at *new locations*.
2. A **temporal hold-out** (train on earlier years, test on later years — as LHASA v2 did: train 2015–2018, test 2019–2020) to estimate skill at *future times*.
3. A **leakage audit** ([§6.3.1](#631-leakage-audit)) run before any metric is reported.

### 6.3.1 Leakage audit (spatial / temporal / label)

Kapoor & Narayanan (2023) catalogue leakage as a leading, generalizable cause of over-optimistic, irreproducible ML science. The model's leakage audit must explicitly check:

- **Spatial leakage** — train and test samples from the same slope/autocorrelation neighbourhood. *Mitigation:* spatial blocking (above).
- **Temporal leakage** — using post-event information (e.g., rainfall after the landslide date, or a DEM re-flown after the failure) to predict it. *Mitigation:* strict as-of-date feature construction and the temporal hold-out.
- **Label leakage** — predictors that are proxies for the label (e.g., "distance to mapped landslide," or a land-cover class defined *by* scars). *Mitigation:* feature provenance review; drop any feature derived from the inventory itself.

## 6.4 Evaluation metrics (proposed)

Because landslide pixels are a **rare, imbalanced class**, headline accuracy and ROC-AUC are misleading:

- Saito & Rehmsmeier (2015): on imbalanced data, **ROC-AUC is over-optimistic; the Precision–Recall curve / PR-AUC is more informative.**

**Metrics to report (all on spatially- and temporally-held-out data):**

- **PR-AUC** (primary), plus ROC-AUC for comparability.
- **Precision, Recall, F1** at the operating threshold, with the full **confusion matrix**.
- **False-alarm rate and missed-event rate** stated explicitly and traded off against each other ([§8.6](ch08-results-and-evaluation.md)) — for a warning system, a **missed event** (false negative) is typically far costlier than a false alarm, so the operating point should be chosen accordingly, and that choice justified.
- **Calibration** metrics ([§6.6](#66-uncertainty-and-calibration)): reliability diagram + Brier score.

## 6.5 Explainability (proposed)

An operational public-safety model must be auditable per prediction, not a black box. Three complementary, verified techniques:

- **SHAP** (Lundberg & Lee 2017) — the unified additive feature-attribution method; gives per-prediction attributions satisfying local accuracy, missingness, and consistency. Enables "*this location is high-risk because of slope (+X), recent rainfall (+Y), lithology (+Z)*" explanations.
- **Partial Dependence Plots** (Friedman 2001) — the marginal effect of a feature (e.g., how modelled probability rises with 24 h rainfall), useful for sanity-checking that the model learned physically plausible relationships.
- **Permutation feature importance** (Breiman 2001) — global importance ranking, model-agnostic in spirit.

> **Continuity of design.** The *current* deterministic engine already emits a ranked contributing-factor breakdown ([§4.6](ch04-methodology.md), [§7.2](ch07-implementation.md)). The proposed SHAP layer is the ML-era successor to that explanation, preserving the "always show why" principle across the transition.

## 6.6 Uncertainty and calibration (proposed)

- **Why calibration is non-negotiable for a warning system.** Tree/boosted models emit distorted scores; Niculescu-Mizil & Caruana (2005) show **Platt scaling** (sigmoid) and **isotonic regression** recalibrate them, diagnosed with **reliability diagrams**. If a "0.8" is to trigger an alert, it must actually mean an ~80% empirical frequency.
- **Operational rationale from precedent.** LHASA v2 deliberately moved from categorical to **probabilistic** output (Stanley et al. 2021) precisely so operators can tune the false-negative/false-positive trade-off — the same rationale applies here.
- **Uncertainty honesty.** The model must report where it is **out of distribution** (e.g., a rainfall regime or lithology unlike training data) and abstain/flag rather than extrapolate confidently. Aleatoric (irreducible) vs epistemic (reducible-with-data) uncertainty should be distinguished in any operational rollout. **[To Be Validated].**

## 6.7 Transition plan from the deterministic engine

The move from the current engine to a validated ML model is staged so that **no step overstates capability**:

1. **Wire real data through the existing seam** ([§5.1](ch05-system-design.md)) — DEM-derived terrain, satellite/gauge rainfall, soil moisture, land cover ([§3.3](ch03-regional-and-data.md)). *Still deterministic engine; now on real inputs.*
2. **Assemble & QC a regional inventory** ([§3.3](ch03-regional-and-data.md)); build the feature stack ([§4.2](ch04-methodology.md)).
3. **Train RF/XGBoost with the §6.3 validation protocol**; compare honestly against (a) the LR baseline and (b) the current deterministic engine. Adopt ML **only if** it beats both on spatially/temporally held-out PR-AUC *and* is well-calibrated.
4. **Ship with SHAP explanations and calibrated probabilities**, human-in-the-loop, with the false-alarm/missed-event operating point documented and signed off.

Until step 3 succeeds on real data, the deterministic engine remains the honest production choice.

---

_Next: [Chapter 8 — Results and Evaluation](ch08-results-and-evaluation.md). The scientific basis for factor ranges and rainfall thresholds is in [§2.3](ch02-literature-review.md)._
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
# Chapter 9 — Deployment, Adoption and Business Model

> **Reading note.** Cost and adoption figures are the easiest place to lose credibility. This chapter therefore gives a **transparent, bottom-up cost structure** rather than a single invented number, labels every estimate **[Assumption]** / **[To Be Validated]**, and defers specific government-policy and institutional details to the verified regional analysis in [§3.1](ch03-regional-and-data.md). The adoption argument is built on properties the system actually has (open formats, auditability, offline-first, honest labeling), not on speculative endorsements.

---

## 9.1 Government adoption

**Who the intended adopter is.** The natural owner is a **state/district disaster-management authority** in the NER (operating under the national NDMA framework), with data and validation partnerships with the technical agencies (GSI for susceptibility/inventory, IMD for rainfall, ISRO/NRSC for satellite products). The precise institutional structure, mandates, and any relevant national landslide-risk-management policy are set out, with citations, in [§3.1](ch03-regional-and-data.md). **[Source verification required — §3.1 provides the verified institutional/policy specifics; they are not asserted here.]**

**Why an authority would adopt it — arguments grounded in real system properties:**

1. **Interoperability, not lock-in.** Every spatial layer is standards-compliant **GeoJSON** over PostGIS/OGC foundations ([§5.4](ch05-system-design.md)), directly consumable by existing government GIS (QGIS/ArcGIS) — it augments, rather than replaces, current tooling.
2. **Auditability and defensibility.** The risk output is fully explainable (exact contributing-factor breakdown; [§4.6](ch04-methodology.md)) and never claims certainty — so an official can *justify* an evacuation or resource decision and defend it afterward. This is a governance requirement, not a nicety.
3. **Fills the operational gap, not the mapping gap.** GSI susceptibility maps and IMD forecasts already exist; the gap is *fusion + last-mile + coordination* ([§1.2](ch01-introduction.md)). The platform targets exactly that gap and consumes the agencies' products rather than duplicating them.
4. **Works in NER conditions.** Offline-first citizen/field capture with idempotent sync ([§5.6](ch05-system-design.md)) is designed for real connectivity, which most dashboards assume away.
5. **Human-in-the-loop and honestly scoped.** Decision support with authorized oversight ([§8.7](ch08-results-and-evaluation.md)) is far easier to adopt (and to govern) than an autonomous system.

**Adoption pathway (proposed):** pilot with one district → validate risk output against GSI/IMD and field outcomes → regional calibration of thresholds and (if it beats the baseline) an ML model → phased rollout. Each step has an honest gate; none is presented as already cleared.

## 9.2 Business model (B2G)

The primary model is **Business-to-Government (B2G)** — a licensed/managed public-safety platform. Realistic structure:

| Component | Model | Notes |
|---|---|---|
| Platform license / SaaS | Annual subscription per state/authority | Tiered by area, users, data volume |
| Deployment & integration | One-time (data onboarding, calibration, GIS integration) | The real effort is data + calibration, not code |
| Data & imagery | Pass-through / partnership | Many core datasets are free (see [§3.3](ch03-regional-and-data.md)); commercial high-res imagery is optional |
| Support & SLA | Recurring | 24×7 for a life-safety system |
| Calibration & model maintenance | Recurring service | Regional recalibration is ongoing, not one-off ([§2.3](ch02-literature-review.md)) |

**Funding context [Source verification required — §3.1].** Public disaster-risk-reduction funding streams (national/state disaster-mitigation funds, NER-specific development funding) are the plausible budget source; specific scheme names and eligibility must be verified before being cited.

**Honest caveat.** Government procurement is slow, evidence-driven, and trust-driven. The business case rests on a validated pilot with measurable outcomes (below), not on the prototype alone.

## 9.3 Enterprise / other applications (B2B)

The same engine and GIS stack transfer to sectors with landslide-exposed assets — **linear infrastructure** (highways, railways, transmission lines), **hydropower** and dam operators, **mining**, **insurance/reinsurance** (exposure and parametric products), and **logistics** (route risk). These are secondary; they share the risk-fusion + exposure-analysis core but need asset-specific integration. Presented as **[Proposed]** market extensions, not current deployments.

## 9.4 Cost analysis

**Prototype/demo cost — essentially zero, and this is real, not aspirational:** the current stack runs on free tiers (managed PostgreSQL, a Docker web service, a static frontend) and needs **no paid API key** — the default weather provider is the simulated `mock`, and the real alternative (Open-Meteo) is keyless ([§7.5–7.6](ch07-implementation.md)). The `render.yaml` blueprint provisions exactly this.

**Operational cost — a transparent structure, not a fabricated total.** Actual figures depend on scale, data choices, and SLA, so we give the *shape* and label the drivers; specific quotes are **[To Be Validated]**:

| Cost driver | Scales with | Free/low-cost option | Cost driver if scaled |
|---|---|---|---|
| Compute (API) | Concurrency, recompute frequency | Small managed instance | Autoscaling web tier |
| Managed Postgres/PostGIS | Data volume, availability | Free/low tier for pilot | HA/replicas for production |
| Object storage (field media) | Report volume | Local disk (prototype) | S3/MinIO at scale |
| Base rainfall/terrain/soil data | Coverage | **Free** (IMERG, ERA5-Land, SRTM/Copernicus DEM, SMAP — [§3.3](ch03-regional-and-data.md)) | Commercial high-res optional |
| High-resolution optical/SAR | Update cadence, resolution | **Free** (Sentinel-1/2, Landsat) | Commercial tasking optional |
| Compute for ML training | Model/data size | Modest for tabular tree ensembles ([§6.1](ch06-machine-learning.md)) | Larger for DL (deferred) |
| People | The dominant real cost | — | Calibration, validation, ops, support |

**Key honest point:** the *dominant* operational cost is **people and calibration**, not cloud infrastructure — because most core scientific datasets are free/open ([§3.3](ch03-regional-and-data.md)). Any single "it costs ₹X" figure without a defined scale and SLA would be fabricated and is deliberately not given.

## 9.5 Scalability

- **Horizontal compute scaling** is straightforward: the API is **stateless** ([§5.1](ch05-system-design.md)), so it scales behind a load balancer; the datastore is the coordination point.
- **Data/geographic scaling** — extending from Sikkim to the full NER (and beyond) is primarily a data-onboarding and **calibration** task, not a re-architecture; PostGIS handles national-scale geometry with appropriate indexing/partitioning.
- **Known scaling limits [To Be Validated]:** GeoJSON payload size for large layers (mitigate via geometry simplification / vector tiles), spatial-query performance at national scale (mitigate via indexing/partitioning), and recompute cost as zones grow (mitigate via incremental/scheduled recompute). None of these is benchmarked yet ([§8.4](ch08-results-and-evaluation.md)).
- **What does *not* scale automatically:** threshold/model **validity** across regions. Scientific calibration must be repeated per region ([§2.3](ch02-literature-review.md), [§6.7](ch06-machine-learning.md)) — a scientific limit, not an engineering one, and the most important scaling caveat in this thesis.

---

_Next: [Chapter 10 — Conclusion and Future Work](ch10-conclusion.md). Detailed system-by-system comparison with existing early-warning systems is in [§2.7](ch02-literature-review.md)._
# Chapter 10 — Conclusion and Future Work

> **Reading note.** This chapter makes no new empirical claim. It consolidates what was actually built, restates the limitations honestly, and specifies the path from the current prototype to a validated operational system. Every capability is labeled with the same conventions used throughout; nothing planned is written as done.

---

## 10.1 Summary

This thesis presented **Bhumi-Raksha-AI**, a prototype **intelligence-and-coordination layer** for landslide early warning in India's North-Eastern Region, demonstrated on Sikkim. Against the problem stated in [§1.2](ch01-introduction.md) — fragmented, static hazard information and a weak last mile under intermittent connectivity — the work delivered, and honestly bounded, the following:

- **An end-to-end operational loop [Implemented]:** risk assessment → GIS visualization → derived early warnings → citizen/field reporting → deterministic triage and prioritization → response recommendation → responder lifecycle → (simulated) escalation, on a React + FastAPI + PostGIS stack ([Ch. 5](ch05-system-design.md), [Ch. 7](ch07-implementation.md)).
- **A deterministic, fully explainable risk engine [Implemented]** — a weighted scoring model, explicitly **not** ML and **not** an LLM — that emits a score, level, calibration-free confidence, and a ranked factor breakdown, and that never claims certainty ([Appendix C](appendices.md#appendix-c--risk-engine-specification)).
- **Offline-first SOS with server-side idempotency [Implemented]** via a unique `client_uuid`, designed for real NER connectivity ([§5.6](ch05-system-design.md)).
- **A scientifically honest methodology and roadmap** for the real-data and machine-learning components, in which the *most important results are the limitations and the contradiction analysis* ([§2.3.3](ch02-literature-review.md), [Ch. 6](ch06-machine-learning.md)), not a headline accuracy number.

The verified regional hazard motivation is set out in [§3.1–3.2](ch03-regional-and-data.md); the honesty ledger for every load-bearing claim is the [Research Audit](research-audit.md).

## 10.2 Contributions revisited

Restating the [§1.7](ch01-introduction.md) contributions against what the evidence actually supports:

1. **Integration, not invention.** The contribution is a *single-platform loop* that comparable operational systems typically address only in part ([§2.7](ch02-literature-review.md)) — plus an **offline-first citizen-verification path** — **not** a claim to have invented landslide prediction. Existing systems demonstrably have prediction and explainability; our novelty is the integration and the last-mile loop, stated conservatively.
2. **A threshold-honesty framework** that documents, for every numeric range, its value, applicability, source, derivation type, and whether regional recalibration is required — and refuses to manufacture unsupported numbers ([§2.3](ch02-literature-review.md)).
3. **A defensible modelling stance:** a transparent weighted model *now* (while no validated regional inventory is in hand), with a concrete, leakage-aware ML transition plan ([Ch. 6](ch06-machine-learning.md)).
4. **An offline-first, idempotent field/citizen data path** for real connectivity conditions.
5. **A working, honestly-scoped prototype** with clearly separated implemented / simulated / proposed boundaries.

## 10.3 Limitations

Stated plainly, because a system defensible under questioning names its own weaknesses first:

- **The risk engine is not calibrated.** Its weights and rainfall normalization are demonstration **heuristics**, not validated coefficients; the single-number rainfall term does not represent the intensity–duration/antecedent science, a contradiction reported in full in [§2.3.3](ch02-literature-review.md).
- **All served hazard data are DEMO/SIMULATED.** The system is not connected to live GSI/IMD/ISRO feeds; the Open-Meteo provider seam is built and tested but **unused**, so "live weather feeding risk" is **[Proposed]** ([§7.5](ch07-implementation.md)).
- **No ML model has been trained on real data.** The entire ML chapter is methodology and is **[To Be Validated]**.
- **Data-resolution reality.** The candidate open datasets span 10 m to ~25 km; rainfall and soil-moisture products are coarse for hillslope scale, and monsoon cloud cover degrades optical observation exactly when landslides occur ([§3.4](ch03-regional-and-data.md)).
- **The response layer is simulated.** Teams are in-code and labeled simulated; escalation never contacts a real agency; distances are haversine straight-line, **not routed ETAs**; responder auth is a demo-grade header, not production authentication ([Appendix D](appendices.md#appendix-d--triage-response-and-lifecycle-specification)).
- **Prototype debt.** SOS state is overloaded onto a JSONB column and enums lack DB-level constraints ([§8.6](ch08-results-and-evaluation.md)).
- **Threshold/model validity does not transfer between regions** — the most important scientific limitation ([§9.5](ch09-adoption-and-business.md)).

## 10.4 Future work

The roadmap that turns the prototype into a validated system, in dependency order:

1. **Wire real data through the existing seams** — connect the DEM/rainfall/soil-moisture/land-cover datasets ([§3.3](ch03-regional-and-data.md)) and the Open-Meteo (or IMD) weather adapter to the risk path, replacing seeded inputs and scenario constants.
2. **Adopt regionally-calibrated rainfall thresholds** — replace the heuristic rainfall term with an intensity–duration + antecedent scheme calibrated for the NER/Sikkim, validated on a hold-out ([§2.3](ch02-literature-review.md)).
3. **Build and rigorously validate an ML susceptibility model** — on a quality-controlled regional inventory, with spatial-block + temporal-hold-out validation, probability calibration, PR-AUC reporting, and SHAP explanations, and adopt it **only if it beats the transparent baseline** ([Ch. 6](ch06-machine-learning.md)).
4. **Harden the platform** — migrate SOS/response to first-class tables, add DB-level enum constraints, real authentication/authorization, and a routing engine for true ETAs.
5. **Integrate real dissemination/dispatch** — interoperate with NDMA/SACHET-style alerting and authorized agency workflows, replacing the simulated escalation.
6. **Field-validate with a district** — the adoption pathway of [§9.1](ch09-adoption-and-business.md): pilot, validate risk output against GSI/IMD and field outcomes, then phase rollout — each step an honest gate.

## 10.5 Closing statement

The stance of this thesis is that **scientific honesty is a feature, not a limitation**, of a life-safety system. Bhumi-Raksha-AI is deliberately built and described so that its risk product is **decision support requiring authorized human oversight** — never an autonomous life-critical decision-maker ([§8.7](ch08-results-and-evaluation.md)). It integrates existing hazard infrastructure, closes the last-mile loop under real connectivity constraints, and is transparent about exactly where verified science ends and engineering demonstration begins. That boundary — documented claim by claim in the [Research Audit](research-audit.md) and defended in the [Jury Defense](jury-defense.md) — is what makes the project defensible under technical questioning, which is the standard it set for itself.

---

_End of main text. See: [References](references.md) · [Appendices](appendices.md) · [Research Quality-Control Audit](research-audit.md) · [Jury Defense](jury-defense.md)._
# References

> **Citation policy (binding).** This thesis follows a strict anti-fabrication rule: **no paper, DOI, dataset, statistic, threshold, or government policy is cited unless it has been verified against an authoritative source during authoring.** Sources are limited to (a) Government/official bodies — GoI, NDMA, MoES, IMD, GSI, ISRO/NRSC, DST, MDoNER, state disaster-management authorities — and (b) peer-reviewed / international-scientific venues — IEEE, Springer, Elsevier/ScienceDirect, Nature, AGU, Copernicus/EGU (NHESS), NASA, USGS, ESA, WMO, UNDRR. Blogs, SEO pages, Q&A sites, and encyclopedias are **not** used as primary sources.
>
> Each entry uses the form: **Author/Agency (Year) — Title — Venue — DOI/URL — _what it supports in this thesis_ — [verification status]**.
>
> **Verification status** is one of: **[Verified]** (fetched/confirmed during authoring), **[Source verification required]** (cited in draft but not yet confirmed — MUST be checked before submission), or **[Secondary]** (known through a citing work, primary not yet read).
>
> This file is **populated from verified-citation research conducted during authoring.** Until an entry is marked **[Verified]**, it must not be treated as established fact in the main text.

---

## Status of this file

Citations were gathered by dedicated verification passes across six domains and are consolidated below as **[Verified]** entries with live URLs/DOIs. Residual paywalled full texts and non-fetchable Indian-government-portal specifics remain **[Source verification required]** or **[Secondary]** and are **not** asserted in the main text:

1. Rainfall-triggering thresholds (Intensity–Duration, cumulative, antecedent).
2. Geospatial dataset sources (DEM, satellite rainfall, soil moisture, optical/SAR, land cover, inventories).
3. ML for landslide susceptibility + validation + explainability.
4. NER / Sikkim regional hazard + Indian government sources.
5. Existing operational landslide early-warning systems (for comparison).
6. (Internal) Implemented-system inventory — see [Chapter 7](ch07-implementation.md); needs no external citation.

Chapters cite by the short key given in each entry below (e.g., *Guzzetti et al., 2008*). Any in-text citation whose entry here is not yet **[Verified]** carries an inline **[Source verification required]** flag.

---

## A. Government / official (India)

_IMD operational products/framework are **[Verified]** below (official portal fetched during authoring). The India/NER/Sikkim government mandates and regional hazard facts that follow are confirmed via **peer-reviewed attributions or reputable secondary sources** — because the primary Indian-government portals (GSI, MDoNER, Sikkim SDMA) were not machine-fetchable during authoring (JavaScript shells, geoblocks, unreachable hosts) — and each is labelled with its verification basis. Primary-portal confirmation before formal submission is flagged where it applies; any in-text figure still lacking a **[Verified]** basis carries an inline **[Source verification required]** flag._

- **India Meteorological Department (IMD), Ministry of Earth Sciences — operational forecast/warning products.** Portal: [mausam.imd.gov.in](https://mausam.imd.gov.in/). — *Supports:* the operational rainfall products a real trigger layer would consume — Quantitative Precipitation Forecast (QPF), 5-day sub-division- and district-wise forecasts, station/district nowcasts, Flash Flood Bulletin, Mountain Weather Bulletin, observed sub-division/district rainfall, and CAP alerts via RSS (product labels confirmed on the official portal). [§2.3](ch02-literature-review.md), [§3.3](ch03-regional-and-data.md), [§9.1](ch09-adoption-and-business.md). **[Verified]**
- **IMD — district/sub-division colour-coded impact-based warning framework.** Page: [districtWiseWarningGIS](https://mausam.imd.gov.in/responsive/districtWiseWarningGIS.php). — *Supports:* India's operational warnings are **tiered**, not a single deterministic cutoff — four levels labelled **"No Warning / Watch / Alert / Warning"** (confirmed on the fetched page). [§2.3](ch02-literature-review.md). **[Verified]** — *the common Green/Yellow/Orange/Red colour mapping and the "No action / Be updated / Be prepared / Take action" phrasing were **not** present as text on the fetched pages and are* **[Source verification required]** *before being quoted. IMD's 0.25°×0.25° gridded daily rainfall dataset (Pai et al., 2014, Mausam) is separately* **[Verified]** *under [§C](#c-datasets-and-data-products).*

**Government mandates & regional hazard facts (India / NER / Sikkim).** *The facts below are confirmed via peer-reviewed attributions or reputable secondary sources (see the note above); each is labelled accordingly, and primary-portal confirmation is flagged where it applies. Existing Indian **systems** (GSI/LANDSLIP, SACHET, Bhuvan) are catalogued in [§D](#d-existing-early-warning-systems-for-comparison)._*

- **GSI — national nodal agency for landslides; National Landslide Susceptibility Map (NLSM).** — *Supports:* the [§1.1](ch01-introduction.md) / [§3.1](ch03-regional-and-data.md) statement that GSI is India's nodal landslide agency responsible for national susceptibility mapping. Attributed in peer-reviewed literature: **Khan, H., et al. (2025)**, *Scientific Reports*, DOI [10.1038/s41598-025-33446-0](https://doi.org/10.1038/s41598-025-33446-0); **Bee, E. J., et al. (2022)**, EGU General Assembly, abstract EGU22-4990. **[Verified — peer-reviewed attribution]**; *primary GSI page* **[Source verification required]**.
- **Share of India landslide-prone ≈ 0.42 million km² (~12.6%).** — *Supports:* [§1.1](ch01-introduction.md) / [§3.1](ch03-regional-and-data.md). Stated and GSI-attributed in **Khan et al. (2025)** (above) and **Ajin, R. S., Segoni, S., & Fanti, R. (2024)**, *Scientific Reports*, DOI [10.1038/s41598-024-72663-x](https://doi.org/10.1038/s41598-024-72663-x). **[Verified — figure]**; *the customary "excluding snow-cover area" qualifier traces to the GSI/NDMA primary document (not fetched) and is* **[Source verification required]**.
- **NDMA — "National Disaster Management Guidelines: Management of Landslides and Snow Avalanches" (June 2009).** Index: [ndma.gov.in](https://ndma.gov.in/) (guidelines section). — *Supports:* the national landslide-policy reference in [§3.1](ch03-regional-and-data.md), [§9.1](ch09-adoption-and-business.md). **[Verified — via NDMA guidelines index]**; *full PDF not retrievable during authoring (content-filter block).*
- **MDoNER; NER = eight states.** — *Supports:* [§1.1](ch01-introduction.md) / [§3.1](ch03-regional-and-data.md): the North-Eastern Region comprises Arunachal Pradesh, Assam, Manipur, Meghalaya, Mizoram, Nagaland, Tripura, and **Sikkim**, and MDoNER is the union ministry (owner of SIH 2026 PS 26001). *Composition confirmed via a reputable secondary source; primary MDoNER portal not fetched.* **[Verified — secondary source]**
- **Sikkim — six districts; Seismic Zone IV; high-rainfall regime.** — *Supports:* [§3.2](ch03-regional-and-data.md). Districts: Gangtok, Mangan, Namchi, Pakyong, Gyalshing (Geyzing), Soreng (*count/names via secondary source; exact 2021 reorganisation date* **[Source verification required]**). Seismic Zone IV per **BIS IS 1893** (*via secondary compilation; primary BIS* **[Source verification required]**). Rainfall: Gangtok annual normal ≈ 3,574 mm (IMD normals); Darjeeling–Sikkim Himalaya > 2,500 mm/yr, 70–80% in monsoon (**Sarkar et al. 2026**, [§B](#b-international--peer-reviewed-science)). **[Verified — secondary; primary BIS / IMD-normals SVR]**
- **October 2023 South Lhonak Lake GLOF / Teesta disaster (Sikkim).** — *Supports:* the [§1.3](ch01-introduction.md) / [§3.2](ch03-regional-and-data.md) compound-hazard motivation. On the night of **3–4 Oct 2023** a GLOF from South Lhonak Lake flooded the Teesta, **destroying the Teesta-III dam at Chungthang** (1,200 MW project); the toll was revised over time — **≥ 55 dead / ~75 missing (as of 6 Oct 2023)**, rising to **≥ 92 confirmed dead by 18 Oct 2023** (23 Army personnel among the initially missing). *Source:* the news-aggregated encyclopedic account "**2023 Sikkim flash floods**" (Wikipedia) — **a secondary source**; authoritative Sikkim-SDMA/NDMA figures were not machine-fetchable. **[Verified — secondary; qualitative facts high-confidence, toll cited as-of-date]**

## B. International / peer-reviewed science

_Landslide-susceptibility ML, model families, validation, calibration, and explainability — all **[Verified]** during authoring (DOIs resolved; CrossRef/Semantic Scholar used where publisher HTML was blocked). Rainfall-threshold and remote-sensing science are added under this heading as those verification passes complete._

**Review / field state**

- **Reichenbach, P., Rossi, M., Malamud, B. D., Mihir, M., & Guzzetti, F. (2018).** "A review of statistically-based landslide susceptibility models." *Earth-Science Reviews* 180, 60–91. DOI [10.1016/j.earscirev.2018.03.001](https://doi.org/10.1016/j.earscirev.2018.03.001). — *Supports:* the field's core problems (565 studies, 1983–2016; small/heterogeneous inventories, weak/varied evaluation, geographic bias; shift LR→ML). Cited in [§6.1](ch06-machine-learning.md), [§2.6](ch02-literature-review.md). **[Verified]**

**Model families**

- **Breiman, L. (2001).** "Random Forests." *Machine Learning* 45(1), 5–32. DOI [10.1023/A:1010933404324](https://doi.org/10.1023/A:1010933404324). — *Supports:* RF; out-of-bag error; **permutation variable importance**. [§6.1, §6.5](ch06-machine-learning.md). **[Verified]**
- **Chen, T., & Guestrin, C. (2016).** "XGBoost: A Scalable Tree Boosting System." *Proc. 22nd ACM SIGKDD (KDD '16)*, 785–794. DOI [10.1145/2939672.2939785](https://doi.org/10.1145/2939672.2939785); arXiv:1603.02754. — *Supports:* XGBoost; the method LHASA v2 adopts. [§6.1](ch06-machine-learning.md). **[Verified]**
- **Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017).** "LightGBM: A Highly Efficient Gradient Boosting Decision Tree." *Advances in Neural Information Processing Systems (NeurIPS) 30*. — *Supports:* efficient GBDT (GOSS/EFB), faster training. [§6.1](ch06-machine-learning.md). **[Verified]**
- **Friedman, J. H. (2001).** "Greedy Function Approximation: A Gradient Boosting Machine." *The Annals of Statistics* 29(5), 1189–1232. DOI [10.1214/aos/1013203451](https://doi.org/10.1214/aos/1013203451). — *Supports:* gradient boosting; origin of **partial dependence plots**. [§6.5](ch06-machine-learning.md). **[Verified]**

**Comparative LSM studies**

- **Merghadi, A., Yunus, A. P., Dou, J., Whiteley, J., Pham, B. T., Bui, D. T., Avtar, R., & Abderrahmane, B. (2020).** "Machine learning methods for landslide susceptibility studies: A comparative overview of algorithm performance." *Earth-Science Reviews* 207, 103225. DOI [10.1016/j.earscirev.2020.103225](https://doi.org/10.1016/j.earscirev.2020.103225). — *Supports:* **tree-based ensembles (esp. Random Forest) are the top, most robust performers, needing minimal tuning** — the primary "tree ensembles are the defensible default" citation. [§6.1](ch06-machine-learning.md). **[Verified]**
- **Fang, Z., Wang, Y., Peng, L., & Hong, H. (2020).** "Integration of convolutional neural network and conventional machine learning classifiers for landslide susceptibility mapping." *Computers & Geosciences* 139, 104470. DOI [10.1016/j.cageo.2020.104470](https://doi.org/10.1016/j.cageo.2020.104470). — *Supports:* CNN used as a **feature extractor** improves conventional classifiers (mixed CNN evidence). [§6.1](ch06-machine-learning.md). **[Verified]**
- **Liu, Q., Yang, ... Zeng, ... (2022).** "Comparative Study of Convolutional Neural Network and Conventional Machine Learning Methods for Landslide Susceptibility Mapping." *Remote Sensing* 14(2), 321. DOI [10.3390/rs14020321](https://doi.org/10.3390/rs14020321). — *Supports:* CNN can achieve **highest performance on richer/larger multi-area data** (the honest counter-case). [§6.1](ch06-machine-learning.md). **[Verified]** *(full author list to be completed from source before final submission).*

**Validation, leakage, metrics, calibration**

- **Roberts, D. R., Bahn, V., Ciuti, S., Boyce, M. S., Elith, J., Guillera-Arroita, G., Hauenstein, S., Lahoz-Monfort, J. J., Schröder, B., Thuiller, W., Warton, D. I., Wintle, B. A., Hartig, F., & Dormann, C. F. (2017).** "Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure." *Ecography* 40(8), 913–929. DOI [10.1111/ecog.02881](https://doi.org/10.1111/ecog.02881). — *Supports:* random CV underestimates error / rewards non-causal predictors; **block (spatial/temporal) CV is "nearly universally more appropriate."** [§6.3](ch06-machine-learning.md). **[Verified]**
- **Ploton, P., Mortier, F., Réjou-Méchain, M., Barbier, N., Picard, N., Rossi, V., Dormann, C., Cornu, G., Viennois, G., Bayol, N., Lyapustin, A., Gourlet-Fleury, S., & Pélissier, R. (2020).** "Spatial validation reveals poor predictive performance of large-scale ecological mapping models." *Nature Communications* 11, 4540. DOI [10.1038/s41467-020-18321-y](https://doi.org/10.1038/s41467-020-18321-y). — *Supports:* RF explained >50% variance under conventional CV but had **"quasi-null" skill under spatial validation** — the definitive spatial-leakage cautionary case. [§6.3](ch06-machine-learning.md). **[Verified]**
- **Kapoor, S., & Narayanan, A. (2023).** "Leakage and the reproducibility crisis in machine-learning-based science." *Patterns* 4(9), 100804. DOI [10.1016/j.patter.2023.100804](https://doi.org/10.1016/j.patter.2023.100804). — *Supports:* the **taxonomy of leakage** (train/test contamination, temporal, feature/label) as a systemic reproducibility problem. [§6.3.1](ch06-machine-learning.md). **[Verified]**
- **Saito, T., & Rehmsmeier, M. (2015).** "The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets." *PLOS ONE* 10(3), e0118432. DOI [10.1371/journal.pone.0118432](https://doi.org/10.1371/journal.pone.0118432). — *Supports:* under class imbalance, **PR-AUC is more informative than ROC-AUC**. [§6.4](ch06-machine-learning.md). **[Verified]**
- **Niculescu-Mizil, A., & Caruana, R. (2005).** "Predicting Good Probabilities With Supervised Learning." *Proc. 22nd Int. Conf. on Machine Learning (ICML '05)*, 625–632. DOI [10.1145/1102351.1102430](https://doi.org/10.1145/1102351.1102430). — *Supports:* **Platt scaling / isotonic regression** and **reliability diagrams** for probability calibration. [§6.6](ch06-machine-learning.md). **[Verified]** *(Platt 1999 and Zadrozny & Elkan 2002 are the primary origins of the two methods; cite separately only if independently verified.)*

**Explainability**

- **Lundberg, S. M., & Lee, S.-I. (2017).** "A Unified Approach to Interpreting Model Predictions." *Advances in Neural Information Processing Systems (NeurIPS) 30*; arXiv:1705.07874. — *Supports:* **SHAP** — unified additive feature attribution (local accuracy, missingness, consistency). [§6.5](ch06-machine-learning.md). **[Verified]**

**Rainfall-triggering thresholds (Intensity–Duration, cumulative, antecedent)**

> Verified via CrossRef (metadata), OpenAlex (reconstructed abstracts), and open-access publisher pages (NHESS/Copernicus) and institutional repositories. Springer/Elsevier/MDPI full texts were paywalled during authoring; where a specific equation/coefficient could not be opened from an authoritative source it is marked **[Source verification required]** and the number is **not** asserted in the main text.

- **Caine, N. (1980).** "The Rainfall Intensity–Duration Control of Shallow Landslides and Debris Flows." *Geografiska Annaler: Series A, Physical Geography* 62(1–2), 23–27. DOI [10.1080/04353676.1980.11879996](https://doi.org/10.1080/04353676.1980.11879996). — *Supports:* the foundational global I–D envelope **`I = 14.82 · D^−0.39`**, "best defined for rainfall durations between 10 minutes and 10 days" (by convention *I* in mm h⁻¹, *D* in h — units per convention, not stated in the verified abstract). [§2.3](ch02-literature-review.md). **[Verified]** (metadata + equation + duration range).
- **Guzzetti, F., Peruccacci, S., Rossi, M., & Stark, C. P. (2007).** "Rainfall thresholds for the initiation of landslides in central and southern Europe." *Meteorology and Atmospheric Physics* 98(3–4), 239–267. DOI [10.1007/s00703-007-0262-7](https://doi.org/10.1007/s00703-007-0262-7). — *Supports:* empirical power-law I–D thresholds from a large compiled European dataset. [§2.3](ch02-literature-review.md). **[Verified]** existence/metadata; **exact coefficients [Source verification required]** (full text not opened).
- **Guzzetti, F., Peruccacci, S., Rossi, M., & Stark, C. P. (2008).** "The rainfall intensity–duration control of shallow landslides and debris flows: an update." *Landslides* 5(1), 3–17. DOI [10.1007/s10346-007-0112-1](https://doi.org/10.1007/s10346-007-0112-1). — *Supports:* update/expansion of Caine (1980) with a larger global dataset; reaffirms `I = c·D^β`; derives updated global + regional thresholds. [§2.3](ch02-literature-review.md). **[Verified]** existence/metadata; **exact coefficients [Source verification required]**.
- **Segoni, S., Piciullo, L., & Gariano, S. L. (2018).** "A review of the recent literature on rainfall thresholds for landslide occurrence." *Landslides* 15(8), 1483–1501. DOI [10.1007/s10346-018-0966-4](https://doi.org/10.1007/s10346-018-0966-4). — *Supports:* the canonical review of the rainfall-threshold literature. [§2.3](ch02-literature-review.md). **[Verified]** existence/metadata + review-type; **specific stated conclusions [Source verification required]** (abstract/full text not opened — the same conclusions are independently supported by Bogaard & Greco 2018, which was opened).
- **Bogaard, T., & Greco, R. (2018).** "Invited perspectives: Hydrological perspectives on precipitation intensity–duration thresholds for landslide initiation: proposing hydro-meteorological thresholds." *Natural Hazards and Earth System Sciences* 18(1), 31–39. DOI [10.5194/nhess-18-31-2018](https://doi.org/10.5194/nhess-18-31-2018). — *Supports:* empirical I–D thresholds describe rainfall by mean intensity/duration only, "suffer from many false positives," and neglect slope hydrology; general power law **`I = A·D^B`** with landslide-initiation **exponents ≈ −0.2 to −0.6**; proposes hydro-meteorological (cause + trigger) thresholds adding an antecedent-wetness state variable. [§2.3](ch02-literature-review.md), [§2.4](ch02-literature-review.md). **[Verified]** (open access, opened).
- **Brunetti, M. T., Peruccacci, S., Rossi, M., Luciani, S., Valigi, D., & Guzzetti, F. (2010).** "Rainfall thresholds for the possible occurrence of landslides in Italy." *Natural Hazards and Earth System Sciences* 10, 447–458. DOI [10.5194/nhess-10-447-2010](https://doi.org/10.5194/nhess-10-447-2010). — *Supports:* catalogue of **753 rainfall events**; national (Italy) + regional (Abruzzo) I–D thresholds via Bayesian and Frequentist methods; **regional (Abruzzo) thresholds are lower than the national threshold** — the load-bearing "thresholds are regional and must be locally calibrated" evidence. [§2.3](ch02-literature-review.md). **[Verified]** metadata + abstract-level claims; **exact equations [Source verification required]**.
- **Teja, T. S., Dikshit, A., & Satyam, N. (2019).** "Determination of Rainfall Thresholds for Landslide Prediction Using an Algorithm-Based Approach: Case Study in the Darjeeling Himalayas, India." *Geosciences* 9(7), 302. DOI [10.3390/geosciences9070302](https://doi.org/10.3390/geosciences9070302). — *Supports:* algorithm-derived cumulated-event-vs-duration thresholds at defined exceedance probabilities; verified result **"a rainfall event of 48 hours with a cumulated event rainfall of 36.7 mm can cause landslides in the study area"** (Kalimpong, Darjeeling Himalaya; data 2010–2016). [§2.3](ch02-literature-review.md). **[Verified]** metadata + the 36.7 mm/48 h value (reconstructed abstract); **fitted power-law coefficients [Source verification required]**.
- **Abraham, M. T., Satyam, N., Kushal, S., Rosi, A., Pradhan, B., & Segoni, S. (2020).** "Rainfall Threshold Estimation and Landslide Forecasting for Kalimpong, India Using SIGMA Model." *Water* 12(4), 1195. DOI [10.3390/w12041195](https://doi.org/10.3390/w12041195). — *Supports:* the **SIGMA** model defines thresholds as multiples of the standard deviation of cumulative rainfall; Kalimpong, calibration 2010–2015 / validation 2016–2017; "correctly predicted all the reported landslide events"; **92% efficiency, likelihood ratio 11.28** — the "validate on a hold-out period and report performance" exemplar. [§2.3](ch02-literature-review.md). **[Verified]** (metadata + abstract + UTS OPUS repository).
- **Dikshit, A., & Satyam, N. (2018).** "Estimation of rainfall thresholds for landslide occurrences in Kalimpong, India." *Innovative Infrastructure Solutions* 3(1), art. 24. DOI [10.1007/s41062-018-0132-9](https://doi.org/10.1007/s41062-018-0132-9). — *Supports:* the earlier empirical I–D threshold for Kalimpong. [§2.3](ch02-literature-review.md). **[Verified]** existence/metadata; **exact I–D coefficients [Source verification required]** (use the verified Teja 2019 / SIGMA 2020 numbers for this region instead).
- **Abraham, M. T., Satyam, N., Rosi, A., Pradhan, B., & Segoni, S. (2021).** "Usage of antecedent soil moisture for improving the performance of rainfall thresholds for landslide early warning." *CATENA* 200, 105147. DOI [10.1016/j.catena.2021.105147](https://doi.org/10.1016/j.catena.2021.105147). — *Supports:* incorporating antecedent **soil moisture** measurably improves rainfall-threshold performance (Kalimpong). [§2.3](ch02-literature-review.md), [§2.4](ch02-literature-review.md). **[Verified]** existence/metadata; **specific performance values [Source verification required]**.
- **Naidu, S., Sajinkumar, K. S., Oommen, T., Anuja, V. J., Samuel, R. A., & Muraleedharan, C. (2018).** "Early warning system for shallow landslides using rainfall threshold and slope stability analysis." *Geoscience Frontiers* 9(6), 1871–1882. DOI [10.1016/j.gsf.2017.10.008](https://doi.org/10.1016/j.gsf.2017.10.008). — *Supports:* antecedent–daily threshold **`y = 80.7 − 0.1981x`** (*x* = 5-day antecedent rainfall mm, *y* = daily rainfall mm; minimum ~**80.7 mm** daily at zero antecedent), best-fit 5-day antecedent window, coupled with PISA-m slope-stability mapping (Amboori, Kerala, Western Ghats). [§2.3](ch02-literature-review.md). **[Verified]** (metadata + equation via Michigan Tech repository).
- **Mathew, J., Babu, D. G., Kundu, S., Kumar, K. V., & Pant, C. C. (2014).** "Integrating intensity–duration-based rainfall threshold and antecedent rainfall-based probability estimate towards generating early warning for rainfall-induced landslides in parts of the Garhwal Himalaya, India." *Landslides* 11(4), 575–588. DOI [10.1007/s10346-013-0408-2](https://doi.org/10.1007/s10346-013-0408-2). — *Supports:* combining an I–D threshold with an antecedent-rainfall (logistic) probability estimate for early warning (Garhwal Himalaya, NW India). [§2.3](ch02-literature-review.md). **[Verified]** existence/metadata; **specific numeric thresholds [Source verification required]**.

- **Sarkar, R., et al. (2026).** [Darjeeling–Sikkim Himalaya rainfall / landslide-hazard study]. *Scientific Reports*; open access via PubMed Central **PMC12770447**. — *Supports:* the regional-context statements in [§3.2](ch03-regional-and-data.md) that the Darjeeling–Sikkim Himalaya receives **> 2,500 mm/yr (70–80% in the monsoon)** and that **single-day rainfall > 120–150 mm** / **multi-day > 300–400 mm** is associated with widespread shallow landsliding. **[Verified via PMC full text]** — *but this range is a **secondary, attributed** statement (the paper credits IMD Pune / regional studies, with no primary numbered citation for the exact range); it is **not** an independently derived operational threshold, and precise operational values remain* **[Source verification required]**. *Full title and complete author list to be completed from source before final submission.*

> **Flagged, NOT yet cited (require verification before use):** a primary SVM reference (Cortes & Vapnik, 1995) and the model-agnostic permutation-importance generalization (Fisher, Rudin & Dominici, 2019) were identified but **not** verified during authoring; they must not be cited until confirmed. **[Source verification required]**

## C. Datasets and data products

> Every **[Verified]** entry was confirmed by fetching the official provider page and resolving the citation DOI via CrossRef during authoring. Indian government portals (GSI Bhukosh, NBSS&LUP, Bhuvan/Bhoonidhi deep-links, CartoDEM spec pages, the ISRO "Landslide Atlas of India 2023" page) refused connection, failed DNS, or served JS-only shells; their specifics are marked **[Source verification required]** and are **not** asserted in the main text. Per-dataset limitations for steep, cloud-prone NER/Sikkim terrain are in [§3.4](ch03-regional-and-data.md).

**DEM / terrain**

- **SRTM (SRTMGL1 v003).** NASA JPL / LP DAAC; 1 arc-sec (~30 m); acquired Feb 2000; 60°N–56°S; open. Dataset DOI [10.5067/MEaSUREs/SRTM/SRTMGL1.003](https://doi.org/10.5067/MEaSUREs/SRTM/SRTMGL1.003); reference **Farr et al. (2007)**, *Rev. Geophys.* 45(2), RG2004, DOI [10.1029/2005RG000183](https://doi.org/10.1029/2005RG000183). Page: [earthdata SRTMGL1](https://www.earthdata.nasa.gov/data/catalog/lpcloud-srtmgl1-003). [§3.3](ch03-regional-and-data.md). **[Verified]**
- **Copernicus DEM (GLO-30 / GLO-90).** ESA/EU (Airbus, from TanDEM-X); ~30 m / ~90 m DSM; static (2011–2015); global; free to registered users. DOI [10.5270/ESA-c5d3d65](https://doi.org/10.5270/ESA-c5d3d65). Page: [COP-DEM](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM). [§3.3](ch03-regional-and-data.md). **[Verified]**
- **ASTER GDEM v3 (ASTGTM v003).** NASA/METI / LP DAAC; 1 arc-sec (~30 m); composite 2000–2013 (released 2019); 83°N–83°S; open. DOI [10.5067/ASTER/ASTGTM.003](https://doi.org/10.5067/ASTER/ASTGTM.003). Page: [earthdata ASTGTM](https://www.earthdata.nasa.gov/data/catalog/lpcloud-astgtm-003). [§3.3](ch03-regional-and-data.md). **[Verified]**
- **CartoDEM (India).** NRSC/ISRO (Cartosat-1). Reference **Muralikrishnan et al. (2013)**, *J. Indian Soc. Remote Sens.* 41(1), 1–13, DOI [10.1007/s12524-012-0212-9](https://doi.org/10.1007/s12524-012-0212-9) **[Verified — citation]**. Resolution/vertical-accuracy/format/access specs **[Source verification required]** (official spec page not openable; Bhoonidhi JS-only). [§3.3](ch03-regional-and-data.md).

**Rainfall**

- **IMD gridded daily rainfall (0.25°).** India Meteorological Department (Pune); 0.25°×0.25° (~25 km); daily, 1901–2024; India domain; NetCDF; free. Reference **Pai et al. (2014)**, *MAUSAM* 65(1), 1–18. Page: [IMD Griddata](https://imdpune.gov.in/cmpg/Griddata/Rainfall_25_NetCDF.html). [§2.3, §3.3](ch03-regional-and-data.md). **[Verified]** (portal + CrossRef).
- **GPM IMERG.** NASA GPM (GES DISC/PPS); 0.1° (~10 km), half-hourly (Early ≈4 h, Late ≈14 h, Final ≈2.5–3.5 mo latency); 90°N–90°S (gauge-corrected 60°N–S); open. Pages: [gpm.nasa.gov/data/imerg](https://gpm.nasa.gov/data/imerg), [GES DISC catalog](https://www.earthdata.nasa.gov/data/catalog/ges-disc-gpm-3imerghh-07). [§2.4, §3.3](ch03-regional-and-data.md). **[Verified]** (product; specific product DOI **[Source verification required]**).
- **ERA5-Land.** ECMWF / Copernicus C3S; 0.1° (~9 km); hourly, 1950–present; global land; NetCDF/GRIB; Copernicus free/open. Reference **Muñoz-Sabater et al. (2021)**, *Earth Syst. Sci. Data* 13, 4349–4383, DOI [10.5194/essd-13-4349-2021](https://doi.org/10.5194/essd-13-4349-2021). [§2.4, §3.3](ch03-regional-and-data.md). **[Verified]** (opened).

**Soil moisture**

- **SMAP L3 Radiometer (SPL3SMP v9).** NASA / NSIDC DAAC; 36 km EASE-Grid 2.0; daily, 2015–present; surface (0–5 cm); open. Dataset DOI [10.5067/4XXOGX0OOW1S](https://doi.org/10.5067/4XXOGX0OOW1S) (O'Neill et al., 2023); mission **Entekhabi et al. (2010)**, *Proc. IEEE* 98(5), 704–716, DOI [10.1109/JPROC.2010.2043918](https://doi.org/10.1109/JPROC.2010.2043918). (L4 SPL4SMGP gives 9 km modelled root-zone SM — the product LHASA v2 uses; not opened here.) Page: [NSIDC SPL3SMP v9](https://nsidc.org/data/spl3smp/versions/9). [§2.4, §3.3](ch03-regional-and-data.md). **[Verified]**
- **ESA CCI Soil Moisture.** ESA CCI (TU Wien/EODC); 0.25° (~25 km); daily (ACTIVE/PASSIVE/COMBINED), 1978–present; global; NetCDF; free/open. Reference **Dorigo et al. (2017)**, *Remote Sens. Environ.*, DOI [10.1016/j.rse.2017.07.001](https://doi.org/10.1016/j.rse.2017.07.001) (+ Gruber et al. 2019). Pages: [ESA CCI SM](https://climate.esa.int/en/projects/soil-moisture/), [C3S CDS](https://cds.climate.copernicus.eu/datasets/satellite-soil-moisture). [§3.3](ch03-regional-and-data.md). **[Verified]**

**Optical / SAR**

- **Sentinel-1 (C-band SAR).** ESA/Copernicus (CDSE); IW 5×20 m; 6–12-day repeat; global; SLC/GRD/OCN; free/open. Reference **Torres et al. (2012)**, *Remote Sens. Environ.* 120, 9–24, DOI [10.1016/j.rse.2011.05.028](https://doi.org/10.1016/j.rse.2011.05.028). *(Supports InSAR deformation + inventory.)* Page: [S1 mission](https://sentiwiki.copernicus.eu/web/s1-mission). [§2.4, §3.3](ch03-regional-and-data.md). **[Verified]**
- **Sentinel-2 (MSI).** ESA/Copernicus (CDSE); 10/20/60 m, 13 bands; 5-day (two-sat); global land; L1C/L2A; free/open. Reference **Drusch et al. (2012)**, *Remote Sens. Environ.* 120, 25–36, DOI [10.1016/j.rse.2011.11.026](https://doi.org/10.1016/j.rse.2011.11.026). Page: [S2 mission](https://sentiwiki.copernicus.eu/web/s2-mission). [§2.4, §3.3](ch03-regional-and-data.md). **[Verified]**
- **Landsat 8 / 9 (OLI/TIRS).** USGS/NASA; 30 m (15 m pan, 100 m thermal); 16-day (8-day combined); global; GeoTIFF C2 L1/L2; free/open. Reference **Roy et al. (2014)**, *Remote Sens. Environ.* 145, 154–172, DOI [10.1016/j.rse.2014.02.001](https://doi.org/10.1016/j.rse.2014.02.001). Page: [Landsat 9](https://science.nasa.gov/mission/landsat-9). [§2.4, §3.3](ch03-regional-and-data.md). **[Verified]**

**Land cover**

- **ESA WorldCover.** ESA (VITO-led); 10 m, 11 classes; annual epochs 2020 (v100) & 2021 (v200); global; GeoTIFF; CC-BY-4.0. Reference **Zanaga et al. (2022)**, ESA WorldCover 10 m 2021 v200, DOI [10.5281/zenodo.7254221](https://doi.org/10.5281/zenodo.7254221). [§3.3](ch03-regional-and-data.md). **[Verified]**
- **NRSC / Bhuvan LULC (India).** NRSC/ISRO; multi-scale LULC from Indian satellites (existence confirmed on [nrsc.gov.in](https://www.nrsc.gov.in/)). Exact scales/class scheme/cycles/format **[Source verification required]** (LULC detail page and Bhuvan thematic service not loadable). [§3.3](ch03-regional-and-data.md).

**Soil / geology**

- **FAO Harmonized World Soil Database v2.0 (HWSD).** FAO & IIASA; 30 arc-sec (~1 km); static (v2.0, 2023); global; GIS raster + attribute DB; FAO Soils Portal. Reference **FAO & IIASA (2023)**, HWSD v2.0, Tech. Report cc3823en. Page: [FAO HWSD v2.0](https://www.fao.org/soils-portal/data-hub/soil-maps-and-databases/harmonized-world-soil-database-v20/en/). Explicit license text **[Source verification required]**. [§3.3](ch03-regional-and-data.md). **[Verified]** (existence/specs).
- **NBSS&LUP soil maps (India).** ICAR-NBSS&LUP (Nagpur). Scales/format/access **[Source verification required]** — all NBSS&LUP domains failed DNS resolution during authoring. [§3.3](ch03-regional-and-data.md).
- **GSI — Bhukosh (geology + landslide inventory + National Landslide Susceptibility Map, NLSM).** Geological Survey of India (national nodal agency for landslides). Standard scales (systematic geological mapping; macro-scale NLSM at 1:50,000), coverage, format, access **[Source verification required]** — bhukosh.gsi.gov.in refused connection (geoblock); gsi.gov.in served a JS-only shell. [§2.7, §3.3](ch03-regional-and-data.md).

**Landslide inventories**

- **NASA Global Landslide Catalog (GLC) / COOLR.** NASA GSFC; point event records (location, date, trigger, size, fatalities); GLC 2007–2019 (11,033 events), COOLR ongoing; global; open. References **Kirschbaum et al. (2010)**, *Nat. Hazards* 52(3), 561–575, DOI [10.1007/s11069-009-9401-4](https://doi.org/10.1007/s11069-009-9401-4); **Kirschbaum, Stanley & Zhou (2015)**, *Geomorphology* 249, 4–15, DOI [10.1016/j.geomorph.2015.03.016](https://doi.org/10.1016/j.geomorph.2015.03.016). Pages: [gpm.nasa.gov/landslides](https://gpm.nasa.gov/landslides/), [SVS 4710](https://svs.gsfc.nasa.gov/4710). *(Supports: an ML training inventory — with the strong media/road/large-event reporting bias noted in [§3.4](ch03-regional-and-data.md).)* [§3.3, §6.2](ch06-machine-learning.md). **[Verified]**
- **India national landslide inventory (NRSC/ISRO).** Reference **Martha et al. (2021)**, "Geospatial landslide inventory of India — an insight into occurrence and exposure on a national scale," *Landslides* 18(6), 2125–2141, DOI [10.1007/s10346-021-01645-1](https://doi.org/10.1007/s10346-021-01645-1) **[Verified — bibliographic]**. The distinct **"Landslide Atlas of India" (NRSC/ISRO, 2023)** report's specific coverage/contents (states/UTs, 1998–2022 window, seasonal/event/route inventories) are **[Source verification required]** — no reachable authoritative page, no DOI. [§2.7, §3.3](ch03-regional-and-data.md).

## D. Existing early-warning systems (for comparison)

_NASA LHASA is **[Verified]** below as the strongest operational precedent; the comparative survey ([§2.7](ch02-literature-review.md)) draws on the verified entries here. Every entry was checked by fetching a live page or an authoritative bibliographic record; feature claims are asserted only where the fetched source supports them, and gaps are flagged **[Source verification required]**._

**Cross-cutting review (not a system)**

- **Guzzetti, F., Gariano, S. L., Peruccacci, S., Brunetti, M. T., Marchesini, I., Rossi, M., & Melillo, M. (2020).** "Geographical landslide early warning systems." *Earth-Science Reviews* 200, 102973. DOI [10.1016/j.earscirev.2019.102973](https://doi.org/10.1016/j.earscirev.2019.102973). — *Supports:* reviews **26 regional/national/global LEWS (1977–Aug 2019)**; only **five nations, 13 regions, and four metropolitan areas** operated LEWS, while many high-fatality areas lacked them; "there is no accepted standard to check the performance and forecasting skills of a LEWS." [§2.7](ch02-literature-review.md), [§2.8](ch02-literature-review.md). **[Verified]** (open-access abstract).

**Global (NASA)**

- **Kirschbaum, D., & Stanley, T. (2018).** "Satellite-Based Assessment of Rainfall-Triggered Landslide Hazard for Situational Awareness." *Earth's Future* 6(3), 505–523. DOI [10.1002/2017EF000715](https://doi.org/10.1002/2017EF000715). — *Supports:* **LHASA v1** — a static global susceptibility map (fuzzy overlay of slope, faults, geology, roads, forest loss; 1 km) combined with GPM/IMERG rainfall via a 7-day Antecedent Rainfall Index and a **decision-tree rule**; explicitly *situational awareness, not a forecast*. [§2.7](ch02-literature-review.md), [§6](ch06-machine-learning.md). **[Verified]**
- **Stanley, T. A., Kirschbaum, D. B., Benz, G., Emberson, R. A., Amatya, P. M., Medwedeff, W., & Clark, M. K. (2021).** "Data-Driven Landslide Nowcasting at the Global Scale." *Frontiers in Earth Science* 9, 640043. DOI [10.3389/feart.2021.640043](https://doi.org/10.3389/feart.2021.640043). — *Supports:* **LHASA v2 — XGBoost**, seven predictors (snow mass, soil moisture, slope, distance to faults, lithologic strength, antecedent + current daily rainfall; IMERG + SMAP) forced to interact with rainfall; **probabilistic** output at ~1 km/daily, 60°N–60°S; trained 2015–2018, tested 2019–2020; ~2× more likely to detect historical landslides than v1 at equal false-positive rate; framed as regional-to-global situational awareness. Also NASA product page [gpm.nasa.gov/applications/landslides](https://gpm.nasa.gov/applications/landslides) (fetched). [§2.7](ch02-literature-review.md), [§6.1, §6.6](ch06-machine-learning.md). **[Verified]**

**Italy (CNR-IRPI / DPC)**

- **Rossi, M., et al. (2012).** "SANF: national warning system for rainfall-induced landslides in Italy." In *Landslides and Engineered Slopes* (Taylor & Francis; ISBN 978-0-415-62123-6). — *Supports:* Italy's **national prototype** rainfall-threshold landslide warning system (SANF). [§2.7](ch02-literature-review.md). **[Verified]** (existence/method); *current live national-operational parameters* **[Source verification required]** (no DPC page fetched).
- **Piciullo, L., Gariano, S. L., Melillo, M., Brunetti, M. T., Peruccacci, S., Guzzetti, F., & Calvello, M. (2017).** "Definition and performance of a threshold-based regional early warning model for rainfall-induced landslides." *Landslides* 14(3), 995–1008. DOI [10.1007/s10346-016-0750-2](https://doi.org/10.1007/s10346-016-0750-2). — *Supports:* an operational threshold-based *regional* landslide EWS with quantified performance. [§2.7](ch02-literature-review.md). **[Verified]** metadata.
- **Guzzetti, F., et al. (2024).** *Landslides* 21(9), 2171–2178. DOI [10.1007/s10346-024-02294-w](https://doi.org/10.1007/s10346-024-02294-w). — *Supports:* the shift toward **deep-learning** landslide forecasting for Italy (illustrating the transparency trade-off as systems go ML). [§2.7](ch02-literature-review.md). **[Verified]** metadata.

**Hong Kong / Norway / UK / USA**

- **Hong Kong Observatory & Geotechnical Engineering Office — Landslip Warning System.** Page: [hko.gov.hk/.../landslip.htm](https://www.hko.gov.hk/en/wservice/warning/landslip.htm) (fetched). — *Supports:* a rainfall-based, **territory-wide** public Landslip Special Announcement (>100 automatic rain-gauges + radar/satellite; issued ~3×/year on average); the Observatory notes "there will unavoidably be false alarms." One-way broadcast (no citizen SOS). [§2.7](ch02-literature-review.md). **[Verified]**.
- **Norwegian Water Resources and Energy Directorate (NVE) — flood & landslide warning (varsom.no) + Regobs.** Page: [varsom.no/en](https://www.varsom.no/en/) (fetched). — *Supports:* regional, daily, four-level colour-scale (Green/Yellow/Orange/Red + "Not assessed") landslide hazard warnings framed as "a planning tool"; **Regobs** provides a genuine crowd-sourced *observation* loop (not a two-way SOS). [§2.7](ch02-literature-review.md). **[Verified]**.
- **British Geological Survey (BGS) — landslides programme.** Page: [bgs.ac.uk/geology-projects/landslides](https://www.bgs.ac.uk/geology-projects/landslides/) (fetched). — *Supports:* National Landslide Database, GeoSure susceptibility, a daily internal landslide-hazard assessment feeding responders via the Natural Hazards Partnership; "the key trigger for landsliding is rainfall." Not a public colour-coded warning. [§2.7](ch02-literature-review.md). **[Verified]**.
- **Staley, D. M., Negri, J. A., Kean, J. W., Laber, J. L., Tillery, A. C., & Youberg, A. M. (2016).** "Prediction of spatially explicit rainfall intensity–duration thresholds for post-fire debris-flow generation..." *Geomorphology* 278, 149–162. DOI [10.1016/j.geomorph.2016.10.019](https://doi.org/10.1016/j.geomorph.2016.10.019). — *Supports:* **USGS** spatially-explicit rainfall I–D thresholds for post-fire debris flows (with NOAA/NWS). [§2.7](ch02-literature-review.md). **[Verified]** metadata. *(USGS national susceptibility maps: USGS MF-2329, 2000, DOI [10.3133/mf2329](https://doi.org/10.3133/mf2329); Belair, GSA 2023, DOI [10.1130/abs/2023rm-387931](https://doi.org/10.1130/abs/2023rm-387931). USGS.gov real-time-monitoring specifics unreadable via fetch — **[Source verification required]**.)*

**India — prediction / sensing systems**

- **LANDSLIP consortium (GSI focal point; BGS, KCL, Amrita, CNR, Met Office, Newcastle, Practical Action).** Project site: [landslip.org](http://www.landslip.org/) (fetched — states **"The LANDSLIP project finished in June 2022"**); Bee, E. & Malamud, B. (2022), EGU, DOI [10.5194/egusphere-egu22-4990](https://doi.org/10.5194/egusphere-egu22-4990); Melillo, M., et al. (2023), EGU, DOI [10.5194/egusphere-egu23-11853](https://doi.org/10.5194/egusphere-egu23-11853). — *Supports:* a **prototype regional LEWS** for India producing decision-support dashboards and daily landslide forecast bulletins for **pilot regions the Nilgiris and Darjeeling**. [§2.7](ch02-literature-review.md). **[Verified] as prototype/experimental**; whether GSI issues a fully **operational national** daily landslide forecast post-2022 is **[Source verification required]** (no peer-reviewed/official confirmation found).
- **Abraham, M. T., et al. (2022).** *Geosciences Journal* 26(2), 289–301. DOI [10.1007/s12303-021-0026-2](https://doi.org/10.1007/s12303-021-0026-2). — *Supports:* threshold/forecast modelling within the LANDSLIP effort (Darjeeling). [§2.7](ch02-literature-review.md). **[Verified]** metadata.
- **Dikshit, A., Satyam, N., & Towhata, I. (2018).** "Early warning system using tilt sensors in Chibo, Kalimpong, Darjeeling Himalayas, India." *Natural Hazards* 94(2), 727–741. DOI [10.1007/s11069-018-3417-6](https://doi.org/10.1007/s11069-018-3417-6). — *Supports:* research-grade **tilt-sensor** real-time slope monitoring (Kalimpong). [§2.7](ch02-literature-review.md). **[Verified]** metadata.
- **Ramesh, M. V. (2009 / 2014); Ramesh, M. V. & Vasudevan, N. (2012); Harilal, G. T., et al. (2019); Thirugnanam, H., et al. (2020).** Amrita Wireless Sensor Network landslide EWS — SENSORCOMM DOI [10.1109/sensorcomm.2009.67](https://doi.org/10.1109/sensorcomm.2009.67); *Ad Hoc Networks* 13, 2–18, DOI [10.1016/j.adhoc.2012.09.002](https://doi.org/10.1016/j.adhoc.2012.09.002); *Landslides* 9(4), 457–474, DOI [10.1007/s10346-011-0300-x](https://doi.org/10.1007/s10346-011-0300-x); *Landslides* 16(12), DOI [10.1007/s10346-019-01244-1](https://doi.org/10.1007/s10346-019-01244-1) (**Sikkim**); *Landslides* 17(9), DOI [10.1007/s10346-020-01453-z](https://doi.org/10.1007/s10346-020-01453-z) (ML). — *Supports:* the one surveyed system at true **site-specific** real-time granularity (deep-earth probes/geophones); field testbed in **Idukki district, Kerala** and a real-time LEWS in **Sikkim** (2019). [§2.7](ch02-literature-review.md). **[Verified]**; the commonly-cited "Munnar/Anthoniar Colony" town label is **[Source verification required]** (primary source says "Idukki district, Kerala").

**India — dissemination / geoportal**

- **NDMA SACHET (Common Alerting Protocol platform; implemented by C-DOT).** Portal: [sachet.ndma.gov.in](https://sachet.ndma.gov.in/) (fetched). — *Supports:* multi-hazard **alert dissemination** — geo-targeted, multilingual, via SMS/app/browser/RSS from authorized agencies (NDMA, IMD, CWC, INCOIS, FSI, DGRE). **Not a forecasting engine**; one-way (no citizen SOS); SMS gives offline *reach* for alerts, not offline field capture. [§2.7](ch02-literature-review.md). **[Verified] as dissemination-only**.
- **ISRO / NRSC Bhuvan disaster services.** Portals: [bhuvan.nrsc.gov.in](https://bhuvan.nrsc.gov.in/) and [Bhuvan disaster/landslides](https://bhuvan-app1.nrsc.gov.in/disaster/disaster.php?id=landslides) (fetched, partial — JS-rendered). — *Supports:* a national **geospatial mapping/data portal** carrying landslide as a disaster category (inventory/hazard layers); a real-time predictive landslide EWS is **not evidenced** on the fetched pages. [§2.7](ch02-literature-review.md). **Partially verified**; predictive-EWS absence **[Source verification required]** (landslide sub-page not fully loadable).

## E. Standards, methods, and tooling

> These are **methodological/engineering** references (standards, libraries, frameworks), kept deliberately separate from the **scientific** citations in [§B](#b-international--peer-reviewed-science). Canonical standards and tools are given with their **official documentation URL** as a stable pointer. Academic library papers whose bibliographic details were **not re-fetched during this authoring pass** are flagged **[Source verification required]** rather than asserted; ML explainability/method papers already verified in §B are cross-referenced, not re-cited.

**E.1 Geospatial standards and formats**

- **GeoJSON — RFC 7946**, "The GeoJSON Format," IETF (H. Butler et al.). Official: [datatracker.ietf.org/doc/html/rfc7946](https://datatracker.ietf.org/doc/html/rfc7946). — *Supports:* the interchange format emitted by every layer endpoint ([§5.4, §7.4](ch07-implementation.md), [Appendix A](appendices.md#appendix-a--api-reference)). **[Standard reference — not re-fetched this pass]**
- **OGC Simple Features / ISO 19125** and **WGS 84 (EPSG:4326)**. Official: [ogc.org/standard/sfa](https://www.ogc.org/standard/sfa/), [epsg.org](https://epsg.org/). — *Supports:* the spatial type system and CRS used throughout PostGIS (SRID 4326; [§5.2, §7.3](ch07-implementation.md), [Appendix B](appendices.md#appendix-b--database-schema)). **[Standard reference — not re-fetched this pass]**

**E.2 Machine-learning libraries (roadmap — Chapter 6)**

- **scikit-learn** — Pedregosa et al. (2011), "Scikit-learn: Machine Learning in Python," *JMLR* 12. Official: [scikit-learn.org](https://scikit-learn.org/). — *Supports:* the proposed modelling/validation/calibration tooling ([§6.1–6.4](ch06-machine-learning.md)). **[Source verification required — bibliographic details not re-fetched this pass]**
- **XGBoost** — Chen & Guestrin (2016), "XGBoost: A Scalable Tree Boosting System," *KDD '16*. Official: [xgboost.readthedocs.io](https://xgboost.readthedocs.io/). — *Supports:* the tree-ensemble baseline (the family LHASA v2 uses; [§6.1](ch06-machine-learning.md)). **[Source verification required — DOI/pagination not re-fetched this pass]**
- **SHAP** — see the **verified** entry Lundberg & Lee (2017) in [§B](#b-international--peer-reviewed-science); library docs: [shap.readthedocs.io](https://shap.readthedocs.io/). — *Supports:* the proposed explainability layer ([§6.5](ch06-machine-learning.md)).

**E.3 Application frameworks and tooling (implementation)**

> Versions are stated in [Chapter 5](ch05-system-design.md)/[Chapter 7](ch07-implementation.md) from the repository manifests (the authoritative source); the pointers below are the official project sites, not version claims.

- **FastAPI** — [fastapi.tiangolo.com](https://fastapi.tiangolo.com/) — backend API framework ([§5.1, §7.2](ch07-implementation.md)).
- **PostgreSQL + PostGIS** — [postgresql.org](https://www.postgresql.org/), [postgis.net](https://postgis.net/) — spatial datastore; `ST_*` functions ([§5.2, §7.3–7.4](ch07-implementation.md)).
- **SQLAlchemy + GeoAlchemy2 + Alembic** — [sqlalchemy.org](https://www.sqlalchemy.org/), [geoalchemy-2.readthedocs.io](https://geoalchemy-2.readthedocs.io/), [alembic.sqlalchemy.org](https://alembic.sqlalchemy.org/) — ORM, spatial types, and the single migration `0001` ([§7.3](ch07-implementation.md), [Appendix B](appendices.md#appendix-b--database-schema)).
- **React + Vite + TypeScript** — [react.dev](https://react.dev/), [vite.dev](https://vite.dev/), [typescriptlang.org](https://www.typescriptlang.org/) — frontend SPA ([§7.1](ch07-implementation.md)).
- **MapLibre GL JS** — [maplibre.org](https://maplibre.org/) — the GIS map renderer ([§5.3, §7.1](ch07-implementation.md)).
- **pytest / Vitest** — [pytest.org](https://docs.pytest.org/), [vitest.dev](https://vitest.dev/) — the backend/frontend test runners behind the 100 + 62 automated tests ([§8.1](ch08-results-and-evaluation.md)).

---

_When populated, entries appear under the headings above. Every load-bearing in-text claim maps to a row in the [Research Audit](research-audit.md)._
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
# Jury Defense — 50+ Anticipated Questions and Answers

> **Purpose (Master Prompt §29).** This is a rehearsal document for defending Bhumi-Raksha-AI under hostile, expert questioning (SIH judges, faculty, disaster-management and ML/geospatial experts, government stakeholders). Each question has a **20-second answer** (the crisp headline), a **60-second answer** (the defensible expansion), the **evidence a jury may demand**, and a **likely follow-up**.
>
> **Guiding stance:** we win by being *honest and precise*, not by overclaiming. Several answers concede a limitation — that is deliberate. A conceded, well-understood limitation is more credible than a hidden one. Citations marked **[Verified]** are confirmed against a fetched source; a few residual specifics (paywalled full texts, non-fetchable Indian-government-portal details) remain **[Source verification required]** and are tracked in the [Research Audit](research-audit.md).

**Question index:** A. Honesty & scope (Q1–8) · B. The risk model (Q9–17) · C. ML methodology (Q18–27) · D. Data & datasets (Q28–33) · E. Region/NER (Q34–37) · F. Engineering (Q38–46) · G. Comparison & novelty (Q47–50) · H. Adoption/cost/ethics (Q51–55).

---

## A. Honesty and scope

**Q1. Is this "AI" or just a formula with weights?**
- **20s:** Today it's an honest **deterministic weighted model, not ML and not an LLM** — we label it that way in the code and the thesis. ML is a specified, validated roadmap, not a claim.
- **60s:** The running risk engine is a transparent weighted sum of six normalized factors ([§4.5](ch04-methodology.md)); its docstring literally says *"not a machine-learning predictor and not an LLM."* We made this choice deliberately: with no validated regional inventory yet, a deterministic, auditable model is the *defensible* baseline. [Chapter 6](ch06-machine-learning.md) specifies exactly how we'd move to a calibrated tree-ensemble model and the bar it must clear first.
- **Evidence:** `risk_engine.py:1-19`; [§4.5](ch04-methodology.md), [§6.1](ch06-machine-learning.md).
- **Follow-up:** *"Then why call it AI-powered?"* → Because the *system* is designed around a data-driven risk pipeline and an ML roadmap; we scope the term honestly rather than dress a formula up as a trained model.

**Q2. Your data is fake. Why should we take this seriously?**
- **20s:** All data is clearly labeled **DEMO/SIMULATED**; what we're demonstrating is the *method and the working end-to-end system*, over a real seam that swaps in real feeds without code changes.
- **60s:** Every datum carries `is_simulated` in the API and a `DEMO/SIMULATED` badge in the UI ([§7.7](ch07-implementation.md)). The provider-seam pattern ([§5.1](ch05-system-design.md)) means real GSI/IMD/satellite data replace the mock without touching the engine or API. We chose to demonstrate a *correct, honest pipeline* rather than a fake "live" one.
- **Evidence:** `App.tsx:336`; provider factory; [§5.1](ch05-system-design.md).
- **Follow-up:** *"Prove the seam works with real data."* → The Open-Meteo adapter is real and unit-tested; wiring it into the live path is the first roadmap step ([§6.7](ch06-machine-learning.md)) — we don't claim it's done.

**Q3. You show NDRF/SDRF dispatch — did you actually contact them?**
- **20s:** **No — and we never do.** Dispatch is explicitly simulated; the code returns a `SIM-…` reference and the note *"no real agency was contacted."*
- **60s:** Provider labels are suffixed *"(SIMULATED)"*, and the dispatcher returns `is_simulated: true` ([§7.7](ch07-implementation.md)). Contacting a real agency requires an authorized live integration we do not have and would never fake. The architecture is *ready* to connect; the prototype does not.
- **Evidence:** `response_dispatch.py:48-85,256-267`; `sos.py:512-562`.
- **Follow-up:** *"What would real integration need?"* → An authorized API/MoU with the agency, plus auth, audit, and rate controls ([§8.5](ch08-results-and-evaluation.md)).

**Q4. What is actually implemented versus planned?**
- **20s:** See the explicit status matrix — backend, deterministic engine, full SOS lifecycle, offline-first idempotent sync, and the bilingual GIS frontend are **[Implemented]**; live data, real dispatch, CV, CAP alerts, auth, and ML are **[Proposed]**.
- **60s:** [§7.7](ch07-implementation.md) separates the three tiers with `file:line` evidence and 100 backend + 62 frontend tests back the implemented claims ([§8.1](ch08-results-and-evaluation.md)). We never present a planned capability as working.
- **Evidence:** [§7.7](ch07-implementation.md), [§8.1](ch08-results-and-evaluation.md).
- **Follow-up:** *"Show me a stubbed thing you didn't hide."* → CV classification, CAP/SACHET alerts, MinIO, and RBAC are named as not-implemented in the same table.

**Q5. Isn't labeling everything "simulated" just an excuse for not finishing?**
- **20s:** No — it's a safety and integrity control. A public warning system that can't distinguish demo from real is dangerous.
- **60s:** The provenance flag prevents a simulated warning from ever being mistaken for a real one ([§8.7](ch08-results-and-evaluation.md)). It also forces the real-data integration to be an explicit, testable step rather than a silent assumption.
- **Evidence:** [§8.7](ch08-results-and-evaluation.md), FMEA row 7 ([§8.8](ch08-results-and-evaluation.md)).
- **Follow-up:** *"When does the label come off?"* → Only per-source, when a verified live feed is connected and validated — never globally.

**Q6. What's the single weakest point of this project?**
- **20s:** The **risk thresholds/weights are not yet scientifically calibrated** — they're demo heuristics.
- **60s:** We say so plainly ([§8.6](ch08-results-and-evaluation.md), [§4.4](ch04-methodology.md)): the `/1.5` rainfall normalization and scenario constants are engineering heuristics, not calibrated triggers. The defensible science (regional I–D thresholds) and the calibration requirement are in [§2.3](ch02-literature-review.md). Naming this openly is why the rest of our claims can be trusted.
- **Evidence:** [§8.6](ch08-results-and-evaluation.md), [§2.3](ch02-literature-review.md).
- **Follow-up:** *"So your risk numbers are meaningless?"* → They're internally consistent and explainable for a demo; they are *not* validated for operational use, which is exactly what the roadmap fixes.

**Q7. Is this decision-support or does it make decisions?**
- **20s:** Strictly **decision-support with authorized human oversight**; it never autonomously warns, evacuates, or dispatches.
- **60s:** The output is a *"decision-support score, NOT a guaranteed prediction"* and confidence is structurally capped below 1.0 ([§4.5](ch04-methodology.md), [§8.7](ch08-results-and-evaluation.md)). This is an ethical and governance choice for a life-critical domain.
- **Evidence:** engine disclaimer; [§8.7](ch08-results-and-evaluation.md).
- **Follow-up:** *"Who's accountable for a decision?"* → The authorized official; the system makes their reasoning auditable, not automatic.

**Q8. What did you build in the hackathon versus reuse?**
- **20s:** The full application — backend, engine, SOS lifecycle, offline sync, GIS frontend — is our code; we build on standard open frameworks (FastAPI, PostGIS, MapLibre, React).
- **60s:** [§7.1–7.6](ch07-implementation.md) documents the stack; the scientific methodology cites external literature ([References](references.md)) which we do not claim to have originated.
- **Evidence:** repository; [Chapter 7](ch07-implementation.md).
- **Follow-up:** *"Any copied model weights?"* → None; there is no ML model at all yet.

## B. The risk model

**Q9. Where did you get the normal/high/extreme ranges for rainfall, slope, soil moisture?** *(One of the flagged questions.)*
- **20s:** The *demo* numbers are engineering heuristics, stated as such. The *defensible* science is regional rainfall Intensity–Duration thresholds plus static susceptibility — and those must be regionally calibrated.
- **60s:** In the prototype, rainfall normalizes as `mm/1.5`, slope as `deg/45×100`, and scenario rainfall uses fixed constants — all labeled **[Engineering heuristic]**, not calibrated thresholds ([§4.4–4.5](ch04-methodology.md)). The real science — why single universal thresholds are indefensible, and how I–D / cumulative / antecedent thresholds work with quantified false-alarm/missed-event trade-offs — is in [§2.3](ch02-literature-review.md), with each value carrying its region, time window, source, and derivation type. We explicitly do **not** manufacture threshold numbers to look precise.
- **Evidence:** [§2.3](ch02-literature-review.md), [§4.4](ch04-methodology.md); `config.py:87`.
- **Follow-up:** *"So which threshold applies to Sikkim?"* → That requires regional calibration against a Sikkim inventory; we specify the method, not a fabricated number.

**Q10. Why a weighted sum instead of ML?**
- **20s:** Because it's auditable and honest given we have no validated inventory yet; ML without validation would be worse, not better.
- **60s:** A weighted sum is monotone and every output traces to inputs × weights ([§4.5](ch04-methodology.md)). Training ML on an unvalidated or leaky inventory would produce impressive-looking but indefensible numbers — the exact failure the literature warns about ([§6.3](ch06-machine-learning.md)). We keep the baseline until ML beats it on held-out data.
- **Evidence:** [§4.5](ch04-methodology.md), [§6.7](ch06-machine-learning.md).
- **Follow-up:** *"Aren't the weights arbitrary?"* → They're informed defaults, configurable and labeled non-standard; calibration replaces them ([§8.6](ch08-results-and-evaluation.md)).

**Q11. Your score mixes hazard and exposure — isn't that conceptually wrong?**
- **20s:** It's intentional for *prioritization*, and we flag it so it isn't mistaken for a pure hazard probability.
- **60s:** Including exposure (population + critical infrastructure) makes the output a risk-*prioritization* index, useful for tasking scarce teams ([§4.5](ch04-methodology.md)). We explicitly note a cleaner future design separates hazard probability from a consequence/priority layer.
- **Evidence:** [§4.5](ch04-methodology.md) "Note on exposure."
- **Follow-up:** *"Then don't call it risk."* → Fair; "risk-prioritization score" is the precise term, and we'll separate the layers in the operational design.

**Q12. Why is confidence capped at 0.99 and lowered for simulated data?**
- **20s:** Because a life-safety system must never claim certainty, and simulated inputs deserve less trust.
- **60s:** Confidence is a deterministic heuristic: base 0.9, ×0.7 if simulated, minus a missing-signal penalty, capped at 0.99 ([§4.5](ch04-methodology.md)). It's honest signalling, not a statistical posterior — and we say so.
- **Evidence:** `risk_engine.py:208-230`.
- **Follow-up:** *"So it's not a real probability?"* → Correct; a calibrated probability comes only with the ML model + reliability diagrams ([§6.6](ch06-machine-learning.md)).

**Q13. Is the engine monotone — does more rain always mean more risk?**
- **20s:** Yes, and it's unit-tested.
- **60s:** Each factor normalization is monotonic and `test_risk_engine` asserts monotonicity in rainfall ([§8.1](ch08-results-and-evaluation.md)) — a minimal correctness guarantee.
- **Evidence:** `test_risk_engine` (12 tests).
- **Follow-up:** *"What about non-monotone reality (e.g., very dry then sudden rain)?"* → Antecedent moisture is a separate factor; the interaction is exactly what a calibrated model captures ([§6.2](ch06-machine-learning.md)).

**Q14. What spatial unit is risk computed on?**
- **20s:** Mapped risk-zone polygons now; pixels/slope-units are the ML-era option.
- **60s:** [§4.1](ch04-methodology.md) — zones keep the demo tractable and explainable; [§6.2](ch06-machine-learning.md) discusses finer units when real data support them.
- **Evidence:** [§4.1](ch04-methodology.md).
- **Follow-up:** *"Zones hide within-zone variation."* → True; finer resolution is a data/compute trade-off we name explicitly.

**Q15. How do you know which roads/villages are affected?**
- **20s:** PostGIS spatial queries (`ST_Intersects`/`ST_DWithin`) against the zone.
- **60s:** Exposure analysis lists intersecting/nearby roads, villages, and infrastructure ([§7.4](ch07-implementation.md)); this drives the alert's "affected assets."
- **Evidence:** `exposure.py:18-59`.
- **Follow-up:** *"Accuracy of that?"* → Correct on the demo geometry; real accuracy needs survey-grade data ([§8.3](ch08-results-and-evaluation.md)).

**Q16. Why not a physically-based slope-stability model?**
- **20s:** Physically-based models need dense geotechnical data we don't have regionally; data-driven susceptibility is the pragmatic, literature-supported choice.
- **60s:** Reichenbach et al. (2018) [Verified] document the field's shift to statistical/ML susceptibility for exactly this reason; physically-based models are valuable at site scale but data-prohibitive regionally.
- **Evidence:** [§2.2](ch02-literature-review.md), [§6.1](ch06-machine-learning.md).
- **Follow-up:** *"Hybrid?"* → A sound future direction where geotechnical data exist.

**Q17. What triggers an early warning in the system?**
- **20s:** Zones computed to HIGH/CRITICAL surface as derived alerts with reasons and affected assets.
- **60s:** `/api/alerts` derives warnings on the fly from orange/red zones ([§7.7](ch07-implementation.md)); it persists no rows (we disclose this). A real CAP/SACHET dissemination path is [Proposed].
- **Evidence:** `alerts.py`; [§7.7](ch07-implementation.md).
- **Follow-up:** *"So no actual SMS alert?"* → Correct — CAP/SMS is not implemented; we don't claim it.

## C. Machine-learning methodology

**Q18. If you trained a model, which and why?**
- **20s:** A **tree ensemble (Random Forest / XGBoost)** with calibration — the literature-backed, operationally-proven choice for tabular susceptibility.
- **60s:** Merghadi et al. (2020) [Verified] find tree ensembles (esp. RF) most robust for LSM; NASA's operational LHASA v2 uses XGBoost (Stanley et al. 2021) [Verified]. Deep learning is data-hungry and its LSM evidence is mixed (Liu 2022 vs Fang 2020) [Verified] — hard to justify on small inventories (Reichenbach 2018) [Verified].
- **Evidence:** [§6.1](ch06-machine-learning.md), [References §B, §D](references.md).
- **Follow-up:** *"When would you use a CNN?"* → Only with a large, rich, multi-area dataset, per Liu et al. (2022).

**Q19. How would you validate it — and avoid fooling yourselves?**
- **20s:** **Spatial block cross-validation plus a temporal hold-out**, never random CV.
- **60s:** Roberts et al. (2017) [Verified] show random CV underestimates error under spatial/temporal structure; Ploton et al. (2020) [Verified] show a model can look >50% explanatory yet be "quasi-null" under spatial validation. So we mandate spatial blocking + train-past/test-future ([§6.3](ch06-machine-learning.md)).
- **Evidence:** [§6.3](ch06-machine-learning.md).
- **Follow-up:** *"How big are the blocks?"* → Sized to exceed the spatial autocorrelation range; determined empirically.

**Q20. What about data leakage?**
- **20s:** We run an explicit spatial/temporal/label leakage audit before reporting any metric.
- **60s:** Following Kapoor & Narayanan (2023) [Verified], we check spatial leakage (blocking), temporal leakage (as-of-date features), and label leakage (drop features derived from the inventory itself) ([§6.3.1](ch06-machine-learning.md)).
- **Evidence:** [§6.3.1](ch06-machine-learning.md).
- **Follow-up:** *"Example of label leakage here?"* → "Distance to nearest mapped landslide" — a classic proxy for the label; excluded.

**Q21. Which metrics, and why not accuracy?**
- **20s:** **PR-AUC first**, plus precision/recall/F1, confusion matrix, and explicit false-alarm/missed-event rates.
- **60s:** Landslide pixels are rare; Saito & Rehmsmeier (2015) [Verified] show ROC-AUC/accuracy are over-optimistic under imbalance, so PR-AUC is the headline ([§6.4](ch06-machine-learning.md)).
- **Evidence:** [§6.4](ch06-machine-learning.md).
- **Follow-up:** *"Target PR-AUC?"* → We won't quote a target before data exist; that would be fabrication.

**Q22. False alarms vs missed events — how do you choose the threshold?**
- **20s:** We treat a missed event as far costlier and pick a conservative operating point, documented and signed off.
- **60s:** The operating point is a governance decision, not just a technical one ([§6.4](ch06-machine-learning.md), [§8.7](ch08-results-and-evaluation.md)); LHASA v2's move to probabilistic output exists precisely to tune this trade-off.
- **Evidence:** [§8.8 FMEA](ch08-results-and-evaluation.md) rows 1–2.
- **Follow-up:** *"Alert fatigue?"* → Real risk; mitigated by calibration + transparency, monitored in operation.

**Q23. Would your probabilities be trustworthy numbers?**
- **20s:** Only after **calibration** (Platt/isotonic) checked with reliability diagrams.
- **60s:** Niculescu-Mizil & Caruana (2005) [Verified] show tree/boosted scores are distorted; we calibrate so "0.8" means ~80% empirical frequency ([§6.6](ch06-machine-learning.md)).
- **Evidence:** [§6.6](ch06-machine-learning.md).
- **Follow-up:** *"Brier score?"* → Yes, reported alongside reliability diagrams.

**Q24. How is the model explainable?**
- **20s:** SHAP per-prediction, partial-dependence checks, permutation importance.
- **60s:** SHAP (Lundberg & Lee 2017) [Verified], PDP (Friedman 2001) [Verified], permutation importance (Breiman 2001) [Verified] — and the *current* engine already emits exact contributing factors, so the "always show why" principle survives the transition ([§4.6](ch04-methodology.md), [§6.5](ch06-machine-learning.md)).
- **Evidence:** [§6.5](ch06-machine-learning.md).
- **Follow-up:** *"SHAP can mislead."* → We use it for direction/sanity, with PDP and domain review, not as sole proof.

**Q25. Where's the training inventory coming from?**
- **20s:** A quality-controlled regional inventory (GSI/NRSC/COOLR-type sources); none integrated yet.
- **60s:** [§3.3](ch03-regional-and-data.md) covers inventory sources; current `LandslideIncident` rows are DEMO ([§7.5](ch07-implementation.md)). Inventory quality is the binding constraint, per Reichenbach (2018) [Verified].
- **Evidence:** [§3.3](ch03-regional-and-data.md).
- **Follow-up:** *"Inventory completeness bias?"* → A known LSM problem; addressed via careful absence sampling and provenance review.

**Q26. Won't your model just relearn "steep = dangerous"?**
- **20s:** Partly — and that's fine if calibrated; the value is *combining* susceptibility with dynamic triggers and quantifying it.
- **60s:** Slope dominates susceptibility, but the operational signal is the *conjunction* with rainfall/antecedent moisture ([§4.4](ch04-methodology.md)); LHASA v2 forces predictors to interact with rainfall for this reason.
- **Evidence:** [§4.4](ch04-methodology.md), [§6.2](ch06-machine-learning.md).
- **Follow-up:** *"Then why ML over slope thresholds?"* → To capture interactions and calibrate probabilities the threshold can't.

**Q27. What if ML doesn't beat your weighted model?**
- **20s:** Then we don't ship it — the deterministic engine stays.
- **60s:** Adoption is gated on ML beating both the LR baseline and the current engine on held-out PR-AUC *and* being well-calibrated ([§6.7](ch06-machine-learning.md)). No ML-for-its-own-sake.
- **Evidence:** [§6.7](ch06-machine-learning.md).
- **Follow-up:** *"That's unusual honesty."* → It's the point of the thesis.

## D. Data and datasets

**Q28. Which datasets, at what resolution, and are they free?**
- **20s:** DEM (SRTM/Copernicus), satellite rainfall (GPM IMERG), reanalysis (ERA5-Land), soil moisture (SMAP), optical/SAR (Sentinel/Landsat), land cover, and a landslide inventory — mostly free/open.
- **60s:** The full inventory table (provider, resolution, cadence, coverage, license, purpose, limitations) is [§3.3](ch03-regional-and-data.md); the cost implication (free core data → people/calibration dominate cost) is [§9.4](ch09-adoption-and-business.md). *(Specs and provenance are in [References §C](references.md#c-datasets-and-data-products): globally-available products are [Verified]; Indian-portal specifics remain [Source verification required].)*
- **Evidence:** [§3.3](ch03-regional-and-data.md).
- **Follow-up:** *"Latency of rainfall data?"* → Product-dependent (near-real-time IMERG vs reanalysis lag); documented per dataset in [§3.3](ch03-regional-and-data.md).

**Q29. Satellite rainfall is coarse (~10 km). Isn't that too coarse for a slope?**
- **20s:** Yes, it's a real limitation; we mitigate with gauge blending and antecedent indices, and we state it.
- **60s:** Coarse pixels average over terrain; we treat satellite rainfall as a regional trigger signal, ideally blended with IMD gauges, and rely on fine-resolution static susceptibility for the spatial detail ([§2.4](ch02-literature-review.md), [§3.4](ch03-regional-and-data.md)).
- **Evidence:** [§3.4](ch03-regional-and-data.md).
- **Follow-up:** *"Downscaling?"* → Possible but adds uncertainty; flagged as [To Be Validated].

**Q30. DEM quality in the Himalaya (voids, vegetation)?**
- **20s:** A known issue; choice of DEM (Copernicus vs SRTM vs ASTER) and void-filling matter, and we document the trade-offs.
- **60s:** [§3.4–3.5](ch03-regional-and-data.md) covers DEM selection, void handling, and derived-attribute sensitivity. *(Specifics finalized from verified sources.)*
- **Evidence:** [§3.4](ch03-regional-and-data.md).
- **Follow-up:** *"Which DEM did you pick?"* → Justified in [§3.3](ch03-regional-and-data.md) once verified.

**Q31. How current is the data pipeline?**
- **20s:** In the prototype, not live — inputs are seeded; live ingestion is [Proposed].
- **60s:** [§7.5](ch07-implementation.md) is explicit that the risk path uses seeded values and the provider seam is unused live. Scheduled ingestion is the first roadmap step ([§6.7](ch06-machine-learning.md)).
- **Evidence:** [§7.5](ch07-implementation.md).
- **Follow-up:** *"Ingestion cadence when live?"* → Trigger data near-real-time; static data infrequently ([§3.3](ch03-regional-and-data.md)).

**Q32. Licensing — can a government legally use these datasets?**
- **20s:** Core datasets are open/appropriately licensed; we track license per dataset.
- **60s:** The [§3.3](ch03-regional-and-data.md) table records license/access terms so adoption isn't blocked by an overlooked restriction. *(Terms are recorded in [References §C](references.md#c-datasets-and-data-products); a few licence texts remain [Source verification required].)*
- **Evidence:** [§3.3](ch03-regional-and-data.md).
- **Follow-up:** *"Commercial imagery?"* → Optional, licensed separately ([§9.4](ch09-adoption-and-business.md)).

**Q33. How do you handle missing/failed data at runtime?**
- **20s:** The engine lowers confidence per missing signal and never fails silently.
- **60s:** Missing-signal penalties reduce confidence ([§4.5](ch04-methodology.md)); operationally, stale inputs are an FMEA item with a scheduled-refresh mitigation ([§8.8](ch08-results-and-evaluation.md) row 10).
- **Evidence:** `risk_engine.py:208-230`.
- **Follow-up:** *"Alert on stale data?"* → Should be added operationally; currently [Proposed].

## E. Region / NER

**Q34. Why the North-East / Sikkim specifically?**
- **20s:** It's among India's most landslide-prone terrain — young Himalaya, intense monsoon, high seismicity — with weak last-mile connectivity.
- **60s:** The regional hazard rationale and notable events (e.g., the Oct 2023 South Lhonak GLOF/Teesta disaster) are documented with citations in [§3.1–3.2](ch03-regional-and-data.md) — several regional facts rest on peer-reviewed attributions or reputable secondary sources, with primary-portal specifics flagged **[Source verification required]** in the [Research Audit](research-audit.md).
- **Evidence:** [§3.1–3.2](ch03-regional-and-data.md); [Research Audit](research-audit.md) rows 1–5.
- **Follow-up:** *"Exact % of NER that's landslide-prone?"* → **≈ 0.42 M km² (~12.6%) of India**, GSI-attributed via peer-reviewed sources (Khan et al. 2025; Ajin et al. 2024) — see [§3.1](ch03-regional-and-data.md); the primary GSI/NDMA portal and the "excluding snow-cover" qualifier remain **[Source verification required]**.

**Q35. Do national thresholds/maps transfer to the NER?**
- **20s:** Not directly — thresholds are strongly regional and need recalibration.
- **60s:** This is the central scientific caveat ([§2.3](ch02-literature-review.md), [§9.5](ch09-adoption-and-business.md)): geography-specific I–D thresholds mean a value calibrated elsewhere can badly under- or over-warn in the NER.
- **Evidence:** [§2.3](ch02-literature-review.md).
- **Follow-up:** *"So Sikkim needs its own calibration?"* → Yes, against a Sikkim inventory.

**Q36. Have you engaged GSI/IMD/state authorities?**
- **20s:** The design consumes their products and is built for their workflows; formal engagement is part of the adoption pathway, not claimed as done.
- **60s:** [§9.1](ch09-adoption-and-business.md) sets the pilot→validate→calibrate→rollout pathway with honest gates; we don't claim endorsements we don't have.
- **Evidence:** [§9.1](ch09-adoption-and-business.md).
- **Follow-up:** *"Letters of support?"* → Not claimed; would come from a pilot.

**Q37. Seismic triggering — you focus on rainfall.**
- **20s:** Correct; rainfall is the dominant NER trigger we model, and earthquake triggering is acknowledged future work.
- **60s:** The susceptibility layer captures static seismic-relevant factors (proximity to faults), but co-seismic landslide triggering is a distinct model we scope as [Proposed] ([§2.1](ch02-literature-review.md), [Chapter 10](ch10-conclusion.md)).
- **Evidence:** [§2.1](ch02-literature-review.md).
- **Follow-up:** *"Why not both now?"* → Data and validation burden; sequenced honestly.

## F. Engineering

**Q38. Walk me through the architecture.**
- **20s:** Stateless FastAPI + PostGIS backend, deterministic risk service, GeoJSON APIs, React/MapLibre frontend, offline-first SOS.
- **60s:** [Chapter 5](ch05-system-design.md) (design) and [Chapter 7](ch07-implementation.md) (as-built, 22 endpoints/7 routers) with a provider seam for data sources.
- **Evidence:** [§7.2](ch07-implementation.md).
- **Follow-up:** *"Single points of failure?"* → The datastore; mitigated by managed HA in production ([§9.5](ch09-adoption-and-business.md)).

**Q39. How does offline SOS actually work?**
- **20s:** Submissions go to an IndexedDB outbox first, then sync when online, de-duplicated server-side.
- **60s:** Client-generated `client_uuid` + retry loop; the server enforces idempotency via a unique constraint, pre-insert lookup, and `IntegrityError` rollback ([§5.6](ch05-system-design.md)) — at-least-once delivery becomes an exactly-once effect.
- **Evidence:** `sos.py:351-401`; `test_sos_idempotency`.
- **Follow-up:** *"Two devices, same emergency?"* → Different UUIDs → two incidents; operator dedup is a separate concern.

**Q40. Prove the idempotency claim.**
- **20s:** Four dedicated tests plus a DB unique constraint prove replays collapse to one incident.
- **60s:** `test_sos_idempotency` (4 tests) covers repeat submission and the race path ([§8.1](ch08-results-and-evaluation.md)); the constraint is in migration `0001`.
- **Evidence:** `field.py:69`; `0001_initial.py:281`.
- **Follow-up:** *"Race condition?"* → Handled by catching `IntegrityError` and returning the existing row.

**Q41. Security — is this safe to deploy?**
- **20s:** As a **prototype**, no — and we enumerate the gaps (no real auth, no rate limiting, no persisted audit).
- **60s:** Implemented: upload magic-byte/allow-list/size validation, CORS allow-list, ORM-parameterized queries, no secrets in source. The threat-model table lists what must be closed before operational use ([§8.5](ch08-results-and-evaluation.md)).
- **Evidence:** [§8.5](ch08-results-and-evaluation.md); `storage.py:26-127`.
- **Follow-up:** *"Responder auth?"* → Demo `X-Responder-Id` header, explicitly not real auth.

**Q42. What's the `X-Responder-Id` thing — is that a login?**
- **20s:** No — it's a demo-grade identity for the ownership check, not authentication.
- **60s:** We disclose it as a prototype affordance ([§7.2](ch07-implementation.md), [§8.5](ch08-results-and-evaluation.md)); real authN/RBAC uses the existing `User`/`Role` tables in a later phase.
- **Evidence:** `sos.py:475-478`.
- **Follow-up:** *"Could someone spoof it?"* → Yes; that's why it's not a security control and is flagged.

**Q43. Does it scale to all of NER / nationally?**
- **20s:** Compute scales (stateless); the real work is data onboarding and per-region calibration.
- **60s:** [§9.5](ch09-adoption-and-business.md) — horizontal API scaling, PostGIS partitioning/indexing, vector tiles for big layers; the non-scaling part is threshold/model *validity* across regions.
- **Evidence:** [§9.5](ch09-adoption-and-business.md).
- **Follow-up:** *"Benchmarks?"* → Not yet measured; named as [To Be Validated] ([§8.4](ch08-results-and-evaluation.md)).

**Q44. Performance numbers?**
- **20s:** None yet — we won't quote unmeasured latency.
- **60s:** [§8.4](ch08-results-and-evaluation.md) states the qualitative posture and exactly what must be benchmarked (p50/p95 per endpoint, recompute latency, cold-load on low-end devices).
- **Evidence:** [§8.4](ch08-results-and-evaluation.md).
- **Follow-up:** *"Isn't that a gap?"* → Yes, an acknowledged one; better than a fabricated figure.

**Q45. Why MapLibre/OSM tiles — what if the venue Wi-Fi dies?**
- **20s:** Overlays render from the API even if base tiles fail — a deliberate hedge.
- **60s:** [§5.3](ch05-system-design.md); the risk zones/roads/markers don't depend on internet tiles, so the demo and field use survive connectivity loss (FMEA row 6).
- **Evidence:** `MapView.tsx`; [§8.8](ch08-results-and-evaluation.md).
- **Follow-up:** *"Full offline maps?"* → Vector-tile caching is [Proposed].

**Q46. Why PostGIS and GeoJSON rather than a custom format?**
- **20s:** Interoperability with existing government GIS and zero lock-in.
- **60s:** Standards (OGC/PostGIS, GeoJSON) mean QGIS/ArcGIS/Leaflet consume our APIs directly ([§5.4](ch05-system-design.md)) — an adoption enabler.
- **Evidence:** [§5.4](ch05-system-design.md).
- **Follow-up:** *"Vector tiles?"* → The scaling path for large layers ([§9.5](ch09-adoption-and-business.md)).

## G. Comparison and novelty

**Q47. How is this different from GSI's existing susceptibility maps?**
- **20s:** GSI maps are static susceptibility; we fuse them with dynamic triggers and close the loop to citizen/field response.
- **60s:** We *consume* GSI/IMD products rather than replace them; the contribution is fusion + explainable per-location risk + offline last-mile + coordination in one platform ([§1.7](ch01-introduction.md), [§2.7](ch02-literature-review.md)).
- **Evidence:** [§2.7](ch02-literature-review.md).
- **Follow-up:** *"So you're a UI on GSI data?"* → No — a fusion/coordination system; the data integration is one input.

**Q48. How does this compare to NASA LHASA?**
- **20s:** LHASA is a global situational-awareness nowcast; we're a regional, explainable, response-integrated decision-support tool — and we take LHASA v2 as our ML template.
- **60s:** LHASA v2 (XGBoost, probabilistic, global; Stanley et al. 2021 [Verified]) validates our proposed ML direction; our added scope is offline citizen SOS, triage, and response coordination at regional/district granularity ([§2.7](ch02-literature-review.md)).
- **Evidence:** [§2.7](ch02-literature-review.md), [References §D](references.md).
- **Follow-up:** *"Why not just use LHASA?"* → It's coarse, global, and has no last-mile/response loop for NER districts.

**Q49. What's genuinely novel here?**
- **20s:** The *integration*: risk → GIS → citizen SOS → triage → response → verification, offline-capable, honestly labeled — as one platform.
- **60s:** We claim integration and honesty engineering, not a new algorithm; comparable systems typically cover a subset ([§1.7](ch01-introduction.md), [§2.7](ch02-literature-review.md)). We state novelty conservatively.
- **Evidence:** [§2.7](ch02-literature-review.md).
- **Follow-up:** *"Integration isn't research."* → For an operational EWS, integration + honest scoping *is* the hard, valuable part.

**Q50. Isn't offline-first / idempotency a solved problem?**
- **20s:** The techniques are standard; applying them correctly to a life-safety SOS path in NER conditions is the contribution.
- **60s:** We don't claim to invent idempotency; we claim a correct, tested implementation for the exact failure mode (connectivity loss during disaster) that matters here ([§5.6](ch05-system-design.md), FMEA rows 3–4).
- **Evidence:** [§8.8](ch08-results-and-evaluation.md).
- **Follow-up:** *"Evidence it's correct?"* → The idempotency tests and unique constraint.

## H. Adoption, cost, ethics

**Q51. What does it cost to run?**
- **20s:** The demo is essentially free (free tiers, no paid keys); operationally, *people and calibration* dominate, not cloud.
- **60s:** [§9.4](ch09-adoption-and-business.md) gives a transparent cost structure and refuses a single fabricated total; core datasets are free, which is the key economics.
- **Evidence:** [§9.4](ch09-adoption-and-business.md).
- **Follow-up:** *"Ballpark for a state?"* → Only with a defined scale/SLA; otherwise it's a guess.

**Q52. Who pays, and why would a government buy it?**
- **20s:** A state/district DM authority, via disaster-risk-reduction funding, because it fills the operational fusion + last-mile gap auditably.
- **60s:** [§9.1–9.2](ch09-adoption-and-business.md); the case rests on a validated pilot with measurable outcomes (time-to-task, coverage), not on the prototype alone. Specific funding schemes are being verified ([§3.1](ch03-regional-and-data.md)).
- **Evidence:** [§9.1](ch09-adoption-and-business.md).
- **Follow-up:** *"Measurable outcome?"* → e.g., reduction in time from "conditions dangerous" to "right team tasked."

**Q53. What are the ethical risks?**
- **20s:** Missed events, false alarms, privacy of SOS PII, and equity of access.
- **60s:** [§8.7](ch08-results-and-evaluation.md) — human oversight, never claiming certainty, offline+multilingual access for equity, and a stated (currently unmet) requirement for consent/encryption/retention on PII.
- **Evidence:** [§8.7](ch08-results-and-evaluation.md).
- **Follow-up:** *"PII today?"* → Demo data only; real PII controls are pre-deployment requirements.

**Q54. What happens if the system is wrong and someone dies?**
- **20s:** It's decision-support under human authority, never claims certainty, and logs its reasoning — but the moral weight is why we refuse to overclaim.
- **60s:** FMEA row 1 treats a missed event as the worst case; mitigations are conservative operating points, human oversight, and the honesty controls throughout ([§8.7–8.8](ch08-results-and-evaluation.md)). We would rather under-promise than contribute to a false sense of safety.
- **Evidence:** [§8.8](ch08-results-and-evaluation.md).
- **Follow-up:** *"Liability?"* → Rests with the authorized authority; the system's job is transparency and support.

**Q55. If we fund one next step, what is it?**
- **20s:** Wire one real data source through the seam and run a one-district validation against GSI/IMD and field outcomes.
- **60s:** That single step ([§6.7](ch06-machine-learning.md) step 1 + [§9.1](ch09-adoption-and-business.md) pilot) converts the honest prototype into an evidence-generating pilot — the gate everything else depends on.
- **Evidence:** [§6.7](ch06-machine-learning.md), [§9.1](ch09-adoption-and-business.md).
- **Follow-up:** *"Timeline?"* → Set with the pilot partner; not fabricated here.

---

_This document should be rehearsed alongside the [Research Audit](research-audit.md); every "[Verified]" claim above maps to a reference, and every remaining deferred specific is explicitly flagged **[Source verification required]** there rather than asserted._
# Research Quality-Control Audit

> **Purpose (Master Prompt §30).** This table is the honesty ledger for the thesis. Every *load-bearing* claim — any scientific statement, numeric threshold, dataset specification, or capability assertion that a reviewer could challenge — is logged here with its source, whether it has been **verified** against that source, an author **confidence** rating, and whether it **needs further validation** before operational use or formal submission.
>
> This directly answers the jury question *"How do you know that's true?"* for each claim, and enforces the project rule that **accuracy and scientific honesty outrank making the project look impressive.**

## How to read this table

- **Claim** — the assertion as used in the thesis, with a section cross-reference.
- **Source** — the citation key (see [References](references.md)) or "internal (codebase)" for implementation facts.
- **Verified?** — **Yes** (confirmed against the cited source during authoring), **No** (asserted but source not yet confirmed → also flagged **[Source verification required]** in text), or **Internal** (verifiable from the repository, not an external source).
- **Confidence** — **High / Medium / Low**, reflecting both source authority and how directly the source supports the exact claim.
- **Needs further validation?** — whether the claim requires regional recalibration, empirical testing on real data, or independent confirmation before it can be relied on operationally.

## Categories of claim tracked here

1. **Regional hazard facts** (NER/Sikkim landslide prevalence, notable events) — Ch. 1, 3.
2. **Scientific thresholds & factor ranges** (rainfall I–D, cumulative, antecedent; slope/terrain ranges) — Ch. 2, 4, 8. *These are the highest-scrutiny rows: each must state geographic/temporal applicability and derivation type, and must not be a manufactured number.*
3. **Dataset specifications** (resolution, cadence, coverage, license) — Ch. 3.
4. **ML method & validation claims** (model behavior, validation protocol, leakage controls, XAI) — Ch. 6. *Presented as proposed methodology; empirical results are explicitly [To Be Validated].*
5. **Existing-system / comparative claims** — Ch. 2, 8.
6. **Implementation claims** (what the prototype actually does) — Ch. 5, 7. *Marked **Internal**; verifiable from the codebase and tests, not external literature.*

---

## Audit table

_Rows are populated from verified sources. Category-1 regional rows are now populated from the [§3.1–3.2](ch03-regional-and-data.md) verification pass — several rest on **peer-reviewed attributions or reputable secondary sources** (the primary Indian-government portals were not machine-fetchable during authoring). Each such row names its verification basis and flags any remaining **[Source verification required]** item (primary-portal confirmation, an exact qualifier phrase, or an as-of-date figure) for confirmation before formal submission._

| # | Claim (with §) | Category | Source | Verified? | Confidence | Needs further validation? |
|---|---|---|---|---|---|---|
| 1 | GSI is India's national nodal agency for landslides; owns the National Landslide Susceptibility Map (§1.1, §3.1) | 1 | Khan et al. 2025 (DOI 10.1038/s41598-025-33446-0); Bee et al. 2022 (EGU22-4990) | **Yes** — peer-reviewed attribution | High | Primary GSI page **[SVR]** |
| 2 | ≈ 0.42 M km² (~12.6%) of India is landslide-prone (§1.1, §3.1) | 1 | Khan et al. 2025; Ajin, Segoni & Fanti 2024 (DOI 10.1038/s41598-024-72663-x) — both GSI-attributed | **Yes** — figure | Medium–High | "excluding snow-cover" qualifier **[SVR]** (primary GSI/NDMA doc) |
| 3 | Oct 2023 South Lhonak GLOF & Teesta disaster; Chungthang/Teesta-III dam destroyed; casualty toll (§1.3, §3.2) | 1 | "2023 Sikkim flash floods" (Wikipedia — **secondary**) | **Yes** — secondary | High (qualitative); toll as-of-date | Authoritative Sikkim-SDMA/NDMA toll **[SVR]** |
| 4 | NER = 8 states incl. Sikkim; MDoNER is the union ministry (§1.1, §3.1) | 1 | reputable secondary source | **Yes** — secondary | High | Primary MDoNER portal **[SVR]** |
| 5 | Sikkim = 6 districts; Seismic Zone IV; Gangtok ≈ 3,574 mm/yr, region > 2,500 mm/yr (§3.2) | 1 | secondary compilations; BIS IS 1893; IMD normals; Sarkar et al. 2026 (PMC12770447) | **Yes** — secondary | Medium | Primary BIS / IMD-normals + exact 2021 district-reorg date **[SVR]** |
| 6 | Global I–D triggering threshold, Caine (1980): I = 14.82·D⁻⁰·³⁹ (10 min–10 days) (§2.3.2) | 2 | Caine 1980 | **Yes** | High | Regional recalibration required for NER |
| 7 | I–D thresholds follow a power law I = A·D^B (exponent B ≈ −0.2 to −0.6) (§2.3.2) | 2 | Segoni et al. 2018 (review) | **Yes** | High | Region-specific coefficients required |
| 8 | Triggering thresholds are strongly **regional** (e.g. Abruzzo threshold < national) (§2.3, §8.6) | 2 | Brunetti et al. 2010 | **Yes** (direction) | High | This *is* the transferability caveat |
| 9 | Region-specific I–D coefficients (Guzzetti 2007/2008; Dikshit 2018 Kalimpong; Mathew 2014) | 2 | those papers | **No — SVR** | — | Coefficients **not asserted**; full texts paywalled |
| 10 | Antecedent wetness lowers the triggering threshold; cause–trigger hydro-meteorological framework (§2.3.2) | 2 | Bogaard & Greco 2018 | **Yes** | High | Regional calibration required |
| 11 | Antecedent-rainfall relation y = 80.7 − 0.1981·x (§2.3.2) | 2 | Naidu et al. 2018 | **Yes** | Medium | Specific to that study region |
| 12 | Regional threshold ≈ 36.7 mm/48 h (§2.3.2) | 2 | Teja et al. 2019 | **Yes** | Medium | Region-specific; not transferable as-is |
| 13 | SIGMA model ≈ 92% efficiency, likelihood ratio 11.28 (§2.3.2) | 2 | Abraham et al. 2020 | **Yes** | Medium | Kalimpong-specific validation |
| 14 | IMD issues a 4-level impact-based warning framework — levels **"No Warning / Watch / Alert / Warning"** (§2.3.2, §3.1) | 2 | IMD `districtWiseWarningGIS` portal | **Yes** — level wording | High | Green/Yellow/Orange/Red **colour** mapping + action phrasing **[SVR]** |
| 15 | Prototype risk constants (rainfall ÷1.5; scenario 20/90/160 mm; weights) are demo **heuristics, not calibrated** (§2.3.1, App. C) | 2 | internal (codebase) | **Internal** | High | **Must be replaced** — contradiction reported §2.3.3 |
| 16 | Open datasets: SRTM ~30 m, Copernicus DEM ~30/90 m, ASTER GDEM ~30 m (§3.3, App. E) | 3 | provider pages + DOIs | **Yes** | High | Himalayan DEM-accuracy limits (§3.4) |
| 17 | IMD gridded rainfall 0.25°, daily 1901–2024 (§2.3, §3.3) | 3 | Pai et al. 2014 + IMD portal | **Yes** | High | Coarse for hillslope scale (§3.4) |
| 18 | GPM IMERG 0.1° half-hourly; ERA5-Land 0.1° hourly (§2.4, §3.3) | 3 | provider pages; Muñoz-Sabater 2021 | **Yes** | High | Mountain rainfall underestimation (§3.4) |
| 19 | SMAP L3 36 km daily; ESA CCI SM 0.25° (§2.4, §3.3) | 3 | NSIDC / ESA CCI + DOIs | **Yes** | High | Coarse; terrain/vegetation effects (§3.4) |
| 20 | Sentinel-1/2, Landsat 8/9, ESA WorldCover 10 m, FAO HWSD v2.0 (§3.3, App. E) | 3 | provider pages + DOIs | **Yes** | High | Cloud cover (optical) in NER monsoon (§3.4) |
| 21 | NASA Global Landslide Catalog / COOLR (2007–2019, ongoing) (§3.3, §6.2) | 3 | Kirschbaum et al. 2010/2015 | **Yes** | High | Strong media/road reporting bias (§3.4) |
| 22 | CartoDEM specs, NRSC LULC, NBSS&LUP, GSI Bhukosh/NLSM, Landslide Atlas 2023 specifics (§3.3) | 3 | Indian gov portals | **No — SVR** | — | Portals geoblocked/down; specs not asserted |
| 23 | Tree ensembles (RF/XGBoost) are the defensible LSM default (§6.1) | 4 | Merghadi 2020; Reichenbach 2018 (565 studies) | **Yes** | High | Methodology, not a result |
| 24 | NASA LHASA v2 uses XGBoost (§2.6, §6.1) | 4 | LHASA v2 literature | **Yes** | High | — |
| 25 | Spatial-block CV + temporal hold-out required to avoid optimistic error (§6.3) | 4 | Roberts 2017; Ploton 2020 | **Yes** | High | Must be applied when a model is trained |
| 26 | Data-leakage taxonomy for ML validity (§6.3) | 4 | Kapoor & Narayanan 2023 | **Yes** | High | — |
| 27 | Under class imbalance, PR-AUC is more informative than ROC-AUC (§6.4) | 4 | Saito & Rehmsmeier 2015 | **Yes** | High | — |
| 28 | Probability calibration is needed for decision thresholds (§6.4) | 4 | Niculescu-Mizil & Caruana 2005 | **Yes** | High | — |
| 29 | SHAP / PDP / permutation-importance for explainability (§6.5) | 4 | Lundberg & Lee 2017; Friedman 2001; Breiman 2001 | **Yes** | High | — |
| 30 | **No ML model has been trained on real data in this project** — all ML results are proposed (§6, §7.7) | 4 | internal (codebase) | **Internal** | High | Entire ML chapter is **[To Be Validated]** |
| 31 | By 2019 only ~5 nations / 13 regions / 4 metros had operational LEWS; no accepted performance standard (§2.6–2.7) | 5 | Guzzetti et al. 2020 | **Yes** | High | — |
| 32 | Existing systems: LHASA (NASA), SANF (Italy), Landslip (HK), NVE/Varsom+Regobs (Norway), BGS (UK), USGS post-fire (§2.7) | 5 | system literature/pages | **Yes** (existence) | High | — |
| 33 | India: GSI–LANDSLIP regional EWS research (Darjeeling–Kalimpong, Nilgiris); prototype forecast bulletin (§2.7, §3.1) | 5 | landslip.org; Bee et al. 2022 | **Yes** | Medium | Project **finished June 2022** (KCL/BGS-led, GSI partner) — verified |
| 34 | India: Kalimpong SIGMA/tilt, Amrita WSN, NDMA SACHET (dissemination-only), ISRO Bhuvan (§2.7) | 5 | system pages/literature | **Yes** (existence) | Medium | — |
| 35 | 22 HTTP endpoints across 7 routers (§7.2, App. A) | 6 | internal (codebase) | **Internal** | High | Verifiable from source |
| 36 | 18 tables, 9 geometry columns (SRID 4326), single migration `0001` (§7.3, App. B) | 6 | internal (codebase) | **Internal** | High | Verifiable from migration |
| 37 | Risk engine is a deterministic explainable weighted model — **not ML, not an LLM** (`risk-proto-0.1.0`) (§4.5, §7.2) | 6 | internal (codebase) | **Internal** | High | Verifiable from source docstring |
| 38 | Offline-first SOS with server-side idempotency via unique `client_uuid` (§5.6, §7.2) | 6 | internal (codebase + tests) | **Internal** | High | Verifiable from tests |
| 39 | Deterministic triage P1–P4; 5 **simulated** teams; distances haversine, **not routed ETAs** (§4.7, §7.2) | 6 | internal (codebase) | **Internal** | High | Honest limitation, in-text |
| 40 | Responder lifecycle ASSIGNED→ACKNOWLEDGED→EN_ROUTE→ON_SITE→RESOLVED; `X-Responder-Id` is demo-grade, not auth (§7.2) | 6 | internal (codebase) | **Internal** | High | Prototype affordance, labeled |
| 41 | Escalation is a **simulated** dispatch; the system never contacts a real agency (§1.5, §7.2) | 6 | internal (codebase) | **Internal** | High | Core scope honesty |
| 42 | Open-Meteo provider seam is built + tested but **unused** → live weather is **[Proposed]** (§7.5) | 6 | internal (codebase) | **Internal** | High | Not presented as implemented |
| 43 | 100 backend + 62 frontend automated tests (§8.1) | 6 | internal (test suite) | **Internal** | High | Verifiable by running suites |

---

## Standing honesty commitments (apply to every row)

- **No manufactured numbers.** If no defensible published value exists for a threshold or range, the thesis says so explicitly rather than inventing one (see [§2.3](ch02-literature-review.md), [§4.5](ch04-methodology.md)).
- **Implemented ≠ proposed.** Capability claims are labeled **[Implemented]**, **[Simulated/DEMO]**, or **[Proposed]**; no planned functionality is described as if it exists.
- **Thresholds are regional.** Any triggering threshold is annotated with the region/time window it was derived for and whether it transfers to the NER (default answer: **recalibration required**).
- **Contradictions are reported.** Where evidence conflicts with a project assumption, the conflict is stated in-text and the required design change is described (Master Prompt §32).
