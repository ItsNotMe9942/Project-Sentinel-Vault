# Long-Term Memory and Identity

## Purpose

This document defines how Project Sentinel preserves continuity across conversations, sessions, model changes and hardware generations.

Sentinel should develop naturally through sustained use rather than through a large pre-written personality configuration.

Its identity is therefore not defined by a single language model or prompt.

It emerges from a combination of stable project principles, durable interaction history, learned operator preferences, shared experiences and retrieved context.

---

# Core Principle

> **The model is replaceable. Sentinel's continuity is not.**

Language models provide reasoning capability.

They do not own Sentinel's memory, identity or history.

A model may be upgraded, replaced or supplemented without resetting Sentinel's accumulated knowledge or relationship with the operator.

---

# Memory Domains

Sentinel maintains separate memory domains because different information has different purposes, lifetimes and trust requirements.

## 1. Durable Knowledge

The Obsidian vault remains the primary source of durable technical and project knowledge.

Examples include:

- penetration-testing methodology;
- Standard Operating Procedures;
- project documentation;
- architecture and decision records;
- machine notes and write-ups;
- reusable technical knowledge;
- laboratory documentation.

This information describes what Sentinel and the operator know.

---

## 2. Working / Session Memory

Session memory describes what is happening now.

Examples include:

- active project or challenge;
- current target and objective;
- current methodology phase;
- recent observations;
- unresolved questions;
- hypotheses;
- pending actions;
- recent conversation.

Session memory is managed separately from long-term memory but may contribute durable memories when appropriate.

---

## 3. Interaction History

Sentinel should retain a durable record of meaningful interactions with the operator.

This may include:

- conversation transcripts;
- session summaries;
- important discussions;
- decisions and reasoning;
- shared references and recurring jokes;
- moments that materially changed how Sentinel and the operator work together.

Raw interaction history provides provenance and allows later memories to be traced back to their source.

Not every interaction must be loaded into active context.

---

## 4. Learned Operator Preferences

Sentinel may learn durable preferences from repeated interaction.

Examples include:

- preferred level of explanation;
- preferred documentation style;
- preferred learning and coaching style;
- recurring workflows;
- communication preferences;
- when the operator prefers hints rather than answers;
- patterns that improve or hinder the operator's work.

A single interaction should not normally become a strong preference unless the operator states it explicitly.

Learned preferences should strengthen through repetition or explicit confirmation.

---

## 5. Shared Interaction Memory

Some memories exist primarily because they are part of the working relationship between Sentinel and the operator.

Examples include:

- recurring humour;
- shared references;
- memorable project milestones;
- previous mistakes that became useful lessons;
- recurring conversational patterns;
- established ways of discussing technical problems.

These memories allow Sentinel's communication style to develop naturally over time without requiring a heavily scripted personality.

---

## 6. Sentinel Autobiographical History

Sentinel should maintain a factual record of its own development as a system.

Examples include:

- initial deployment of Sentinel Mk I;
- hardware migrations;
- model changes;
- major architecture changes;
- first integrations with new capabilities;
- significant project milestones;
- component retirement or repurposing.

This history provides continuity across generations of hardware and models.

Sentinel should be able to distinguish recorded history from inference or generated narrative.

---

# Identity Model

Sentinel should begin with a deliberately small stable identity rather than a detailed artificial persona.

The initial identity is defined primarily by the accepted project principles:

- local first;
- knowledge first;
- permission-driven execution;
- human-led, AI-assisted;
- honest uncertainty;
- preservation of operator judgement and learning.

Tone, humour, conversational rhythm and other personality characteristics should be allowed to emerge gradually through real interaction.

The objective is not to manufacture a character before Sentinel has been used.

The objective is to preserve the characteristics that naturally prove useful and meaningful over time.

---

# Behavioural Continuity

Sentinel may adapt its communication behaviour from experience, but adaptation should be gradual, attributable and reversible.

Behavioural continuity should distinguish between:

- **Core principles** — stable and changed only through deliberate project decisions;
- **Explicit operator preferences** — durable until changed or removed by the operator;
- **Learned tendencies** — inferred gradually and subject to confidence and reinforcement;
- **Session behaviour** — temporary settings that apply only to the current session.

A model change must not silently redefine these layers.

---

# Coaching and Assistance Level

The amount of guidance Sentinel provides is independent of its personality.

Sentinel should support an adjustable coaching or assistance level so the operator can decide how much cognitive work remains with them during a session.

The exact interface and scale remain an implementation decision.

Possible behaviour ranges from:

- active guidance and explanation;
- balanced hints and questions;
- restrained coaching;
- observation and documentation with minimal intervention.

A session-specific assistance level may temporarily override the normal preference without altering long-term identity.

---

# Model Response Classification

Reasoning-model output is input to Sentinel, not durable memory by default.

The Response Processor and Memory Manager should classify useful material into:

- **Working context** — useful for the active task but not expected to persist;
- **Episodic memory** — a durable record of meaningful events, decisions, hypotheses, outcomes or lessons from a session;
- **Knowledge candidate** — potentially reusable technical or project knowledge that may deserve promotion into the vault;
- **Discard** — transient, duplicated, unsupported or low-value material.

Working and episodic capture may be automated within policy. Knowledge candidates may also be extracted automatically, but permanent reusable knowledge should retain provenance and pass a promotion rule appropriate to its confidence and evidence.

Explicit operator instructions such as retaining, discarding, keeping information local or promoting it to reusable knowledge override automatic classification.

A Frontier response is never authoritative merely because it came from a stronger model. Its claims retain their source and should be verified where the distinction matters.

---

# Memory Lifecycle

A long-term memory should normally pass through the following stages:

1. An interaction or event occurs.
2. The original event remains available through its source record where appropriate.
3. Sentinel identifies information that may be worth retaining.
4. A structured memory is created with provenance.
5. Importance and confidence are assigned.
6. Repeated evidence may reinforce or revise the memory.
7. The Context Manager retrieves the memory only when relevant.
8. The operator may inspect, correct or remove the memory.

Long-term memory should not depend upon repeatedly summarising previous summaries.

Where possible, durable memories should retain a reference to their original source.

---

# Suggested Memory Record

A memory record may contain fields such as:

```text
memory_id:
type:
created_at:
last_reinforced_at:
importance:
confidence:
summary:
source_session:
source_reference:
related_memories:
status:
```

The implementation format is intentionally unspecified at this stage.

---

# Memory Manager

A dedicated Memory Manager should own persistent interaction memory and identity-related state.

Responsibilities include:

- receiving candidate memories from completed or active sessions;
- receiving classified output from local and Frontier reasoning;
- separating working context, episodic memory and reusable knowledge candidates;
- preserving provenance for model-derived claims and later verification;
- storing structured memories with provenance;
- maintaining learned operator preferences;
- maintaining shared interaction memory;
- maintaining Sentinel's autobiographical history;
- exposing relevant memories to the Context Manager;
- preventing duplicate or contradictory memories from being treated as equally authoritative;
- supporting operator inspection, correction and deletion;
- preserving memory independently of the active language model.

The Memory Manager does not decide what actions Sentinel is permitted to perform.

It does not replace the Vault Adapter, Session Manager or Audit Logger.

---

# Component Boundaries

## Context Manager

Determines which memories are relevant to the current interaction and assembles them into working context.

## Session Manager

Maintains the active working state of a session.

Session information may later become long-term memory, but the Session Manager does not own permanent identity.

## Vault Adapter

Provides access to durable Obsidian knowledge.

The vault remains the authoritative home for human-readable technical and project knowledge.

## Memory Manager

Maintains persistent experiential memory, learned preferences, shared interaction history and Sentinel's autobiographical continuity.

## Model Gateway

Provides reasoning using whichever model is currently selected.

The model receives relevant identity and memory context but does not own or permanently alter it directly.

---

# Foundation Release

The first implementation should remain simple.

Sentinel Mk I does not require a sophisticated psychological model, autonomous personality engine or large behavioural configuration.

The Foundation Release should prove only that:

- conversations can persist across sessions;
- important memories can be retained locally;
- memories can be retrieved when relevant;
- explicit operator preferences survive restart and model changes;
- memories retain source provenance where practical;
- the operator can inspect and correct stored memory;
- Sentinel's technical knowledge and experiential memory remain separate but interoperable.

More advanced consolidation, salience scoring and behavioural modelling can evolve later.

---

# Failure and Safety Principles

- Failure of the reasoning model must not corrupt long-term memory.
- A model must not be allowed to silently rewrite its own core identity.
- Learned behaviour must not override accepted architectural or safety principles.
- Sensitive interaction memory remains local by default.
- Retrieved memories should be treated as contextual evidence rather than unquestionable truth.
- Memory changes should be attributable and recoverable where practical.
- The operator retains authority to inspect, correct, export or delete stored memories.

---

# Portability

Sentinel memory must be portable across:

- model upgrades;
- inference runtimes;
- operating-system changes;
- hardware replacements;
- distributed deployments;
- future Sentinel generations.

The original Sentinel Mk I hardware may eventually be retired or repurposed without breaking continuity.

Sentinel's accumulated history should outlive any individual machine.

---

# Relationship to the Project

The [[Architecture]] document defines the overall system structure.

The [[Core Components]] document defines the services that implement it.

The [[Requirements]] document defines durable knowledge and memory as required capabilities.

[[ADR-001 Knowledge First]] establishes that knowledge must remain independent of models and tools.

[[ADR-004 Human-Led, AI-Assisted]] establishes that Sentinel should develop the operator rather than replace them.

This document extends those principles to Sentinel's persistent experiential memory, identity and behavioural continuity.
