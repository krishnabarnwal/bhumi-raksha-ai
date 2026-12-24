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
