<div align="center">

# JevLimit Results

**60 configurations · Decision reliability · Agent workflow judgments**

[Project home](../README.md) · [All documentation](README.md) · [Benchmark guide](benchmarks.md) · [Discussion & insights](https://omniai-lab-cuhksz.github.io/Jev_Survey/)

</div>

> **Reading focus**
>
> Inspect the complete results in main-paper Table 3. The tables separate decision reliability, agent judgments, and elapsed batch time, while preserving every reported configuration, missing value, and result qualification.

## 🧭 Reading Guide

| Section | What you will find |
| :--- | :--- |
| **[Scope and scoring](#scope)** | Dataset sizes, metric definitions, and the notes needed to compare scores. |
| **[Decision reliability](#decision-results)** | GC, evidence/rule mean, evidence sufficiency, rule composition, and evidence changes. |
| **[Agent workflow judgments](#agent-results)** | Difficulty-weighted, macro, overall, and actions-and-effects scores. |
| **[Batch time](#batch-time)** | Reported elapsed batch time per assigned item. |
| **[Downloads](#downloads)** | CSV tables and the source PDFs. |

**Suggested route.** Read [scope and scoring](#scope), compare [decision scores](#decision-results) and [agent scores](#agent-results), then consult [batch time](#batch-time). For cross-benchmark evidence, see the [external benchmark results](external-benchmarks.md).

---

<a id="scope"></a>

## Scope and Scoring

Source: [main paper, Table 3, p. 9](../Jev-Like_Models_and_Decision_Systems_A_Survey.pdf#page=9), with construction and scoring details in [supplement, §4, pp. 4–5](../Supplementary_Materials.pdf#page=4). All accuracy scores below are percentages.

| Reported component | Size | Scoring view |
| :--- | :--- | :--- |
| Grounded choice | 11,976 items | GC weights five category accuracies equally. |
| Focused decision set | 3,000 items | E/R mean averages ES and RC; each task is scored on 1,050 items. |
| Evidence changes | 360 matched triplets / 1,080 scored items | 540 items per task; decisive and irrelevant edits hold the question and options fixed. |
| Agent main set | 3,613 questions / 296 source tasks | States from ALFWorld, AppWorld, and ToolSandbox; any reference-set option earns credit. |
| Agent controls | 387 questions | 369 matched T4 controls, 14 explicit-instruction controls, and 4 native-menu controls. |
| Actions and effects | 765 questions | 192 T4 argument-mapping + 303 T5 outcome predictions + 270 T6 selection/rejection items. |

The focused-set and evidence-change counts describe the scoring views reported by the PDFs; they are not presented here as disjoint subsets to be added together. Invalid answers and context-limit failures count as errors in the decision track.

| Metric | Definition |
| :--- | :--- |
| GC | Equal-weight mean over the five grounded-choice categories. |
| E/R | Equal-weight mean of evidence sufficiency (ES) and rule composition (RC). |
| EC | Accuracy over all 1,080 evidence-change items; this is item accuracy, not all-correct triplet accuracy. |
| DW | Difficulty-weighted agent accuracy; weights favor items that fewer closed-source reference models answer correctly. |
| Macro | Equal-weight mean of T1–T6 accuracies. Entries marked c use valid replies within each type. |
| OA | Correct choices divided by all 3,613 main questions, including invalid replies in the denominator. |
| A&E | Accuracy on the 765-item actions-and-effects subset. |

The supplement defines $w_i=(1.02-p_i)^{0.55}$ and $\mathrm{DW}=\sum_i w_i\,\mathrm{correct}_i/\sum_i w_i$, where $p_i$ is the fraction of closed-source API reference models answering item $i$ correctly.

> **Result notes**
>
> **a** MiMo grounded choice is computed from rounded category scores. **b** Gemini Decision 1 and GPT-6 Luna decisions use the original Agent 4000 release; their agent values are not v3 difficulty-weighted results. Gemini includes all 4,000 rows; GPT-6 Luna includes all 3,613 main rows and 386 of 387 controls. **c** Type accuracies underlying the macro score use valid replies, so compare them together with OA. Kev balanced and Kev runoff have 47.85% valid main responses; Laya English has 62.58%. **—** means unavailable or inapplicable, and is never a zero.

<a id="decision-results"></a>

## Decision Reliability

Higher is better. All five metrics from Table 3 are retained. Model names and readout variants follow that table.

### Decision APIs

| Model / readout | GC ↑ | E/R ↑ | ES ↑ | RC ↑ | EC ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Jev 1.14 | 95.01 | 73.67 | 64.38 | 82.95 | 63.52 |
| Jev 1.13 | 94.82 | 70.67 | 62.19 | 79.14 | 58.98 |
| pplx-decider 1.3 | 98.13 | 82.62 | 72.29 | 92.95 | 72.96 |
| d1.2-ultra | 97.55 | 82.10 | 66.95 | 97.24 | 75.37 |
| heygen 1-turbo | 97.21 | 79.86 | 69.52 | 90.19 | 74.26 |
| microsoft 1.1 | 95.77 | 71.29 | 63.71 | 78.86 | 63.06 |
| gemini decision 1 | 91.49 | 67.81 | 72.19 | 63.43 | 72.31 |
| gpt-6-luna decisions | 88.24 | 55.86 | 54.48 | 57.24 | 57.78 |
| drex-v1.5 | 86.89 | 51.33 | 53.52 | 49.14 | 49.91 |
| mammoth-1 | 97.26 | 81.19 | 72.29 | 90.10 | 74.54 |
| d1-ultra | 96.99 | 80.52 | 71.90 | 89.14 | 70.65 |
| pplx-decider 1.2 | 97.14 | 79.00 | 68.00 | 90.00 | 68.80 |
| d1.2 | 97.18 | 76.57 | 66.76 | 86.38 | 66.94 |
| microsoft 1 | 97.40 | 73.38 | 62.86 | 83.90 | 57.96 |
| pplx-flash 1.3 | 97.03 | 69.71 | 62.29 | 77.14 | 53.33 |
| elephant-1 | 94.36 | 68.86 | 64.19 | 73.52 | 58.80 |
| pplx-flash 1.2 | 96.07 | 66.24 | 60.00 | 72.48 | 49.63 |
| clef | 88.69 | 56.00 | 60.67 | 51.33 | 57.41 |
| drex-v2.0 | 90.57 | 52.86 | 55.71 | 50.00 | 44.63 |
| clef-omni | 85.82 | 49.29 | 56.67 | 41.90 | 48.80 |

### Local decision models

| Model / readout | GC ↑ | E/R ↑ | ES ↑ | RC ↑ | EC ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Laya multilingual | 51.36 | 31.62 | 30.76 | 32.48 | 26.67 |
| Laya English | 55.50 | 26.95 | 26.38 | 27.52 | 30.56 |
| Laya typed | 57.71 | 28.43 | 28.00 | 28.86 | 29.91 |
| NanoJev-0.6B | 26.57 | 33.90 | 31.71 | 36.10 | 33.43 |
| NEV-0.8B | 56.79 | 33.90 | 34.29 | 33.52 | 33.52 |
| AnyJev L0 | 71.91 | 36.62 | 34.29 | 38.95 | 31.85 |
| AnyJev raw | 57.07 | 29.14 | 32.67 | 25.62 | 29.35 |
| Decider-0.8B | 75.91 | 41.33 | 43.05 | 39.62 | 37.78 |
| Kev balanced | 66.57 | 27.62 | 16.76 | 38.48 | 24.91 |
| Kev runoff | 65.09 | 25.67 | 15.71 | 35.62 | 24.07 |
| Kev-0.8B | 65.81 | 37.76 | 37.62 | 37.90 | 35.09 |
| QEV-0.8B forced | 77.29 | 38.24 | 44.10 | 32.38 | 36.39 |
| QEV-0.8B native | 77.35 | 39.52 | 42.95 | 36.10 | 36.20 |
| Tev1-0.8B | 74.42 | 34.10 | 40.76 | 27.43 | 37.50 |
| Valen-0.8B | 83.78 | 51.33 | 50.38 | 52.29 | 38.43 |
| Jeva-4B | 79.59 | 35.90 | 40.10 | 31.71 | 37.87 |
| Kev-4B | 78.54 | 40.48 | 44.57 | 36.38 | 44.26 |
| Piccolo 9B | 95.01 | 73.57 | 68.10 | 79.05 | 61.67 |
| StartLux v1 9B | 92.38 | 56.48 | 53.81 | 59.14 | 46.30 |
| Jeeves 9B v2 | — | — | — | — | — |
| StartLux AutoThink 9B | 95.38 | 63.48 | 56.48 | 70.48 | 47.22 |
| Nimble 9B | 88.79 | 54.81 | 52.29 | 57.33 | 44.54 |
| AutoTrust 9B | 86.01 | 48.14 | 49.33 | 46.95 | 50.19 |
| Clef-Flash 9B | 88.92 | 51.00 | 54.38 | 47.62 | 42.78 |
| Kev 9B | 84.87 | 46.67 | 51.71 | 41.62 | 44.91 |
| SII-Decision 4B | 83.27 | 38.33 | 46.67 | 30.00 | 41.30 |

### Autoregressive LLM baselines

| Model / readout | GC ↑ | E/R ↑ | ES ↑ | RC ↑ | EC ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Qwen3.5-0.8B | 65.18 | 33.62 | 33.81 | 33.43 | 30.65 |
| Qwen3.5-0.8B Base | 63.05 | 34.33 | 32.57 | 36.10 | 30.46 |
| Qwen3.5-4B Base | 79.02 | 32.90 | 36.38 | 29.43 | 36.48 |
| Qwen3-8B | 81.87 | 35.43 | 41.71 | 29.14 | 38.24 |
| Qwen3.5-9B | 83.09 | 38.52 | 44.38 | 32.67 | 43.15 |
| Qwen3.8-27B | 86.52 | 48.29 | 49.90 | 46.67 | 54.54 |
| GLM 5.3 Flash | 95.13 | 81.00 | 79.71 | 82.29 | 83.24 |
| MiMo V2.6 Flash | 84.79<sup>a</sup> | 43.52 | 45.05 | 42.00 | 47.78 |
| MiniMax M3.1 Flash | 97.45 | 60.62 | 62.95 | 58.29 | 59.91 |
| DeepSeek-V4-Pro | 98.21 | — | — | — | — |
| DeepSeek-V4.1-Flash | 98.57 | — | — | — | — |
| HY3 | 85.81 | 46.57 | 48.48 | 44.67 | 53.98 |
| HY4 | 91.61 | 64.81 | 66.95 | 62.67 | 69.44 |
| HY4-flash | 91.23 | 61.05 | 62.29 | 59.81 | 63.70 |

<a id="agent-results"></a>

## Agent Workflow Judgments

Higher is better. These tests ask for judgments at supplied workflow states; these scores do not measure closed-loop task completion. Read the valid-response and original-release notes before comparing macro or DW values.

### Decision APIs — current comparison

| Model / readout | DW ↑ | Macro ↑ | OA ↑ | A&E ↑ |
| :--- | :---: | :---: | :---: | :---: |
| Jev 1.14 | 61.82 | 82.60 | 83.20 | 74.12 |
| Jev 1.13 | 62.28 | 82.92 | 83.45 | 75.56 |
| pplx-decider 1.3 | 80.79 | 92.48 | 92.67 | 93.33 |
| d1.2-ultra | 78.76 | 91.58 | 91.81 | 92.16 |
| heygen 1-turbo | 71.73 | 86.93 | 87.54 | 84.44 |
| microsoft 1.1 | 67.61 | 84.43 | 85.22 | 82.09 |
| drex-v1.5 | 59.78 | 79.12 | 79.46 | 68.76 |
| mammoth-1 | 81.21 | 92.56 | 92.80 | 92.94 |
| d1-ultra | 81.97 | 92.84 | 93.00 | 91.63 |
| pplx-decider 1.2 | 77.42 | 91.07 | 91.20 | 92.03 |
| d1.2 | 67.96 | 86.39 | 86.83 | 86.01 |
| microsoft 1 | 59.17 | 80.35 | 80.79 | 80.52 |
| pplx-flash 1.3 | 57.05 | 79.28 | 79.77 | 75.56 |
| elephant-1 | 60.52 | 81.35 | 81.90 | 79.35 |
| pplx-flash 1.2 | 55.88 | 78.03 | 78.36 | 73.20 |
| clef | 66.59 | 84.48 | 84.80 | 72.16 |
| drex-v2.0 | 59.22 | 80.65 | 80.93 | 73.20 |
| clef-omni | 50.68 | 72.73 | 73.35 | 62.48 |

### Local decision models

| Model / readout | DW ↑ | Macro ↑ | OA ↑ | A&E ↑ |
| :--- | :---: | :---: | :---: | :---: |
| Laya multilingual | 27.41 | 31.93<sup>c</sup> | 30.94 | 23.14 |
| Laya English | 26.75 | 35.23<sup>c</sup> | 32.55 | 28.50 |
| Laya typed | 25.93 | 35.72<sup>c</sup> | 32.00 | 29.54 |
| NanoJev-0.6B | 25.54 | 31.32<sup>c</sup> | 29.28 | 23.79 |
| NEV-0.8B | 33.25 | 51.93<sup>c</sup> | 44.01 | 33.99 |
| AnyJev L0 | 37.60 | 54.21<sup>c</sup> | 46.22 | 33.73 |
| AnyJev raw | 30.31 | 35.95<sup>c</sup> | 33.24 | 24.84 |
| Decider-0.8B | 35.50 | 62.06<sup>c</sup> | 50.24 | 39.61 |
| Kev balanced | 38.09 | 55.00<sup>c</sup> | 46.25 | 35.82 |
| Kev runoff | 37.74 | 53.88<sup>c</sup> | 46.06 | 36.08 |
| Kev-0.8B | 36.74 | 52.12<sup>c</sup> | 45.14 | 34.90 |
| QEV-0.8B forced | 39.35 | 64.18<sup>c</sup> | 51.65 | 41.44 |
| QEV-0.8B native | 40.11 | 63.81<sup>c</sup> | 51.95 | 41.44 |
| Tev1-0.8B | 36.59 | 57.94<sup>c</sup> | 48.27 | 36.34 |
| Valen-0.8B | 38.39 | 64.74<sup>c</sup> | 53.83 | 40.39 |
| Jeva-4B | 41.58 | 57.43<sup>c</sup> | 52.64 | 36.34 |
| Kev-4B | 45.54 | 76.75<sup>c</sup> | 67.01 | 56.73 |
| Piccolo 9B | 60.75 | 88.81 | 82.26 | 79.08 |
| StartLux v1 9B | 55.88 | 87.64 | 78.77 | 70.59 |
| Jeeves 9B v2 | 55.34 | 85.36 | 77.25 | 71.50 |
| StartLux AutoThink 9B | 53.36 | 84.81 | 76.83 | 69.54 |
| Nimble 9B | 55.72 | 84.97 | 76.28 | 66.93 |
| AutoTrust 9B | 52.37 | 83.54 | 74.79 | 65.49 |
| Clef-Flash 9B | 48.94 | 82.18 | 71.85 | 63.53 |
| Kev 9B | 51.99 | 81.99 | 73.79 | 62.35 |
| SII-Decision 4B | 46.13 | 81.04 | 69.42 | 56.47 |

### Autoregressive LLM baselines

| Model / readout | DW ↑ | Macro ↑ | OA ↑ | A&E ↑ |
| :--- | :---: | :---: | :---: | :---: |
| Qwen3.5-0.8B | 35.05 | 44.68<sup>c</sup> | 38.67 | 31.50 |
| Qwen3.5-0.8B Base | 35.50 | 52.44<sup>c</sup> | 44.51 | 33.73 |
| Qwen3.5-4B Base | 41.32 | 66.50<sup>c</sup> | 55.58 | 42.75 |
| Qwen3-8B | 42.52 | 75.01<sup>c</sup> | 62.55 | 49.02 |
| Qwen3.5-9B | 49.70 | 80.09<sup>c</sup> | 67.37 | 50.59 |
| Qwen3.8-27B | — | 91.39<sup>c</sup> | 79.08 | 64.44 |
| GLM 5.3 Flash | 82.81 | 91.32 | 91.45 | 86.54 |
| MiMo V2.6 Flash | 63.11 | 81.54 | 81.76 | 70.33 |
| MiniMax M3.1 Flash | 66.89 | 83.35 | 83.75 | 73.46 |
| DeepSeek-V4-Pro | — | 97.20 | — | — |
| DeepSeek-V4.1-Flash | — | 98.16 | — | — |
| HY3 | — | 79.99 | 80.32 | 68.63 |
| HY4 | — | 93.35 | 93.58 | 85.36 |
| HY4-flash | — | 87.78 | 88.18 | 78.43 |

### Original Agent 4000 API results

These two rows are shown separately because the main paper qualifies their original-release agent settings. Their displayed DW values should not be treated as v3 difficulty-weighted results.

| Model / readout | DW as reported | Macro ↑ | OA ↑ | A&E ↑ |
| :--- | :---: | :---: | :---: | :---: |
| gemini decision 1 | 87.07 | 89.91 | 90.09 | 79.35 |
| gpt-6-luna decisions | 77.12 | 81.61 | 81.98 | 67.45 |

<a id="batch-time"></a>

## Batch Time

Elapsed batch time divided by the number of assigned items, in **milliseconds per item**. Decision uses the 11,976 grounded-choice assignments; agent uses all 4,000 workflow assignments, including controls. These are batch-time averages, not median request latencies. Source serving settings can differ.

<details>
<summary><b>Decision APIs: batch times</b></summary>

| Model / readout | Decision ms/item ↓ | Agent ms/item ↓ |
| :--- | :---: | :---: |
| Jev 1.14 | 189.33 | 181.17 |
| Jev 1.13 | 294.30 | 181.86 |
| pplx-decider 1.3 | — | 197.34 |
| d1.2-ultra | — | 197.52 |
| heygen 1-turbo | — | 206.59 |
| microsoft 1.1 | — | 207.62 |
| gemini decision 1 | — | 263.10<sup>b</sup> |
| gpt-6-luna decisions | — | 276.60<sup>b</sup> |
| drex-v1.5 | — | 223.55 |
| mammoth-1 | 227.55 | 201.16 |
| d1-ultra | 225.44 | 196.22 |
| pplx-decider 1.2 | 225.40 | 203.83 |
| d1.2 | 214.47 | 196.62 |
| microsoft 1 | 221.84 | 209.70 |
| pplx-flash 1.3 | 187.87 | 178.07 |
| elephant-1 | 219.84 | 189.73 |
| pplx-flash 1.2 | 217.57 | 216.81 |
| clef | 235.15 | 218.70 |
| drex-v2.0 | 237.24 | 223.67 |
| clef-omni | 199.30 | 174.41 |

</details>

<details>
<summary><b>Local decision models: batch times</b></summary>

| Model / readout | Decision ms/item ↓ | Agent ms/item ↓ |
| :--- | :---: | :---: |
| Laya multilingual | 16.58 | 37.90 |
| Laya English | 19.52 | 43.65 |
| Laya typed | 19.61 | 41.88 |
| NanoJev-0.6B | 67.80 | 109.83 |
| NEV-0.8B | 25.43 | 60.55 |
| AnyJev L0 | 47.11 | 140.10 |
| AnyJev raw | 44.37 | 44.20 |
| Decider-0.8B | 29.94 | 27.13 |
| Kev balanced | 234.95 | 17.05 |
| Kev runoff | 162.08 | 66.63 |
| Kev-0.8B | 25.44 | 56.48 |
| QEV-0.8B forced | 36.03 | 37.05 |
| QEV-0.8B native | 36.47 | 36.63 |
| Tev1-0.8B | 51.01 | 67.70 |
| Valen-0.8B | 38.20 | 92.58 |
| Jeva-4B | 46.33 | 271.38 |
| Kev-4B | 141.71 | 91.15 |
| Piccolo 9B | 223.34 | 938.99 |
| StartLux v1 9B | 76.60 | 175.77 |
| Jeeves 9B v2 | — | — |
| StartLux AutoThink 9B | 84.26 | 208.87 |
| Nimble 9B | 147.64 | 1400.43 |
| AutoTrust 9B | 254.85 | 164.91 |
| Clef-Flash 9B | 93.19 | 211.08 |
| Kev 9B | 77.77 | 763.24 |
| SII-Decision 4B | 107.44 | 949.73 |

</details>

<details>
<summary><b>Autoregressive LLM baselines: batch times</b></summary>

| Model / readout | Decision ms/item ↓ | Agent ms/item ↓ |
| :--- | :---: | :---: |
| Qwen3.5-0.8B | 49.02 | 51.93 |
| Qwen3.5-0.8B Base | 30.54 | 19.95 |
| Qwen3.5-4B Base | 49.86 | 61.13 |
| Qwen3-8B | 98.60 | 170.78 |
| Qwen3.5-9B | 118.36 | 179.00 |
| Qwen3.8-27B | 211.92 | 583.50 |
| GLM 5.3 Flash | 286.04 | 273.89 |
| MiMo V2.6 Flash | 309.76 | 204.04 |
| MiniMax M3.1 Flash | 280.83 | 255.25 |
| DeepSeek-V4-Pro | — | — |
| DeepSeek-V4.1-Flash | — | — |
| HY3 | — | — |
| HY4 | — | — |
| HY4-flash | — | — |

</details>

<a id="downloads"></a>

## Downloads and Sources

- [All 60 configurations and 11 result columns — CSV](results/jevlimit.csv)
- [CSV schema and source information](results/README.md)
- [Main paper — Table 3](../Jev-Like_Models_and_Decision_Systems_A_Survey.pdf#page=9)
- [Supplement — construction and scoring](../Supplementary_Materials.pdf#page=4)
- [External benchmark results](external-benchmarks.md)

Benchmark evaluation code and question data are coming soon. These downloads contain the reported aggregate results.
