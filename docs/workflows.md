<div align="center">

# Agentic Workflows and Applications

**Putting judgments to work, coordinating execution, and learning from outcomes.**

[Project home](../README.md) · [All documentation](README.md) · [Discussion & insights](https://omniai-lab-cuhksz.github.io/Jev_Survey/)

</div>

> **Reading focus**
>
> Study the roles a decision model can serve inside an agent: selecting information, controlling reasoning, reviewing results, and choosing actions. Then follow how these judgments are coordinated across a run and how checked outcomes can support later improvement.

## 🧭 Reading Guide

| Section | What you will learn |
| :--- | :--- |
| **[Information and memory](#information-and-memory-selection)** | Which evidence should reach the reasoner, and what should be retained or retrieved? |
| **[Reasoning control](#computation-and-reasoning-control)** | When should the system route work, acquire information, or intervene in reasoning? |
| **[Verification and action](#verification-and-review)** | How are results checked before the workflow chooses and executes an action? |
| **[Runtime coordination](#runtime-coordination)** | How are control, shared state, pending results, and reused work kept consistent? |
| **[Learning from execution](#system-improvement)** | How can feedback improve models, memory, procedures, and the improvement process itself? |
| **[Domain applications](#domain-applications)** | Where are these judgments used in healthcare, language, industry, and multimodal tasks? |

**Suggested route.** Start with the [workflow overview](#agentic-workflows), then read [coordination](#runtime-coordination) and [system improvement](#system-improvement). For a specific use case, jump to [applications](#domain-applications); for the tests of supplied workflow judgments, see [JevLimit](benchmarks.md#jevlimit).

[Browse papers and resources for this topic →](references.md#agentic-workflows)

For controlled tests of these judgments, see the [agent workflow results](jevlimit-results.md#agent-results) and the [supplementary construction and scoring details](../Supplementary_Materials.pdf#page=5). These results evaluate supplied states; closed-loop task outcomes are discussed separately.

---

<a id="agentic-workflows"></a>

## 🤖 Jev in Agentic Workflows

Inside an agent, typed judgments decide which evidence reaches the reasoner, how much computation to spend, whether a result is acceptable, and which action to take next. Coordinated systems additionally have to hand over control between fast and slow components, keep shared task state consistent, and check whether pending results are still valid.

<p align="center">
<a href="../assets/decision_guided_workflow.pdf"><img src="../assets/decision_guided_workflow.png" width="720" alt="Decision-guided workflow for placing the blue cup on the plate."/></a>
</p>
<p align="center"><sub><i>Decision-guided workflow. Given an instruction to place the blue cup on the plate, the system (a) observes the scene and checks the available objects, (b) constructs candidate actions and filters them by feasibility, (c) selects the option that best matches the instruction, (d) reviews and executes the action, and (e) verifies the outcome against the goal to decide whether the task is complete or needs another attempt.</i></sub></p>

The taxonomy below maps the works collected in this section onto workflow roles and domains (§5.1), runtime coordination (§5.2), and system self-improvement (§5.3).

<p align="center">
<a href="../assets/agentic_taxonomy.pdf"><img src="../assets/agentic_taxonomy.png" width="720" alt="Taxonomy of Jev in agentic workflows and coordinated systems."/></a>
</p>
<p align="center"><sub><i>Taxonomy of Jev in agentic workflows and coordinated systems. Workflow components cover information and memory selection, computation and reasoning control, verification and review, and action selection, together with domain-specific applications. Runtime coordination covers scheduling and task updates and reuse. Decision-guided self-improvement distinguishes feedback-driven system improvement from improving the improver. A study may appear in multiple branches when it supports distinct mechanisms.</i></sub></p>

<a id="information-and-memory-selection"></a>

### Information and Memory Selection

#### Memory Organization and Compaction

[Related papers and resources](references.md#memory-organization-and-compaction).

#### Retrieval Routing and Candidate Selection

[Related papers and resources](references.md#retrieval-routing-and-candidate-selection).

#### Record-Level Selection and Aggregation

[Related papers and resources](references.md#record-level-selection-and-aggregation).

<a id="computation-and-reasoning-control"></a>

### Computation and Reasoning Control

#### Model and Worker Routing

[Related papers and resources](references.md#model-and-worker-routing).

#### Information Acquisition

[Related papers and resources](references.md#information-acquisition).

#### Answer Readout and Reasoning Control

[Related papers and resources](references.md#answer-readout-and-reasoning-control).

#### Behavior Monitoring and Intervention

[Related papers and resources](references.md#behavior-monitoring-and-intervention).

<a id="verification-and-review"></a>

### Verification and Review

#### Quality Review

[Related papers and resources](references.md#quality-review).

#### Policy Compliance

[Related papers and resources](references.md#policy-compliance).

#### Scoring for Output Improvement

[Related papers and resources](references.md#scoring-for-output-improvement).

<a id="action-selection"></a>

### Action Selection

#### Tool and Action Selection

[Related papers and resources](references.md#tool-and-action-selection).

#### Action Evaluation and Refinement

[Related papers and resources](references.md#action-evaluation-and-refinement).

#### Mapping Decisions to Action

[Related papers and resources](references.md#mapping-decisions-to-action).

<a id="runtime-coordination"></a>

### Runtime Coordination

Fast and slow components run at different speeds, so a coordinated system must decide when to wait, who controls the next step, and which earlier work is still valid after new observations or request changes.

**⏱️ Scheduling.** Dependencies decide which work can proceed and which must await a pending result, and reasoning triggers must specify who controls the next step.

#### Continuing or Waiting for Results

[Related papers and resources](references.md#continuing-or-waiting-for-results).

#### Reasoning and Transferring Control

[Related papers and resources](references.md#reasoning-and-transferring-control).

**🔄 Task updates and reuse.** Execution results and new observations feed back through the reasoning–action loop; coordination then governs state updates, reuse of earlier work, and result validity when requests change.

#### Updating Task State and Progress

[Related papers and resources](references.md#updating-task-state-and-progress).

#### Checking and Reusing Work

[Related papers and resources](references.md#checking-and-reusing-work).

#### Request Changes and Outdated Results

[Related papers and resources](references.md#request-changes-and-outdated-results).

<a id="system-improvement"></a>

<a id="recursive-self-improvement"></a>

### Decision-Guided System Improvement

Execution feedback can also guide revisions that carry over to subsequent runs, to input features, policies, downstream learners, and harnesses. Recursive self-improvement (RSI) extends this use of feedback to the procedures that select, evaluate, and organize further improvements.

#### Feedback-Driven System Improvement

[Related papers and resources](references.md#feedback-driven-system-improvement).

#### Improving the Improver

[Related papers and resources](references.md#improving-the-improver).

<a id="domain-applications"></a>

## 🏥 Domain Applications

Domain studies include both hosted Jev applications and separately developed Jev-style models, often used without any generative agent. The figure shows how task-specific judgments are expressed as structured decisions.

<p align="center">
<a href="../assets/domain_applications.pdf"><img src="../assets/domain_applications.png" width="420" alt="Representative applications of decision models across six domains."/></a>
</p>
<p align="center"><sub><i>Representative applications across six domains: (a) healthcare, (b) language and speech, (c) recommendation and data matching, (d) legal analysis, (e) industry, and (f) multimodal understanding.</i></sub></p>

### Healthcare and Education

[Related papers and resources](references.md#healthcare-and-education).

### Language and Speech

[Related papers and resources](references.md#language-and-speech).

### Recommendation and Data Matching

[Related papers and resources](references.md#recommendation-and-data-matching).

### Scientific, Legal, and Social Analysis

[Related papers and resources](references.md#scientific-legal-and-social-analysis).

### Industry and Infrastructure

[Related papers and resources](references.md#industry-and-infrastructure).

### Embodied and Multimodal Decisions

[Related papers and resources](references.md#embodied-and-multimodal-decisions).

### Security

[Related papers and resources](references.md#security).
