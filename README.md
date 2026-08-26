# Project Sentinel

**Human-led. AI-assisted. Operator controlled.**

Project Sentinel is the wider engineering project behind **Sentinel**, an experimental local intelligence and workflow system being developed first around authorised penetration testing, security research and learning.

Rather than building an autonomous security agent and attempting to constrain it afterwards, Project Sentinel starts from the opposite assumption:

> **AI may reason, recommend and assist — but authority belongs to the operator.**

The project explores how local AI reasoning, structured session state, durable knowledge, security tooling and human oversight can be combined into a coherent system while preserving explicit boundaries around state, policy, execution and data egress.

Project Sentinel is intended to reduce the cognitive overhead surrounding technical work.

The long-term system should help maintain engagement context, surface relevant knowledge and methodology, organise evidence, preserve reasoning, support documentation and assist with repeatable workflows so that the operator can devote more attention to understanding the problem itself.

For a transparent account of how I have developed this project with OpenAI, see [[AI-Assisted Development and Authorship]].

---

## Project Sentinel and Sentinel

The distinction between **Project Sentinel** and **Sentinel** is intentional.

### Project Sentinel

Project Sentinel is the overall engineering project.

This repository is the **Project Sentinel Vault** and acts as the project's architectural and development record.

It contains:

- vision and guiding principles;

- requirements;

- architecture;

- Architectural Decision Records;

- roadmap and release planning;

- development history;

- test records;

- implementation rationale;

- hardware planning;

- security and trust boundaries;

- Standard Operating Procedures;

- future capability design.


The Project Sentinel Vault is maintained in Obsidian and evolves alongside the software.

Project Sentinel may form one part of the operator's wider Obsidian knowledge base.

### Sentinel

Sentinel is the Python application being built as part of Project Sentinel.

The Sentinel software repository remains separate from the Obsidian vault.

Its current implementation contains:

- structured engagement state;

- observation parsing;

- deterministic planning;

- policy evaluation;

- explicit operator approval;

- capability registration and bounded execution;

- operator-facing session state;

- an interactive terminal command loop;

- a read-only Obsidian Vault Adapter;

- conversational retrieval coordination;

- bounded Context Management;

- session-aware reasoning;

- a provider-independent Model Gateway;

- a real local `llama.cpp` model provider;

- automated regression tests.


Sentinel application repository:

[Sentinel](https://github.com/ItsNotMe9942/Sentinel)

This separation allows the software repository to remain focused on implementation while the Project Sentinel Vault preserves the architectural reasoning and engineering history behind it.

---

## Core Principle

Project Sentinel is based on a simple control principle:

> **A recommendation is not authority to execute.**

Reasoning and execution are deliberately separated.

A planner or language model may recommend or propose something, but Sentinel retains control over authoritative state and executable behaviour.

For an executable action to proceed through the current control architecture, it must:

1. pass policy;

2. receive operator approval where required;

3. resolve to an explicitly registered capability.


The introduction of a real local language model has not changed this principle.

The current model has no direct authority over:

- engagement state;

- policy;

- approval;

- vault mutation;

- capability registration;

- execution.


---

## Development Naming

Project Sentinel distinguishes development increments from software release versions.

Current development history includes:

```
Phase 0
├── Phase 0.1 — Minimal Control Loop
└── Phase 0.2 — Structured State and Capability Registry

Foundation Release
├── Foundation 0.1 — Model Gateway Boundary
├── Foundation 0.2 — Vault Retrieval and Context Pipeline
└── Foundation 0.3 — First Usable Local CLI and Local Reasoning Integration
```

These numbers describe development increments.

They are not semantic software versions.

Formal versions such as `v0.1.0` or `v1.0.0` are reserved for future software releases and are not currently in use.

---

## Development Approach

Project Sentinel is developed through small, understandable and testable increments.

```
Design
  |
  v
Document
  |
  v
Implement
  |
  v
Test
  |
  v
Review
  |
  v
Grow
```

Architecture and documentation evolve alongside implementation rather than being reconstructed after the software has already changed.

The objective is not to maximise capability as quickly as possible.

The objective is to ensure Sentinel remains understandable, testable and operator-controlled as its capabilities grow.

---

# Phase 0 — Agent Runtime Prototype

**Status: COMPLETE at prototype level.**

Phase 0 validated Sentinel's control architecture independently of AI model quality.

It proved that Sentinel can:

- maintain engagement state;

- accept structured observations;

- propose a next action;

- evaluate the action through policy;

- preserve operator approval;

- resolve bounded capabilities;

- record successful actions;

- operate independently of a reasoning model.


Phase 0 completed with:

> **PASS — 22/22 automated tests**

The key invariant established during Phase 0 remains:

> **Planning does not create execution authority.**

---

# Foundation Release

**Status: IN PROGRESS**

The Foundation Release introduces intelligence, knowledge retrieval, context and continuity around the proven Phase 0 control architecture.

The fundamental constraint remains:

> **Models may reason and propose. Sentinel controls whether anything happens.**

---

## Foundation 0.1 — Model Gateway Boundary

**Status: VERIFIED — 22nd August 2026**

Foundation 0.1 established the provider-independent reasoning boundary.

It introduced:

- `ModelRequest`;

- `ModelResponse`;

- `ModelProvider`;

- `ModelGateway`;

- fake-provider substitution;

- prompt validation.


The complete regression suite reached:

> **PASS — 25/25 automated tests**

No real model was required at this stage.

---

## Foundation 0.2 — Vault Retrieval and Context Pipeline

**Status: VERIFIED — 23rd August 2026**

Foundation 0.2 established:

- read-only Markdown retrieval;

- recursive vault search;

- nested notes;

- path-traversal protection;

- Obsidian wikilink awareness;

- ambiguity handling;

- provenance-preserving `VaultNote` objects;

- bounded context selection;

- one-hop linked-note retrieval;

- unresolved-link tracking;

- a Reasoning Service connecting retrieval to the Model Gateway.


The complete Sentinel regression suite reached:

> **PASS — 61/61 automated tests**

---

## Foundation 0.3 — First Usable Local CLI and Local Reasoning Integration

**Status: VERIFIED — 23rd August 2026**

Foundation 0.3 establishes the first genuinely usable local Sentinel workflow.

### Session Layer

A `SentinelSession` now provides operator-facing live session state.

It tracks:

- target;

- objective;

- methodology phase;

- observations;

- findings;

- completed actions;

- evidence references.


State remains owned by Sentinel.

The language model receives only a read-only snapshot.

### Hybrid Terminal Interface

Sentinel now runs as a persistent terminal application.

Explicit slash commands perform deterministic operations:

```
/target
/objective
/phase
/observe
/status
/search
/open
/ask
```

Ordinary text is treated as a reasoning request.

This distinction allows explicit state mutation while preserving natural conversation.

### Conversational Retrieval

The Context Manager now supports simple conversational query decomposition.

A question such as:

```
What does my vault say about Proxmox?
```

can retrieve notes containing the meaningful term `Proxmox` without requiring the full sentence to appear verbatim.

### Hard Context Budget

Live testing exposed that limiting the number of notes alone does not reliably limit model context size.

The Context Manager therefore now enforces both:

- maximum note count;

- maximum model-facing character budget.


The current content budget is:

```
12,000 characters
```

This is an initial deterministic approximation.

### Session-Aware Reasoning

The model prompt now combines:

```
OPERATOR QUERY
+
CURRENT SESSION
+
RETRIEVED KNOWLEDGE
+
UNRESOLVED VAULT LINKS
```

The current live session can therefore influence reasoning without being owned by the model.

### Real Local Model

The first real local provider uses:

```
LlamaCppProvider
        ↓
llama.cpp
        ↓
Qwen3 1.7B Q4_K_M
```

The development model server runs locally on the Mac and listens only on loopback:

```
127.0.0.1:8080
```

The current small Qwen model is a proving engine rather than a permanent model choice.

### First End-to-End Live Reasoning

A live Foundation session was successfully exercised with:

```
Target: 10.10.10.10
Objective: web enumeration
Phase: enumeration

Observations:
- 80/tcp open http
- The login page appears to be custom-built
```

The operator asked:

```
Given my current session and the knowledge in my vault, what should I focus on next?
```

Sentinel successfully:

- preserved live session state;

- retrieved real Obsidian knowledge;

- bounded model context;

- preserved source paths;

- generated a real local model request;

- returned a visible locally generated answer.


The full regression baseline is now:

> **PASS — 137/137 automated tests**

---

# Current Foundation Architecture

```
Operator
    ↓
Sentinel CLI
    ↓
SentinelSession
    ↓
Context Manager
    ↓
Vault Adapter
    ↓
Obsidian Knowledge
    ↓
Bounded Working Context
    ↓
Reasoning Service
    ↓
Model Gateway
    ↓
LlamaCppProvider
    ↓
llama.cpp
    ↓
Qwen3 1.7B
    ↓
Sentinel Response
```

The existing Phase 0 control path remains separate and authoritative for executable behaviour.

---

# What Is Useful Today?

Sentinel can currently be launched locally and used to:

- set an engagement target;

- set an operator objective;

- set a methodology phase;

- record structured observations;

- record free-form observations;

- inspect current session state;

- search a real Obsidian knowledge root;

- open retrieved Markdown notes;

- ask natural-language questions;

- combine live session context with retrieved knowledge;

- send bounded context to a real local model;

- show the source paths used for reasoning.


This is deliberately basic.

It is now useful enough to begin exposing real workflow problems through use rather than designing every future capability in the abstract.

---

# Current Limitation

The first live model verification used only the Project Sentinel documentation directory as the configured knowledge root.

As a result, an operational web-enumeration question retrieved Project Sentinel Requirements and Architecture material rather than dedicated penetration-testing methodology.

The reasoning pipeline worked correctly with the knowledge supplied.

The next meaningful knowledge step is therefore to connect Sentinel to the broader Obsidian vault and provide useful pentesting methodology, SOPs, templates and lab context.

---

# Knowledge and the Obsidian Vault

The wider Obsidian vault is intended to become Sentinel's broad operator-controlled knowledge base.

It may eventually contain:

- Project Sentinel documentation;

- penetration-testing methodology;

- Standard Operating Procedures;

- laboratory documentation;

- previous engagements;

- machine write-ups;

- templates;

- personal technical knowledge;

- other operator-curated knowledge.


Project Sentinel itself is therefore only one knowledge domain.

Sentinel should retrieve across the broader configured knowledge environment while preserving source provenance and explicit boundaries.

The current Vault Adapter remains read-only.

---

# Reasoning Tiers

Project Sentinel defines three logical reasoning tiers:

- **Local Fast**

- **Local Reasoning**

- **Frontier**


The first real proving model currently occupies the Local Fast role.

Frontier remains optional and explicitly controlled.

External reasoning must never implicitly grant access to:

- the web;

- laboratory systems;

- local tools;

- the vault;

- private engagement data.


---

# Remaining Foundation Work

The Foundation Release is not yet complete.

Important remaining areas include:

- broader Obsidian knowledge integration;

- pentesting methodology and SOP retrieval;

- useful templates and write-up workflows;

- persistent sessions;

- session resumption;

- hypotheses and decisions;

- operator reasoning capture;

- persistent memory;

- improved retrieval relevance;

- token-aware context budgeting;

- Reference Corpus retrieval;

- evidence workflows;

- continued integration between reasoning and the Agent Runtime;

- eventual voice capture after the text workflow is better understood.


---

# Vault Structure

The Project Sentinel Vault is organised around the responsibilities involved in designing, developing and operating the system.

```
Project Sentinel
├── Vision
├── Requirements
├── Architecture
├── Decisions
├── Roadmap
├── Development
├── Testing
├── Hardware
├── Models
├── Plugins
├── SOPs
└── Supporting project knowledge
```

The exact structure will continue to evolve.

The purpose of the Project Sentinel Vault is to preserve:

- what the system is intended to become;

- why architectural decisions were made;

- what has actually been implemented;

- how behaviour was verified;

- what failed during development;

- why changes were made;

- what remains planned.


---

# Project Status

**Project Sentinel:** Active development

**Phase 0 — Agent Runtime Prototype:** Complete

**Phase 0.1 — Minimal Control Loop:** Verified

**Phase 0.2 — Structured State and Capability Registry:** Verified

**Foundation Release:** In progress

**Foundation 0.1 — Model Gateway Boundary:** Verified

**Foundation 0.2 — Vault Retrieval and Context Pipeline:** Verified

**Foundation 0.3 — First Usable Local CLI and Local Reasoning Integration:** Verified

**Current Sentinel regression baseline:** 137/137 tests passing

**Current operator interface:** Local terminal CLI

**Current local model runtime:** llama.cpp

**Current proving model:** Qwen3 1.7B Q4_K_M

**Next practical focus:** broader Obsidian knowledge integration and real pentesting workflow use

Project Sentinel is deliberately being built from the control architecture outward.

Capability will grow.

The boundaries controlling that capability must grow with it.