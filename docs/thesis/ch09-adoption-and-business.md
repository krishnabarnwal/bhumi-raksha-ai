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
