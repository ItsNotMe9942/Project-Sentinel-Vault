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

Project Sentinel documentation exists within the wider Obsidian knowledge environment from which Sentinel can retrieve operator-controlled knowledge.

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
- **Context bounded** — model context is deliberately selected rather than filled indiscriminately.
- **Retrieval isolated** — knowledge from unrelated targets or operational domains should not silently enter working context.
- **Deterministic where practical** — Sentinel should make reliable filtering, state and authority decisions outside the language model when those decisions can be made explicitly.
- **Fail safe** — unavailable models or integrations should degrade functionality rather than corrupt state or trigger unsafe actions.

---

## High-Level Architecture

```text
┌──────────────────────────────────────────────────────────────┐
│                         Operator                             │
│            Keyboard · Voice · Future Interfaces              │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│                     Interaction Layer                        │
│        CLI current · Voice later · Displays later            │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│                Session / Coordination Layer                  │
│       SentinelSession · Context · Response coordination      │
└───────────────┬──────────────────────┬───────────────────────┘
                │                      │
┌───────────────▼──────────────┐  ┌────▼───────────────────────┐
│ Knowledge / Reasoning Path   │  │ Control / Capability Path  │
│ Context Manager              │  │ Agent Runtime              │
│ Retrieval Intent             │  │ Planner                    │
│ Target / Domain Isolation    │  │ Policy & Approval          │
│ Deterministic Ranking        │  │ Capability Registry        │
│ Vault Adapter                │  │                            │
│ Reasoning Service            │  │                            │
│ Model Gateway                │  │                            │
└───────────────┬──────────────┘  └────┬───────────────────────┘
                │                      │
┌───────────────▼──────────────┐       │
│ Reasoning Provider           │       │
│ llama.cpp / local model      │       │
└───────────────┬──────────────┘       │
                │                      │
┌───────────────▼──────────────────────▼───────────────────────┐
│                       Lab Environment                        │
│  Mac · Kali · Proxmox · Targets · Network services          │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│                  Logging and Evidence Layer                  │
│       Future audit · evidence · durable session records      │
└──────────────────────────────────────────────────────────────┘
```

---

## Current Foundation Implementation

As of 24th August 2026, the local reasoning path is implemented, manually verified and connected to the wider Obsidian knowledge environment.

The current reasoning path is:

```text
Operator
    ↓
Sentinel CLI
    ↓
SentinelSession
    ↓
Context Manager
    ↓
Retrieval Intent
    ↓
Target and Domain Isolation
    ↓
Deterministic Ranking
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

The Phase 0 execution and control architecture remains independently available.

The reasoning model does not bypass it.

This creates two deliberately separate architectural paths:

```text
Reasoning Path
    Select context
    Retrieve knowledge
    Reason
    Explain
    Recommend

Control Path
    Plan executable behaviour
    Apply policy
    Obtain approval
    Resolve capability
    Execute bounded action
```

Reasoning does not itself create execution authority.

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

The Context Manager decides what information is relevant enough to enter the current model-facing working context.

Its role has expanded beyond basic vault matching.

The current retrieval pipeline can use:

- operator query;
- current session state;
- target;
- objective;
- workflow phase;
- observations;
- note paths;
- note contents;
- directly linked knowledge; and
- unresolved links.

The Context Manager now performs four important system-level functions:

```text
Determine retrieval intent
        ↓
Apply target and domain boundaries
        ↓
Rank eligible knowledge deterministically
        ↓
Construct bounded working context
```

#### Retrieval Intent

The current deterministic retrieval intents are:

```text
ENGAGEMENT
LAB
SENTINEL
GENERAL
```

These distinguish between active assessment knowledge, lab infrastructure, Project Sentinel documentation and less clearly classified requests.

The active session enriches engagement retrieval but does not automatically override explicit query intent.

A question about Proxmox during an active assessment can therefore remain a LAB request.

A question about the Context Manager can remain a SENTINEL request.

#### Target Isolation

Machine-specific knowledge beneath:

```text
Machines/<machine>/
```

is treated as engagement-specific.

When possible, Sentinel resolves the active target against the documented machine engagement.

Notes belonging to unrelated machine engagements are excluded from active engagement context.

This prevents findings from one target from silently contaminating reasoning about another.

#### Deterministic Ranking

Eligible notes are ranked using deterministic relevance signals rather than asking the model to determine relevance after arbitrary documents have already entered its prompt.

Current ranking can consider information such as:

- query terms;
- session-derived terms;
- paths;
- titles;
- contents;
- objective;
- phase;
- observed services;
- target association; and
- knowledge domain.

The ranking mechanism is intentionally simple and inspectable.

#### Context Budget

The Context Manager currently enforces both note-count and character-based limits.

The current model-content budget is:

```text
12,000 characters
```

This limit was introduced after live testing showed that note count alone could produce prompts larger than the configured model context window.

Future retrieval improvements may include:

- tokenizer-aware budgeting;
- metadata-aware retrieval;
- semantic similarity;
- BM25-style ranking;
- richer source weighting;
- recency;
- confidence;
- section extraction;
- embeddings; and
- more sophisticated intent classification.

The architectural responsibility remains stable:

> **Sentinel selects and bounds working context before model reasoning begins.**

The model does not decide its own unrestricted context.

See [[Core Components]] for the detailed component responsibilities.

---

### 5. Knowledge and Memory Layer

The wider Obsidian vault is Sentinel's current operator-controlled durable knowledge environment.

The vault contains distinct knowledge domains including:

- Project Sentinel documentation;
- lab infrastructure;
- reusable pentesting knowledge;
- machine and challenge notes;
- templates;
- write-ups; and
- operator-curated technical knowledge.

Live Foundation testing now retrieves from this wider vault rather than limiting reasoning to the Project Sentinel documentation directory.

This broader retrieval scope made knowledge isolation an architectural requirement.

For example:

```text
Knowledge/
```

may contain reusable operational knowledge.

```text
Machines/
```

contains engagement-specific knowledge.

```text
Lab/
```

describes the operator's infrastructure.

```text
Project Sentinel/
```

describes the project and application themselves.

These information classes should remain available to Sentinel without being treated as interchangeable.

The next major knowledge-development increment will begin deliberately structuring operational knowledge, starting with enumeration.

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

The Vault Adapter provides controlled access to knowledge.

The Context Manager remains responsible for deciding which accessible knowledge belongs in a particular reasoning request.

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

The Reasoning Service does not give the model direct vault access.

Retrieval decisions are made before the model-facing request is submitted.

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

The small Qwen deployment currently runs with model reasoning disabled to prioritise visible operator responses.

Its response allowance has also been increased during live testing after the initial limit caused useful answers to be truncated.

These are deployment and development choices rather than permanent reasoning policies.

Future tiers remain:

- Local Fast;
- Local Reasoning;
- Frontier.

Frontier remains optional and explicitly controlled.

The model is a reasoning component.

It is not the authority for:

- session state;
- retrieval boundaries;
- target identity;
- policy;
- approval; or
- executable capability.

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

The retrieval architecture now also distinguishes knowledge **about the Lab** from knowledge **about an active engagement**.

Future network segmentation and trust boundaries should preserve both distinctions.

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

## Retrieval and Reasoning Boundary

The current Foundation implementation establishes a specific boundary between retrieval and model reasoning.

The model should not be expected to repair avoidable context-selection errors.

Where Sentinel can determine relevance or isolation deterministically, that decision should occur before inference.

The current relationship is:

```text
Operator Query
      |
      v
Retrieval Intent
      |
      v
Session-Aware Retrieval
      |
      v
Target / Domain Isolation
      |
      v
Deterministic Ranking
      |
      v
Context Budget
      |
      v
Bounded Working Context
      |
      v
Reasoning Model
```

This is particularly important for smaller local models.

Removing irrelevant information before inference reduces the burden on the model and decreases the chance that unrelated but plausible-looking material will influence the response.

---

## Knowledge Trust Boundaries

The wider vault contains information with different scopes and meanings.

The current architecture therefore distinguishes:

```text
Session State
    What is known about the current working session.

Reusable Knowledge
    General methodology and technical knowledge.

Machine Knowledge
    Information belonging to a particular engagement.

Lab Knowledge
    Information about the operator's own infrastructure.

Sentinel Knowledge
    Information about Project Sentinel itself.
```

These information classes may share terminology without being interchangeable.

For example, an enumeration note from another machine may be topically relevant while remaining invalid evidence for the current target.

Likewise, Project Sentinel's Session Model may contain the word "enumeration" while remaining irrelevant to the operator's next enumeration action.

Retrieval boundaries therefore protect both relevance and trust.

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
2. The CLI passes the request into the reasoning path.
3. The current session provides relevant live engagement state.
4. The Context Manager determines the retrieval intent.
5. Appropriate target and knowledge-domain boundaries are applied.
6. Candidate knowledge is discovered and ranked deterministically.
7. The Context Manager enforces note-count and context-size limits.
8. The Vault Adapter provides controlled read-only access to eligible notes.
9. A bounded working context is assembled.
10. The Reasoning Service clearly separates session state from retrieved knowledge.
11. The Model Gateway delegates generation through the configured provider.
12. The local provider submits the bounded request to `llama.cpp`.
13. The local model returns a response.
14. Sentinel presents the response and retrieved source paths.

A future executable request additionally enters the Agent Runtime, policy and capability path rather than allowing the model to execute directly.

---

## Trust Boundaries

Key trust boundaries include:

- operator instruction versus model interpretation;
- Sentinel state versus model context;
- current engagement versus historical engagement knowledge;
- engagement knowledge versus Lab knowledge;
- engagement knowledge versus Project Sentinel development knowledge;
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
│   │   ├── Retrieval Intent
│   │   ├── Target / Domain Isolation
│   │   └── Deterministic Ranking
│   ├── Vault Adapter
│   ├── Reasoning Service
│   ├── Model Gateway
│   └── LlamaCppProvider
│
├── llama.cpp server
│   └── Qwen3 1.7B Q4_K_M
│
└── Wider local Obsidian knowledge vault
    ├── Knowledge
    ├── Machines
    ├── Lab
    └── Project Sentinel

Separate lab systems
├── Proxmox
├── Kali
└── authorised targets
```

The model runtime may later move to another local machine without requiring the rest of Sentinel to be redesigned.

The wider Obsidian knowledge vault remains independent of the Sentinel software repository.

---

## Current Architectural Limitation

Recent retrieval work has significantly reduced context contamination during live engagement reasoning.

A representative web-enumeration session previously retrieved combinations of:

```text
Machines/Jump/
Project Sentinel/
Lab/
Knowledge/Nmap.md
```

After session-aware retrieval, target isolation and deterministic retrieval intent were introduced, the same class of query retrieved:

```text
Sources:
- Knowledge/Nmap.md
```

This exposed the next architectural constraint.

The current operational knowledge base is relatively sparse.

Retrieval can increasingly identify the correct knowledge domain, but the quality of the final reasoning is limited by the quality and structure of the knowledge available within that domain.

The next development direction is therefore not simply to make retrieval broader.

It is to make operational knowledge more deliberate.

---

## Next Knowledge Architecture Direction

The next major increment will begin designing a structured operational knowledge system.

The first focus will be:

```text
Knowledge/
└── Enumeration/
```

The exact structure remains to be designed, but the architecture should distinguish between at least:

```text
Methodology
    How and why an investigation should proceed.

Tool Knowledge
    What a tool does and how it can support the methodology.

Authoritative References
    Upstream or recognised technical documentation.
```

The objective is not to create a vault containing disconnected commands.

Sentinel's operational knowledge should increasingly help answer:

- what is currently known;
- what remains unknown;
- what should be investigated next;
- why that investigation is appropriate;
- what a particular action is intended to establish;
- how its result should affect subsequent decisions; and
- when the evidence does not yet justify deeper testing.

This knowledge remains operator controlled.

The model reasons over selected knowledge rather than replacing it.

---

## Non-Goals for the Current Foundation Implementation

- fully autonomous penetration testing;
- unrestricted shell access controlled by a model;
- automatic exploitation;
- silent state mutation from ordinary conversation;
- unrestricted vault writes;
- dumping the entire knowledge base into every model request;
- asking the model to repair deterministic retrieval failures that Sentinel can prevent;
- depending permanently on Qwen or llama.cpp;
- replacing professional judgement;
- building voice or graphical polish before the workflow is useful.

---

## Verification

The previously recorded complete automated regression baseline is:

> **PASS — 107/107 tests**

Additional Context Manager and retrieval work has been implemented since that baseline.

The complete suite should therefore be rerun before the next documentation and Git checkpoint, and this figure should then be replaced with the current verified result.

Live CLI testing has additionally demonstrated:

- session-aware vault-grounded reasoning;
- target-specific engagement isolation;
- deterministic retrieval intent;
- separation of engagement, Lab and Project Sentinel knowledge;
- deterministic candidate ranking; and
- bounded retrieval from the wider Obsidian vault.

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

- What should the final operational knowledge architecture look like?
- How should `Knowledge/Enumeration/` be organised?
- How should authoritative documentation be represented without turning the vault into an uncontrolled documentation mirror?
- Should knowledge roots be further scoped by domain while preserving intentional cross-domain retrieval?
- What persistent Session Store format should be used?
- When should the last active session automatically resume?
- How should hypotheses, decisions and operator reasoning be represented?
- How should deterministic ranking evolve beyond the current implementation?
- When should character budgeting become token-aware?
- How should relevant sections be extracted from large notes?
- What metadata should eventually describe knowledge type, authority and scope?
- What is the first safe vault write workflow?
- What local model should eventually fill the Local Reasoning tier?
- What is the minimum useful voice capture workflow?
- How should credentials and sensitive evidence be separated from ordinary knowledge?