# Foundation Release

## Purpose

The Foundation Release is the first AI-integrated working implementation of Project Sentinel.

It follows [[Phase 0 - Agent Runtime Prototype]], which validated the core control loop without requiring a reasoning model.

Its objective is not to demonstrate every planned capability.

Its objective is to integrate the reasoning, retrieval, context and continuity capabilities required to turn the proven Phase 0 runtime into the first useful AI-assisted Sentinel release.

A successful Foundation Release proves that the core architecture functions correctly and that Project Sentinel can assist the operator during real learning sessions.

---

## Development Naming

Project Sentinel uses phase and release increment numbers to describe development progress.

Examples include:

- **Phase 0.1 — Minimal Control Loop**
- **Phase 0.2 — Structured State and Capability Registry**
- **Foundation 0.1 — Model Gateway Boundary**
- **Foundation 0.2 — Vault Retrieval and Context Pipeline**

These are development increments within a named phase or release.

They are not semantic software versions.

Software version numbers such as `v0.1.0` or `v1.0.0` are reserved for future formal software releases and are not currently in use.

---

# Success Criteria

The Foundation Release is considered successful when the following capabilities operate together as a single system:

- natural text-based conversation;
- retrieval of relevant knowledge from the Obsidian vault;
- context-aware responses using the current working session;
- persistent continuity across separate sessions;
- operator-controlled interaction;
- local execution using configurable reasoning engines;
- a Model Gateway interface capable of representing Local Fast, Local Reasoning and Frontier tiers without requiring Frontier to be enabled.

Voice interaction, automation, multi-monitor displays and advanced plugins are intentionally excluded.

---

# Scope

The Foundation Release includes only the capabilities required to validate the architecture.

## Operator Interface

- terminal or simple desktop interface;
- text input;
- text output.

The first usable operator interface should remain deliberately small.

Its purpose is to expose Sentinel's retrieval and reasoning capabilities in a form that can be used during real work before more advanced interfaces are considered.

---

## Reasoning Engine

- configurable Local Fast reasoning engine;
- interface for a stronger Local Reasoning tier;
- interchangeable implementations with no dependency on a specific model;
- Model Gateway contracts that can later support controlled Frontier escalation.

The Foundation Release does not require paid Frontier inference to be operational.

It should establish the boundary so Frontier can be added without redesigning context, memory or policy.

Reasoning providers remain downstream consumers of deliberately selected context.

Connecting a model through the Model Gateway does not grant that model authority over policy, approval, execution, vault access or other Sentinel components.

---

## Vault Integration

The Foundation Release should provide a read-only boundary into the operator's Obsidian knowledge base.

This includes:

- reading known Markdown notes;
- recursively searching Markdown notes across the configured vault;
- retrieving relevant documentation;
- searching note content and note paths;
- reading nested notes;
- understanding basic Obsidian wikilinks;
- resolving explicit linked notes;
- identifying ambiguous or unresolved links rather than guessing;
- preserving the source path of retrieved knowledge;
- returning referenced knowledge through bounded retrieval.

The Obsidian vault is treated as Sentinel's broader knowledge base.

Project Sentinel documentation may live within that vault, but the Sentinel software itself remains a separate application outside the vault.

No automatic editing or rewriting is required during the Foundation Release.

---

## Reference Retrieval Boundary

Establish the architectural boundary for a machine-managed local Reference Corpus that remains separate from the Obsidian knowledge base.

The Foundation Release should define enough interface behaviour to support provenance-aware retrieval of approved offline references without requiring a complete documentation mirror, automated source refresh or unrestricted internet access.

Reference retrieval should preserve source identity and information class so later reasoning can distinguish Reference from Knowledge, Memory and Evidence.

This remains separate from the current Vault Adapter, which retrieves operator-curated knowledge from the Obsidian vault.

---

## Context Management

Sentinel should progressively maintain awareness of:

- current session;
- current objective;
- current target;
- recent conversation;
- retrieved knowledge.

The initial retrieval context boundary should remain deliberately bounded.

Retrieved notes should not expand recursively through the entire vault simply because notes link to one another.

The current Foundation implementation therefore allows directly relevant notes and one level of explicitly linked knowledge to enter working context while enforcing a configurable maximum number of notes.

Missing or ambiguous links should remain visible as unresolved relationships rather than being silently guessed.

The Foundation Release should also provide a minimal persistent Memory Manager capable of retaining important interaction memories and explicit operator preferences between sessions.

It should not attempt to manufacture a detailed personality.

Conversational behaviour should be allowed to develop gradually from real use, with persistent memories providing continuity.

---

## Retrieval-to-Reasoning Boundary

Retrieved knowledge should reach reasoning providers through an explicit coordination layer rather than giving a model direct access to the vault.

The Foundation architecture therefore separates:

- the Vault Adapter, which retrieves knowledge;
- the Context Manager, which decides what retrieved knowledge enters working context;
- the Reasoning Service, which prepares that context for reasoning;
- the Model Gateway, which communicates with the configured reasoning provider.

Source paths should remain visible when retrieved knowledge is supplied for reasoning.

Unresolved vault relationships should also remain visible rather than being hidden from the reasoning layer.

This preserves provenance and keeps retrieval policy independent of model implementation.

---

## Operator Control

The operator remains responsible for all decisions.

Project Sentinel may:

- explain;
- recommend;
- retrieve knowledge;
- assist documentation.

Project Sentinel shall not perform significant actions without explicit operator approval.

The Phase 0 control architecture remains authoritative as reasoning capability is introduced.

> **Models may reason and propose. Sentinel controls whether anything happens.**

---

## Out of Scope

The following capabilities are intentionally excluded from the Foundation Release:

- voice interaction;
- autonomous execution;
- plugin ecosystem;
- multi-monitor workspace management;
- laboratory monitoring;
- distributed components;
- advanced automation;
- cloud-dependent features;
- automatic Frontier escalation;
- unrestricted model web access.

These capabilities may be introduced in future releases without changing the underlying architecture.

---

# Foundation Development

## Foundation 0.1 — Model Gateway Boundary

**Status: VERIFIED — 22nd August 2026**

The first Foundation increment established a provider-independent reasoning boundary without integrating a real language model or modifying the proven Phase 0 control loop.

The increment introduced:

- structured `ModelRequest` and `ModelResponse` objects;
- a `ModelProvider` protocol;
- a `ModelGateway`;
- deterministic provider substitution through a fake provider used during testing;
- validation that empty prompts are rejected before reaching a reasoning provider.

The Model Gateway establishes the contract through which future Local Fast, Local Reasoning and controlled Frontier providers can communicate with Sentinel.

A reasoning provider does not gain policy, approval or execution authority by satisfying the Model Gateway contract.

The existing `RuleBasedPlanner`, `SentinelRuntime`, `PolicyEngine`, operator-approval path and capability execution path remain unchanged.

Focused Model Gateway testing passed:

> **PASS — 3/3 automated tests**

The complete regression suite passed:

> **PASS — 25/25 automated tests**

This confirmed that the first Foundation reasoning boundary had been introduced without regressing the verified Phase 0 control architecture.

No real reasoning model was connected at this stage.

---

## Foundation 0.2 — Vault Retrieval and Context Pipeline

**Status: VERIFIED — 23rd August 2026**

Foundation 0.2 establishes the first complete knowledge-retrieval and retrieval-to-reasoning path.

The objective of this increment is not to create sophisticated retrieval.

It is to establish clear boundaries around how Sentinel accesses the Obsidian knowledge base, selects working knowledge and supplies that knowledge to a reasoning provider.

### Vault Adapter

A read-only `VaultAdapter` now provides the controlled filesystem boundary into the configured Obsidian vault.

The adapter supports:

- reading known Markdown notes;
- reading notes in nested directories;
- rejecting path traversal outside the configured vault;
- recursively searching Markdown notes;
- case-insensitive search;
- searching both note content and note paths;
- returning multiple matching notes;
- rejecting empty searches;
- resolving unique Obsidian wikilinks;
- resolving explicit path wikilinks;
- normalising aliases and heading references at note level;
- rejecting ambiguous wikilinks rather than guessing;
- extracting wikilinks from retrieved notes;
- avoiding duplicate extracted links.

The adapter deliberately does not provide automatic write access to the vault.

### Context Manager

A bounded `ContextManager` now coordinates which retrieved notes enter a working reasoning context.

The initial implementation:

- retrieves directly matching notes;
- preserves their source paths;
- follows one level of explicit wikilinks;
- avoids duplicate notes;
- records missing or ambiguous links as unresolved;
- enforces a configurable maximum number of notes;
- does not recursively crawl the wider vault.

This establishes a clear separation between retrieving knowledge and deciding which knowledge should be supplied for reasoning.

### Reasoning Service

A `ReasoningService` now connects bounded working context to the existing Model Gateway.

It:

- accepts an operator query;
- requests bounded context from the Context Manager;
- preserves the operator query;
- includes retrieved note content with source paths;
- exposes unresolved vault links;
- constructs the model-facing prompt;
- sends the prompt through the provider-independent Model Gateway;
- returns both the working context and the resulting `ModelResponse`.

The reasoning provider therefore does not search the vault directly.

It receives only the context deliberately assembled by Sentinel.

### Verification

Focused Vault Adapter testing passes:

> **PASS — 19/19 automated tests**

Focused Context Manager testing passes:

> **PASS — 10/10 automated tests**

Focused Reasoning Service testing passes:

> **PASS — 7/7 automated tests**

The complete Sentinel regression suite passes:

> **PASS — 61/61 automated tests**

Foundation 0.2 therefore establishes a verified path from operator query to bounded vault retrieval and through the reasoning-provider boundary without requiring a real language model.

### Architectural Result

The current Foundation reasoning and retrieval path is:

```text
Operator Query
      |
      v
Context Manager
      |
      v
Vault Adapter
      |
      v
Bounded Working Context
      |
      v
Reasoning Service
      |
      v
Model Gateway
      |
      v
Model Provider