# Benchmark Result Exports

[Documentation index](../README.md) · [JevLimit results](../jevlimit-results.md) · [External benchmark results](../external-benchmarks.md)

These files reproduce the aggregate result tables in the current paper and supplement. They contain reported scores and qualifications, with no imputation of missing values.

| File | Coverage | Format |
| :--- | :--- | :--- |
| [benchmark-coverage.csv](benchmark-coverage.csv) | Main Table 2: 27 benchmark/study entries and 6 diagnostic coverage dimensions. | One benchmark per row; original protocols, counts, and coverage marks. |
| [jevlimit.csv](jevlimit.csv) | Main Table 3: 60 configurations × 11 result columns. | One configuration per row; metric notes in separate `_note` fields. |
| [external-benchmarks.csv](external-benchmarks.csv) | Tables S2(a)–S2(b): 48 configurations × 36 metrics; 1,407 reported and 321 unavailable cells. | One configuration–benchmark–metric cell per row. |
| [cross-benchmark-correlations.csv](cross-benchmark-correlations.csv) | Main Figure 6: 3 benchmarks × 8 JevLimit metrics; 9 name-matched entries. | One external benchmark per row. |
| [sources.json](sources.json) | Source PDF names, SHA-256 hashes, table references, and coverage counts. | Provenance metadata. |

## Data Definitions

JevLimit accuracy fields are percentages. `decision_ms_per_item` and `agent_ms_per_item` are elapsed batch time per assigned item. Empty metric fields mean unavailable or inapplicable. Notes `a`, `b`, and `c`, and `legacy_agent_release`, preserve the qualifications explained on the [JevLimit result page](../jevlimit-results.md#scope).

The external CSV preserves source spelling and native precision, including values such as `.424`. `source` is `reported`, `OpenRouter`, `local H20`, or `unreported`. `answer_rate_below_99_5` reproduces the source asterisk; `original_bold` preserves emphasis from the original comparison. The `source_page` and `source_table` fields identify the supplement location. Empty `value` fields are not zeros.

Correlation values are Spearman coefficients. T1–T6 denote facts, state updates, action selection, multi-condition actions, action effects, and rejection/selection.

Benchmark evaluation code and question data are coming soon. These exports contain aggregate result tables; scoring protocols are documented in the [benchmark guide](../benchmarks.md) and source PDFs.
