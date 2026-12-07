<div align="center">

# Survey Guide

**From typed judgments to decision systems.**

[Project home](../README.md) · [All documentation](README.md) · [Discussion & insights](https://omniai-lab-cuhksz.github.io/Jev_Survey/)

</div>

> **Reading focus**
>
> Understand what a decision model returns, where its capabilities come from, and how the surrounding workflow makes those judgments useful. The guide connects the decision interface with model evolution and the research agenda.

## 🧭 Reading Guide

| Section | What you will learn |
| :--- | :--- |
| **[Overview](#overview)** | How do learning, judgment, action, and execution feedback fit together? |
| **[Typed decision interface](#typed-decision-interface)** | What do Choice, Noul, Score, and Box return, and what does the caller supply? |
| **[Evolution of decision models](#evolution)** | Which five research lines lead to reusable decision capabilities? |
| **[Research agenda](#research-agenda)** | How should systems revise candidates, request assistance, and learn from deliberation? |

**Suggested route.** Start with the [typed interface](#typed-decision-interface), follow the [model evolution](#evolution), then explore the [research agenda](#research-agenda). Continue with [model construction](models.md) for the technical designs or [agent workflows](workflows.md) for their use in a system.

[Browse papers and resources for this topic →](references.md#evolution)

The [supplement](../Supplementary_Materials.pdf) provides the architecture catalogue, external benchmark results, and scoring protocols. For the experiments, see [complete JevLimit results](jevlimit-results.md) and [external benchmark comparisons](external-benchmarks.md).

---

<a id="introduction"></a>

<a id="overview"></a>

## 📖 Overview

> **Abstract.** Large language model (LLM) agents repeatedly perform routine tasks requiring rapid, structured judgments. However, deliberating at every step is computationally costly and often unnecessary. Emerging decision models such as **Jev** provide **typed judgments** for programmatic use, yet their effectiveness in complex workflows depends on coordination with reasoning and execution. This survey traces the evolution of Jev and open Jev-like models, reviewing model architectures, the design of decision spaces, inference reliability, training data, and evaluation benchmarks. We introduce **JevLimit**, a benchmark for grounded choice and judgments at supplied workflow states. Its decision track tests how models respond to changes in the evidence and the presentation of answer options. The results expose limitations in assessing evidence sufficiency and composing rules, together with uneven performance across workflow judgments. Beyond these aspects, we review applications of decision models and their roles as components in agent workflows, analyze runtime coordination alongside the use of execution feedback to refine model behavior and guide system-level updates. Finally, we discuss Jev's limitations and identify three open research questions to guide future work.

The overview figure follows decision capabilities through three stages:

| Stage | What happens | Covered in |
| :--- | :--- | :--- |
| **01 Learn to Judge** | Pretrained backbones, labels, and teacher reasoning are turned into typed decisions. | [Building Jev Models](models.md#building-jev-models) |
| **02 Judge to Act** | Typed judgments screen evidence and options, call on a reasoning LLM when needed, and drive execution. | [Agentic Workflows](workflows.md#agentic-workflows) |
| **03 Learn from Execution** | Execution feedback flows into memory, training, and distillation, producing reusable capability and system improvement. | [System Improvement](workflows.md#system-improvement) · [Future Directions](#future-directions) |

**Takeaways.** Computational reuse can reduce repeated work, while candidate coverage and evidence sufficiency shape which judgments a model can resolve reliably. Collaboration pays off only when additional processing addresses unresolved difficulties, and it also produces experience that can improve future decisions. We identify candidate construction, adaptive collaboration, and capability internalization as connected research directions.

<a id="typed-decision-interface"></a>

## 🧩 Typed Decision Interface

A typed decision model answers a request $r=(s,q,\tau,\Gamma)$, where $s$ is the evidence state, $q$ the question, $\tau$ the response type, and $\Gamma$ the permitted answer space. Both $q$ and $\Gamma$ are supplied at inference time, so one model can serve many changing decision tasks through a common interface. Jev exposes three text primitives, and the figure below adds `Box` for image grounding:

<p align="center">
<a href="../assets/typed_judgments.pdf"><img src="../assets/typed_judgments.png" width="420" alt="Typed judgments in a customer-support scenario: Choice, Noul, Score, and Box."/></a>
</p>

<p align="center"><sub><i>Typed judgments in a customer-support scenario. <code>Choice</code> selects a team, <code>Noul</code> assesses a proposition, <code>Score</code> rates urgency, and <code>Box</code> locates an object in an image. Each request specifies how the output should be interpreted.</i></sub></p>

| Primitive | Question it answers | Output |
| :--- | :--- | :--- |
| `Choice` | Which supplied option should be taken? | Probabilities over the candidate set |
| `Noul` | Is this proposition true? | Probability that it holds |
| `Score` | Where does the case fall on an ordered scale? | Distribution over rating levels |
| `Box` | Where is the object in the image? | Bounding-box coordinates |

We analyze every system in the survey along three shared dimensions:

| Dimension | Meaning | Typical failure when it is inadequate |
| :--- | :--- | :--- |
| **Decision space** $D_t$ | Available answers, task actions, and computational operations | The correct option is absent, so normalization still picks a wrong one |
| **Information state** $I_t$ | Observations, evidence, memory, and intermediate results | Overconfident judgments on missing or stale evidence |
| **Computation policy** | Combines a judgment with task context to act, acquire evidence, escalate, or verify | Extra computation spent where it cannot correct the error |

System 1 and System 2 are used here as **computational roles** rather than fixed model categories: fast judgment applies learned capabilities with limited deliberation, while deliberate reasoning adds search, analysis, and verification. Both roles can live in one model or be split across cooperating components.

<a id="evolution"></a>

## 🌳 Evolution of Decision Models

Jev-like models grow out of five research lines that make learned prediction reusable across changing decision tasks. Classic lines run up to 2025; the post-Jev wave (from **15 Sep 2026**) is shown on a finer time axis. Click any figure in this guide to open the original vector PDF.

<p align="center">
<a href="../assets/decision_model_tree.pdf"><img src="../assets/decision_model_tree.png" width="720" alt="Evolution of decision models along five research lines: discriminative prediction, representation matching, LM probability readout, candidate/query structure, and iterative/adaptive computation."/></a>
</p>
<p align="center"><sub><i>Timeline of representative decision models and their technical foundations, organized into five directions. The vertical band marks Jev's introduction on 15 September 2026, separating earlier foundations from subsequent developments.</i></sub></p>

<a id="discriminative-prediction"></a>

### 1. Discriminative Prediction

From fixed-label classifiers and NLI-based zero-shot classification to encoders that read candidate descriptions together with the evidence.

[Related papers and resources](references.md#discriminative-prediction).

<a id="representation-matching"></a>

### 2. Representation Matching

Requests and candidates are embedded separately and compared, enabling cached candidate representations and order-invariant scoring.

[Related papers and resources](references.md#representation-matching).

<a id="lm-probability-readout"></a>

### 3. LM Probability Readout

Candidate scores are read from the answer-token likelihoods of existing LLMs, with or without light adaptation.

[Related papers and resources](references.md#lm-probability-readout).

<a id="candidate-query-structure"></a>

### 4. Candidate / Query Structure

Architectures that make the comparison between options explicit, isolate candidate scoring, or share one evidence encoding across many questions.

[Related papers and resources](references.md#candidate-query-structure).

<a id="iterative-adaptive-computation"></a>

### 5. Iterative / Adaptive Computation

Mechanisms that control how much processing precedes a judgment, from adaptive computation time to looped and fast–slow decision models.

[Related papers and resources](references.md#iterative-adaptive-computation).

<a id="future-directions"></a>

## 🔭 Challenges and Future Directions

The effectiveness of a Jev-like model depends on more than the quality of its individual predictions: its decisions depend on the alternatives and evidence it receives, and the value of its judgments depends on how the surrounding system uses them. This points to three connected challenges: constructing decision spaces that contain useful choices, adapting collaboration to task needs, and learning from deliberation to improve future decisions.

<a id="research-agenda"></a>

### Research Agenda

<div align="center">

| Research question | Evaluation strategy | Key criteria |
| :--- | :--- | :--- |
| ***Decision-space design*** | | |
| **RQ 1:** When should candidates be revised? | Add, remove, or clarify candidates on the same task states; use retrieval and further reasoning as baselines. | Candidate coverage, selection accuracy, and revision cost. |
| ***Runtime collaboration*** | | |
| **RQ 2:** When does assistance improve decisions? | Measure which errors assistance corrects and which new errors it introduces under a fixed total budget. | Correction rate, introduced errors, and total cost. |
| ***Learning from deliberation*** | | |
| **RQ 3:** Which capabilities can be internalized? | Test direct predictions on new rule combinations and longer reasoning chains after training with deliberation. | Transfer accuracy, inference cost, and assistance demand. |
| **RQ 4:** What makes supervision reliable? | Check that the learner has enough evidence to support each label. Change key evidence and test predictions against independently verified answers. | Evidence sensitivity and appropriate abstention. |
| **RQ 5:** Can adaptation be sustained? | Track performance on new and earlier tasks over successive updates, with fixed supervision as a baseline. | Generalization, forgetting, and cumulative cost. |

</div>

### Expanding Decision Spaces

A Jev-like model cannot select an action that is absent from its candidate set. Open questions are how to recognize and revise an inadequate set, how to separate failures to *propose* from failures to *select*, and when to prefer candidate revision over retrieval or further reasoning.

[Related papers and resources](references.md#expanding-decision-spaces).

### Adaptive Collaboration

Predicting an error is not the same as predicting whether assistance will fix it. Systems must learn which form of help (retrieval, reasoning, or deferral) to request, from logs that only reveal the outcome of the chosen operation, and under shifting task distributions.

[Related papers and resources](references.md#adaptive-collaboration).

### Reasoning Internalization and Co-Evolution

Deliberation resolves hard cases and produces experience that can be distilled back into fast judgment. The open question is whether this reciprocal loop transfers beyond familiar examples, rests on supervision that matches the learner's inputs, and can be sustained across changing tasks without forgetting.

[Related papers and resources](references.md#reasoning-internalization-and-co-evolution).

<a id="news"></a>

## 📰 News

- **[2026/12/06]** <img src="../assets/jevlimit_logo.png" height="16" alt="JevLimit logo"/> We release [**JevLimit**](benchmarks.md#jevlimit), a comprehensive benchmark for Jev-like decision models, together with the updated survey ([PDF](../Jev-Like_Models_and_Decision_Systems_A_Survey.pdf)). The [project website](https://omniai-lab-cuhksz.github.io/Jev_Survey/) walks through typed judgments and the benchmark. Code and data are coming soon.
- **[2026/11/20]** 📢 Our survey is now available on [Preprints.org](https://www.preprints.org/manuscript/202611.2129/v1).
- **[2026/11/18]** 📄 The survey paper is finalized ([PDF](../Jev-Like_Models_and_Decision_Systems_A_Survey.pdf)).
- **[2026/11/10]** 🚀 We release **Jev Survey**, a curated collection of papers, models, and benchmarks on Jev and typed decision models.
