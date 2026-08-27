# Project Sentinel

**AI-led development. Local-first operation. Operator controlled.**

Project Sentinel is the wider engineering project behind **Sentinel**, an experimental local assistant being developed to support authorised penetration testing, cybersecurity learning and technical research.

Its purpose is to reduce the cognitive overhead surrounding an assessment. Sentinel should help the operator preserve context, follow a sound methodology, recognise gaps, avoid tunnel vision and document work as it happens. It is not intended to replace professional judgement, conduct autonomous penetration tests or invent increasingly clever ways to exploit a target.

## AI-Led Development

Project Sentinel is an AI-led development project and an exploration of what can be built primarily through collaboration with AI. I define its vision, requirements, priorities and boundaries, while OpenAI leads much of the technical design, implementation, testing and documentation.

The project was partly motivated by cloud-based assistants refusing to provide routine shell commands or guidance for security tools once the wider context was identified as penetration testing, even when the same information was readily available through built-in help or public documentation. This encouraged me to build a local assistant for authorised cybersecurity work, operating within boundaries I understand and control.

AI-led development does not mean AI-controlled operation. When Sentinel is being used, the operator defines the objective, evaluates the evidence and decides what happens.

For a fuller account of the development process and the respective contributions, see [[AI-Assisted Development and Authorship]]. The background and guiding principles are documented in [[Origin]] and [[Vision]].

---

## Project Sentinel and Sentinel

**Project Sentinel** is the complete engineering project. This Obsidian vault preserves its vision, requirements, architecture, decisions, roadmap, development history and supporting knowledge.

**Sentinel** is the Python application being built within that project. Its source code and implementation-focused documentation are maintained separately in the [Sentinel repository](https://github.com/ItsNotMe9942/Sentinel).

Keeping them separate allows the software repository to remain focused on the application while this vault records why the system has been designed and developed in its present form.

---

## Intended Role

Sentinel is intended to act as a local workflow, knowledge and coaching assistant. Its value should come from helping the operator remain methodical and attentive, not from trying to outperform the operator at exploitation.

For example, if an operator becomes absorbed in investigating one web service while other discovered services remain unexplored, Sentinel should identify the gap, relate it to the current methodology and ask whether the available evidence justifies that focus. The operator remains responsible for deciding whether to continue or change direction.

During an assessment, Sentinel should eventually be able to:

- maintain the current target, scope, objective and methodology phase;

- record observations, hypotheses, decisions and outstanding questions;

- retrieve relevant methodology, notes and authoritative references;

- identify neglected evidence or incomplete investigative steps;

- accept dictated reasoning without interrupting the operator's workflow;

- timestamp and organise observations and evidence; and

- progressively assemble draft notes and write-ups as the work develops.


Voice capture, automatic timestamping and progressive write-up generation are planned capabilities. They are not part of the current implementation.

---

## Local-First Reasoning

Local reasoning is the preferred operating model for Sentinel. Routine conversation, retrieval, session guidance and documentation assistance should remain on hardware controlled by the operator wherever practical.

The architecture can support different reasoning tiers, but using a hosted Frontier model is not a goal in itself. Frontier reasoning should remain an optional, explicitly authorised fallback for an exceptional task. If local models provide the guidance Sentinel needs, Frontier may not be used at all.

Sentinel does not need to be a general-purpose expert capable of devising novel exploitation strategies. A smaller or more specialised local model may be entirely adequate if it can use good session context and curated knowledge to keep the operator organised, methodical and aware of what may have been overlooked.

Periodic internet research is a separate planned capability. Sentinel may eventually search for useful articles, official documentation and changes in recognised methodology, while retaining publication details and source provenance. Material discovered this way should be reviewed and deliberately promoted into the local knowledge base rather than silently treated as trusted knowledge. Internet access should remain bounded and should not be implied merely because a reasoning model is available.

---

## Control Model

The central operational principle is:

> **A recommendation is not authority to execute.**

Sentinel owns its authoritative state, policy and executable capabilities. A model may analyse information and propose a next step, but it does not gain direct authority over the vault, laboratory, tools or targets.

An executable action must pass the relevant policy checks, receive operator approval where required and resolve to a registered capability. This separation allows reasoning models to change without transferring control of the system to them.

---

## Current Implementation

Sentinel currently provides:

- an interactive local terminal interface;

- structured live session state;

- observation recording and deterministic planning;

- policy evaluation and explicit operator approval;

- registered, bounded capabilities;

- read-only retrieval from an Obsidian knowledge environment;

- bounded, session-aware context assembly;

- a provider-independent Model Gateway; and

- local inference through `llama.cpp` using a small Qwen proving model.


The current regression baseline is:

> **PASS — 137/137 automated tests**

Phase 0 established the control architecture independently of model quality. The Foundation Release has since connected live session state, vault retrieval, bounded context and a real local model while preserving the separation between reasoning and execution authority.

Sentinel is usable as an early local prototype, but it does not yet provide persistent session resumption, mature operational knowledge, voice capture, progressive write-up generation, unrestricted vault writing or general tool execution.

The next practical focus is the operational knowledge architecture, beginning with enumeration methodology. Persistent session saving and resumption remain required before the Foundation Release is complete.

Detailed implementation history and completion criteria are maintained in [[Phase 0 - Agent Runtime Prototype]], [[Foundation Release]] and [[Development Log]].

---

## Documentation Guide

- [[Origin]] explains why the project exists.

- [[Vision]] defines its purpose and principles.

- [[AI-Assisted Development and Authorship]] explains how it has been developed.

- [[Requirements]] defines the intended capabilities.

- [[Architecture]] describes the wider system design.

- [[Core Components]] records component responsibilities and implementation status.

- [[Session Model]] defines how engagement state is represented.

- `03 - Decisions/` contains the Architectural Decision Records.

- `04 - Roadmap/` records development increments and completion criteria.

- `05 - Development/` records implementation history and test evidence.


Project Sentinel is being developed in small, documented and testable increments. Its success will be measured by whether it helps the operator work more methodically, preserve understanding and become a more capable penetration tester—not by how much of the assessment it can automate.