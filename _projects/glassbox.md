---
layout: page
title: Glassbox
description: Argument maps that make LLM reasoning interpretable, inspectable and contestable
img: assets/img/projects/glassbox_logo.svg
og_image: /assets/img/og/glassbox.jpg # link-preview card (1200x630)
importance: 0
category: AI
---

**Year:** 2026

**Glassbox** is a chat system that pairs every answer from a large language model (LLM) with an **argument map**: a typed graph of the
claims behind the answer and how they support or attack each other. It makes the model's stated reasoning _interpretable_, _inspectable_ and
_interactive_.

[Try Glassbox](https://project-glassbox.com) · [Read the paper on arXiv](https://arxiv.org/abs/2611.38626)

{% include figure.liquid loading="eager" path="assets/img/projects/glassbox_interface.png" alt="Glassbox interface with a chat on the left and a QBAF argument map on the right, one node edited by the user" title="The Glassbox interface" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    The Glassbox interface while a user contests an argument map: the chat on the left, the argument map (here a QBAF) on the right, with
    an edited node showing its previous value and the claim's new strength.
</div>

## Why argument maps?

LLMs often give confident answers backed by reasoning that is flawed, or that does not reflect how the model actually reached its answer.
Chain-of-thought prompting exposes the reasoning, but only as free text: before checking it, a reader first has to find the claims and work
out how they relate. Argument maps do that work up front by making claims and their relations explicit, and they have been shown to improve
comprehension and critical thinking. Earlier interactive argumentative LLM systems work on yes/no claims and use QBAFs
alone; Glassbox handles open-ended chat, chooses among four argumentation frameworks per question, and checks every map it produces.

## Interpretable: reasoning as a typed argument map

Each answer's reasoning is expressed in one of four frameworks:

- **Propositional maps:** formulas linked by named inference rules
- **Bayesian maps:** priors and derivations
- **QBAFs** (quantitative bipolar argumentation frameworks): arguments with confidences, joined by support or attack edges
- **Toulmin maps:** claim, grounds, warrant, backing and rebuttal

Propositional and Toulmin maps are read from their structure, while Glassbox computes the strengths in QBAF and Bayesian maps. In **auto
mode**, a selector picks the framework that fits the question (or none) and explains why.

## Inspectable: an ensemble of LLM judges

Every map is checked by a panel of LLM judges _while the answer streams_. As soon as a map is complete, the backend pauses generation and
holds the draft back while the judges vote pass or fail on a rubric of syntax, validity, readability, contrastivity, completeness and
calibration. A map passes on a strict majority. If it fails, the same model repairs it using the judges' feedback, and the repair is judged
again. A slider sets the judge level:

<div class="table-responsive" markdown="1">

| Level  | Judges (_N_) | Max. repairs (_k_) |
| ------ | :----------: | :----------------: |
| none   |      0       |         0          |
| low    |      1       |         1          |
| medium |      3       |         2          |
| high   |      5       |         2          |
| max    |      7       |         3          |

</div>

A judging view shows every run: each judge's vote, the map it judged, and its assessment, so users can see exactly why a map was rejected and
how it was repaired.

{% include figure.liquid loading="lazy" path="assets/img/projects/glassbox_judging.png" alt="Judging view listing two runs: the first draft rejected by two of three judges, the repaired map accepted" title="The judging view" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    The judging view for the example below: the first draft was rejected by two of three judges, and the repaired map (run 2) passed.
</div>

## Interactive: contesting the reasoning

For QBAF and Bayesian maps, users can push back on the reasoning directly in the map: adjust a confidence or prior, add their own argument,
or remove one. The map recomputes immediately, showing each edited node's old value and the resulting shift in the claim. When the user
submits the edits, the model receives them together with all recomputed values and must either adopt them or justify keeping its original
map. Its new map then goes through the judges again.

{% include figure.liquid loading="eager" path="assets/img/projects/glassbox_loops.png" alt="Diagram of the judge loop, which checks and repairs maps during streaming, and the contest loop, which sends user edits back to the model" title="The judge loop and the contest loop" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    The two loops. The judge loop (top) checks and repairs each argument map during streaming; the contest loop (bottom) feeds user edits
    back to the model, whose new map is judged again.
</div>

## Example

**1. Ask.** A researcher asks whether to accept a fourth review request this month. Auto mode chooses a QBAF, since the decision weighs
workload and career benefits against available time. Two of three judges reject the first draft because its supporting arguments are
disconnected from the claim (see the judging view above); the repaired map rates accepting at 40%.

{% include figure.liquid loading="lazy" path="assets/img/projects/glassbox_step1_reply.png" alt="First reply to the review-request question, with a QBAF map rating accepting at 40%" title="The first reply and its argument map" class="img-fluid rounded z-depth-1" %}

**2. Contest.** Without rephrasing the question, the researcher raises the confidence of "you have capacity in your schedule" from 0.60 to
0.90, watches the claim rise to 52%, and submits the edit with a short note explaining why.

{% include figure.liquid loading="lazy" path="assets/img/projects/glassbox_step3_submit.png" alt="User raising a node confidence from 0.60 to 0.90 and submitting the edit with a note" title="Submitting an edit with a note" class="img-fluid rounded z-depth-1" %}

**3. Compare.** The model adopts the edit and drops the "other commitments" attack that the note resolves; two of three judges accept the new
map, and the claim rises to 63%. Compared with plain chat, the researcher has seen why the model leaned towards declining, watched a flawed
map get repaired, and changed the outcome by correcting one assumption.

{% include figure.liquid loading="lazy" path="assets/img/projects/glassbox_step4_after.png" alt="Model's revised reply after the edit, with the claim at 63%" title="The model's reply after the edit" class="img-fluid rounded z-depth-1" %}

## Does it cost accuracy?

Argument maps are only worth having if they don't make the answers worse. With judging disabled to isolate the effect of the maps, we
compared each framework and auto mode against chain-of-thought (CoT) for two models on three benchmarks:

<div class="table-responsive" markdown="1">

| Model               | Benchmark        |   CoT    | Prop. | Toulmin  |   QBAF   |  Bayes.  |   Auto   |
| ------------------- | ---------------- | :------: | :---: | :------: | :------: | :------: | :------: |
| DeepSeek V4.1 Flash | HellaSwag (1000) |   90.0   | 88.0  |   90.9   | **91.4** |   86.5   |   89.8   |
|                     | HLE-MC (563)     |   20.2   | 18.3  | **20.6** |   19.7   |   16.2   |   18.3   |
|                     | StrategyQA (682) |   84.6   | 84.0  |   79.9   |   79.5   | **85.5** |   83.6   |
| Claude Haiku 5.5    | HellaSwag (1000) |   85.8   | 86.2  |   86.0   |   86.2   |   85.8   | **86.5** |
|                     | HLE-MC (563)     |   25.6   | 26.5  |   25.6   |   26.6   | **28.6** |   26.3   |
|                     | StrategyQA (682) | **84.6** | 84.3  |   83.7   |   82.8   |   84.3   |   83.6   |

</div>

Accuracy in %, best per row in bold. Maps stay close to CoT with no systematic loss, and some frameworks score slightly higher, such as
Bayesian maps by 3.0 points on HLE with Claude. The largest drops are on StrategyQA, where Toulmin and QBAF maps trail CoT by about 5 points
with DeepSeek.

**Limitations.** An argument map shows the model's _stated_ reasoning, not its internal computation, and the judges have not yet been
validated against human raters. Next steps are measuring judge–human agreement, testing how faithful maps are under perturbation, and
studying whether maps help people detect injected errors.

## Architecture

Glassbox runs as five services written in React, Go and Python, with both a web frontend and a CLI client. The Go backend streams tokens in
real time (server-sent events) from a multi-vendor LLM runtime, covering both cloud models and local models through Ollama, and relays them
live to the web and CLI clients. A core logic unit (CLU) parses each argument map into typed JSON with a grammar and computes the strengths
of QBAF and Bayesian maps.

## Team and my role

Glassbox was built as a TU Delft Software Project (graded 9.0/10) by five equal contributors, with researchers from Google DeepMind and Google
(Zurich). Among other things, I:

- designed how judging and streaming work together: detecting a completed map mid-answer, pausing generation, and holding the draft until a
  majority of judges accept it or the model repairs it;
- built the contest loop, in which the model receives the user's edits with recomputed values and must adopt them or justify its original
  map;
- built real-time token streaming from the multi-vendor LLM runtime through the Go backend, relayed live to the web and CLI clients.

The work was presented at BNAIC 2026 in Maastricht, and a demo paper has been submitted to ACM IUI 2027.

## Publications

<div class="publications">
{% bibliography --query @*[glassbox=true] %}
</div>
