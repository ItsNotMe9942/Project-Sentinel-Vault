## Purpose

The Foundation Release is the first AI-integrated working implementation of Project Sentinel.

It follows [[Phase 0 - Agent Runtime Prototype]], which validates the core control loop without requiring a reasoning model.

Its objective is not to demonstrate every planned capability.

Its objective is to integrate the reasoning, retrieval, context and continuity capabilities required to turn the proven Phase 0 runtime into the first useful AI-assisted Sentinel release.

A successful Foundation Release proves that the core architecture functions correctly and that Project Sentinel can assist the operator during real learning sessions.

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

---

## Reasoning Engine

- configurable Local Fast reasoning engine;
- interface for a stronger Local Reasoning tier;
- interchangeable implementations with no dependency on a specific model;
- Model Gateway contracts that can later support controlled Frontier escalation.

The Foundation Release does not require paid Frontier inference to be operational. It should establish the boundary so Frontier can be added without redesigning context, memory or policy.

---

## Vault Integration

- search notes;
- retrieve relevant documentation;
- read linked notes;
- return referenced knowledge.

No automatic editing or rewriting.

---

## Reference Retrieval Boundary

Establish the architectural boundary for a machine-managed local Reference Corpus that remains separate from the Obsidian knowledge base.

The Foundation Release should define enough interface behaviour to support provenance-aware retrieval of approved offline references without requiring a complete documentation mirror, automated source refresh or unrestricted internet access.

Reference retrieval should preserve source identity and information class so later reasoning can distinguish Reference from Knowledge, Memory and Evidence.

---

## Context Management

Maintain awareness of:

- current session;
- current objective;
- current target;
- recent conversation;
- retrieved knowledge.

The Foundation Release should also provide a minimal persistent Memory Manager capable of retaining important interaction memories and explicit operator preferences between sessions.

It should not attempt to manufacture a detailed personality. Conversational behaviour should be allowed to develop gradually from real use, with persistent memories providing continuity.

---

## Operator Control

The operator remains responsible for all decisions.

Project Sentinel may:

- explain;
- recommend;
- retrieve knowledge;
- assist documentation.

Project Sentinel shall not perform significant actions without explicit operator approval.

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

The first Foundation increment establishes a provider-independent reasoning boundary without integrating a real language model or modifying the proven Phase 0 control loop.

The increment introduces:

- structured `ModelRequest` and `ModelResponse` objects;
- a `ModelProvider` protocol;
- a `ModelGateway`;
- deterministic provider substitution through a fake provider used during testing;
- validation that empty prompts are rejected before reaching a reasoning provider.

The Model Gateway establishes the contract through which future Local Fast, Local Reasoning and controlled Frontier providers can communicate with Sentinel.

A reasoning provider does not gain policy, approval or execution authority by satisfying the Model Gateway contract.

The existing `RuleBasedPlanner`, `SentinelRuntime`, `PolicyEngine`, operator-approval path and capability execution path remain unchanged.

Focused Model Gateway testing passes:

> **PASS — 3/3 automated tests**

The complete regression suite passes:

> **PASS — 25/25 automated tests**

This confirms that the first Foundation reasoning boundary has been introduced without regressing the verified Phase 0 control architecture.

No real reasoning model is connected at this stage.

### Next Increment

The next Foundation increment should begin the read-only Vault Adapter and retrieval boundary.

Vault retrieval should be established independently before retrieved knowledge is combined with model reasoning or incorporated into the operational control loop.

---

# Guiding Principle

The Foundation Release exists to validate the architecture rather than maximise functionality.

A small, reliable foundation is more valuable than a large, incomplete system.

---

# Completion

The Foundation Release is complete when Project Sentinel can participate naturally in a penetration testing learning session by retrieving durable knowledge, maintaining context and persistent continuity, and assisting the operator whilst remaining local, human-led and permission-driven.

At this point, the architectural foundation is considered validated and future development can focus on extending capabilities rather than redesigning the system.