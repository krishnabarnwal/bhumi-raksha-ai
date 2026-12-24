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
