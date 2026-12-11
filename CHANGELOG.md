# Changelog

## 1.0.0 — 2026-12-11

Initial release for Bohrium Period 2, Research Data Analysis track
(agent-6aefb2fd).

- Seven-step checkpointed pipeline (ingest, profile, clean, analyze,
  charts, report, verify) with step ledger, failure classification
  (source_data / contract / step_logic), idempotent resume.
- Inter-step contract validation (`scripts/contracts.py`).
- Cleaning log with per-rule row impact and source row ids; outliers
  flagged not deleted; missing kept pairwise by default.
- Statistics: descriptives, Welch t, Mann-Whitney U, one-way ANOVA,
  Kruskal-Wallis, chi-square, Pearson/Spearman, OLS/ridge, stratified
  kNN CV — standard library only, p-values via incomplete beta/gamma.
- SVG charts (box plot, group means ±95% CI, histogram, scatter) with
  exported chart data.
- Metric lineage registry; report generated from the registry with
  hidden markers; `lineage.py verify/query` audit tools.
- Inputs: CSV/TSV/JSON/SQLite/SQL dump, recorded SQL queries, secondary
  inputs profiled.
- Three synthetic examples with real generated outputs; preflight
  package check.
