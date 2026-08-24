## Purpose

The Foundation Release is the first AI-integrated working implementation of Project Sentinel.

It follows [[Phase 0 - Agent Runtime Prototype]], which validated the core control loop independently of a reasoning model.

Its objective is not to demonstrate every planned Sentinel capability.

Its objective is to integrate the reasoning, retrieval, context and continuity capabilities required to turn the proven Phase 0 runtime into the first genuinely useful AI-assisted Sentinel release.

A successful Foundation Release should demonstrate that Sentinel can assist the operator during real learning and authorised assessment sessions while preserving the control boundaries established during Phase 0.

---

## Foundation Principle

Phase 0 established the fundamental control rule:

> **Models may reason and propose. Sentinel controls whether anything happens.**

The Foundation Release must preserve that rule while introducing useful AI reasoning.

Reasoning providers must not gain ownership of:

- engagement state;
- session state;
- policy;
- operator approval;
- retrieval boundaries;
- executable capabilities; or
- durable knowledge.

The Foundation Release should add intelligence around the proven runtime rather than replace the runtime with an AI agent.

---

## Foundation Objectives

The Foundation Release should establish:

- a provider-independent reasoning boundary;
- a real local reasoning provider;
- controlled read-only access to the Obsidian knowledge environment;
- bounded context construction;
- session-aware reasoning;
- a usable local operator interface;
- deterministic retrieval boundaries;
- target-aware engagement isolation;
- persistent session continuity;
- a stable base for later operational knowledge, evidence, tooling and voice capabilities.

The Foundation Release is not intended to complete Project Sentinel.

It establishes the first useful AI-assisted platform upon which later capabilities can be built.

---

## Foundation Architecture

The current Foundation reasoning path is:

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
Local Model
    ↓
Sentinel Response
```

The existing Phase 0 execution path remains separate:

```text
Engagement State
    ↓
Planner
    ↓
Proposed Action
    ↓
Policy Engine
    ↓
Operator Approval
    ↓
Capability Registry
    ↓
Bounded Execution
```

The reasoning path does not bypass the execution path.

---

# Foundation Development

## Foundation 0.1 — Model Gateway Boundary

**Status: VERIFIED — 22nd August 2026**

Foundation development began by establishing a provider-independent reasoning boundary.

This increment introduced:

- structured `ModelRequest` and `ModelResponse` objects;
- a `ModelProvider` protocol;
- the initial `ModelGateway`;
- provider substitution through dependency injection;
- deterministic fake-provider testing;
- rejection of empty prompts before provider invocation.

The gateway was deliberately introduced without modifying:

- `RuleBasedPlanner`;
- `SentinelRuntime`;
- `PolicyEngine`;
- operator approval;
- capability execution.

This proved that reasoning providers can be attached to Sentinel without inheriting control authority.

Focused Model Gateway testing passed:

> **PASS — 3/3 automated tests**

The complete regression suite at this milestone passed:

> **PASS — 25/25 automated tests**

### Outcome

The reasoning-provider boundary was established successfully.

Local Fast, future Local Reasoning and controlled Frontier providers can use the same architectural gateway without requiring callers to depend directly on a particular model runtime.

---

## Foundation 0.2 — Knowledge Retrieval and Reasoning Pipeline

**Status: VERIFIED**

The next Foundation increment established the first controlled knowledge-retrieval and model-facing reasoning path.

This work introduced the initial:

- read-only `VaultAdapter`;
- `ContextManager`;
- `ReasoningService`;
- bounded `WorkingContext`;
- source-path preservation;
- Obsidian wikilink handling;
- unresolved-link reporting;
- model-facing context budgeting.

The Vault Adapter established a controlled read boundary over the configured Obsidian knowledge root.

The Context Manager established responsibility for deciding what information enters model-facing working context.

The Reasoning Service established the boundary that combines retrieved knowledge with a model request without granting the model direct access to the vault.

The initial reasoning path became:

```text
Operator Query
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
```

### Context Budget

Live model testing demonstrated that note count alone was not a sufficient context boundary.

A deterministic content budget was therefore introduced.

The current default is:

```text
12,000 characters
```

This remains an intentionally simple Foundation mechanism and may later become tokenizer-aware.

### Outcome

Sentinel could now retrieve operator-controlled knowledge and place a bounded subset of it into a provider-independent reasoning request.

The model still had no direct vault, filesystem, policy or execution authority.

---

## Foundation 0.3 — Usable Local Sentinel CLI

**Status: IMPLEMENTED AND LIVE-TESTED**

Foundation 0.3 connected the previously separate Foundation components into the first usable local Sentinel workflow.

This increment introduced:

- `SentinelSession`;
- the first usable `sentinel_cli.py`;
- the real `LlamaCppProvider`;
- local `llama.cpp` inference;
- the initial Qwen development model;
- session-aware reasoning;
- explicit operator commands;
- natural-language reasoning requests;
- live Obsidian retrieval;
- source visibility in responses.

The CLI currently supports:

```text
/help
/target
/objective
/phase
/observe
/status
/search
/open
/ask
/quit
/exit
```

Ordinary text is treated as a reasoning request.

This distinction allows explicit state-changing commands to remain deterministic while ordinary language is used for reasoning.

### Local Model Path

The first real local provider uses:

```text
LlamaCppProvider
    ↓
127.0.0.1:8080
    ↓
llama.cpp
    ↓
Qwen3 1.7B Q4_K_M
```

The Qwen model is a development proving model rather than a permanent architectural choice.

The local server remains bound to loopback.

During live testing, the response-token allowance was increased after the original limit caused useful answers to terminate prematurely.

This improved output length but also made a separate problem clearer: increasing generation allowance does not improve the relevance of the context supplied to the model.

### Outcome

For the first time, the operator could establish a live session, record observations, retrieve Obsidian knowledge and ask a local language model for session-aware guidance through one usable Sentinel interface.

This represented the first genuinely usable local Sentinel workflow.

---

## Foundation 0.3 Retrieval Refinement

**Status: IMPLEMENTED AND LIVE-TESTED**

Live use of the Foundation 0.3 CLI exposed an important retrieval problem.

Sentinel could successfully retrieve relevant-looking information, but topical relevance alone was insufficient.

During an artificial engagement against:

```text
10.10.10.10
```

retrieval could initially include information from:

```text
Machines/Jump/
```

The model subsequently treated findings from that unrelated machine as though they belonged to the active target.

Later tests also retrieved:

```text
Project Sentinel/
```

and:

```text
Lab/
```

during operational engagement reasoning.

These documents were legitimate vault knowledge but belonged to the wrong reasoning domain.

This demonstrated that retrieval quality is also a trust-boundary problem.

### Session-Aware Retrieval

The Context Manager was extended so engagement-oriented retrieval can use:

- target;
- objective;
- workflow phase;
- observations;
- services;
- ports; and
- other relevant session terms.

The operator therefore does not need to repeat the complete session state in every question.

### Target Engagement Resolution

Machine-specific notes beneath:

```text
Machines/<machine>/
```

are treated as engagement-specific knowledge.

When possible, Sentinel resolves the current target against documented machine engagements.

Notes belonging to unrelated engagements are excluded from the active engagement context.

This prevents historical findings from one machine from silently contaminating reasoning about another.

### Deterministic Retrieval Intent

The initial retrieval intents are:

```text
ENGAGEMENT
LAB
SENTINEL
GENERAL
```

These distinguish between:

- active assessment and training knowledge;
- the operator's lab infrastructure;
- Project Sentinel development knowledge; and
- requests that do not clearly belong to one of those domains.

Explicit query intent takes priority over merely having an active engagement.

An operator can therefore ask about Proxmox or Sentinel architecture during an engagement without forcing those questions through engagement retrieval.

### Deterministic Ranking

Eligible notes are ranked using deterministic signals before model-facing context is constructed.

Signals can include:

- operator-query terms;
- session-derived terms;
- title;
- path;
- content;
- objective;
- phase;
- observed services;
- target association; and
- knowledge domain.

The mechanism remains deliberately simple and inspectable.

### Linked-Note Boundaries

Domain and engagement boundaries also apply to directly linked Obsidian notes.

A note that is eligible for retrieval cannot bypass those boundaries merely by linking to an unrelated Lab, Project Sentinel or machine-engagement note.

### Live Result

A representative web-enumeration session eventually reduced its retrieved context to:

```text
Sources:
- Knowledge/Nmap.md
```

rather than combinations of:

```text
Machines/Jump/
Project Sentinel/
Lab/
Knowledge/Nmap.md
```

This represented a substantial improvement in context isolation.

---

## Current Foundation State

The Foundation Release has now established most of the first useful local reasoning path.

### Implemented

- provider-independent Model Gateway;
- local `llama.cpp` provider;
- real local-model inference;
- read-only Vault Adapter;
- bounded Context Manager;
- Reasoning Service;
- operator-facing `SentinelSession`;
- usable local CLI;
- session-aware reasoning;
- wider Obsidian-vault retrieval;
- deterministic retrieval intent;
- target-engagement isolation;
- deterministic candidate ranking;
- linked-note retrieval boundaries;
- model-facing context budget;
- source visibility;
- separation between reasoning and execution authority.

### Still Outstanding

The most significant original Foundation capability that remains outstanding is:

> **Persistent session continuity**

The current `SentinelSession` exists only in memory.

Closing the CLI therefore ends the live session state.

Foundation should not be declared complete until an appropriate persistence and resume mechanism has been designed, implemented and tested.

Other future capabilities such as mature evidence handling, unrestricted vault writing, Kali execution, voice interaction and Frontier reasoning are not required merely to close the current Foundation milestone unless later design work explicitly changes that scope.

---

## Current Verification

The previously recorded complete regression baseline is:

> **PASS — 107/107 automated tests**

Additional Context Manager and retrieval-ranking work has been introduced since that recorded baseline.

The complete Sentinel suite must therefore be rerun before the next development checkpoint, and the verified total should replace the historical figure above.

Live CLI testing has additionally demonstrated:

- local model inference;
- session-aware reasoning;
- wider-vault retrieval;
- target-engagement isolation;
- deterministic retrieval intent;
- deterministic candidate ranking;
- domain isolation;
- source reporting;
- bounded working context.

---

## Current Limitation — Operational Knowledge

The retrieval pipeline is now increasingly capable of selecting the correct **kind** of knowledge.

However, the operational knowledge available in the wider vault remains intentionally small.

The existing:

```text
Knowledge/
```

directory was created early in the life of the Obsidian vault as a general location for reusable knowledge.

It has not yet been designed as a mature Sentinel operational knowledge system.

At present, it contains only a limited amount of material, including the existing Nmap note.

This is important because the latest live tests show that retrieval improvements alone cannot produce strong methodology when the required methodology does not yet exist in the knowledge base.

The current bottleneck is therefore beginning to shift from:

```text
Can Sentinel retrieve the right domain?
```

toward:

```text
Does the right domain contain sufficiently useful knowledge?
```

---

## Next Immediate Increment — Operational Knowledge Architecture

Before adding large quantities of knowledge, the structure and purpose of the operational knowledge base should be designed deliberately.

The first focus will be enumeration.

A possible starting area is:

```text
Knowledge/
└── Enumeration/
```

The exact structure is not yet decided.

The design should distinguish between at least three information roles.

### Methodology

Methodology should explain how an investigation is approached.

It should help Sentinel understand:

- what is currently known;
- what remains unknown;
- what should logically be established next;
- why a particular investigative step is appropriate;
- how results should influence subsequent decisions.

### Tool Knowledge

Tool knowledge should describe what individual tools can establish and how they support methodology.

For example, Nmap knowledge should not become the entire enumeration methodology merely because Nmap is useful during enumeration.

### Authoritative References

Where useful, Sentinel should be able to draw upon authoritative technical material such as official tool documentation and recognised security-testing guidance.

The intention is not to copy entire external documentation sets into Obsidian without structure.

Reference material should support operator-curated knowledge rather than replace it.

The relationship should eventually resemble:

```text
Authoritative References
        ↓
Operator-Curated Methodology
        ↓
Deterministic Retrieval
        +
Current Session
        ↓
Bounded Working Context
        ↓
Local Reasoning
        ↓
Operator Guidance
```

This design work should happen before the `Knowledge/` directory is expanded substantially.

---

## Foundation Completion Criteria

The Foundation Release can be considered complete when Sentinel can reliably demonstrate the following as one coherent local workflow:

1. accept operator interaction through the local interface;
2. maintain structured live session state;
3. retrieve bounded knowledge from the configured Obsidian environment;
4. distinguish major retrieval domains;
5. prevent unrelated engagement knowledge from entering active target context;
6. construct bounded model-facing working context;
7. reason through a replaceable local provider;
8. preserve source provenance;
9. maintain the Phase 0 separation between reasoning and execution authority;
10. persist a session locally;
11. restore or resume a persisted session;
12. pass the complete automated regression suite;
13. pass a representative manual end-to-end Foundation workflow.

Operational knowledge architecture can begin before persistence is complete.

The Foundation Release itself should not be marked complete solely because the reasoning pipeline is usable.

---

## Deferred Beyond Foundation

The following capabilities remain outside the minimum Foundation completion boundary unless later evidence demonstrates that one is required sooner:

- unrestricted or general-purpose tool execution;
- mature Kali Agent integration;
- automatic exploitation;
- dynamic plugin discovery;
- mature Evidence Manager;
- mature Audit Logger;
- unrestricted vault writing;
- voice interaction;
- display orchestration;
- full lab monitoring;
- automatic Frontier escalation;
- permanent Local Reasoning model selection;
- broad autonomous workflow execution.

These capabilities can build on the Foundation without redefining its core control boundaries.

---

## Foundation Development Order

The development sequence so far is:

```text
Phase 0
Prove control architecture
        ↓
Foundation 0.1
Model Gateway
        ↓
Foundation 0.2
Vault retrieval and reasoning boundaries
        ↓
Foundation 0.3
Usable local CLI and real local inference
        ↓
Foundation 0.3 Retrieval Refinement
Session awareness, target isolation,
retrieval intent and deterministic ranking
        ↓
Current
Operational knowledge architecture
        ↓
Next Foundation Requirement
Persistent session continuity
        ↓
Foundation Completion Review
```

Operational knowledge work is intentionally beginning before session persistence because live use has now exposed knowledge quality as an immediate limitation.

Persistence nevertheless remains part of the Foundation completion boundary.

---

## Architectural Constraints Preserved

Foundation development must continue to preserve the boundaries established during Phase 0:

- Sentinel owns authoritative state.
- Models receive selected context.
- The Context Manager controls retrieval boundaries.
- Models may reason and propose.
- Policy determines whether executable behaviour may proceed.
- Operator approval remains explicit where required.
- Capabilities perform bounded executable behaviour.
- Reasoning providers do not receive authority merely by satisfying the Model Gateway contract.
- Unrelated machine engagements must remain isolated.
- Knowledge domains must not be treated as interchangeable.
- Durable knowledge remains operator controlled.
- Optional component failure should degrade capability rather than corrupt state.

---

## Related Documents

- [[Phase 0 - Agent Runtime Prototype]]
- [[Architecture]]
- [[Core Components]]
- [[Session Model]]
- [[Intelligence Routing and Response Lifecycle]]
- [[Requirements]]
- [[Development Log]]
- [[ADR-003 Permission-Driven Execution]]
- [[ADR-004 Human-Led, AI-Assisted]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]
- [[ADR-007 Frontier Model Boundary]]