---

---

> **Status:** Initial Foundation implementation established — 23rd August 2026

## Purpose

The Session Model defines Sentinel's operator-facing working context.

It provides a stable boundary between human interaction and the underlying engagement state so that terminal, voice and future interfaces can work with the same session model rather than owning separate copies of state.

The session is owned by Sentinel.

A reasoning model may receive a selected read-only snapshot of session state, but it does not own or directly mutate authoritative session state.

---

## Current Implementation

The first implementation is provided by:

```text
SentinelSession
```

`SentinelSession` wraps the existing Phase 0 `EngagementState`.

The current shape is:

```text
SentinelSession
├── objective
│
└── EngagementState
    ├── target
    ├── phase
    ├── observations
    ├── findings
    ├── actions_completed
    └── evidence
```

The separation is deliberate.

The Phase 0 `EngagementState` was already verified as part of the control architecture.

Foundation development required a broader operator-level `objective`, but this did not justify immediately changing the proven Phase 0 state model.

If future use demonstrates that objectives belong permanently inside durable engagement state, that promotion can be made deliberately and regression-tested.

---

## Session Fields

### Target

The current engagement or learning target.

Example:

```text
10.10.10.10
```

Setting a target is an explicit state-changing operation.

---

### Objective

Describes what the operator is currently trying to achieve.

Examples:

```text
web enumeration
Linux privilege escalation
review the lab architecture
```

An objective is different from methodology phase.

---

### Phase

Describes where the operator currently is within the workflow.

Examples:

```text
enumeration
initial access
privilege escalation
post-exploitation
reporting
```

Objective and phase remain separate because the same objective may span several phases and the same phase may support different objectives.

---

### Observations

Observations represent information deliberately recorded into engagement state.

They may be structured:

```text
80/tcp open http
```

or preserved as free-form operator observations:

```text
The login page appears to be custom-built
```

The existing Observation Parser remains responsible for recognising simple structured service observations.

Unknown but non-empty observations are preserved without inventing unsupported structure.

---

### Findings

Findings represent meaningful conclusions identified during an engagement.

The current Session Model exposes existing findings from `EngagementState`, but no dedicated Foundation CLI command for creating findings has yet been implemented.

This remains future workflow work.

---

### Completed Actions

Completed actions represent actions Sentinel has recorded as successfully completed through the existing Agent Runtime.

The session can expose this information to reasoning without giving the model authority to mark actions complete.

---

### Evidence

Evidence references represent artefacts associated with the engagement.

The current session exposes the existing evidence collection in `EngagementState`.

Richer Evidence Manager behaviour remains future work.

---

## SessionStatus

Interfaces and reasoning components should not receive mutable state containers unnecessarily.

The current session therefore exposes a frozen `SessionStatus` snapshot containing:

- target;
- objective;
- phase;
- observations;
- findings;
- completed actions;
- evidence.

Mutable lists from `EngagementState` are represented as tuples in the snapshot.

This establishes the rule:

> **Interfaces may inspect session state without owning session state.**

---

## Explicit State Mutation

The current CLI uses explicit slash commands for authoritative session changes.

Examples:

```text
/target 10.10.10.10
/objective web enumeration
/phase enumeration
/observe 80/tcp open http
```

Ordinary natural-language conversation does not silently mutate session state.

For example:

```text
I wonder if the web service is the most interesting route.
```

is a reasoning request, not automatically a confirmed observation.

This distinction is important because natural-language interpretation is probabilistic while engagement state should remain deliberate and inspectable.

---

## Future Natural-Language State Changes

Future models may assist with proposed state updates.

The preferred pattern is:

```text
Operator language
      ↓
Interpretation
      ↓
Proposed state change
      ↓
Sentinel validation
      ↓
Operator confirmation where appropriate
      ↓
Session mutation
```

The model should not be granted direct write access to authoritative state merely because it can interpret natural language.

---

## Session and Reasoning

The current `ReasoningService` receives a `SentinelSession`.

For each reasoning request it obtains a read-only `SessionStatus` snapshot.

Model-facing session context currently includes:

```text
CURRENT SESSION

Target:
Objective:
Phase:

Observations:
Findings:
Completed actions:
Evidence:
```

This session information is clearly separated from:

```text
RETRIEVED KNOWLEDGE
```

so a model can distinguish current operator state from durable knowledge retrieved from the vault.

---

## Session and Interfaces

The session layer exists specifically so operator interfaces remain replaceable.

Current:

```text
CLI
  ↓
SentinelSession
```

Accepted future direction:

```text
CLI ───────┐
           │
Voice ─────┼──> SentinelSession
           │
GUI ───────┘
```

Voice should therefore become another input interface into the same session/workflow architecture rather than creating a second state system.

---

## Voice and Real-Time Reasoning Capture

A major future use case is capturing the operator's thought process while an assessment is happening.

The aim is not merely to provide voice commands.

The aim is to preserve reasoning that would otherwise have to be reconstructed retrospectively during a write-up.

Future spoken material may be classified separately as:

- confirmed observation;
- hypothesis;
- operator note;
- decision;
- question;
- documentation candidate.

The raw transcript should remain distinguishable from model-derived interpretation.

A speculative statement such as:

```text
I think this might be a cron job, but I'm not sure.
```

must not silently become:

```text
Confirmed observation: cron job exists.
```

This distinction will become important when voice/session capture is implemented.

---

## Persistence

The current session is in-memory only.

Closing Sentinel loses the current session.

This is intentional for the first usable CLI.

Future persistence should support:

- saving sessions;
- loading previous sessions;
- selecting an active engagement;
- automatic resumption of the last active engagement where appropriate;
- durable timestamps;
- session history;
- operator-inspectable corrections.

Persistence should be introduced behind the session boundary rather than implemented directly by the CLI.

A likely future shape is:

```text
SentinelSession
      ↓
SessionStore
      ├── save
      ├── load
      └── resume
```

The persistence format remains undecided.

---

## Model Authority

The Session Model preserves a strict rule:

> **Sentinel owns session state. Models reason over selected session context.**

A model may eventually recommend or propose a change.

It does not directly gain the authority to mutate:

- target;
- objective;
- phase;
- observations;
- findings;
- completed actions;
- evidence.

This preserves the Phase 0 principle that reasoning and authority are separate.

---

## Current Verification

The dedicated session suite currently passes:

> **PASS — 11/11 automated tests**

Additional CLI and Reasoning Service tests verify that:

- CLI state commands update the live session;
- the same session instance is shared with the Reasoning Service;
- target, objective, phase and observations reach the model-facing prompt;
- status snapshots do not expose mutable engagement-state lists.

The complete Sentinel regression baseline is:

> **PASS — 107/107 automated tests**

---

## Next Session Work

The next meaningful Session Model improvements should be driven by actual use rather than speculative completeness.

Likely areas include:

- persistent session storage;
- explicit session start/select/resume behaviour;
- hypotheses;
- decisions;
- questions;
- operator reasoning;
- documentation candidates;
- richer findings and evidence workflows;
- timestamps;
- relationship between session records and durable engagement notes.

The model should remain replaceable throughout these changes.

---

## Related Documents

- [[Architecture]]
- [[Core Components]]
- [[Foundation Release]]
- [[Requirements]]
- [[ADR-004 Human-Led, AI-Assisted]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]