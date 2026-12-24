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
