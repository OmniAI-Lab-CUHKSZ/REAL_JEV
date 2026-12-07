<div align="center">

# Datasets, Benchmarks, and JevLimit

**What models learn, what evaluations measure, and what the results establish.**

[Project home](../README.md) · [All documentation](README.md) · [Discussion & insights](https://omniai-lab-cuhksz.github.io/Jev_Survey/)

</div>

> **Reading focus**
>
> Connect training targets with the capabilities tested at evaluation time. This guide introduces the JevLimit benchmark, reviews other evaluation settings, and separates within-study findings from questions that the available evidence leaves open.

## 🧭 Reading Guide

| Section | What you will learn |
| :--- | :--- |
| **[Training data and supervision](#training-data)** | Which labels, teacher targets, evidence edits, and recovery states are available to learners? |
| **[Evaluation benchmarks](#evaluation-benchmarks)** | Which protocols test accuracy, probabilities, robustness, task completion, and cost? |
| **[JevLimit benchmark](#jevlimit)** | What do the static decision and agent workflow tracks test, and what do they reveal? |
| **[Complete JevLimit results](jevlimit-results.md)** | All 60 configurations, 11 result columns, metric definitions, and batch times. |
| **[External benchmark results](external-benchmarks.md)** | All 48 configurations from supplementary Table S2, with 36 metrics and per-cell provenance. |
| **[Key empirical findings](#key-findings)** | What do controlled comparisons tell us about reuse, reliability, and system utility? |
| **[Evaluation gaps](#evaluation-gaps)** | What is still needed to establish cost savings, reliability, and transfer? |

**Suggested route.** For our benchmark, start with [JevLimit](#jevlimit). For the wider evidence, read [evaluation protocols](#evaluation-benchmarks) → [empirical findings](#key-findings) → [evaluation gaps](#evaluation-gaps). Read the [supplement](../Supplementary_Materials.pdf) alongside the full results for scoring rules and local serving settings.

[Browse papers and resources for this topic →](references.md#datasets-and-benchmarks)

---

<a id="datasets-and-benchmarks"></a>

## 📊 Datasets and Benchmarks

Training data specify the decision targets and situations available to the learner. Evaluation tests how the resulting capabilities extend beyond those examples. The tables below summarize selected training resources and evaluation protocols. The topic lists link to additional work discussed in the survey.

<a id="training-data"></a>

### Training Data and Supervision

Supervision differs in both its targets and the situations it covers: a selected answer, relative probability mass, a position on an ordered scale, paired evidence changes, or states that follow deliberately induced mistakes.

<div align="center">

| Resource | Training source and scale | Gold | Soft | Contrast | Recovery | Held-out unit |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| ***Model-derived targets*** | | | | | | |
| [SII-Decision](https://arxiv.org/abs/2610.03935v2) | Public decision tasks<br><sub>39,279 questions (27B setting)</sub> |  | ● |  |  | Frozen dev. set (selection) |
| [JevAgentHarness](https://arxiv.org/abs/2610.21412v1) | 587 agent tasks<br><sub>15,694 states; 30.9% post-mistake</sub> | ● | ● |  | ● | Task seed† |
| ***Labelled multimodal targets*** | | | | | | |
| [Visual Jev](https://arxiv.org/abs/2609.25845v1) | GQA Choice + SNLI-VE Claim<br><sub>30,416 + 9,000 items; 2–8 candidates</sub> | ● |  | ◐ |  | Image; TextVQA, TallyQA |
| [UniJev](https://arxiv.org/abs/2610.25784v1) | Text, image, and video sources<br><sub>160,608 train / 3,124 test questions</sub> | ● | ● |  |  | Source group |
| ***Evidence- and rubric-structured targets*** | | | | | | |
| [PACT](https://arxiv.org/abs/2609.35865) | Answer-changing fact edits<br><sub>1,167 curated pairs; 2,334 records</sub> | ● |  | ● |  | Source family |
| [RubriX](https://arxiv.org/abs/2610.34875v1) | Public + proprietary synthetic<br><sub>34,261 examples; 2,284 criteria</sub> | ● |  |  |  | Criterion / level‡ |

</div>

<sub>**Gold**: benchmark, human, or rubric labels. **Soft**: model- or teacher-derived probability targets. **Contrast**: paired, counterfactual, or evidence-ablated views. **Recovery**: states that follow deliberately induced errors. ● primary training signal, ◐ partial. Counts keep each study's original units.<br>† Splits share the task generator, and some early states repeat across splits. ‡ Held out at test but not fully at validation; also evaluated on human-labelled benchmarks.</sub>

[Related papers and resources](references.md#training-data).

<a id="evaluation-benchmarks"></a>

### Evaluation Benchmarks

The current paper's [Table 2](../Jev-Like_Models_and_Decision_Systems_A_Survey.pdf#page=8) compares **27 benchmarks or evaluation studies**, including JevLimit. The inventory below retains every entry, its task, source scale, and protocol. Diagnostic coverage is available in the expandable table.

**Protocols:** S static evaluation; I controlled intervention; R replay at recorded states; C closed-loop execution; T trajectory audit. Studies can use several protocols. Counts retain their original units and subsets.

| Benchmark / study | Protocol | Task | Reported scale |
| :--- | :---: | :--- | :--- |
| **General-purpose** | | | |
| [SO-Arena](https://arxiv.org/abs/2611.15777v1) | S · I · R · C · T | Mixed decisions | 2,919 tasks; 11 domains |
| [Broad evaluation](https://arxiv.org/abs/2609.37647v1) | S · I · C | Mixed decisions | 37 datasets; 346,009 requests |
| [JEVal](https://arxiv.org/abs/2610.03935v2) | S · I · C | Mixed decisions | 36 datasets; 11,257 bilingual items |
| [JevBench · Benchmark Heaven](https://benchmarkheaven.com/jev-models/methodology) | S | Typed decisions | 1,500 decisions per full draw |
| **Diagnostic** | | | |
| [DecisionPivot](https://arxiv.org/abs/2610.28522v1) | S · I | Decision tasks | 40,033 items; 48 tasks |
| [TypedBench](https://arxiv.org/abs/2610.11392v2) | S · I | Calibration / framing / scaling | 9 suites |
| [GraphDecisionBench](https://arxiv.org/abs/2610.06354v3) | S · I | Graph recognition / construction | — |
| [JevBench · metamorphic](https://jevbench.github.io/) | S · I | Consistency | 50 laws; 1,200 mini-tests |
| [Sys1Cal-v1](https://arxiv.org/abs/2609.35342v1) | S · I | Known-probability propositions | — |
| [Beyond Answer Confidence](https://arxiv.org/abs/2610.01006v1) | S · I | Confidence | 15+ datasets; approximately 575,000 API calls |
| [Missing-answer study](https://arxiv.org/abs/2609.39496v1) | S · I | Answer-present / absent arithmetic | — |
| [Candidate-coverage transfer](https://arxiv.org/abs/2610.03387v2) | S · I | Missing-answer transfer | 4 classification datasets |
| [Selection-bias study](https://arxiv.org/abs/2610.35826v2) | S · I | Presentation bias | 1,700 questions; 8 formats |
| [Confidence reference audit](https://arxiv.org/abs/2610.36311v1) | S · I | Confidence under drift | 190 evaluations; 51 locales |
| [SHIFT-JEV](https://arxiv.org/abs/2610.34329v1) | S · I | Domain / prior / candidate shifts | 10 environments |
| **Robustness** | | | |
| [JevAdvBench](https://arxiv.org/abs/2609.31142v2) | S · I | Single-edit attacks | 812 questions; 9,744 variants |
| [DecisionRobust](https://arxiv.org/abs/2610.19118v1) | S · I | Text / image attacks | 30 text configurations; 17 vision configurations |
| [VisualJevBench](https://arxiv.org/abs/2611.25435v1) | S · I | Visual attacks | 800 images; 3,200 questions |
| **Agent / interactive** | | | |
| [System1-Arena](https://arxiv.org/abs/2610.21244v1) | S · R · C | Agent decisions | 105 tasks; approximately 92,000 questions |
| [JevAgentHarness](https://arxiv.org/abs/2610.21412v1) | S · I · R · C | Agent decisions · L2 | 5,314 states; 200 tasks |
| [Paired harness study](https://arxiv.org/abs/2610.02267v1) | S · I | Paired decisions | 7,283 cases; 6,640 variants |
| [Reading Right, Acting Wrong](https://arxiv.org/abs/2610.18579v1) | S · I · R | Paired decisions | 19,663 test states |
| [What Can't Jev Decide?](https://arxiv.org/abs/2610.24929v1) | S · I | State updates | 738 real-world items |
| [Code Owns the Simulation](https://arxiv.org/abs/2610.01834v2) | S · I · R · C | Game / robot control | 134 unseen ALFWorld tasks |
| [BLADE](https://arxiv.org/abs/2610.18780v1) | I · T | Failure attribution | 1,228 failed trajectories |
| [RealtimeBench](https://arxiv.org/abs/2610.20665v1) | I · C | Real-time control | 180 tasks; 6 game types |
| **This work** | | | |
| [JevLimit](jevlimit-results.md) | S · I | Decision reliability / supplied agent states | 11,976 GC; 3,000 focused; 3,613 main + 387 controls |

<details>
<summary><b>Diagnostic coverage: evidence, rules, updates, effects, rejection, and live execution</b></summary>

| Benchmark / study | Suff. | Rules | Updates | Effects | Reject | Live |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| SO-Arena | ● | ◐ | ◐ | — | ● | ● |
| Broad evaluation | ◐ | — | — | — | ● | — |
| JEVal | ◐ | — | — | — | ◐ | ● |
| JevBench · Benchmark Heaven | — | — | — | — | — | — |
| DecisionPivot | ● | ● | ◐ | — | ◐ | — |
| TypedBench | ◐ | ● | — | — | ● | — |
| GraphDecisionBench | ◐ | — | — | — | — | ● |
| JevBench · metamorphic | — | — | — | — | — | — |
| Sys1Cal-v1 | — | — | — | — | — | — |
| Beyond Answer Confidence | ● | — | — | — | ● | — |
| Missing-answer study | — | — | — | — | ● | — |
| Candidate-coverage transfer | — | — | — | — | ● | — |
| Selection-bias study | — | — | — | — | — | — |
| Confidence reference audit | — | — | — | — | — | — |
| SHIFT-JEV | — | — | — | — | ● | — |
| JevAdvBench | — | — | — | — | — | — |
| DecisionRobust | — | — | — | — | — | — |
| VisualJevBench | — | — | — | — | — | — |
| System1-Arena | ● | ◐ | ● | ◐ | ◐ | ● |
| JevAgentHarness | ◐ | — | — | ◐ | ◐ | ● |
| Paired harness study | ◐ | — | — | — | ◐ | — |
| Reading Right, Acting Wrong | ◐ | ● | ◐ | — | ◐ | — |
| What Can't Jev Decide? | — | — | ● | — | — | — |
| Code Owns the Simulation | ◐ | — | — | ◐ | — | ● |
| BLADE | — | — | — | — | — | — |
| RealtimeBench | — | — | — | — | — | ● |
| JevLimit | ● | ● | ● | ● | ● | — |

**●** direct test; **◐** narrower or indirect test; **—** no matching test identified in the cited evaluation. Suff. tests whether supplied evidence answers the question; Rules tests composition of stated rules or prerequisites; Updates tracks the current state; Effects predicts a specified action's outcome; Reject recognizes that no substantive candidate is acceptable; Live tests task performance in closed-loop execution. Marks follow the paper, including JEVal's companion τ-bench evaluation. The two JevBench projects and the two Arena projects are distinct.

[Download benchmark inventory and coverage — CSV](results/benchmark-coverage.csv)

</details>

**Reading the protocols.** Static tests assess fixed requests, interventions isolate sensitivity to changed inputs, replay uses recorded states, and trajectory audits inspect completed runs. Closed-loop evaluation additionally measures states induced by the tested policy. JevLimit's supplied-state agent track therefore complements tests of complete task execution.

[Full DecisionPivot, System1-Arena, and SO-Arena results →](external-benchmarks.md)

#### General-Purpose Evaluations

These suites compare capabilities across many tasks; their task mixture and aggregation rules shape the overall score. [Related papers and resources](references.md#general-purpose-evaluations).

#### Capability-Specific and Diagnostic Evaluations

These tests isolate behaviors such as answerability, rule composition, sensitivity to evidence changes, and confidence under shifts. [Related papers and resources](references.md#capability-specific-and-diagnostic-evaluations).

#### Adversarial and Multimodal Robustness Evaluations

Controlled text and image edits test whether predictions respond appropriately when inputs change. [Related papers and resources](references.md#adversarial-and-multimodal-robustness-evaluations).

#### Agent-Oriented and Interactive Evaluations

Recorded-state, paired, and closed-loop tests connect local judgments with action choices, recovery, completion, and cost. [Related papers and resources](references.md#agent-oriented-and-interactive-evaluations).

<a id="jevlimit"></a>

### <img src="../assets/jevlimit_logo.png" height="24" alt="JevLimit logo"/> JevLimit Benchmark: Capabilities and Limits

[Main paper §4.2 and Table 3](../Jev-Like_Models_and_Decision_Systems_A_Survey.pdf#page=9) · [Supplement §4](../Supplementary_Materials.pdf#page=4) · [Complete JevLimit results](jevlimit-results.md) · [CSV](results/jevlimit.csv)

**JevLimit** tests grounded choice and judgments at supplied agent workflow states. The current main table contains **60 configurations: 20 decision APIs, 26 local decision configurations, and 14 autoregressive LLM baselines**. Release and readout variants remain separate; different analysis cohorts are identified below.

| Component | Reported size | What it tests |
| :--- | :--- | :--- |
| **Grounded choice** | 11,976 items; 5 equally weighted categories | Similar options; reordered/reformatted candidates; distractor evidence; missing/conflicting evidence; multi-step reasoning. |
| **Focused decision set** | 3,000 items; ES and RC have 1,050 scored items each | Evidence sufficiency and composition of supplied rules. E/R weights these two accuracies equally. |
| **Evidence changes** | 360 matched triplets; 1,080 scored items | A decisive edit changes the supported answer; an irrelevant edit preserves it. EC scores items individually. |
| **Agent main set** | 3,613 questions; 296 tasks | Six judgment types at states from ALFWorld, AppWorld, and ToolSandbox. |
| **Agent controls** | 387 questions | 369 matched T4 controls, 14 explicit-instruction controls, and 4 native-menu controls. |
| **Actions and effects** | 765 questions | 192 T4 argument mappings, 303 T5 outcome predictions, and 270 T6 selection/rejection questions. |

The focused-set and evidence-change sizes are reported scoring views, rather than disjoint counts to add. The 303 T5 examples include 155 native post-action states and 148 simulated dispatch outcomes. The 270 T6 examples in A&E form 90 triplets.

#### What the agent track asks

| Type | Judgment | Required evidence or reasoning |
| :---: | :--- | :--- |
| **T1** | Facts | Assess a single fact or a conjunction from the supplied record. |
| **T2** | State updates | Identify the current state after observations supersede earlier information. |
| **T3** | Next action | Select an action, including cases where a decisive fact changes. |
| **T4** | Multi-condition actions | Satisfy several requirements and map the right values to tool arguments. |
| **T5** | Action effects | Predict the immediate outcome of a specified action using native receipts or simulated dispatch rules. |
| **T6** | Rejection or selection | Compare same-state candidate menus with all, one, or no acceptable actions, including explicit rejection. |

For example, the supplement's ALFWorld T5 item moves one of two soap bars to a garbage can. A correct answer must report both the arrival location and that the full two-bar goal remains unfinished.

#### Reading the result columns

| Decision reliability | Agent workflow judgments | Time |
| :--- | :--- | :--- |
| **GC:** equal-weight category mean.<br>**E/R:** mean of ES and RC.<br>**ES / RC:** task accuracy.<br>**EC:** evidence-change item accuracy. | **DW:** difficulty-weighted accuracy.<br>**Macro:** equal-weight mean of T1–T6.<br>**OA:** correct choices over all 3,613 main questions.<br>**A&E:** accuracy on the 765-item subset. | **Decision / Agent:** elapsed batch time per assigned item, in ms. Decision uses 11,976 assignments; agent uses all 4,000, including controls. |

Macro scores marked **c** use valid replies within each type; read them together with OA. Gemini Decision 1 and GPT-6 Luna decisions use the original Agent 4000 release, and their agent values are not v3 difficulty-weighted results. Missing values are **—**, not zero. [Complete definitions and table notes →](jevlimit-results.md#scope)

#### Selected complete result rows

These rows illustrate the reported profiles. The [full result page](jevlimit-results.md) preserves every configuration and all 11 columns.

| Model / configuration | GC ↑ | E/R ↑ | OA ↑ | A&E ↑ |
| :--- | :---: | :---: | :---: | :---: |
| Jev 1.14 | 95.01 | 73.67 | 83.20 | 74.12 |
| pplx-decider 1.3 | 98.13 | 82.62 | 92.67 | 93.33 |
| d1.2-ultra | 97.55 | 82.10 | 91.81 | 92.16 |
| mammoth-1 | 97.26 | 81.19 | 92.80 | 92.94 |
| Piccolo 9B | 95.01 | 73.57 | 82.26 | 79.08 |
| GLM 5.3 Flash | 95.13 | 81.00 | 91.45 | 86.54 |
| HY4 | 91.61 | 64.81 | 93.58 | 85.36 |

#### Main findings and their analysis cohorts

| Analysis cohort | Observation reported in the main paper |
| :--- | :--- |
| **18 current decision APIs / 6 hosted LLMs** | Median ES: **64.0% / 62.6%**; median RC: **81.0% / 59.1%**. Fourteen of the 18 decision APIs score higher on RC than ES. |
| **25 local decision configurations with both task scores** | Thirteen score higher on RC and twelve on ES. AnyJev readouts differ by 13.3 points on RC; QEV readouts by 3.7 points, with ES differences below two points. |
| **23 local configurations: 17 decision models + 6 LLMs** | All score lower on A&E than on the remaining 2,848 questions. Median gap: **13.0 points** for decision models and **16.7** for LLMs. |
| **9 additional local decision configurations** | T6 is the hardest judgment type for all nine. Median T6 accuracy: **73.2%**, versus **84.4%** for T3. |
| **183 matched candidate-menu groups, the same 9 configurations** | Median unsupported-action selection: **37.7%** when no action is acceptable; unnecessary rejection: **14.2%** when an acceptable action remains. This diagnostic cohort is distinct from the 90 T6 triplets in the A&E subset. |
| **123 T4 questions × 9 configurations** | Restating facts corrects **38 of 202** original errors, a subgoal hint corrects **19**, and irrelevant information corrects **12**. Restatement also overturns 12 correct choices, giving **26 net additional correct responses in 1,107 judgments**. |
| **22 configurations with both reported measures in the analyzed cohort** | DW is lower than macro accuracy throughout. Cross-configuration IQR increases from **9.2 to 16.0 points**, while rank agreement remains high (**Spearman ρ = 0.97**). |

#### Agreement with external benchmarks

The paper matches nine entries by model name. Correlations for T6 rejection/selection are **0.77–0.85**, compared with **0.42–0.63** for T3 action selection. For T4, System1-Arena has the highest rank agreement (**0.73**), followed by SO-Arena (**0.48**) and DecisionPivot (**0.45**). Evaluation settings retain their original source definitions.

<p align="center">
<a href="../assets/jevlimit_cross_benchmark.pdf"><img src="../assets/jevlimit_cross_benchmark.png" width="420" alt="Cross-benchmark Spearman rank correlations between JevLimit and external benchmarks."/></a>
</p>
<p align="center"><sub><i>Cross-benchmark Spearman rank correlations for nine model entries matched by name. Rows use DecisionPivot group accuracy, System1-Arena static accuracy, and SO-Arena overall score; original evaluation settings are retained.</i></sub></p>

[All external results and correlation coefficients →](external-benchmarks.md#matched-comparisons)

Benchmark evaluation code and question data are coming soon. Aggregate result tables are available as [CSV exports](results/README.md). [Model cards and reports for the comparison](references.md#jevlimit).

<a id="key-findings"></a>

### Key Empirical Findings

Within-study comparisons point to four recurring findings; heterogeneous tasks and cost measures rule out a cross-study ranking.

1. **Efficiency depends on computation depth and reuse.** Early-exit readouts and multi-question packing save substantial compute, but only when inputs and caches are actually shared.
2. **Accuracy does not establish decision reliability.** Models with near-identical accuracy can differ several-fold in coverage at a fixed error rate.
3. **Candidate coverage and evidence constrain selection.** Closed-set accuracy says little about rejecting when the right answer is missing; better candidates and evidence often matter more than a better selector.
4. **Static gains need not translate into system-level gains.** Identical static accuracy can yield very different closed-loop completion, and careless delegation can raise total cost.

<div align="center">

| Study | Comparison setting | Main finding |
| :--- | :--- | :--- |
| ***Computation depth and reuse*** | | |
| [FunDM](https://arxiv.org/abs/2610.17175v1) | 24-layer readout vs. full 36-layer Qwen3-8B; eight benchmarks. | Mean accuracy: 75.0% (+1 head layer) vs. 75.7%. MMLU-Pro BF16 vLLM throughput: 1.56× teacher (16 active sequences). |
| [Verdict](https://arxiv.org/abs/2610.20778v1) | Five packed vs. separate questions; same weights, BF16, typed-decisions test. | Per-case latency speedup: 1.3–1.8× (batch 1), 2.7–2.8× (batch 8), across base/large models. |
| [SanSi](https://arxiv.org/abs/2610.07730v2) | Ouro-1.4B one-loop baseline vs. SanSi at three/eight loops; 10,027 test items, three seeds. | Mean accuracy: 58.6% / 70.4% / 72.0%. Eight-loop test-set GPU time: 7.7× baseline (RTX A6000). |
| [Iris](https://arxiv.org/abs/2610.33702) | Independent vs. state-conditioned Iris-4B; Mind2Web cross-task split, 16 crops. | First-choice accuracy: 78.38% vs. 89.60%; OneJev-4B retrained on the same crop steps: 90.58%. Conditioning prevents cross-request reuse. |
| [Clinical criteria](https://arxiv.org/abs/2610.35721v1) | Jev 1.14 Single vs. Batch; TrialGPT test, 774 criteria. | Median complete-job latency: 8.08 → 1.20 s; macro-F1: 0.646 → 0.652. |
| ***Decision reliability*** | | |
| [Broad evaluation](https://arxiv.org/abs/2609.37647v1) | Pooled vs. dataset-level ECE; 279,925 answers, 22 Choice datasets, 15 bins. | Pooled ECE: 0.028; unweighted mean dataset ECE: 0.061. |
| [OpenJev-RLCD](https://arxiv.org/abs/2609.38850) | Two-stage RLCD vs. GRPO+KL; Qwen3-1.7B, 1,260 GSM8K-Verify items; dev-fitted temperature scaling. | Accuracy: (92.2±0.7)% vs. (91.8±0.6)%. Coverage at empirical error ≤5%: (81.1±7.2)% vs. (19.4±7.3)% (three-seed mean ± s.d.). |
| ***Candidate coverage and supplied evidence*** | | |
| [Missing answers](https://arxiv.org/abs/2609.39496v1) | 100 paired arithmetic cases, explicit rejection; threshold fitted on 20 separate cases. | Answer-present accuracy / answer-absent rejection: 99% / 7% by default, 97% / 79% with thresholding. |
| [Simulation](https://arxiv.org/abs/2610.01834v2) | 134 unseen ALFWorld games, 50-step limit; no lookahead vs. cloned-game observations and new commands. | Completion: 42/134 → 116/134 with lookahead (first run). |
| ***System-level utility*** | | |
| [System1-Arena](https://arxiv.org/abs/2610.21244v1) | Decision-2.0-Vega-27B / Jev 1.13 / Qwen3.5-9B; agent-category tests. | Static agent-category accuracy: 67.8% each; closed-loop completion: 26.5% / 17.4% / 5.7%. |
| [JevAgentHarness](https://arxiv.org/abs/2610.21412v1) | Full tool replacement or fitted delegation vs. Gemini 3.5 Flash; 500 DecisionGym tasks. | Full replacement: -19.0 pp success. Fitted tool/argument delegation: 14.2% net cost saving; unchanged observed task outcomes. |
| [SearchJev](https://arxiv.org/abs/2610.05107) | SearchJev-0.8B + Qwen3.5-27B vs. System 2 alone; 100 BrowseComp-Plus questions, one run each. | Median active time (model calls + retrieval): 4,080 → 868 s; accuracy: 45% → 46%. |
| [Coding control](https://arxiv.org/abs/2610.24649v1) | Jev vs. no controller; Sonnet 5.5, Terminal-Bench 2.1; 21 held-out tasks, three repetitions/arm. | Pass rate: 73.0% each; no detectable difference. Geometric-mean USD/attempt ratio: 1.19 (95% CI: 1.02–1.36). |

</div>

<sub>Representative within-study comparisons; conditions and cost measures differ across studies, so numbers are not comparable across rows. pp: percentage points; ECE: expected calibration error; CI: confidence interval.</sub>

<a id="evaluation-gaps"></a>

### Evaluation Limitations and Gaps

The new paper's §4.3 emphasizes how fixed-state judgments relate to complete task execution:

- **From judgment to task outcomes.** A poor choice may be recoverable once the agent observes its effect. Closed-loop tests should compare acting, seeking evidence, and reasoning on the same held-out tasks, measuring recovery, completion, and total cost.
- **Comparable settings.** Benchmark panels, releases, readouts, reasoning modes, response coverage, and serving environments differ. The [complete tables](external-benchmarks.md#reading-results) preserve these distinctions; supplied-state accuracy alone does not establish end-to-end savings.
- **Evidence-sensitive improvement.** Decisive edits and irrelevant edits ask for different behavior. Controls should report both corrected errors and newly introduced errors, so an intervention's net contribution is visible.

[Related papers and resources](references.md#evaluation-gaps).
