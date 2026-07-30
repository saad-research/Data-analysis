# TODO — v2.0.0 and beyond

Known debt and deferred work, recorded so it is not forgotten and not acted on prematurely.

> **Rule: nothing in this file is worked on until both papers are submitted.**
> The locked V2.2 baseline (32,898 rows / 1,918 stat / 658 IF / 658 Stat∩IF / 623 LOF /
> 54 IF∩LOF / 33 HDBSCAN / 5 DBSCAN / 163 unmatched districts / Ahilyanagar DPR 193)
> is a regression anchor. Any deviation after a code change is a bug unless explicitly
> intended. IndiaID-Bench v1.0.0 is published and immutable; changes ship as a new
> version, never as edits to the existing deposit.

---

## Correctness

- **`PNA_upper_bound` double-counts growth.** `add_population_uncertainty()` in
  `src/scoring.py` computes `TAI / (est_pincode_pop × POP_GROWTH_FACTOR_MAX)`, but in
  V2 `est_pincode_pop` already reflects RGI-projected 2026 growth. The engine docstring
  flags this. Fix: use `est_pincode_pop_lower` / `est_pincode_pop_upper` (the ±5% bands)
  as denominators, or drop both columns.
- **`PNA_conservative` is redundant** — numerically identical to `PNA`. Drop or redefine.
- **`POP_GROWTH_FACTOR_MIN` / `POP_GROWTH_FACTOR_MAX` in `src/config.py` are dead
  config** once the above is fixed.
- **`DPR_v2` is computed but never released or used.** Decide: define it properly and
  release it, or remove it from `engine.py`.

## Dataset (v2.0.0)

- **Re-pull the full upstream data.** As of July 2026 the three data.gov.in resources
  hold ~7.0M / 10.5M / 10.1M records versus 1.0M / 2.1M / 1.9M in the January 2026
  extract; the biometric stream now reaches back to February 2025, and August 2025 is
  present upstream but missing from the extract. A full re-pull changes every number in
  the pipeline, so it is a new dataset version and a new baseline — not a fix to v1.0.0.
- **Temporal analysis becomes feasible** with a fuller, more uniform window: sustained
  integrity drift versus single-period spikes, and genuine forecasting. Not possible on
  the v1.0.0 extract, which is non-uniform and has a missing month.
- **Regenerate the Census file from the official PCA directly.** `data/raw/Census_2011.csv`
  is a three-column cut of the Kaggle `danofer/india-census` compilation with incidental
  orthographic edits (trailing whitespace, `AND`→`&`, Pondicherry→Puducherry). Content is
  validated (sum = 1,210,854,977, the official 2011 total), but sourcing from
  censusindia.gov.in directly would remove the third-party dependency.
- **Tier 1 district-level projections** if RGI ever publishes them — would replace the
  state-level rates currently applied to all matched districts.
- **Per-PINCODE k-anonymity.** The current threshold is evaluated against *district*
  projected population; per-PINCODE estimates are strictly smaller, so the control is
  coarse. Consider evaluating against `est_pincode_pop` instead.

## Methodology

- **DBSCAN epsilon sweep.** The ablation currently reports a single fixed radius
  (`eps=0.5`). Sweeping eps (e.g. 0.1–2.0) and reporting cluster count and size-weighted
  purity at each setting would support the stronger claim that *no* fixed radius
  reproduces HDBSCAN's regime separation. Until run, no such claim is made anywhere.
- **Manual verification pass on reconciliation edge cases:** the 154 `fuzzy_review`
  pairs (matched below threshold 85, retained with `needs_review = True`) and the 9
  `excluded_junk` entries.
- **Regime-count disclosure in `app.py`.** The dashboard assigns behavioural regimes by
  dominant positive mean z-score (yielding 1 high-TAI / 14 high-PNA / 15 high-DPR /
  3 mixed of 33 clusters); the paper's profile-similarity analysis reports 1 / 9 / 19.
  Both describe the same three regimes at different granularity. Add one sentence to the
  dashboard noting the rule-dependence. Do not re-derive the paper's split in code.

## Engineering

- **`src/maps.py` is inactive** — either restore or remove.
- **Stale `claude` entry in the GitHub contributor sidebar.** Cosmetic cache artifact:
  no commit in any ref has that author (verified via `git log --all` and GitHub's own
  author filter, which returns "No commits history"). If it survives, file a Support
  request to recompute the contributor list.
- **September semester project** (separate scope): FastAPI + Docker deployment, with
  synthetic-injection evaluation instead of a fabricated "golden set", and simulated
  streaming instead of fabricated drift monitoring. HF Spaces or Render, not Railway.

## Explicitly out of scope indefinitely

MERN rewrite; differential-privacy layer; state choropleth mapping; any dataset
expansion beyond a documented v2.0.0 re-pull.