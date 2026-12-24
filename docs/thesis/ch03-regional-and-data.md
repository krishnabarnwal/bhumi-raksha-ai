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
