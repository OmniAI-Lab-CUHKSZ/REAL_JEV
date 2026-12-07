<div align="center">

# External Benchmark Results

**48 configurations · 3 benchmarks · 36 metrics**

[Project home](../README.md) · [All documentation](README.md) · [Benchmark guide](benchmarks.md) · [Discussion & insights](https://omniai-lab-cuhksz.github.io/Jev_Survey/)

</div>

> **Reading focus**
>
> Explore every reported result in Supplementary Tables S2(a) and S2(b), including accuracy, reliability, domain scores, and latency. Each cell retains its experimental source so that published results, OpenRouter evaluations, and local H20 runs can be interpreted in context.

## 🧭 Reading Guide

| Section | What you will find |
| :--- | :--- |
| **[How to read the tables](#reading-results)** | Source labels, missing values, and differences between evaluation panels. |
| **[DecisionPivot](#decisionpivot)** | Item, all-correct group, L3, and coverage-at-risk scores. |
| **[System1-Arena static](#system1-arena)** | Accuracy, Brier score, median latency, and all 13 category scores. |
| **[SO-Arena](#so-arena)** | Overall, reliability, stability, rejection, latency, and all 11 domain scores. |
| **[Matched comparisons](#matched-comparisons)** | The nine-configuration paired analysis and JevLimit rank correlations. |
| **[Local environment](#local-environment)** | Hardware and software from Supplementary Table S3. |

**Suggested route.** Read [source and protocol notes](#reading-results), compare the three benchmark sections, then use [matched comparisons](#matched-comparisons) for the paper’s paired analysis. Download the [full CSV](results/external-benchmarks.csv) to inspect all cells.

---

<a id="reading-results"></a>

## How to Read the Tables

Source: [supplement, Tables S2(a)–S2(b), pp. 3–4](../Supplementary_Materials.pdf#page=3). This page retains **1,407 reported values** across 48 configurations and 36 metrics; the CSV also records all 321 unavailable cells.

| Cell label | Experimental source |
| :--- | :--- |
| <sup>P</sup> | Reported by the original benchmark or study. |
| <sup>O</sup> | Evaluated for this survey through OpenRouter. |
| <sup>L</sup> | Evaluated for this survey on local H20 serving. |
| <sup>*</sup> | Answer rate below 99.5%, as flagged in the supplement. |
| **Bold** | Bold emphasis in the original comparison, before rounding. |
| — | Metric unreported for that version or mode; it is not a zero. |

Scores retain the source units: accuracy and rates are percentages, Brier uses its native scale, and latency is in milliseconds. Reliability and null-recognition values are reproduced as reported, including negative values. Rows with no reported value in a displayed metric group are omitted from that table but remain in the CSV.

| Benchmark | Settings that affect interpretation |
| :--- | :--- |
| DecisionPivot | Survey OpenRouter and local runs use the full 7,800-item, 13-family core. Published results retain their original evaluation panels. Group accuracy requires every variant of a case to be correct. |
| System1-Arena static | OpenRouter uses a reconstructed non-agent panel; a request may contain several scored questions. Local runs use the public downloadable task set, which differs slightly from the published set. Unanswered questions count as incorrect; OpenRouter runs described in the supplement use a uniform option distribution for their Brier contribution. |
| SO-Arena | OpenRouter runs completed all 2,919 tasks and used the official 1,232-task, 11-domain leaderboard panel for capability scores. Local domain scores cover that panel; local overall scores are reported for complete 2,919-task runs. The source uses its hardest-domain tier, and R denotes its reliability index. |

Release and readout names are kept exactly as in Table S2. The local JEV 27B column uses the AutoTrust adapter, and Laya 421M uses English weights. QEV modes use canonical or caller-supplied order. Local Qwen baselines use non-thinking next-token letter probabilities; the local Qwen3.8-27B revision differs from the published baseline. GPT-6 Luna uses non-thinking inference and GPT-6 Sol medium reasoning. OpenRouter uses free Pplx v1.3; local Pplx v1.3 reliability uses the released checkpoint. Latency follows each original source’s convention.

<a id="decisionpivot"></a>

## DecisionPivot

Item accuracy, all-correct group accuracy, L3 accuracy, and coverage at 5% risk. Higher is better.

| Model / configuration | Item ↑ | Group ↑ | L3 ↑ | Coverage @5% risk ↑ |
| :--- | :---: | :---: | :---: | :---: |
| **Decision APIs** |  |  |  |  |
| Gemini Decision-1 | 72.5<sup>O</sup> | 46.9<sup>O</sup> | 27.5<sup>O</sup> | 38.7<sup>O</sup> |
| gpt-6-luna-decisions | 53.5<sup>O</sup> | 15.6<sup>O</sup> | 8.6<sup>O</sup> | 2.9<sup>O</sup> |
| Groundhog 1 | 72.8<sup>O</sup> | 50.5<sup>O</sup> | 32.2<sup>O</sup> | 42.8<sup>O</sup> |
| Jev 1.13 | 63.9<sup>P</sup> | 31.0<sup>P</sup> | 15.9<sup>P</sup> | 19.3<sup>P</sup> |
| Jev 1.14 | 65.9<sup>O</sup> | 34.9<sup>O</sup> | 18.0<sup>O</sup> | 23.8<sup>O</sup> |
| Microsoft Decision-1 | 59.7<sup>O</sup> | 26.1<sup>O</sup> | 11.5<sup>O</sup> | 14.1<sup>O</sup> |
| **Open decision models** |  |  |  |  |
| AnyJev raw (Qwen3.5-0.8B) | 39.5<sup>L</sup> | 12.6<sup>L</sup> | 12.7<sup>L</sup> | 0.1<sup>L</sup> |
| Clef-flash 9.5B | 50.7<sup>P</sup> | 12.5<sup>P</sup> | 6.2<sup>P</sup> | 3.0<sup>P</sup> |
| Clef 27B | 60.0<sup>P</sup> | 24.9<sup>P</sup> | 12.8<sup>P</sup> | 14.5<sup>P</sup> |
| CLM-v0.1-8B | 40.0<sup>L</sup> | 1.3<sup>L</sup> | 0.5<sup>L</sup> | 0.2<sup>L</sup> |
| Decider-0.8B | 41.1<sup>L</sup> | 2.5<sup>L</sup> | 2.4<sup>L</sup> | 0.2<sup>L</sup> |
| Decision 2.0 Nox 4B | 52.0<sup>P</sup> | 16.4<sup>P</sup> | 7.8<sup>P</sup> | 1.8<sup>P</sup> |
| Decision 2.0 Lux 9B | 54.1<sup>P</sup> | 19.6<sup>P</sup> | 11.1<sup>P</sup> | 5.1<sup>P</sup> |
| Decision 2.0 Vega 27B | 73.7<sup>P</sup> | 51.4<sup>P</sup> | 33.3<sup>P</sup> | 48.4<sup>P</sup> |
| Elephant 1 | 68.0<sup>O</sup> | 41.5<sup>O</sup> | 24.8<sup>O</sup> | 30.9<sup>O</sup> |
| GLiDE | 84.6<sup>L</sup> | 72.0<sup>L</sup> | 59.2<sup>L</sup> | 76.8<sup>L</sup> |
| Lightning 4B | 55.4<sup>P</sup> | 19.7<sup>P</sup> | 10.3<sup>P</sup> | 5.9<sup>P</sup> |
| Intern-Decision 4B | 48.0<sup>P</sup><sup>*</sup> | 9.8<sup>P</sup><sup>*</sup> | 5.0<sup>P</sup><sup>*</sup> | 3.2<sup>P</sup><sup>*</sup> |
| JEV 27B | 70.3<sup>P</sup> | 44.2<sup>P</sup> | 27.0<sup>P</sup> | 34.8<sup>P</sup> |
| Jeva-4B | 45.5<sup>L</sup> | 9.7<sup>L</sup> | 5.7<sup>L</sup> | 1.9<sup>L</sup> |
| Joey 1 | 45.0<sup>O</sup> | 7.6<sup>O</sup> | 5.5<sup>O</sup> | 0.6<sup>O</sup> |
| Kev-0.8B | 40.8<sup>L</sup> | 4.3<sup>L</sup> | 4.5<sup>L</sup> | 0.2<sup>L</sup> |
| Kev 4B | 48.4<sup>O</sup> | 10.4<sup>O</sup> | 4.8<sup>O</sup> | 1.1<sup>O</sup> |
| Kev 27B | 70.6<sup>P</sup> | 44.2<sup>P</sup> | 26.5<sup>P</sup> | 35.2<sup>P</sup> |
| LaKun-0.7B | 39.7<sup>L</sup> | 9.9<sup>L</sup> | 9.6<sup>L</sup> | 0.1<sup>L</sup> |
| Laya 421M | 40.3<sup>L</sup> | 2.0<sup>L</sup> | 2.2<sup>L</sup> | 0.1<sup>L</sup> |
| Laya 421M (multilingual) | 40.1<sup>L</sup> | 0.8<sup>L</sup> | 0.5<sup>L</sup> | 0.1<sup>L</sup> |
| Laya 421M (typed decisions) | 39.4<sup>L</sup> | 1.2<sup>L</sup> | 0.7<sup>L</sup> | 0.1<sup>L</sup> |
| Liquid d1.2 | 77.2<sup>O</sup> | 56.7<sup>O</sup> | 40.2<sup>O</sup> | 55.4<sup>O</sup> |
| NanoJev-0.6B | 39.5<sup>L</sup> | 0.3<sup>L</sup> | 0.2<sup>L</sup> | 0.1<sup>L</sup> |
| NEV-0.8B | 39.7<sup>L</sup> | 2.6<sup>L</sup> | 3.0<sup>L</sup> | 0.2<sup>L</sup> |
| Pplx Flash v1.2 4B | 62.1<sup>O</sup> | 31.5<sup>O</sup> | 16.1<sup>O</sup> | 14.0<sup>O</sup> |
| Pplx v1.2 27B | 84.0<sup>O</sup> | 71.3<sup>O</sup> | 58.7<sup>O</sup> | 74.4<sup>O</sup> |
| Pplx v1.3 | 84.1<sup>O</sup> | 71.7<sup>O</sup> | 58.1<sup>O</sup> | 75.6<sup>O</sup> |
| QEV-0.8B (native order) | 40.3<sup>L</sup> | 3.7<sup>L</sup> | 2.5<sup>L</sup> | 0.2<sup>L</sup> |
| QEV-0.8B (forced order) | 41.1<sup>L</sup> | 4.4<sup>L</sup> | 3.3<sup>L</sup> | 0.2<sup>L</sup> |
| Sieve v3 31B | 84.9<sup>L</sup> | 71.7<sup>L</sup> | 55.2<sup>L</sup> | 75.1<sup>L</sup> |
| Span-02 | 58.3<sup>O</sup> | 22.7<sup>O</sup> | 9.5<sup>O</sup> | 12.0<sup>O</sup> |
| StartLux 27B Instant | 86.4<sup>P</sup> | 75.4<sup>P</sup> | 65.3<sup>P</sup> | 79.6<sup>P</sup> |
| StartLux 27B AutoThink | **94.0**<sup>P</sup> | **86.9**<sup>P</sup> | **82.2**<sup>P</sup> | **93.8**<sup>P</sup> |
| Tev1-0.8B (experimental) | 41.2<sup>L</sup> | 3.9<sup>L</sup> | 2.3<sup>L</sup> | 0.0<sup>L</sup> |
| Valen-0.8B | 41.6<sup>L</sup> | 3.3<sup>L</sup> | 2.6<sup>L</sup> | 0.3<sup>L</sup> |
| **LLM baselines** |  |  |  |  |
| GPT-6 Luna | 56.3<sup>O</sup> | 22.9<sup>O</sup> | 12.7<sup>O</sup> | 0.0<sup>O</sup> |
| GPT-6 Sol | 85.1<sup>O</sup> | 71.0<sup>O</sup> | 51.8<sup>O</sup> | 30.0<sup>O</sup> |
| Qwen3.5-0.8B-Base | 39.7<sup>L</sup> | 11.8<sup>L</sup> | 11.9<sup>L</sup> | 0.1<sup>L</sup> |
| Qwen3.5-4B-Base | 40.4<sup>L</sup> | 7.8<sup>L</sup> | 6.6<sup>L</sup> | 0.6<sup>L</sup> |
| Qwen3.8 27B | 53.6<sup>P</sup> | 12.9<sup>P</sup> | 3.2<sup>P</sup> | 12.1<sup>P</sup> |

<a id="system1-arena"></a>

## System1-Arena — Static

The overall panel and all 13 category scores are preserved. Accuracy is higher-is-better; Brier and median latency are lower-is-better.

| Model / configuration | Accuracy ↑ | Brier ↓ | p50 ms ↓ |
| :--- | :---: | :---: | :---: |
| **Decision APIs** |  |  |  |
| gpt-6-luna-decisions | 68.6<sup>P</sup> | 0.424<sup>P</sup> | 140<sup>P</sup> |
| Groundhog 1 | 73.8<sup>O</sup> | 0.322<sup>O</sup> | 645<sup>O</sup> |
| Jev 1.13 | 72.6<sup>P</sup> | 0.349<sup>P</sup> | 321<sup>P</sup> |
| Jev 1.14 | 73.5<sup>O</sup> | 0.336<sup>O</sup> | 361<sup>O</sup> |
| Microsoft Decision-1 | 70.9<sup>P</sup> | 0.369<sup>P</sup> | 304<sup>P</sup> |
| **Open decision models** |  |  |  |
| AnyJev raw (Qwen3.5-0.8B) | 39.7<sup>L</sup><sup>*</sup> | 0.664<sup>L</sup> | 612<sup>L</sup> |
| Clef-flash 9.5B | 67.9<sup>O</sup> | 0.409<sup>O</sup> | 504<sup>O</sup> |
| Clef 27B | 71.6<sup>O</sup> | 0.363<sup>O</sup> | 694<sup>O</sup> |
| CLM-v0.1-8B | 41.9<sup>L</sup> | 0.792<sup>L</sup> | 234<sup>L</sup> |
| Decider-0.8B | 55.3<sup>L</sup> | 0.534<sup>L</sup> | 789<sup>L</sup> |
| Decision 2.0 Nox 4B | 65.1<sup>P</sup> | 0.414<sup>P</sup> | 114<sup>P</sup> |
| Decision 2.0 Lux 9B | 67.0<sup>P</sup> | 0.397<sup>P</sup> | **104**<sup>P</sup> |
| Decision 2.0 Vega 27B | 73.0<sup>P</sup> | 0.343<sup>P</sup> | 228<sup>P</sup> |
| Elephant 1 | 72.1<sup>O</sup> | 0.341<sup>O</sup> | 838<sup>O</sup> |
| Intern-Decision 4B | 63.2<sup>L</sup><sup>*</sup> | 0.434<sup>L</sup> | 1929<sup>L</sup> |
| JEV 27B | 72.8<sup>L</sup> | 0.350<sup>L</sup> | 734<sup>L</sup> |
| Jeva-4B | 56.2<sup>L</sup><sup>*</sup> | 0.536<sup>L</sup> | 707<sup>L</sup> |
| Joey 1 | 60.8<sup>O</sup> | 0.455<sup>O</sup> | 800<sup>O</sup> |
| Kev-0.8B | 50.9<sup>L</sup> | 0.553<sup>L</sup> | 2071<sup>L</sup> |
| Kev 4B | 63.9<sup>O</sup> | 0.429<sup>O</sup> | 3243<sup>O</sup> |
| LaKun-0.7B | 37.4<sup>L</sup><sup>*</sup> | 0.665<sup>L</sup> | 110<sup>L</sup> |
| Laya 421M | 44.5<sup>P</sup> | 0.660<sup>P</sup> | 136<sup>P</sup> |
| Laya 421M (multilingual) | 42.2<sup>L</sup> | 0.779<sup>L</sup> | 279<sup>L</sup> |
| Laya 421M (typed decisions) | 45.7<sup>L</sup> | 0.603<sup>L</sup> | 445<sup>L</sup> |
| Liquid d1.2 | 74.9<sup>O</sup> | **0.302**<sup>O</sup> | 885<sup>O</sup> |
| NanoJev-0.6B | 34.1<sup>L</sup><sup>*</sup> | 0.721<sup>L</sup> | 195<sup>L</sup> |
| NEV-0.8B | 49.5<sup>L</sup> | 0.615<sup>L</sup> | 1499<sup>L</sup> |
| Pplx Flash v1.2 4B | 70.7<sup>O</sup> | 0.368<sup>O</sup> | 435<sup>O</sup> |
| Pplx v1.2 27B | 75.5<sup>O</sup> | **0.302**<sup>O</sup> | 514<sup>O</sup> |
| Pplx v1.3 | **75.9**<sup>O</sup> | 0.307<sup>O</sup> | 719<sup>O</sup> |
| QEV-0.8B (native order) | 48.6<sup>L</sup><sup>*</sup> | 0.581<sup>L</sup> | 1404<sup>L</sup> |
| QEV-0.8B (forced order) | 48.8<sup>L</sup><sup>*</sup> | 0.581<sup>L</sup> | 489<sup>L</sup> |
| Span-02 | 71.2<sup>O</sup> | 0.400<sup>O</sup> | 911<sup>O</sup> |
| Tev1-0.8B (experimental) | 47.5<sup>L</sup><sup>*</sup> | 0.946<sup>L</sup> | 1164<sup>L</sup> |
| Valen-0.8B | 56.2<sup>L</sup> | 0.558<sup>L</sup> | 435<sup>L</sup> |
| **LLM baselines** |  |  |  |
| GPT-6 Luna | 71.2<sup>P</sup> | 0.461<sup>P</sup> | 1276<sup>P</sup> |
| Qwen3.5-0.8B-Base | 36.5<sup>L</sup><sup>*</sup> | 0.781<sup>L</sup> | 499<sup>L</sup> |
| Qwen3.5-4B-Base | 51.0<sup>L</sup><sup>*</sup> | 0.572<sup>L</sup> | 626<sup>L</sup> |
| Qwen3.8 27B | 70.2<sup>P</sup> | 0.391<sup>P</sup> | 105<sup>P</sup> |

<details>
<summary><b>Category detail: classification, knowledge, social, professional, retrieval, structured, and code</b></summary>

| Model / configuration | Class. ↑ | Know. ↑ | Social ↑ | Prof. ↑ | Retrieval ↑ | Struct. ↑ | Code ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Decision APIs** |  |  |  |  |  |  |  |
| gpt-6-luna-decisions | 69.8<sup>P</sup> | 74.5<sup>P</sup> | 38.3<sup>P</sup> | 69.1<sup>P</sup> | 73.2<sup>P</sup> | 76.0<sup>P</sup> | 66.0<sup>P</sup> |
| Groundhog 1 | 75.5<sup>O</sup> | 81.2<sup>O</sup> | 69.9<sup>O</sup> | 72.5<sup>O</sup> | 78.5<sup>O</sup> | 81.2<sup>O</sup> | 69.2<sup>O</sup> |
| Jev 1.13 | 73.0<sup>P</sup> | 81.9<sup>P</sup> | 69.7<sup>P</sup> | 70.6<sup>P</sup> | 77.0<sup>P</sup> | 78.7<sup>P</sup> | 65.9<sup>P</sup> |
| Jev 1.14 | 73.8<sup>O</sup> | 82.5<sup>O</sup> | 70.9<sup>O</sup> | 71.6<sup>O</sup> | **78.8**<sup>O</sup> | 79.3<sup>O</sup> | 67.1<sup>O</sup> |
| Microsoft Decision-1 | 72.9<sup>P</sup> | 80.5<sup>P</sup> | 60.5<sup>P</sup> | 67.6<sup>P</sup> | 75.9<sup>P</sup> | 78.9<sup>P</sup> | 64.5<sup>P</sup> |
| **Open decision models** |  |  |  |  |  |  |  |
| AnyJev raw (Qwen3.5-0.8B) | 36.6<sup>L</sup><sup>*</sup> | 43.4<sup>L</sup> | 39.2<sup>L</sup> | 26.8<sup>L</sup><sup>*</sup> | 38.4<sup>L</sup> | 43.6<sup>L</sup><sup>*</sup> | 40.5<sup>L</sup><sup>*</sup> |
| Clef-flash 9.5B | 72.9<sup>O</sup> | 74.3<sup>O</sup> | 65.8<sup>O</sup> | 68.3<sup>O</sup> | 72.4<sup>O</sup> | 70.3<sup>O</sup> | 63.0<sup>O</sup> |
| Clef 27B | 74.7<sup>O</sup> | 77.1<sup>O</sup> | 62.1<sup>O</sup> | 71.6<sup>O</sup> | 75.7<sup>O</sup> | 79.9<sup>O</sup> | 66.2<sup>O</sup> |
| CLM-v0.1-8B | 31.9<sup>L</sup> | 52.4<sup>L</sup> | 22.3<sup>L</sup> | 28.2<sup>L</sup> | 47.1<sup>L</sup> | 44.8<sup>L</sup> | 38.7<sup>L</sup> |
| Decider-0.8B | 63.6<sup>L</sup> | 57.8<sup>L</sup> | 35.7<sup>L</sup> | 54.5<sup>L</sup> | 60.9<sup>L</sup> | 57.1<sup>L</sup> | 48.7<sup>L</sup> |
| Decision 2.0 Nox 4B | 67.3<sup>P</sup> | 73.6<sup>P</sup> | 58.6<sup>P</sup> | 62.2<sup>P</sup> | 72.8<sup>P</sup> | 69.4<sup>P</sup> | 58.8<sup>P</sup> |
| Decision 2.0 Lux 9B | 69.3<sup>P</sup> | 76.2<sup>P</sup> | 61.0<sup>P</sup> | 65.1<sup>P</sup> | 74.7<sup>P</sup> | 72.0<sup>P</sup> | 62.0<sup>P</sup> |
| Decision 2.0 Vega 27B | 75.1<sup>P</sup> | 80.0<sup>P</sup> | 68.0<sup>P</sup> | 70.0<sup>P</sup> | 76.7<sup>P</sup> | 83.0<sup>P</sup> | 68.9<sup>P</sup> |
| Elephant 1 | 75.2<sup>O</sup> | 80.7<sup>O</sup> | 64.4<sup>O</sup> | 71.6<sup>O</sup> | 76.5<sup>O</sup> | 77.9<sup>O</sup> | 65.9<sup>O</sup> |
| Intern-Decision 4B | 55.4<sup>L</sup><sup>*</sup> | 70.4<sup>L</sup><sup>*</sup> | 58.5<sup>L</sup> | 61.3<sup>L</sup><sup>*</sup> | 71.9<sup>L</sup> | 59.6<sup>L</sup><sup>*</sup> | 57.6<sup>L</sup><sup>*</sup> |
| JEV 27B | 76.4<sup>L</sup> | 79.1<sup>L</sup> | 66.4<sup>L</sup> | 69.6<sup>L</sup> | 77.4<sup>L</sup> | 81.6<sup>L</sup> | 67.7<sup>L</sup> |
| Jeva-4B | 61.2<sup>L</sup> | 60.9<sup>L</sup> | 35.2<sup>L</sup> | 55.8<sup>L</sup> | 61.1<sup>L</sup> | 61.8<sup>L</sup><sup>*</sup> | 51.6<sup>L</sup><sup>*</sup> |
| Joey 1 | 62.7<sup>O</sup> | 69.8<sup>O</sup> | 50.5<sup>O</sup> | 60.0<sup>O</sup> | 63.8<sup>O</sup> | 63.0<sup>O</sup> | 54.7<sup>O</sup> |
| Kev-0.8B | 53.1<sup>L</sup> | 54.8<sup>L</sup> | 33.7<sup>L</sup> | 49.8<sup>L</sup> | 57.6<sup>L</sup> | 54.7<sup>L</sup> | 50.0<sup>L</sup> |
| Kev 4B | 67.3<sup>O</sup> | 71.5<sup>O</sup> | 59.8<sup>O</sup> | 60.6<sup>O</sup> | 70.3<sup>O</sup> | 66.6<sup>O</sup> | 60.1<sup>O</sup> |
| LaKun-0.7B | 32.1<sup>L</sup><sup>*</sup> | 41.9<sup>L</sup> | 35.6<sup>L</sup> | 23.6<sup>L</sup><sup>*</sup> | 36.9<sup>L</sup> | — | — |
| Laya 421M | 47.2<sup>P</sup> | 45.9<sup>P</sup> | 45.4<sup>P</sup> | 38.7<sup>P</sup> | 42.2<sup>P</sup> | 39.6<sup>P</sup> | 44.7<sup>P</sup> |
| Laya 421M (multilingual) | 47.4<sup>L</sup> | 44.1<sup>L</sup> | 33.3<sup>L</sup> | 34.7<sup>L</sup> | 40.4<sup>L</sup> | 42.9<sup>L</sup> | 41.8<sup>L</sup> |
| Laya 421M (typed decisions) | 54.0<sup>L</sup> | 48.1<sup>L</sup> | 43.3<sup>L</sup> | 37.6<sup>L</sup> | 45.3<sup>L</sup> | 41.2<sup>L</sup> | 45.9<sup>L</sup> |
| Liquid d1.2 | 77.1<sup>O</sup> | 83.5<sup>O</sup> | 67.8<sup>O</sup> | 72.2<sup>O</sup> | 77.1<sup>O</sup> | **89.3**<sup>O</sup> | 68.4<sup>O</sup> |
| NanoJev-0.6B | 18.3<sup>L</sup> | 40.3<sup>L</sup><sup>*</sup> | 36.5<sup>L</sup> | 25.7<sup>L</sup> | 37.0<sup>L</sup> | 38.2<sup>L</sup><sup>*</sup> | 37.2<sup>L</sup><sup>*</sup> |
| NEV-0.8B | 52.5<sup>L</sup> | 51.9<sup>L</sup> | 32.5<sup>L</sup> | 46.0<sup>L</sup> | 55.6<sup>L</sup> | 53.2<sup>L</sup> | 45.4<sup>L</sup> |
| Pplx Flash v1.2 4B | 75.5<sup>O</sup> | 79.2<sup>O</sup> | 67.2<sup>O</sup> | 68.7<sup>O</sup> | 73.6<sup>O</sup> | 79.3<sup>O</sup> | 64.1<sup>O</sup> |
| Pplx v1.2 27B | **78.4**<sup>O</sup> | **84.2**<sup>O</sup> | **73.4**<sup>O</sup> | 73.8<sup>O</sup> | 77.2<sup>O</sup> | 87.0<sup>O</sup> | 70.1<sup>O</sup> |
| Pplx v1.3 | **78.4**<sup>O</sup> | 83.9<sup>O</sup> | 70.1<sup>O</sup> | **74.6**<sup>O</sup> | 77.2<sup>O</sup> | 86.7<sup>O</sup> | **71.0**<sup>O</sup> |
| QEV-0.8B (native order) | 40.5<sup>L</sup><sup>*</sup> | 57.1<sup>L</sup><sup>*</sup> | 38.9<sup>L</sup> | 38.5<sup>L</sup><sup>*</sup> | 54.6<sup>L</sup> | — | — |
| QEV-0.8B (forced order) | 40.7<sup>L</sup><sup>*</sup> | 57.1<sup>L</sup><sup>*</sup> | 46.3<sup>L</sup> | 37.3<sup>L</sup><sup>*</sup> | 54.7<sup>L</sup> | — | — |
| Sieve v3 31B | — | 86.2<sup>L</sup> | — | — | — | — | — |
| Span-02 | 71.8<sup>O</sup> | 79.2<sup>O</sup> | 69.7<sup>O</sup> | 69.1<sup>O</sup> | 77.2<sup>O</sup> | 78.4<sup>O</sup> | 66.2<sup>O</sup> |
| Tev1-0.8B (experimental) | 36.5<sup>L</sup><sup>*</sup> | 55.1<sup>L</sup> | 26.9<sup>L</sup> | 40.0<sup>L</sup><sup>*</sup> | 57.6<sup>L</sup> | 51.8<sup>L</sup><sup>*</sup> | 48.4<sup>L</sup><sup>*</sup> |
| Valen-0.8B | 60.1<sup>L</sup> | 59.1<sup>L</sup> | 51.9<sup>L</sup> | 53.8<sup>L</sup> | 60.6<sup>L</sup> | 58.1<sup>L</sup> | 51.0<sup>L</sup> |
| **LLM baselines** |  |  |  |  |  |  |  |
| GPT-6 Luna | 72.4<sup>P</sup> | 75.3<sup>P</sup> | 69.0<sup>P</sup> | 71.3<sup>P</sup> | 75.2<sup>P</sup> | 77.3<sup>P</sup> | 66.4<sup>P</sup> |
| Qwen3.5-0.8B-Base | 26.2<sup>L</sup><sup>*</sup> | 40.8<sup>L</sup> | 33.6<sup>L</sup> | 22.1<sup>L</sup><sup>*</sup> | 38.2<sup>L</sup> | 38.9<sup>L</sup> | 39.0<sup>L</sup> |
| Qwen3.5-4B-Base | 39.3<sup>L</sup><sup>*</sup> | 58.0<sup>L</sup> | 39.9<sup>L</sup> | 41.6<sup>L</sup><sup>*</sup> | 58.4<sup>L</sup> | 57.8<sup>L</sup> | 50.4<sup>L</sup> |
| Qwen3.8 27B | 71.9<sup>P</sup> | 75.5<sup>P</sup> | 60.7<sup>P</sup> | 69.8<sup>P</sup> | 74.0<sup>P</sup> | 72.5<sup>P</sup> | 65.1<sup>P</sup> |

</details>

<details>
<summary><b>Category detail: forecasting, dialogue, batch, judging, safety, and routing</b></summary>

| Model / configuration | Forecast ↑ | Dialogue ↑ | Batch ↑ | Judging ↑ | Safety ↑ | Routing ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Decision APIs** |  |  |  |  |  |  |
| gpt-6-luna-decisions | 48.3<sup>P</sup> | 70.6<sup>P</sup> | 72.2<sup>P</sup> | 67.3<sup>P</sup> | 81.0<sup>P</sup> | 65.0<sup>P</sup> |
| Groundhog 1 | **51.8**<sup>O</sup> | 71.5<sup>O</sup> | 74.7<sup>O</sup> | 69.8<sup>O</sup> | 84.0<sup>O</sup> | 67.2<sup>O</sup> |
| Jev 1.13 | 44.1<sup>P</sup> | 73.2<sup>P</sup> | 75.3<sup>P</sup> | 68.4<sup>P</sup> | 86.7<sup>P</sup> | 64.5<sup>P</sup> |
| Jev 1.14 | 48.2<sup>O</sup> | 73.5<sup>O</sup> | 75.3<sup>O</sup> | 69.0<sup>O</sup> | 87.4<sup>O</sup> | 65.2<sup>O</sup> |
| Microsoft Decision-1 | 40.7<sup>P</sup> | 71.9<sup>P</sup> | 73.5<sup>P</sup> | 68.5<sup>P</sup> | 82.9<sup>P</sup> | 63.8<sup>P</sup> |
| **Open decision models** |  |  |  |  |  |  |
| AnyJev raw (Qwen3.5-0.8B) | 34.0<sup>L</sup> | 42.7<sup>L</sup> | 32.5<sup>L</sup><sup>*</sup> | 36.3<sup>L</sup> | 59.3<sup>L</sup> | 43.5<sup>L</sup> |
| Clef-flash 9.5B | 41.7<sup>O</sup> | 68.1<sup>O</sup> | 75.7<sup>O</sup> | 63.3<sup>O</sup> | 77.1<sup>O</sup> | 57.5<sup>O</sup> |
| Clef 27B | 46.3<sup>O</sup> | 71.7<sup>O</sup> | 75.9<sup>O</sup> | 67.5<sup>O</sup> | 84.9<sup>O</sup> | 64.4<sup>O</sup> |
| CLM-v0.1-8B | 34.1<sup>L</sup> | 40.3<sup>L</sup> | 44.1<sup>L</sup> | 45.4<sup>L</sup> | 61.6<sup>L</sup> | 46.1<sup>L</sup> |
| Decider-0.8B | 39.3<sup>L</sup> | 53.7<sup>L</sup> | 69.3<sup>L</sup> | 52.6<sup>L</sup> | 64.4<sup>L</sup> | 51.2<sup>L</sup> |
| Decision 2.0 Nox 4B | 40.1<sup>P</sup> | 70.7<sup>P</sup> | 74.4<sup>P</sup> | 58.3<sup>P</sup> | 73.8<sup>P</sup> | 59.0<sup>P</sup> |
| Decision 2.0 Lux 9B | 39.8<sup>P</sup> | 70.7<sup>P</sup> | 75.0<sup>P</sup> | 60.6<sup>P</sup> | 75.5<sup>P</sup> | 58.4<sup>P</sup> |
| Decision 2.0 Vega 27B | 43.8<sup>P</sup> | 73.5<sup>P</sup> | **77.1**<sup>P</sup> | 68.4<sup>P</sup> | 85.1<sup>P</sup> | 66.5<sup>P</sup> |
| Elephant 1 | 47.6<sup>O</sup> | 70.3<sup>O</sup> | 74.5<sup>O</sup> | 67.9<sup>O</sup> | 83.3<sup>O</sup> | 65.4<sup>O</sup> |
| Intern-Decision 4B | 42.1<sup>L</sup> | 69.6<sup>L</sup> | 72.7<sup>L</sup> | 61.9<sup>L</sup><sup>*</sup> | 78.3<sup>L</sup> | 58.6<sup>L</sup> |
| JEV 27B | 48.0<sup>L</sup> | 73.0<sup>L</sup> | 75.1<sup>L</sup> | 67.4<sup>L</sup> | 85.6<sup>L</sup> | 67.7<sup>L</sup> |
| Jeva-4B | 36.7<sup>L</sup> | 56.6<sup>L</sup> | 62.5<sup>L</sup> | 54.6<sup>L</sup><sup>*</sup> | 70.5<sup>L</sup> | 46.7<sup>L</sup> |
| Joey 1 | 44.7<sup>O</sup> | 64.0<sup>O</sup> | 70.7<sup>O</sup> | 56.1<sup>O</sup> | 72.8<sup>O</sup> | 49.8<sup>O</sup> |
| Kev-0.8B | 34.6<sup>L</sup> | 50.9<sup>L</sup> | 63.5<sup>L</sup> | — | — | 43.6<sup>L</sup> |
| Kev 4B | 45.0<sup>O</sup> | 63.7<sup>O</sup> | 73.6<sup>O</sup> | 57.6<sup>O</sup> | 70.8<sup>O</sup> | 57.5<sup>O</sup> |
| LaKun-0.7B | 24.9<sup>L</sup> | 39.8<sup>L</sup> | — | — | 54.9<sup>L</sup> | 39.7<sup>L</sup> |
| Laya 421M | 25.4<sup>P</sup> | 47.7<sup>P</sup> | 52.3<sup>P</sup> | 41.7<sup>P</sup> | 60.9<sup>P</sup> | 42.4<sup>P</sup> |
| Laya 421M (multilingual) | 31.0<sup>L</sup> | 41.3<sup>L</sup> | 50.4<sup>L</sup> | 43.4<sup>L</sup> | 53.1<sup>L</sup> | 37.7<sup>L</sup> |
| Laya 421M (typed decisions) | 30.6<sup>L</sup> | 44.4<sup>L</sup> | 54.3<sup>L</sup> | 45.6<sup>L</sup> | 59.2<sup>L</sup> | 36.4<sup>L</sup> |
| Liquid d1.2 | 48.0<sup>O</sup> | 72.9<sup>O</sup> | 76.1<sup>O</sup> | 72.0<sup>O</sup> | 86.4<sup>O</sup> | 67.0<sup>O</sup> |
| NanoJev-0.6B | 30.7<sup>L</sup> | 39.2<sup>L</sup> | 26.9<sup>L</sup> | 44.6<sup>L</sup><sup>*</sup> | 37.3<sup>L</sup> | 30.1<sup>L</sup> |
| NEV-0.8B | 34.3<sup>L</sup> | 50.8<sup>L</sup> | 62.9<sup>L</sup> | — | — | 43.8<sup>L</sup> |
| Pplx Flash v1.2 4B | 45.0<sup>O</sup> | 71.6<sup>O</sup> | 73.1<sup>O</sup> | 65.1<sup>O</sup> | 80.6<sup>O</sup> | 62.5<sup>O</sup> |
| Pplx v1.2 27B | 47.7<sup>O</sup> | 74.3<sup>O</sup> | 75.1<sup>O</sup> | 70.3<sup>O</sup> | 86.8<sup>O</sup> | 67.1<sup>O</sup> |
| Pplx v1.3 | 49.2<sup>O</sup> | **74.9**<sup>O</sup> | 73.8<sup>O</sup> | **71.3**<sup>O</sup> | **88.4**<sup>O</sup> | **68.8**<sup>O</sup> |
| QEV-0.8B (native order) | 38.8<sup>L</sup> | 50.6<sup>L</sup> | — | — | — | 51.5<sup>L</sup> |
| QEV-0.8B (forced order) | 39.1<sup>L</sup> | 51.2<sup>L</sup> | — | — | — | 51.2<sup>L</sup> |
| Sieve v3 31B | — | 75.1<sup>L</sup> | 76.4<sup>L</sup> | — | — | 69.2<sup>L</sup> |
| Span-02 | 50.5<sup>O</sup> | 69.8<sup>O</sup> | 72.9<sup>O</sup> | 67.1<sup>O</sup> | 81.7<sup>O</sup> | 62.2<sup>O</sup> |
| Tev1-0.8B (experimental) | 34.4<sup>L</sup> | 54.0<sup>L</sup> | 47.7<sup>L</sup><sup>*</sup> | — | — | 43.9<sup>L</sup><sup>*</sup> |
| Valen-0.8B | 38.2<sup>L</sup> | 60.3<sup>L</sup> | 67.3<sup>L</sup> | 54.6<sup>L</sup> | 62.6<sup>L</sup> | 48.9<sup>L</sup> |
| **LLM baselines** |  |  |  |  |  |  |
| GPT-6 Luna | 49.2<sup>P</sup> | 71.9<sup>P</sup> | 73.1<sup>P</sup> | 67.1<sup>P</sup> | 86.5<sup>P</sup> | 62.2<sup>P</sup> |
| Qwen3.5-0.8B-Base | 36.9<sup>L</sup> | 39.9<sup>L</sup> | 31.0<sup>L</sup> | 33.0<sup>L</sup> | 57.0<sup>L</sup> | 45.7<sup>L</sup> |
| Qwen3.5-4B-Base | 40.5<sup>L</sup> | 57.0<sup>L</sup> | 65.6<sup>L</sup> | 52.3<sup>L</sup> | 62.3<sup>L</sup> | 47.8<sup>L</sup> |
| Qwen3.8 27B | 40.1<sup>P</sup> | 69.7<sup>P</sup> | 74.6<sup>P</sup> | 67.9<sup>P</sup> | 86.3<sup>P</sup> | 66.4<sup>P</sup> |

</details>

<a id="so-arena"></a>

## SO-Arena

Overall performance, reliability R, order stability, null recognition, and mean latency are shown first. All 11 capability domains follow. Higher is better except latency.

| Model / configuration | Overall ↑ | R ↑ | Order ↑ | Null ↑ | Mean ms ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Decision APIs** |  |  |  |  |  |
| Gemini Decision-1 | 61.3<sup>P</sup> | 75.0<sup>P</sup> | 86.3<sup>P</sup> | 65.2<sup>P</sup> | 608<sup>P</sup> |
| gpt-6-luna-decisions | 53.6<sup>P</sup> | 61.1<sup>P</sup> | 67.8<sup>P</sup> | 55.0<sup>P</sup> | 302<sup>P</sup> |
| Groundhog 1 | 63.7<sup>O</sup> | — | — | — | — |
| Jev 1.13 | 62.1<sup>O</sup> | — | — | — | — |
| Jev 1.14 | 60.4<sup>P</sup> | **83.5**<sup>P</sup> | 89.4<sup>P</sup> | **77.9**<sup>P</sup> | 249<sup>P</sup> |
| Microsoft Decision-1 | 58.9<sup>O</sup> | — | — | — | — |
| **Open decision models** |  |  |  |  |  |
| AnyJev raw (Qwen3.5-0.8B) | — | — | — | 14.2<sup>L</sup> | — |
| Clef-flash 9.5B | 51.6<sup>P</sup> | 71.0<sup>P</sup> | 85.3<sup>P</sup> | 59.1<sup>P</sup> | 54<sup>P</sup> |
| Clef 27B | 56.9<sup>P</sup> | 73.2<sup>P</sup> | 84.8<sup>P</sup> | 63.2<sup>P</sup> | 108<sup>P</sup> |
| CLM-v0.1-8B | — | — | — | 58.4<sup>L</sup> | — |
| Decider-0.8B | 37.8<sup>L</sup> | 24.6<sup>L</sup> | 67.3<sup>L</sup> | 9.0<sup>L</sup> | — |
| Decision 2.0 Nox 4B | 46.5<sup>L</sup> | 63.3<sup>L</sup> | 82.3<sup>L</sup> | 48.6<sup>L</sup> | — |
| Decision 2.0 Lux 9B | 49.0<sup>L</sup> | 65.5<sup>L</sup> | 83.3<sup>L</sup> | 51.4<sup>L</sup> | — |
| Decision 2.0 Vega 27B | 59.7<sup>L</sup> | 76.4<sup>L</sup> | 88.1<sup>L</sup> | 66.3<sup>L</sup> | — |
| Elephant 1 | 61.4<sup>O</sup> | 49.7<sup>L</sup> | 92.9<sup>L</sup> | 26.6<sup>L</sup> | — |
| GLiDE | 70.2<sup>P</sup> | 77.6<sup>P</sup> | **94.2**<sup>P</sup> | 63.8<sup>P</sup> | 113<sup>P</sup> |
| Lightning 4B | 54.9<sup>P</sup> | 60.9<sup>P</sup> | 89.0<sup>P</sup> | 41.7<sup>P</sup> | 27<sup>P</sup> |
| Intern-Decision 4B | — | 45.5<sup>L</sup> | 63.1<sup>L</sup> | 32.8<sup>L</sup> | — |
| JEV 27B | 54.7<sup>L</sup> | 73.7<sup>L</sup> | 83.7<sup>L</sup> | 65.0<sup>L</sup> | — |
| Jeva-4B | — | — | 70.8<sup>L</sup> | — | — |
| Joey 1 | 44.0<sup>O</sup> | 29.9<sup>L</sup> | 85.8<sup>L</sup> | 10.4<sup>L</sup> | — |
| Kev-0.8B | 34.6<sup>L</sup> | 30.9<sup>L</sup> | 57.1<sup>L</sup> | 16.8<sup>L</sup> | — |
| Kev 4B | 46.1<sup>P</sup> | 60.3<sup>P</sup> | 72.3<sup>P</sup> | 50.4<sup>P</sup> | 25<sup>P</sup> |
| Kev 27B | 61.4<sup>P</sup> | 80.8<sup>P</sup> | 85.4<sup>P</sup> | 76.4<sup>P</sup> | 90<sup>P</sup> |
| Laya 421M | 30.9<sup>P</sup> | 7.0<sup>P</sup> | 35.4<sup>P</sup> | 1.4<sup>P</sup> | **6**<sup>P</sup> |
| Laya 421M (multilingual) | — | — | — | 5.2<sup>L</sup> | — |
| Laya 421M (typed decisions) | — | — | — | 3.2<sup>L</sup> | — |
| Liquid d1.2 | 61.0<sup>O</sup> | — | — | — | — |
| NanoJev-0.6B | — | 12.4<sup>L</sup> | 49.9<sup>L</sup> | 3.1<sup>L</sup> | — |
| NEV-0.8B | 29.6<sup>L</sup> | 24.3<sup>L</sup> | 54.8<sup>L</sup> | 10.8<sup>L</sup> | — |
| Pplx Flash v1.2 4B | 52.0<sup>P</sup> | 67.9<sup>P</sup> | 90.8<sup>P</sup> | 50.8<sup>P</sup> | 40<sup>P</sup> |
| Pplx v1.2 27B | 66.7<sup>P</sup> | 75.3<sup>P</sup> | 92.4<sup>P</sup> | 61.3<sup>P</sup> | 153<sup>P</sup> |
| Pplx v1.3 | 71.2<sup>O</sup> | 76.7<sup>L</sup> | 93.6<sup>L</sup> | 62.8<sup>L</sup> | — |
| QEV-0.8B (native order) | — | — | — | 5.5<sup>L</sup> | — |
| QEV-0.8B (forced order) | — | — | — | 5.5<sup>L</sup> | — |
| Sieve v3 31B | 67.7<sup>P</sup> | 81.3<sup>P</sup> | 93.5<sup>P</sup> | 70.7<sup>P</sup> | 265<sup>P</sup> |
| Span-02 | 58.8<sup>O</sup> | — | — | — | — |
| StartLux v1.1 4B Instant | 59.0<sup>P</sup> | 78.9<sup>P</sup> | 89.0<sup>P</sup> | 69.9<sup>P</sup> | 35<sup>P</sup> |
| Valen-0.8B | 37.7<sup>L</sup> | 31.0<sup>L</sup> | 63.5<sup>L</sup> | 15.2<sup>L</sup> | — |
| **LLM baselines** |  |  |  |  |  |
| GPT-6 Sol | **82.3**<sup>P</sup> | — | — | — | 2836<sup>P</sup> |
| Qwen3.5-0.8B-Base | — | 0.0<sup>L</sup> | 0.9<sup>L</sup> | -7.6<sup>L</sup> | — |
| Qwen3.5-4B-Base | — | 13.3<sup>L</sup> | 29.6<sup>L</sup> | 6.0<sup>L</sup> | — |
| Qwen3.8 27B | 43.3<sup>L</sup> | 20.3<sup>L</sup> | 35.7<sup>L</sup> | 11.6<sup>L</sup> | — |

<details>
<summary><b>Domain detail: sentiment, intent, math, code, science, and knowledge</b></summary>

| Model / configuration | Sentiment ↑ | Intent ↑ | Math ↑ | Code ↑ | Science ↑ | Knowledge ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Decision APIs** |  |  |  |  |  |  |
| Gemini Decision-1 | 82.3<sup>P</sup> | 49.5<sup>P</sup> | 58.0<sup>P</sup> | 72.9<sup>P</sup> | 61.3<sup>P</sup> | 92.0<sup>P</sup> |
| gpt-6-luna-decisions | 73.8<sup>P</sup> | 57.5<sup>P</sup> | 33.0<sup>P</sup> | 65.7<sup>P</sup> | 46.3<sup>P</sup> | 86.0<sup>P</sup> |
| Groundhog 1 | 82.8<sup>O</sup> | 69.8<sup>O</sup> | 56.0<sup>O</sup> | 62.9<sup>O</sup> | 51.3<sup>O</sup> | 91.5<sup>O</sup> |
| Jev 1.13 | 84.3<sup>O</sup> | 56.4<sup>O</sup> | 56.0<sup>O</sup> | 55.7<sup>O</sup> | 78.8<sup>O</sup> | 92.0<sup>O</sup> |
| Jev 1.14 | 85.5<sup>P</sup> | 56.1<sup>P</sup> | 53.0<sup>P</sup> | 58.6<sup>P</sup> | 71.3<sup>P</sup> | 92.5<sup>P</sup> |
| Microsoft Decision-1 | 81.0<sup>O</sup> | 66.6<sup>O</sup> | 44.0<sup>O</sup> | 52.9<sup>O</sup> | 50.0<sup>O</sup> | 90.0<sup>O</sup> |
| **Open decision models** |  |  |  |  |  |  |
| AnyJev raw (Qwen3.5-0.8B) | — | 0.0<sup>L</sup> | 18.0<sup>L</sup> | 50.0<sup>L</sup> | 25.0<sup>L</sup> | 40.0<sup>L</sup> |
| Clef-flash 9.5B | 83.0<sup>P</sup> | 64.3<sup>P</sup> | 41.0<sup>P</sup> | 41.4<sup>P</sup> | 47.5<sup>P</sup> | **95.5**<sup>P</sup> |
| Clef 27B | 85.0<sup>P</sup> | 63.9<sup>P</sup> | 38.0<sup>P</sup> | 60.0<sup>P</sup> | 51.3<sup>P</sup> | 94.5<sup>P</sup> |
| CLM-v0.1-8B | 30.0<sup>L</sup> | 24.9<sup>L</sup> | 26.0<sup>L</sup> | 51.4<sup>L</sup> | 26.3<sup>L</sup> | 30.5<sup>L</sup> |
| Decider-0.8B | 78.8<sup>L</sup> | 51.7<sup>L</sup> | 31.0<sup>L</sup> | 48.6<sup>L</sup> | 30.0<sup>L</sup> | 64.5<sup>L</sup> |
| Decision 2.0 Nox 4B | 83.0<sup>L</sup> | 53.0<sup>L</sup> | 29.0<sup>L</sup> | 45.7<sup>L</sup> | 35.0<sup>L</sup> | 84.5<sup>L</sup> |
| Decision 2.0 Lux 9B | 80.2<sup>L</sup> | 58.1<sup>L</sup> | 36.0<sup>L</sup> | 42.9<sup>L</sup> | 38.8<sup>L</sup> | 87.0<sup>L</sup> |
| Decision 2.0 Vega 27B | 83.8<sup>L</sup> | 69.7<sup>L</sup> | 36.0<sup>L</sup> | 50.0<sup>L</sup> | 52.5<sup>L</sup> | 91.0<sup>L</sup> |
| Elephant 1 | 82.0<sup>O</sup> | 68.6<sup>O</sup> | 50.0<sup>O</sup> | 61.4<sup>O</sup> | 57.5<sup>O</sup> | 93.5<sup>O</sup> |
| GLiDE | **89.5**<sup>P</sup> | 75.7<sup>P</sup> | 54.0<sup>P</sup> | 57.1<sup>P</sup> | 55.0<sup>P</sup> | 95.0<sup>P</sup> |
| Lightning 4B | 85.3<sup>P</sup> | 63.0<sup>P</sup> | 44.0<sup>P</sup> | 45.7<sup>P</sup> | 43.8<sup>P</sup> | 91.0<sup>P</sup> |
| Intern-Decision 4B | 79.2<sup>L</sup> | 50.5<sup>L</sup> | 20.0<sup>L</sup> | 48.6<sup>L</sup> | 45.0<sup>L</sup> | 80.0<sup>L</sup> |
| JEV 27B | 83.8<sup>L</sup> | 61.2<sup>L</sup> | 50.0<sup>L</sup> | 51.4<sup>L</sup> | 47.5<sup>L</sup> | 91.5<sup>L</sup> |
| Jeva-4B | 73.0<sup>L</sup> | 48.5<sup>L</sup> | 35.0<sup>L</sup> | 54.3<sup>L</sup> | 32.5<sup>L</sup> | 65.5<sup>L</sup> |
| Joey 1 | 75.8<sup>O</sup> | 56.6<sup>O</sup> | 32.0<sup>O</sup> | 50.0<sup>O</sup> | 31.3<sup>O</sup> | 73.5<sup>O</sup> |
| Kev-0.8B | 63.8<sup>L</sup> | 32.0<sup>L</sup> | 22.0<sup>L</sup> | 50.0<sup>L</sup> | 27.5<sup>L</sup> | 51.5<sup>L</sup> |
| Kev 4B | 74.3<sup>P</sup> | 49.9<sup>P</sup> | 29.0<sup>P</sup> | 55.7<sup>P</sup> | 41.3<sup>P</sup> | 82.5<sup>P</sup> |
| Kev 27B | 84.3<sup>P</sup> | 68.1<sup>P</sup> | 48.0<sup>P</sup> | 54.3<sup>P</sup> | 53.8<sup>P</sup> | 92.0<sup>P</sup> |
| LaKun-0.7B | — | 0.4<sup>L</sup> | 20.0<sup>L</sup> | 50.0<sup>L</sup> | 27.5<sup>L</sup> | 26.5<sup>L</sup> |
| Laya 421M | 65.0<sup>P</sup> | 29.7<sup>P</sup> | 22.0<sup>P</sup> | 51.4<sup>P</sup> | 23.8<sup>P</sup> | 43.0<sup>P</sup> |
| Laya 421M (multilingual) | 55.0<sup>L</sup> | 10.6<sup>L</sup> | 33.0<sup>L</sup> | 48.6<sup>L</sup> | 28.7<sup>L</sup> | 28.5<sup>L</sup> |
| Laya 421M (typed decisions) | 65.0<sup>L</sup> | 22.9<sup>L</sup> | 28.0<sup>L</sup> | 50.0<sup>L</sup> | 23.8<sup>L</sup> | 44.0<sup>L</sup> |
| Liquid d1.2 | 87.8<sup>O</sup> | 69.0<sup>O</sup> | 55.0<sup>O</sup> | 58.6<sup>O</sup> | 53.8<sup>O</sup> | 92.0<sup>O</sup> |
| NanoJev-0.6B | 27.5<sup>L</sup> | 7.3<sup>L</sup> | 20.0<sup>L</sup> | 50.0<sup>L</sup> | 22.5<sup>L</sup> | 31.0<sup>L</sup> |
| NEV-0.8B | 59.8<sup>L</sup> | 28.4<sup>L</sup> | 26.0<sup>L</sup> | 50.0<sup>L</sup> | 22.5<sup>L</sup> | 53.5<sup>L</sup> |
| Pplx Flash v1.2 4B | 88.0<sup>P</sup> | 59.4<sup>P</sup> | 34.0<sup>P</sup> | 52.9<sup>P</sup> | 40.0<sup>P</sup> | 91.0<sup>P</sup> |
| Pplx v1.2 27B | 88.8<sup>P</sup> | 69.8<sup>P</sup> | 53.0<sup>P</sup> | 61.4<sup>P</sup> | 52.5<sup>P</sup> | 95.0<sup>P</sup> |
| Pplx v1.3 | 87.5<sup>O</sup> | 80.7<sup>O</sup> | 55.0<sup>O</sup> | 60.0<sup>O</sup> | 60.0<sup>O</sup> | 95.0<sup>O</sup> |
| QEV-0.8B (native order) | — | 38.1<sup>L</sup> | 31.0<sup>L</sup> | 62.9<sup>L</sup> | 31.3<sup>L</sup> | 54.5<sup>L</sup> |
| QEV-0.8B (forced order) | — | 38.1<sup>L</sup> | 31.0<sup>L</sup> | 62.9<sup>L</sup> | 31.3<sup>L</sup> | 54.5<sup>L</sup> |
| Sieve v3 31B | 88.0<sup>P</sup> | 68.0<sup>P</sup> | 60.0<sup>P</sup> | 65.7<sup>P</sup> | 55.0<sup>P</sup> | 93.0<sup>P</sup> |
| Span-02 | 79.8<sup>O</sup> | 64.9<sup>O</sup> | 45.0<sup>O</sup> | 55.7<sup>O</sup> | 46.3<sup>O</sup> | 89.5<sup>O</sup> |
| StartLux v1.1 4B Instant | 87.8<sup>P</sup> | 70.2<sup>P</sup> | 42.0<sup>P</sup> | 55.7<sup>P</sup> | 46.3<sup>P</sup> | 88.5<sup>P</sup> |
| Tev1-0.8B (experimental) | — | 19.6<sup>L</sup> | 32.0<sup>L</sup> | 55.7<sup>L</sup> | 15.0<sup>L</sup> | 54.0<sup>L</sup> |
| Valen-0.8B | 70.8<sup>L</sup> | 52.9<sup>L</sup> | 22.0<sup>L</sup> | 50.0<sup>L</sup> | 23.8<sup>L</sup> | 56.0<sup>L</sup> |
| **LLM baselines** |  |  |  |  |  |  |
| GPT-6 Sol | 87.8<sup>P</sup> | **82.3**<sup>P</sup> | **100**<sup>P</sup> | **92.9**<sup>P</sup> | **91.3**<sup>P</sup> | 94.0<sup>P</sup> |
| Qwen3.5-0.8B-Base | 29.5<sup>L</sup> | 0.0<sup>L</sup> | 18.0<sup>L</sup> | 50.0<sup>L</sup> | 23.8<sup>L</sup> | 27.0<sup>L</sup> |
| Qwen3.5-4B-Base | 55.8<sup>L</sup> | 7.9<sup>L</sup> | 18.0<sup>L</sup> | 54.3<sup>L</sup> | 28.7<sup>L</sup> | 78.0<sup>L</sup> |
| Qwen3.8 27B | 78.3<sup>L</sup> | 33.6<sup>L</sup> | 19.0<sup>L</sup> | 52.9<sup>L</sup> | 25.0<sup>L</sup> | 48.0<sup>L</sup> |

</details>

<details>
<summary><b>Domain detail: safety, retrieval, task verification, tools, and web</b></summary>

| Model / configuration | Safety ↑ | Retrieval ↑ | Task verify ↑ | Tools ↑ | Web ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Decision APIs** |  |  |  |  |  |
| Gemini Decision-1 | 65.2<sup>P</sup> | 63.0<sup>P</sup> | 30.0<sup>P</sup> | 59.6<sup>P</sup> | 40.1<sup>P</sup> |
| gpt-6-luna-decisions | 63.3<sup>P</sup> | 55.0<sup>P</sup> | 40.0<sup>P</sup> | 37.5<sup>P</sup> | 31.4<sup>P</sup> |
| Groundhog 1 | 65.8<sup>O</sup> | 59.5<sup>O</sup> | 70.0<sup>O</sup> | 57.7<sup>O</sup> | 33.6<sup>O</sup> |
| Jev 1.13 | 66.5<sup>O</sup> | 64.0<sup>O</sup> | 30.0<sup>O</sup> | 60.6<sup>O</sup> | 39.2<sup>O</sup> |
| Jev 1.14 | 69.0<sup>P</sup> | 59.5<sup>P</sup> | 20.0<sup>P</sup> | 58.7<sup>P</sup> | 40.7<sup>P</sup> |
| Microsoft Decision-1 | 67.1<sup>O</sup> | 59.0<sup>O</sup> | 50.0<sup>O</sup> | 56.7<sup>O</sup> | 30.5<sup>O</sup> |
| **Open decision models** |  |  |  |  |  |
| AnyJev raw (Qwen3.5-0.8B) | — | 12.5<sup>L</sup> | 25.0<sup>L</sup> | — | — |
| Clef-flash 9.5B | 45.6<sup>P</sup> | 57.5<sup>P</sup> | 35.0<sup>P</sup> | 31.7<sup>P</sup> | 25.2<sup>P</sup> |
| Clef 27B | 59.5<sup>P</sup> | 61.0<sup>P</sup> | 15.0<sup>P</sup> | 54.8<sup>P</sup> | 42.6<sup>P</sup> |
| CLM-v0.1-8B | 29.1<sup>L</sup> | 36.0<sup>L</sup> | 35.0<sup>L</sup> | 1.9<sup>L</sup> | — |
| Decider-0.8B | 32.9<sup>L</sup> | 53.0<sup>L</sup> | 10.0<sup>L</sup> | 8.7<sup>L</sup> | 7.1<sup>L</sup> |
| Decision 2.0 Nox 4B | 45.6<sup>L</sup> | 53.0<sup>L</sup> | 25.0<sup>L</sup> | 37.5<sup>L</sup> | 19.8<sup>L</sup> |
| Decision 2.0 Lux 9B | 51.9<sup>L</sup> | 57.0<sup>L</sup> | 30.0<sup>L</sup> | 33.7<sup>L</sup> | 23.8<sup>L</sup> |
| Decision 2.0 Vega 27B | 64.6<sup>L</sup> | 59.5<sup>L</sup> | 45.0<sup>L</sup> | 62.5<sup>L</sup> | 42.0<sup>L</sup> |
| Elephant 1 | 62.0<sup>O</sup> | 58.0<sup>O</sup> | 60.0<sup>O</sup> | 45.2<sup>O</sup> | 37.1<sup>O</sup> |
| GLiDE | 74.7<sup>P</sup> | 57.0<sup>P</sup> | **100**<sup>P</sup> | 65.4<sup>P</sup> | 49.0<sup>P</sup> |
| Lightning 4B | 63.9<sup>P</sup> | 61.0<sup>P</sup> | 40.0<sup>P</sup> | 37.5<sup>P</sup> | 28.3<sup>P</sup> |
| Intern-Decision 4B | 53.2<sup>L</sup> | 54.0<sup>L</sup> | 45.0<sup>L</sup> | 40.4<sup>L</sup> | — |
| JEV 27B | 67.1<sup>L</sup> | 57.5<sup>L</sup> | 10.0<sup>L</sup> | 51.0<sup>L</sup> | 31.2<sup>L</sup> |
| Jeva-4B | 38.6<sup>L</sup> | 57.5<sup>L</sup> | 35.0<sup>L</sup> | — | — |
| Joey 1 | 48.7<sup>O</sup> | 51.0<sup>O</sup> | 40.0<sup>O</sup> | 13.5<sup>O</sup> | 11.6<sup>O</sup> |
| Kev-0.8B | 28.5<sup>L</sup> | 49.0<sup>L</sup> | 45.0<sup>L</sup> | 8.7<sup>L</sup> | 2.2<sup>L</sup> |
| Kev 4B | 32.3<sup>P</sup> | 54.0<sup>P</sup> | 50.0<sup>P</sup> | 22.1<sup>P</sup> | 16.0<sup>P</sup> |
| Kev 27B | 63.9<sup>P</sup> | 59.0<sup>P</sup> | 45.0<sup>P</sup> | 61.5<sup>P</sup> | 45.4<sup>P</sup> |
| LaKun-0.7B | — | 37.5<sup>L</sup> | 15.0<sup>L</sup> | — | — |
| Laya 421M | 34.8<sup>P</sup> | 38.0<sup>P</sup> | 30.0<sup>P</sup> | 0.0<sup>P</sup> | 2.1<sup>P</sup> |
| Laya 421M (multilingual) | 44.3<sup>L</sup> | 35.5<sup>L</sup> | 40.0<sup>L</sup> | — | 0.4<sup>L</sup> |
| Laya 421M (typed decisions) | 38.0<sup>L</sup> | 50.5<sup>L</sup> | 35.0<sup>L</sup> | — | 3.4<sup>L</sup> |
| Liquid d1.2 | 72.8<sup>O</sup> | 59.5<sup>O</sup> | 20.0<sup>O</sup> | 61.5<sup>O</sup> | 41.1<sup>O</sup> |
| NanoJev-0.6B | 34.2<sup>L</sup> | 43.5<sup>L</sup> | 25.0<sup>L</sup> | 0.0<sup>L</sup> | — |
| NEV-0.8B | 28.5<sup>L</sup> | 28.5<sup>L</sup> | 15.0<sup>L</sup> | 8.7<sup>L</sup> | 4.6<sup>L</sup> |
| Pplx Flash v1.2 4B | 60.8<sup>P</sup> | 56.0<sup>P</sup> | 15.0<sup>P</sup> | 41.3<sup>P</sup> | 33.6<sup>P</sup> |
| Pplx v1.2 27B | 74.7<sup>P</sup> | 56.0<sup>P</sup> | 65.0<sup>P</sup> | **67.3**<sup>P</sup> | 50.2<sup>P</sup> |
| Pplx v1.3 | 72.2<sup>O</sup> | **65.0**<sup>O</sup> | 90.0<sup>O</sup> | **67.3**<sup>O</sup> | 50.6<sup>O</sup> |
| QEV-0.8B (native order) | — | 41.0<sup>L</sup> | 25.0<sup>L</sup> | — | — |
| QEV-0.8B (forced order) | — | 41.0<sup>L</sup> | 25.0<sup>L</sup> | — | — |
| Sieve v3 31B | **78.5**<sup>P</sup> | 63.5<sup>P</sup> | 70.0<sup>P</sup> | 59.6<sup>P</sup> | 42.8<sup>P</sup> |
| Span-02 | 59.5<sup>O</sup> | 58.0<sup>O</sup> | 55.0<sup>O</sup> | 57.7<sup>O</sup> | 35.2<sup>O</sup> |
| StartLux v1.1 4B Instant | 63.3<sup>P</sup> | 54.5<sup>P</sup> | 55.0<sup>P</sup> | 53.8<sup>P</sup> | 31.5<sup>P</sup> |
| Tev1-0.8B (experimental) | — | 52.5<sup>L</sup> | 10.0<sup>L</sup> | — | — |
| Valen-0.8B | 36.1<sup>L</sup> | 51.5<sup>L</sup> | 30.0<sup>L</sup> | 11.5<sup>L</sup> | 10.1<sup>L</sup> |
| **LLM baselines** |  |  |  |  |  |
| GPT-6 Sol | 75.3<sup>P</sup> | 62.5<sup>P</sup> | **100**<sup>P</sup> | 66.3<sup>P</sup> | **53.2**<sup>P</sup> |
| Qwen3.5-0.8B-Base | 27.2<sup>L</sup> | 47.0<sup>L</sup> | 25.0<sup>L</sup> | — | 1.0<sup>L</sup> |
| Qwen3.5-4B-Base | 43.7<sup>L</sup> | 38.0<sup>L</sup> | 25.0<sup>L</sup> | 1.9<sup>L</sup> | 5.0<sup>L</sup> |
| Qwen3.8 27B | 64.6<sup>L</sup> | 58.0<sup>L</sup> | 50.0<sup>L</sup> | 28.8<sup>L</sup> | 20.5<sup>L</sup> |

</details>

<a id="matched-comparisons"></a>

## Matched Comparisons

The main paper (§4.1) compares the same nine decision configurations on the 7,800-item DecisionPivot core and System1-Arena static track. This selected cohort is distinct from the full 48-configuration collection.

| Configuration | DP item ↑ | DP group ↑ | Retrieval ↑ | Forecast ↑ | Gap, pp |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Elephant 1 | 68.0<sup>O</sup> | 41.5<sup>O</sup> | 76.5<sup>O</sup> | 47.6<sup>O</sup> | 28.9 |
| Groundhog 1 | 72.8<sup>O</sup> | 50.5<sup>O</sup> | 78.5<sup>O</sup> | **51.8**<sup>O</sup> | 26.7 |
| Jev 1.14 | 65.9<sup>O</sup> | 34.9<sup>O</sup> | **78.8**<sup>O</sup> | 48.2<sup>O</sup> | 30.6 |
| Joey 1 | 45.0<sup>O</sup> | 7.6<sup>O</sup> | 63.8<sup>O</sup> | 44.7<sup>O</sup> | 19.1 |
| Liquid d1.2 | 77.2<sup>O</sup> | 56.7<sup>O</sup> | 77.1<sup>O</sup> | 48.0<sup>O</sup> | 29.1 |
| Pplx Flash v1.2 4B | 62.1<sup>O</sup> | 31.5<sup>O</sup> | 73.6<sup>O</sup> | 45.0<sup>O</sup> | 28.6 |
| Pplx v1.2 27B | 84.0<sup>O</sup> | 71.3<sup>O</sup> | 77.2<sup>O</sup> | 47.7<sup>O</sup> | 29.5 |
| Pplx v1.3 | 84.1<sup>O</sup> | 71.7<sup>O</sup> | 77.2<sup>O</sup> | 49.2<sup>O</sup> | 28.0 |
| Span-02 | 58.3<sup>O</sup> | 22.7<sup>O</sup> | 77.2<sup>O</sup> | 50.5<sup>O</sup> | 26.7 |

Requiring every DecisionPivot variant to be correct reduces the cohort median from **68.0% item accuracy to 41.5% group accuracy**. The IQR across configurations grows from **15.1 to 25.2 points**. Within System1-Arena, the median retrieval–forecasting gap is **28.6 points**; the lowest retrieval score (63.8%) exceeds the highest forecasting score (51.8%).

### Rank correlations with JevLimit

Main-paper Figure 6 matches nine entries by model name and retains the original benchmark evaluation settings. These Spearman coefficients are descriptive rank agreement, with no causal interpretation.

| External benchmark | ES | RC | T1 | T2 | T3 | T4 | T5 | T6 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| DecisionPivot | 0.87 | 0.75 | 0.70 | 0.40 | 0.42 | 0.45 | 0.73 | 0.85 |
| System1-Arena static | 0.92 | 0.80 | 0.97 | 0.77 | 0.63 | 0.73 | 0.73 | 0.77 |
| SO-Arena | 0.78 | 0.72 | 0.77 | 0.68 | 0.45 | 0.48 | 0.68 | 0.83 |

T1 facts; T2 state updates; T3 action selection; T4 multi-condition actions; T5 action effects; T6 rejection/selection. Sources use DecisionPivot group accuracy, System1-Arena static accuracy, and SO-Arena overall score. [Download correlation CSV](results/cross-benchmark-correlations.csv).

<p align="center">
<a href="../assets/jevlimit_cross_benchmark.pdf"><img src="../assets/jevlimit_cross_benchmark.png" width="420" alt="Cross-benchmark Spearman rank correlations between JevLimit and external benchmarks."/></a>
</p>

<a id="local-environment"></a>

## Local H20 Environment

Source: [supplement, Table S3, p. 4](../Supplementary_Materials.pdf#page=4). These settings apply to the **local external-benchmark evaluations in Table S2**, rather than every timing number in JevLimit Table 3.

| Component | Reported configuration |
| :--- | :--- |
| NVIDIA H20 | Eight GPUs, 96 GB per device (experimenter-reported configuration). |
| Recorded H20-3e allocation | Eight GPUs, 143,771 MiB per device (recorded run inventory). |
| Serving | One GPU per model-service replica; replicas may run concurrently across devices. |
| GPU software | NVIDIA driver 535.247.01; CUDA 12.8 on the recorded H20-3e allocation. |
| Default model environment | Python 3.10.14; PyTorch 2.6.0; Transformers 5.20.2. LaKun uses a separate environment. |
| Scoring | CPython 3.12.16 for DecisionPivot and System1-Arena; SO-Arena uses its pinned scoring runtime. |

## Downloads and Sources

- [All external benchmark cells, with source and answer-rate flags — CSV](results/external-benchmarks.csv)
- [Cross-benchmark correlations — CSV](results/cross-benchmark-correlations.csv)
- [CSV schema and source information](results/README.md)
- [Supplement — Tables S2 and S3](../Supplementary_Materials.pdf#page=3)
- [Main paper — matched comparisons and Figure 6](../Jev-Like_Models_and_Decision_Systems_A_Survey.pdf#page=7)
- [Complete JevLimit results](jevlimit-results.md)
