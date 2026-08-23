# Project Sentinel Architecture

## Purpose

Project Sentinel is a modular, local-first AI assistant for authorised penetration-testing workflows and home-lab operations.

Its role is to help the operator prepare, reason, retrieve knowledge, follow established procedures, capture evidence and maintain structured documentation.

Sentinel must support the operator without silently taking control of the assessment.

---

## Project and Application Naming

**Project Sentinel** is the overarching engineering project, encompassing its architecture, documentation, software and supporting infrastructure.

**Sentinel** is the Python software application being developed as part of Project Sentinel.

The Sentinel source repository remains separate from the Obsidian knowledge base.

Project Sentinel documentation may exist within the wider Obsidian knowledge environment from which Sentinel retrieves operator-controlled knowledge.

Development labels such as **Phase 0.1** and **Foundation 0.3** represent development increments rather than semantic software versions.

---

## Architectural Principles

- **Local first** — sensitive notes, evidence, credentials and lab context remain local unless deliberately shared.
- **Operator controlled** — meaningful state changes and executable actions remain under Sentinel and operator control.
- **Modular** — interfaces, reasoning models, retrieval, tools, displays and persistence remain replaceable.
- **Knowledge centred** — the Obsidian vault is a primary durable knowledge source.
- **Procedure aware** — Sentinel should use documented SOPs and methodology rather than improvise every workflow.
- **Evidence preserving** — observations, reasoning, outputs and decisions should eventually be capturable in repeatable form.
- **Capability separated** — advisory reasoning is distinct from execution authority.
- **Context bounded** — model context should be deliberately selected rather than filled indiscriminately.
- **Fail safe** — unavailable models or integrations should degrade functionality rather than corrupt state or trigger unsafe actions.

---

## High-Level Architecture

```text
┌──────────────────────────────────────────────────────────────┐
│                        Operator                              │
│           Keyboard · Voice · Future Interfaces               │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│                    Interaction Layer                         │
│       CLI current · Voice later · Displays later             │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│               Session / Coordination Layer                   │
│  SentinelSession · Intent · Context · Response coordination  │
└───────────────┬──────────────────────┬───────────────────────┘
                │                      │
┌───────────────▼──────────────┐  ┌────▼───────────────────────┐
│ Knowledge / Context Path     │  │ Control / Capability Path  │
│ Vault Adapter                │  │ Agent Runtime              │
│ Context Manager              |  │ Planner                    │
│ Reasoning Service            │  │ Policy & Approval          │
│ Model Gateway                │  │ Capability Registry        │
└───────────────┬──────────────┘  └────┬───────────────────────┘
                │                      │
┌───────────────▼──────────────┐       │
│ Reasoning Provider           │       │
│ llama.cpp / local model      │       │
└───────────────┬──────────────┘       │
                │                      │
┌───────────────▼──────────────────────▼───────────────────────┐
│                       Lab Environment                        │
│  Mac · Kali · Proxmox · Targets · Network services           │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│                  Logging and Evidence Layer                  │
│       Future audit · evidence · durable session records      │
└──────────────────────────────────────────────────────────────┘
```

---

## Current Foundation Implementation

As of 23rd August 2026, the first complete local reasoning path is implemented and manually verified.

```text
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

The Phase 0 execution/control architecture remains independently available.

The model does not bypass it.

---

## Core Layers

### 1. Interaction Layer

The Interaction Layer provides ways for the operator to communicate with Sentinel.

The current interface is a terminal CLI.

It supports two interaction forms.

Explicit slash commands perform deterministic operations:

```text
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

This distinction prevents casual conversation from silently becoming authoritative state mutation.

Future interfaces may include:

- voice;
- desktop UI;
- multi-monitor displays;
- local web UI.

The Interaction Layer should remain thin.

It passes requests into Sentinel services rather than owning pentesting logic or session state.

---

### 2. Session and Coordination Layer

The current `SentinelSession` owns operator-facing live session context.

It wraps the proven `EngagementState` and adds the current objective.

The session currently represents:

- target;
- objective;
- phase;
- observations;
- findings;
- completed actions;
- evidence.

Interfaces receive immutable status snapshots rather than direct ownership of mutable state.

The current session is in-memory only.

Persistence remains future Foundation work.

See [[Session Model]].

---

### 3. Agent Runtime

The Agent Runtime remains the central control loop for executable behaviour.

It coordinates:

- engagement state;
- planning;
- policy;
- operator approval;
- capability resolution;
- execution;
- completed-action recording.

The Agent Runtime is independent of the reasoning model.

This remains one of Project Sentinel's most important architectural invariants.

> **Planning or reasoning does not create execution authority.**

---

### 4. Context Manager

The Context Manager decides what information enters the current model-facing working context.

It currently handles:

- direct vault matches;
- conversational query decomposition;
- duplicate suppression;
- directly linked knowledge;
- unresolved links;
- note-count limits;
- a hard character-based context budget.

The current model-content budget is 12,000 characters.

This limit was introduced after live testing showed that note count alone could produce prompts larger than the configured model context window.

The long-term Context Manager may additionally consider:

- target relevance;
- objective relevance;
- methodology phase;
- recency;
- confidence;
- information type;
- semantic similarity;
- source quality;
- token budget.

The model does not decide its own unrestricted context.

---

### 5. Knowledge and Memory Layer

The Obsidian vault is intended to become Sentinel's broad operator-controlled durable knowledge base.

Relevant domains may include:

- Project Sentinel documentation;
- lab infrastructure;
- SOPs;
- reusable pentesting knowledge;
- machine and challenge notes;
- previous engagements;
- templates;
- write-ups;
- operator-curated technical knowledge.

The first live Foundation test used only the Project Sentinel documentation directory as a controlled knowledge root.

The broader Obsidian vault remains the intended retrieval scope.

Durable Memory Manager behaviour is not yet implemented.

---

### 6. Vault Adapter

The current Vault Adapter provides read-only local filesystem access to Markdown notes within a configured knowledge root.

It supports:

- nested Markdown retrieval;
- recursive search;
- path and content matching;
- case-insensitive search;
- safe relative-path reads;
- prevention of escape outside the configured root;
- basic Obsidian wikilink resolution;
- alias and heading normalisation;
- ambiguity detection;
- wikilink extraction.

The adapter does not currently create or modify vault files.

Write operations should be added separately with their own permissions and tests.

---

### 7. Reasoning Service

The Reasoning Service prepares selected context for the model.

It combines:

- operator query;
- read-only session snapshot;
- retrieved knowledge;
- provenance;
- unresolved links.

Current prompt sections are deliberately explicit:

```text
OPERATOR QUERY

CURRENT SESSION

RETRIEVED KNOWLEDGE

UNRESOLVED VAULT LINKS
```

This prevents live engagement state and durable knowledge from being treated as indistinguishable information classes.

---

### 8. Model Layer

The Model Layer provides language reasoning, explanation and synthesis.

The architecture supports interchangeable providers.

The first real Local Fast proving path uses:

```text
ModelGateway
    ↓
LlamaCppProvider
    ↓
llama.cpp
    ↓
Qwen3 1.7B Q4_K_M
```

The model server is currently bound to:

```text
127.0.0.1:8080
```

and therefore remains local to the development Mac.

The small Qwen deployment currently runs with model reasoning disabled to prioritise concise visible answers.

This is a deployment choice rather than a permanent reasoning policy.

Future tiers remain:

- Local Fast;
- Local Reasoning;
- Frontier.

Frontier remains optional and explicitly controlled.

---

### 9. Capability Layer

The Capability Layer contains explicitly registered executable behaviour.

Current Phase 0 capabilities are simulated and bounded.

A proposed action can execute only if it:

1. passes policy;
2. receives required operator approval;
3. resolves to a registered capability.

The model does not gain direct access to capabilities through the reasoning path.

Future capabilities may include:

- read-only lab checks;
- Kali agent operations;
- evidence handling;
- report generation;
- workspace assistance.

Each should preserve narrow contracts and explicit authority.

---

### 10. Lab Integration Layer

The long-term system will interact with the home lab through controlled interfaces.

Relevant systems include:

- operator Mac;
- Dell OptiPlex Proxmox host;
- Kali environment;
- authorised training or lab targets;
- networking infrastructure;
- Raspberry Pi services where relevant.

Knowledge of a system should not automatically imply authority over that system.

Future network segmentation and trust boundaries should preserve that distinction.

---

### 11. Logging and Evidence Layer

Future operational logging should distinguish:

- conversation;
- session state;
- model reasoning results;
- audit events;
- evidence;
- raw tool output;
- durable knowledge.

The current implementation does not yet provide the final Audit Logger or Evidence Manager.

Tests, console output and Git history remain development evidence rather than the eventual operational logging architecture.

---

## Control Levels

Sentinel capabilities should remain classifiable by risk.

| Level | Behaviour | Example |
|---|---|---|
| 0 | Informational only | Explain methodology |
| 1 | Read local context | Search notes or inspect saved output |
| 2 | Prepare an action | Generate a command or checklist |
| 3 | Execute a bounded action with approval | Run authorised enumeration |
| 4 | Sensitive or high-impact action | Modify systems, exploit a target or handle credentials |

Level 4 actions require explicit control and detailed logging.

Some behaviours may remain permanently manual.

---

## Data Flow

A current reasoning request follows this path:

1. The operator enters natural language through the CLI.
2. The CLI passes the request to the Reasoning Service.
3. The Context Manager retrieves relevant vault material.
4. The Context Manager enforces context limits.
5. The Reasoning Service obtains a read-only session snapshot.
6. Session and retrieved knowledge are clearly separated in the model prompt.
7. The Model Gateway delegates generation through the configured provider.
8. The local provider sends the bounded request to `llama.cpp`.
9. The local model returns a response.
10. Sentinel presents the response and retrieved source paths.

A future executable request additionally enters the Agent Runtime, policy and capability path rather than allowing the model to execute directly.

---

## Trust Boundaries

Key trust boundaries include:

- operator instruction versus model interpretation;
- Sentinel state versus model context;
- durable vault content versus temporary working context;
- Sentinel application versus local inference runtime;
- local models versus remote providers;
- trusted lab infrastructure versus assessment targets;
- read-only retrieval versus write capabilities;
- reasoning proposals versus executable capabilities;
- operational logs versus sensitive evidence.

Each integration should document what crosses its boundary and what authority is granted.

---

## Initial Deployment Shape — Current

The current usable Foundation deployment is:

```text
Mac
├── Sentinel Python application
│   ├── CLI
│   ├── SentinelSession
│   ├── Context Manager
│   ├── Vault Adapter
│   ├── Reasoning Service
│   ├── Model Gateway
│   └── LlamaCppProvider
│
├── llama.cpp server
│   └── Qwen3 1.7B Q4_K_M
│
└── Local Obsidian knowledge root

Separate lab systems
├── Proxmox
├── Kali
└── authorised targets
```

The model runtime may later move to another local machine without requiring the rest of Sentinel to be redesigned.

---

## Non-Goals for the Current Foundation Implementation

- fully autonomous penetration testing;
- unrestricted shell access controlled by a model;
- automatic exploitation;
- silent state mutation from ordinary conversation;
- unrestricted vault writes;
- dumping the entire knowledge base into every model request;
- depending permanently on Qwen or llama.cpp;
- replacing professional judgement;
- building voice or graphical polish before the workflow is useful.

---

## Verification

Current complete automated regression baseline:

> **PASS — 107/107 tests**

The first local session-aware, vault-grounded reasoning request has also been successfully completed manually.

---

## Related Notes

- [[Vision]]
- [[Requirements]]
- [[Core Components]]
- [[Session Model]]
- [[Foundation Release]]
- [[Security Model]]
- [[Standard Operating Procedures]]
- [[Plugin Architecture]]
- [[Hardware]]
- [[Models]]

---

## Open Questions

- What is the final broader Obsidian knowledge-root structure?
- Should knowledge roots be scoped by domain while preserving global search?
- What persistent Session Store format should be used?
- When should the last active session automatically resume?
- How should hypotheses, decisions and operator reasoning be represented?
- What retrieval-ranking strategy should follow the current deterministic term search?
- When should character budgeting become token-aware?
- How should relevant sections be extracted from large notes?
- What is the first safe vault write workflow?
- What local model should eventually fill the Local Reasoning tier?
- What is the minimum useful voice capture workflow?
- How should credentials and sensitive evidence be separated from ordinary knowledge?