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
