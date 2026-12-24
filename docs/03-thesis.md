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
