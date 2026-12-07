<div align="center">

# Building Jev Models

**Representations, supervision, and computation behind a judgment.**

[Project home](../README.md) · [All documentation](README.md) · [Discussion & insights](https://omniai-lab-cuhksz.github.io/Jev_Survey/)

</div>

> **Reading focus**
>
> Follow the construction of a Jev-like model from its pretrained backbone to a typed output. Compare how candidates are encoded, which parts of the model are trained, and how much reasoning happens before the decision.

## 🧭 Reading Guide

| Section | What you will learn |
| :--- | :--- |
| **[Decision readout](#decision-readout)** | How are request and candidate representations turned into scores? |
| **[Learning methods](#learning-methods)** | What can labels, teacher judgments, reasoning traces, and task feedback teach? |
| **[Inference strategies](#inference-strategies)** | When is a direct judgment enough, and when does computation adapt? |
| **[Representative models](#representative-models)** | How do reviewed systems differ in architecture, modality, training, and inference? |
| **[Advantages and limitations](#advantages-and-limitations)** | Where does computation reuse help, and what can make judgments unreliable? |

**Suggested route.** Read [decision readout](#decision-readout) → [learning methods](#learning-methods) → [inference strategies](#inference-strategies), then use the [model comparison](#representative-models) to connect the designs. Continue with [datasets and benchmarks](benchmarks.md) to see how these capabilities are evaluated.

[Browse papers and resources for this topic →](references.md#building-jev-models)

---

<a id="building-jev-models"></a>

## 🧠 Building Jev Models

A pretrained language model already encodes much of what a judgment needs. Turning it into a Jev-like model requires a **readout** that maps representations to typed decisions, **learning signals** that shape those decisions, and an **inference strategy** that decides how much computation precedes the output.

<p align="center">
<a href="../assets/model_architectures.pdf"><img src="../assets/model_architectures.png" width="720" alt="Representative architectures for decision models."/></a>
</p>
<p align="center"><sub><i>Representative architectures for decision models. (a) An LLM scores candidate label tokens through its vocabulary head. (b) An LLM uses a dedicated decision head. (c) An encoder-based model uses a decision head. (d) Separate encoders represent the request and candidate descriptions for similarity scoring. The lower panel illustrates an optional multimodal input configuration.</i></sub></p>

<a id="decision-readout"></a>

### Decision Readout

The survey groups models by how they encode the candidates. A joint encoder reads the request and the whole list together. A candidate-wise cross-encoder reads each request–candidate pair separately. A factorized model encodes the request and candidates separately, so it can reuse candidate vectors across requests.

#### Vocabulary-Based Readout

A joint encoder can assign each candidate a code and score it with the vocabulary head. Some models correct for label or order priors. Others use a compact head over answer codes.

[Related papers and resources](references.md#vocabulary-based-readout).

#### Decision-Specific Scorers

A dedicated head scores candidates from backbone hidden states, either jointly encoded or per option.

[Related papers and resources](references.md#decision-specific-scorers).

#### Candidate Interactions

Whether a candidate's score may depend on the other candidates: isolated scoring versus set-aware scoring with a null outcome.

[Related papers and resources](references.md#candidate-interactions).

#### Shared Computation

Models can reuse evidence across questions, add image or audio encoders, or share computation between decision and generation.

[Related papers and resources](references.md#shared-computation).

<a id="learning-methods"></a>

### Learning Methods

#### Training-Free Use of Pretrained Models

Read candidate likelihoods from frozen weights, calibrate with a fitted temperature, or shortlist and compare.

[Related papers and resources](references.md#training-free-use-of-pretrained-models).

#### Choosing What to Train

Update the readout, the backbone (e.g., via LoRA), or only one side of a dual encoder.

[Related papers and resources](references.md#choosing-what-to-train).

#### Labels and Teacher Judgments

Gold labels, ordinal targets, soft teacher distributions, counterfactual edits, order-consistency, and on-policy recovery states.

[Related papers and resources](references.md#labels-and-teacher-judgments).

#### Reasoning Traces

Distilling explicit or latent reasoning into decision capability, from curriculum and masked self-distillation to on-policy distillation.

[Related papers and resources](references.md#reasoning-traces).

#### Task Feedback

Using decision quality as a reward for reasoning, and decision signals as supervision for other learners.

[Related papers and resources](references.md#task-feedback).

<a id="inference-strategies"></a>

### Inference Strategies

After encoding a request, a model can read out a decision directly, follow a preset reasoning procedure, or adapt its computation before or during reasoning.

<p align="center">
<a href="../assets/inference_strategies.pdf"><img src="../assets/inference_strategies.png" width="420" alt="Four inference strategies for Jev-style decision making."/></a>
</p>

<p align="center"><sub><i>Four inference strategies for Jev-style decision making, distinguished by the use of extra reasoning and the point at which computation can adapt.</i></sub></p>

| Strategy | Extra reasoning | When computation adapts |
| :--- | :--- | :--- |
| (a) Direct judgment | None | Never |
| (b) Fixed reasoning | Preset tokens or latent loops | Never |
| (c) Adaptive planning | Chosen per request | Before reasoning starts |
| (d) Adaptive control | Extended or stopped on the fly | During reasoning |

#### Direct Judgment

[Related papers and resources](references.md#direct-judgment).

#### Fixed Reasoning

[Related papers and resources](references.md#fixed-reasoning).

#### Adaptive Planning Before Reasoning

[Related papers and resources](references.md#adaptive-planning-before-reasoning).

#### Adaptive Control During Reasoning

[Related papers and resources](references.md#adaptive-control-during-reasoning).

<a id="representative-models"></a>

### Representative Models

The updated comparison below follows [Supplementary Table S1, p. 2](../Supplementary_Materials.pdf#page=2), which organizes reusable decision models by **candidate-encoding topology**. The full catalogue is in the supplement; these representative rows connect the readout, learning, and inference sections above.

Names and backbones follow S1's reviewed configurations. A model family can have other releases in the [benchmark result tables](jevlimit-results.md), so a family name alone does not establish checkpoint identity.

| Model | Backbone | Input | Readout / mechanism | Training and updates | Inference |
| :--- | :--- | :---: | :--- | :--- | :---: |
| **Joint encoding · token-indexed** | | | | | |
| LLM-as-Jev | Qwen3.5 | T | Answer-code likelihoods; unchanged LM head | None; frozen | D / F |
| AnyJev | Gemma 4-31B | T | Restricted token logits; bidirectional full attention | Not reported | D |
| SII-Decision | Qwen3.8-27B | T | Answer-code probabilities | Self-distillation; full-rank updates | D |
| Intern-Decision | Qwen3.5 | M | Slot-wise logits from masked JSON slots | SFT; language updates, vision/projector frozen | D |
| Visual Jev | Qwen3-VL | M | Question-wise code logits; shared visual prefix | SFT; LoRA, vision frozen | D |
| StartLux-Decision | Qwen3.5 architecture | M | Initial / reasoned probabilities; confidence gate | SFT → RLCD2; full / LoRA, vision frozen | B |
| GLiDE | Qwen3.8-27B | T | 255-code linear scores; bidirectional attention | Distillation + SFT; teacher-stage LoRA then full conversion | D / F |
| **Joint encoding · candidate-indexed** | | | | | |
| Laya | ModernBERT | T | Option-marker scores; two-layer transformer | RLCD; full updates | D |
| KEV | Qwen3.8-27B | T | Question–option similarity; bilinear pointer | SFT; full + head | D |
| UniJev | Qwen3.5-9B | M | Question–option similarity; bilinear pointer | SFT → CORA; LoRA + head, vision merger trained | D |
| LEV | Ouro-2.6B | T | Depth-wise option scores; shared pointer | SFT + distillation; LoRA + head | F |
| RSI-Jev | Qwen3.5-4B | M | Cross-attention option scores; multi-depth MLP | SFT + knowledge retention; full + heads, vision frozen | D / C |
| FunDM | Qwen3-8B | T | Contextual option scores; truncated LM and bilinear head | Teacher KL; head only | D |
| **Candidate-wise cross-encoding** | | | | | |
| Open-Jev | Qwen3.8 | T | Independent option scores; per-option LM | Cross-entropy + Brier; LoRA + head | D |
| **Factorized encoding** | | | | | |
| Jeva | Qwen3.5-4B | T | Set-conditioned similarity; dual encoder and set mixer | SFT; LoRA + head | D |
| CLM | Qwen3-8B | T | Request–option similarity; dual encoder and projection | Contrastive; heads only | D |
| MetaEncoder | MG-30B | M | Request–option dot product; multimodal bi-encoder | Contrastive; update scope unreported | D |

**Input:** T text; M text with images or video. **Inference:** D direct judgment; F fixed reasoning; B adaptive planning before reasoning; C adaptive control during reasoning. Fixed latent loops are F; RSI-Jev's automatic exit is C. Repeated input or option-order readings without generated reasoning remain D. SFT is supervised fine-tuning; KL is Kullback–Leibler divergence; LoRA denotes low-rank adapters. Update scopes and frozen branches retain the supplement's qualifications.

[Full architecture catalogue and notes →](../Supplementary_Materials.pdf#page=2)

<a id="advantages-and-limitations"></a>

<a id="reliability-and-limitations"></a>

### Advantages and Limitations

| | Summary |
| :--- | :--- |
| ⚡ **Computational cost** | Returning a judgment without an extended response cuts output tokens, and shared context encoding or cached candidates avoid repeated work. Savings depend on architecture and workload; extra reasoning and repeated judgments add overhead, so a faster single decision does not always make the whole workflow faster. |
| 🎯 **Judgment quality and reliability** | Every judgment is made inside a specified answer space. `Choice` must distribute mass even when several or no candidates are correct; `Score` can collapse onto a few levels. Order, labels, and candidate composition can shift predictions; confidence thresholds may not transfer across tasks or locales; and missing evidence can produce confident but unsupported decisions. |
| 🧭 **Suitable uses** | Frequent, bounded judgments with sufficient evidence and suitable candidates, such as classification, ranking, verification, and action selection. When options are incomplete, evidence is missing, or further reasoning is needed, a generative model or another component should construct alternatives, acquire information, or reason first. |

[Related papers and resources](references.md#reliability-and-limitations).
