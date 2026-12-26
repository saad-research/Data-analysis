# Aadhaar‑Sentinel
### Geospatial Risk Analytics for National Identity Infrastructure

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=flat-square&logo=streamlit)](https://streamlit.io)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Anomaly_Detection-F7931E?style=flat-square&logo=scikit-learn)](https://scikit-learn.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21507204.svg)](https://doi.org/10.5281/zenodo.21507204)

---

> **Aadhaar‑Sentinel** is a geospatial analytics framework for India's national digital identity infrastructure.
> It separates *capacity stress* from *identity‑integrity anomalies* at PINCODE resolution, moving audit focus from complaint‑based selection to severity‑based prioritisation.

**Status (December 2026 — V2.2):**

- Full ensemble pipeline implemented and tested: statistical baseline + Isolation Forest + Local Outlier Factor + HDBSCAN clustering (DBSCAN as ablation).
- District name reconciliation complete: 1,095 UIDAI (state, district) pairs resolved through a five‑method cascade with per‑pair provenance and match scores.
- RGI 2011–2036 state‑level growth rates integrated as tiered population projection.
- Sensitivity analysis complete (IF contamination, LOF neighbourhood size, composite weights).
- 67 unit tests, all passing; results exactly reproducible (`random_state=42`).
- **IndiaID‑Bench v1.0.0 released on Zenodo** — [10.5281/zenodo.21507204](https://doi.org/10.5281/zenodo.21507204) (CC BY 4.0).
- Methods paper accepted at IEEE BigData 2026 (Industry & Government track, short paper); data descriptor under review.

---

## Motivation

Aadhaar is the world's largest biometric identity infrastructure, handling billions of authentications and updates each year. Operational dashboards are largely aggregate and volume‑based: they report enrolments, demographic updates, and biometric updates at state/district level and rank high‑volume locations for audit.

This creates three problems:

1. **Silent anomalies**
   Low‑volume centres can process hundreds of demographic updates with almost no biometric verification. They look "normal" in volume dashboards but weaken identity integrity guarantees.

2. **Mixed signals**
   High update activity can mean genuine demand (capacity stress), process irregularity (identity risk), or both. Aggregate dashboards cannot disentangle these.

3. **Outdated denominators**
   The 2021 Population Census was never conducted; Census 2011 is over a decade old and the RGI 2011–2036 projections exist only as a PDF report. Most analyses still use district‑level 2011 counts, blurring capacity signals.

**Aadhaar‑Sentinel** addresses these issues by:

- Joining three UIDAI update streams with population denominators at PINCODE resolution.
- Defining dual metrics for capacity stress and identity integrity lag.
- Applying multi‑method unsupervised anomaly detection over this feature space.
- Producing a reusable benchmark dataset (**IndiaID‑Bench**) for further research.

---

## What Sentinel Does Differently

| Conventional Approach              | Sentinel Approach                                                    |
|------------------------------------|----------------------------------------------------------------------|
| Volume‑based ranking               | Severity‑weighted composite scoring (Z‑normalised)                  |
| Single metric (volume)             | Dual metrics (Capacity vs Integrity) + composite risk               |
| Independent thresholds per metric  | Multi‑method detection (Isolation Forest + LOF + HDBSCAN ensemble)  |
| Static district maps               | Interactive PINCODE‑resolution dashboard                            |
| Point estimates from 2011 Census   | RGI‑projected 2026 denominators with tiered fallback + uncertainty  |

---

## Repository Architecture

```text
aadhaar-sentinel/
├── src/
│   ├── config.py        # Thresholds, weights, paths, policy constants
│   ├── loader.py        # Raw CSV ingestion and PINCODE aggregation
│   ├── projections.py   # Tiered RGI population projection to 2026 + validation
│   ├── engine.py        # Metric computation (TAI, DPR, PNA) + Census join
│   ├── scoring.py       # IF + LOF + HDBSCAN/DBSCAN ensemble + composite score
│   └── maps.py          # Geospatial output (currently inactive)
├── scripts/
│   ├── build_district_map.py   # Two-stage fuzzy district reconciliation
│   ├── build_release.py        # IndiaID-Bench release builder (Zenodo deposit)
│   ├── cluster_diagnostics.py  # HDBSCAN/DBSCAN purity + regime diagnostics
│   ├── figures.py              # Publication figures
│   └── sensitivity.py          # Jaccard stability sweeps
├── data/
│   ├── raw/             # UIDAI & Census sources (untracked); RGI growth rates
│   │                    #   and district reconciliation map (tracked)
│   └── processed/       # Derived features and outputs (regeneratable)
├── outputs/
│   ├── figures/         # Publication figures (PDF)
│   ├── maps/            # Interactive HTML maps
│   └── release/         # IndiaID-Bench v1.0.0 release files + checksums
├── notebooks/           # Exploratory analysis only
├── tests/               # 67 unit tests
├── app.py               # Streamlit dashboard
├── pipeline.py          # End-to-end pipeline runner
└── requirements.txt
```

Design principle: **separation of concerns** — projection, metrics, scoring, orchestration, and visualisation are cleanly separated and individually testable.

---

## Core Metrics (PINCODE Level)

### 1. Total Activity Index (TAI)

```text
TAI = Enrolments + Demographic Updates + Biometric Updates
```

Overall operational throughput; low‑weight context in composite scoring.

### 2. Demographic‑to‑Biometric Processing Ratio (DPR)

```text
DPR = Demographic Updates / (Biometric Updates + 1)
```

- **Identity integrity proxy.** High DPR indicates demographic changes (name, address, date of birth) occurring without corresponding biometric re‑verification.
- The `+1` denominator handles the zero‑biometric case, which is precisely the regime of interest; no row is dropped.
- DPR uses no population denominator, so it remains defined for districts with no Census match.
- Example: a single PINCODE in Ahilyanagar district (Maharashtra) records DPR = 193 — i.e. 193 demographic updates per biometric re‑verification — while the district‑level pooled DPR is 0.64 and the median per‑PINCODE DPR is 1.21. The anomaly is invisible at district resolution; this is precisely the class of signal Sentinel targets.

![Ahilyanagar district case study](docs/img/fig6_case_study-1.png)

*All 258 Ahilyanagar PINCODE rows: one PINCODE at DPR = 193 against a
per-PINCODE median of 1.21 — invisible in any district-level statistic.*

### 3. Population‑Normalised Activity (PNA)

```text
PNA = TAI / Estimated PINCODE Population
```

- **Capacity stress indicator.** Values significantly above 1.0 suggest activity exceeding the estimated resident population (extreme demand or cross‑boundary footfall).

#### Population Estimation (Tiered RGI Projection)

District populations are projected from Census 2011 to 2026 using a tiered growth‑rate system:

- **Tier 1 — district‑level RGI rates** (not publicly available; reserved for future integration).
- **Tier 2 — state‑level RGI rates (ACTIVE):** compound annual growth rates derived from Table 8 of the official RGI/NCP report *Population Projections for India and States 2011–2036* (Nov 2019). Shipped with the repository as `data/raw/RGI_growth_rates.csv`.
- **Tier 3 — national fallback** (1.2%/yr; unused on the current baseline).

Coverage on the current baseline: 30,198 rows carry Tier 2 state rates (`growth_source = state_rgi_fallback`); 2,700 rows, spanning 163 distinct post‑2011 districts, have no Census 2011 equivalent and receive a constant fallback denominator of 30,000 (`growth_source = no_census_match`). **Population‑normalised values for those 2,700 rows are not interpretable; DPR remains valid for them.**

District correction factors `f = (1 + r)^15` range from 1.06 (Odisha) to 2.90 (Daman & Diu), national mean 1.15. Three small UTs (Daman & Diu, Dadra & Nagar Haveli, Puducherry) carry genuine RGI projections outside normal plausibility bounds (migration‑driven). These published rates are retained **uncapped** and reported as expected special cases rather than validation errors — see `config.RGI_HIGH_GROWTH_UTS`.

Projected district populations carry symmetric ±5% uncertainty bounds, propagated to `est_pincode_pop_lower` / `est_pincode_pop_upper`. PINCODE populations divide the district total uniformly — a documented approximation, since no official PINCODE‑level population source exists for India.

### District Name Reconciliation

UIDAI district names are operator‑entered free text; Census 2011 uses standardised nomenclature. The 1,095 unique UIDAI (state, district) pairs are resolved in a fixed order — state‑name overrides → Telangana‑to‑Andhra‑Pradesh crosswalk → district overrides → hierarchical fuzzy matching (rapidfuzz `WRatio`, state matched first, then district *within* that state, auto‑accept threshold 85).

| Match method       | Pairs |
|--------------------|-------|
| `fuzzy_auto`       | 838   |
| `fuzzy_review`     | 154   |
| `manual_override`  | 55    |
| `telangana_proxy`  | 39    |
| `excluded_junk`    | 9     |

The 154 `fuzzy_review` pairs matched below threshold and are retained with `needs_review = True` rather than silently accepted or discarded. The full crosswalk with per‑pair scores ships as `data/raw/district_name_map.csv` and is part of the Zenodo release.

---

## Anomaly Detection Framework

### Method 1 — Statistical Baseline (98th‑Percentile Thresholding)

Univariate flags on TAI, DPR, or PNA. Simple, interpretable, reproducible — but blind to multivariate structure.

### Method 2 — Isolation Forest (Primary Multivariate Detector)

`sklearn.ensemble.IsolationForest` (`n_estimators=200`, `contamination = 1 − 0.98 = 0.02`, `random_state=42`) over the joint `(TAI, DPR, PNA)` space. Contamination is derived from the percentile threshold, so the statistical and model‑based criteria are coupled by construction. The binary flag provides the anomaly signal; the continuous `iso_score` ranks severity **within** the flagged set, supporting prioritised audit queues.

### Method 3 — Local Outlier Factor (Complementary Detector)

`sklearn.neighbors.LocalOutlierFactor` (`n_neighbors=20`, `novelty=True`, same contamination as IF). LOF detects **locally** anomalous points — deviations from neighbourhood density — where IF detects **globally** isolated ones. `lof_score` uses the same sign convention as `iso_score` (negative = anomaly, threshold at 0).

**Fitting protocol:** both model‑based detectors fit exclusively on rows not flagged by the small‑population control, so sparse‑district population proxies cannot distort the learned boundary; **all** rows are then scored. Missing metric values are treated as zero when building the feature matrix.

**Complementarity finding:** IF and LOF agree on only 8% of flags, and their respective top‑20 lists are fully disjoint. This is not noise — the two mechanisms surface different anomaly classes, which is the empirical argument for an ensemble over any single method.

### Clustering Stage — HDBSCAN (primary) + DBSCAN (ablation)

Both run on the IF‑flagged subset in `StandardScaler`‑normalised feature space. `sklearn.cluster.HDBSCAN` (`min_cluster_size=5`, `min_samples=3`) is primary, producing a cluster label and a soft membership probability; `sklearn.cluster.DBSCAN` (`eps=0.5`, `min_samples=3`) serves as the ablation baseline.

HDBSCAN yields 33 clusters (481 clustered, 177 noise) which organise into three interpretable behavioural regimes — high‑TAI metropolitan, high‑PNA capacity stress, and low‑volume high‑DPR "silent anomalies". The **regime structure** is the robust finding; per‑regime cluster *counts* depend on the assignment rule and on `min_cluster_size`, and differ between the dashboard's dominant‑z‑score rule and the profile‑similarity analysis used in the paper.

DBSCAN ablation: a single fixed radius places 627 of 658 flagged rows (95%) into one cluster spanning 31 of HDBSCAN's 33 clusters — size‑weighted purity 29% — collapsing integrity anomalies and metropolitan volume into one undifferentiated group.

### Sensitivity Analysis

Top‑20 audit‑list stability (Jaccard) swept across IF contamination {0.01–0.10}, LOF `n_neighbors` {10–50}, and DPR weight {0.40–0.60}:

- IF contamination: **Jaccard 1.0 across all configurations** — the most extreme PINcodes are fully threshold‑robust.
- Composite weights: Jaccard 0.54–0.74 — ranking shifts moderately with weights; the underlying flag set does not.
- LOF `n_neighbors`: Jaccard 0.08–1.0 — strongly sensitive (a known property of LOF), disclosed as a limitation. LOF's contribution is treated as the *class* of local anomalies it surfaces, not any specific ranking within it.

### Composite Risk Score

```text
audit_priority_score = 0.50 * Z(DPR) + 0.35 * Z(PNA) + 0.15 * Z(TAI)
```

DPR weighted highest: integrity anomalies are hardest to detect and carry the highest audit urgency. Weights are configurable in `src/config.py` and validated by the sensitivity analysis above.

**Note on the released column:** `audit_priority_score` is reported after subtracting its minimum, so values are non‑negative and the lowest score in the dataset is exactly zero. This preserves the induced ranking, but the column should **not** be read as a signed z‑score composite — only relative ordering and differences between rows are meaningful.

---

## Key Results (Current Validated Baseline)

| Quantity                              | Value        |
|---------------------------------------|--------------|
| PINCODE rows analysed                 | 32,898       |
| Distinct districts                    | 797          |
| Statistical flags (98th pct)          | 1,918        |
| Isolation Forest flags                | 658          |
| Statistical ∩ IF                      | 658 (100%)   |
| LOF flags                             | 623          |
| IF ∩ LOF                              | 54 (8%)      |
| LOF flags outside Stat ∪ IF           | 490          |
| HDBSCAN clusters (primary)            | 33           |
| DBSCAN clusters (ablation)            | 5            |
| Districts without Census match        | 163          |

All counts are **row‑level**. `pincode` is not a unique key — a PINCODE spanning multiple districts appears as multiple rows — so never deduplicate by pincode or join processed CSVs on it; use boolean masks.

![Joint PNA–DPR space, coloured by detection outcome](docs/img/fig2_dpr_pna_scatter-1.png)

*All 32,898 PINCODE rows in (PNA, DPR) space, log–log. Isolation Forest
flags concentrate at global extremes; LOF-only flags occupy moderate-value
regions that threshold-based detection never reaches. The DPR = 193
anomaly is annotated top-left.*

**Highest‑DPR PINcodes (verified on current baseline):**

| District                  | State       | DPR   |
|---------------------------|-------------|-------|
| Ahilyanagar (AHMADNAGAR)  | Maharashtra | 193.0 |
| Didwana‑Kuchaman          | Rajasthan   | 115.0 |
| Khairthal‑Tijara          | Rajasthan   | 114.0 |
| Ahilyanagar (2nd PINcode) | Maharashtra | 107.0 |
| Jalor                     | Rajasthan   | 104.0 |

Notably, three of the top five sit in Rajasthan, and two of those are districts created in 2023 — hence absent from Census 2011 records, so only DPR claims are safe for them.

> **Important:** High DPR is classified as a *process anomaly requiring audit investigation*, **not** as evidence of fraud. Ground‑truth audit outcomes are required to distinguish operator error, data entry patterns, and intentional irregularity.

---

## IndiaID‑Bench (Dataset)

**Released:** [10.5281/zenodo.21507204](https://doi.org/10.5281/zenodo.21507204) · v1.0.0 · CC BY 4.0
(Concept DOI resolving to the latest version: [10.5281/zenodo.21507203](https://doi.org/10.5281/zenodo.21507203))

A PINCODE‑resolution compilation joining UIDAI enrolment and update statistics to Census 2011 district populations projected to 2026 via official RGI growth rates, with derived metrics and unsupervised anomaly‑detection outputs. To our knowledge it is the first formally documented, reproducible PINCODE‑resolution UIDAI–Census–RGI compilation released as a versioned, citable artefact. Intended for:

- Demographic and public policy analysis (under‑enrolment vs capacity).
- Benchmarking unsupervised anomaly detectors on real administrative data.
- AI governance and digital identity audit research.

**Release contents** (`outputs/release/`, built by `scripts/build_release.py`):

| File | Description |
|---|---|
| `indiaid_bench_v1.0.0.csv` | 32,898 PINCODE rows × 28 columns |
| `district_name_map_v1.0.0.csv` | UIDAI→Census reconciliation crosswalk with per‑pair scores and provenance |
| `checksums.txt` | SHA‑256 of both CSVs |
| `README.md` | Schema dictionary, row semantics, attribution, usage caveats |

**Released columns (28):** `pincode`, `district`, `state`, `enrol_total`, `demo_total`, `bio_total`, `TAI`, `DPR`, `PNA`, `PNA_conservative`, `PNA_upper_bound`, `est_pincode_pop`, `est_pincode_pop_lower`, `est_pincode_pop_upper`, `annual_growth_rate`, `growth_source`, `dpr_z`, `pna_z`, `activity_z`, `audit_priority_score`, `if_flag`, `iso_score`, `lof_flag`, `lof_score`, `hdbscan_cluster`, `hdbscan_probability`, `dbscan_cluster`, `Privacy_Masked`.

Cluster columns are null for rows outside the IF‑flagged subset. `DPR_v2` is computed inside the pipeline but is **not** part of the release.

> **Deprecated columns.** `PNA_conservative` and `PNA_upper_bound` are retained from a pre‑RGI version of the pipeline. `PNA_conservative` is numerically identical to `PNA`, and `PNA_upper_bound` applies a further 20% growth factor to an already‑projected denominator, double‑counting growth. Neither is used in any analysis. Use `PNA` together with `est_pincode_pop_lower` / `est_pincode_pop_upper` instead. See `TODO-v2.md`.

---

## Streamlit Dashboard

`app.py` surfaces the V2.2 ensemble: PNA capacity rankings, high‑DPR integrity drill‑downs, live detector‑agreement composition (computed from the data, never hardcoded), HDBSCAN clusters with computed behavioural regimes, a `growth_source` provenance filter, and a methodology tab.

```bash
python pipeline.py      # generate processed data
streamlit run app.py    # launch dashboard
```

---

## Quick Start

**Requirements:** Python 3.10+ (scikit‑learn ≥ 1.3 for `sklearn.cluster.HDBSCAN`).

```bash
git clone https://github.com/saad-research/aadhaar-sentinel.git
cd aadhaar-sentinel

pip install -r requirements.txt

# Place UIDAI CSV folders in data/raw/
# Place district population CSV in data/raw/Census_2011.csv
#   (columns: 'District name', 'State name', 'Population')
# RGI_growth_rates.csv and district_name_map.csv ship with the repository.

python pipeline.py                    # full pipeline
python scripts/build_release.py       # build the IndiaID-Bench release files
streamlit run app.py                  # dashboard
python -m pytest tests -v             # 67 tests
```

---

## Data Sources

All three UIDAI resources sit in the data.gov.in catalogue *Aadhaar Enrolment and Update Data*, published by the **Ministry of Electronics and Information Technology (MeitY)** and the **Unique Identification Authority of India (UIDAI)** under the Government Open Data License – India.

| Dataset | Resource ID | Granularity |
|---|---|---|
| [Aadhaar Monthly Enrolment Data](https://www.data.gov.in/resource/aadhaar-monthly-enrolment-data) | `ecd49b12-3084-4521-8f7e-ca8bf72069ba` | Date × PINCODE × age band |
| [Aadhaar Demographic Monthly Update Data](https://www.data.gov.in/resource/aadhaar-demographic-monthly-update-data) | `19eac040-0b94-49fa-b239-4f2fd8677d53` | Date × PINCODE × age band |
| [Aadhaar Biometric Monthly Update Data](https://www.data.gov.in/resource/aadhaar-biometric-monthly-update-data) | `65454dab-1517-40a3-ac1d-47d4dfe6891c` | Date × PINCODE × age band |
| District population — Census of India 2011 Primary Census Abstract, via a [compiled district table](https://www.kaggle.com/datasets/danofer/india-census) (640 districts; sum validates to 1,210,854,977, the official 2011 total) | — | District |
| Growth projections — RGI/NCP *Population Projections for India and States 2011–2036* (Nov 2019), Table 8 | — | State |

### Extract provenance (important)

The UIDAI records were obtained as a **bulk extract on 16 January 2026**:

| Stream | Records in extract | Window |
|---|---|---|
| Enrolment | 1,006,029 | 2 Mar – 31 Dec 2025 |
| Demographic updates | 2,071,700 | 1 Mar – 29 Dec 2025 |
| Biometric updates | 1,861,108 | 1 Mar – 29 Dec 2025 |
| **Total** | **4,938,837** | |

Caveats a reuser must know:

- **Record density is highly uneven.** The large majority of enrolment and demographic records fall in September–December 2025; biometric volume is roughly flat across the window. Because DPR is a ratio between two streams, its magnitude is a property of this window's composition.
- **No August 2025 records are present in the extract**, although the upstream resources do contain that month.
- **The upstream resources have grown substantially since the extract.** As of July 2026 they hold roughly 7.0M / 10.5M / 10.1M records respectively, and the biometric stream now reaches back to February 2025. Re‑downloading will therefore **not** reproduce this input. This dataset is a fixed, documented snapshot.
- The data are **not a uniform monthly panel**; do not treat TAI as a rate per period or compare across months.

Age bands present in the source are summed to totals; the release does not retain age‑band detail.

All analysis uses **aggregated, non‑personal** data. No Aadhaar numbers, biometric templates, or individual records are processed.

---

## Privacy & Ethical Considerations

- Only public, aggregated government data is used; no PII is ingested or derivable.
- Districts whose projected 2026 population falls below 500 are flagged (`Privacy_Masked`), excluded from model **fitting**, but still **scored** — so no location silently disappears from the audit. Suppression (row removal) happens at release time, not inside the pipeline.
- **On the current baseline no district falls below the threshold**, so zero rows were suppressed and the release contains all 32,898 rows. The column is retained, constant and false, so the schema is stable across future versions.
- This is a conservative small‑population suppression heuristic, **not** a formal *k*-anonymity guarantee: the data contain no individual records or quasi‑identifiers, and the threshold is evaluated against district rather than per‑PINCODE population. Reusers needing a stricter criterion can apply one from the released population columns.
- Findings are **signals for audit and governance**, not adjudications of misconduct.
- Unsupervised detection operates without labelled anomalies; evaluation is via cross‑method agreement, sensitivity analysis, and ablation — formal precision/recall requires ground‑truth audit outcomes that do not publicly exist.

---

## Limitations & Roadmap

**Current limitations:**

- Cross‑sectional over a single, non‑uniform observation window (see *Extract provenance*); temporal patterns are not modelled and are not supported by this extract.
- Growth rates are state‑level (Tier 2); district‑level RGI rates are not publicly available.
- 163 post‑2011 districts have no Census 2011 equivalent and are documented as unmatched rather than force‑matched; their population‑normalised values are not interpretable.
- PINCODE populations divide district totals uniformly; no official PINCODE boundary or population source exists.
- LOF's top‑20 ranking is sensitive to neighbourhood size.
- Two deprecated PNA bound columns ship in v1.0.0 (see above).

**Planned extensions** — tracked in [`TODO-v2.md`](TODO-v2.md); nothing in that list is currently scheduled.

---

## Tech Stack

| Component              | Technology                                      |
|------------------------|-------------------------------------------------|
| Data Engineering       | Python, Pandas, NumPy                           |
| Anomaly Detection      | scikit‑learn (IsolationForest, LOF, HDBSCAN, DBSCAN) |
| Reconciliation         | rapidfuzz (hierarchical fuzzy matching)         |
| Statistics             | SciPy (Z‑score normalisation)                   |
| Interactive Dashboard  | Streamlit                                       |
| Testing                | pytest (67 tests)                               |

---

## Acknowledgements

Population estimation uses Census of India 2011 district statistics projected to 2026 via official RGI state‑level growth rates. This is suitable for research; production deployment in a government context would require official registry denominators and policy review.

Anthropic Claude (chat interface and Claude Code) assisted in implementing the pipeline, test suite, dashboard, and figure scripts, and in preparing documentation. All design decisions, methodological choices, and verification of reported numbers are the author's.

---

## Citation

```bibtex
@inproceedings{shareef2026aadhaarsentinel,
  title     = {Aadhaar-Sentinel: Dual-Metric Anomaly Detection for India’s Identity Infrastructure},
  author    = {Shareef, Mohammed Saad},
  booktitle = {2026 IEEE International Conference on Big Data (BigData)},
  year      = {2026}
}

@dataset{shareef2026indiaidbench,
  title     = {IndiaID-Bench},
  author    = {Shareef, Mohammed Saad},
  year      = {2026},
  version   = {1.0.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.21507204}
}
```

---

## License

- **Code** (this repository): [MIT License](LICENSE).
- **IndiaID-Bench dataset** (Zenodo release): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Upstream data**: UIDAI datasets are published on data.gov.in under the
  [Government Open Data License – India (GODL)](https://data.gov.in/government-open-data-license-india);
  attribution to MeitY/UIDAI and data.gov.in is required. The publishing agencies do not endorse this work
  or any interpretation of it.

---

*Built as part of applied research in privacy‑preserving analytics and AI security.*
