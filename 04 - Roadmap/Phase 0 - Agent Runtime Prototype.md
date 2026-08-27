## Purpose

Phase 0 begins implementation of Project Sentinel before the dedicated Sentinel hardware and final local reasoning model are available.

Its objective is to validate the control architecture independently of AI model quality.

Phase 0 proves that Sentinel can maintain engagement state, propose a next action, enforce policy, obtain operator approval, invoke a bounded capability and record the result.

The phase deliberately uses deterministic or simulated components where appropriate.

---

## Phase 0.1 — Minimal Control Loop

### Objective

Build the smallest executable Sentinel runtime that demonstrates the complete control path.

### Included

- basic `EngagementState`;
- structured `ProposedAction`;
- deterministic `RuleBasedPlanner`;
- `PolicyEngine`;
- explicit operator approval;
- simulated capability execution;
- recording of completed actions;
- basic policy tests.

### Control Flow

```text
Observation
    ↓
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
Simulated Execution
    ↓
Updated State
```

### Success Criteria

Phase 0.1 is successful when Sentinel can:

1. create an engagement with an identified target;
2. accept an observation;
3. propose a logical next action;
4. evaluate that action through policy;
5. require operator approval;
6. simulate the approved action;
7. record the action in engagement state;
8. pass the initial automated policy tests.

### Outcome

**Phase 0.1 was verified at prototype level.**

The initial control loop satisfied all eight success criteria.

A repeated HTTP-enumeration recommendation identified during verification was subsequently corrected and regression-tested. The automated Phase 0.1 baseline was expanded to **10/10 passing tests** before Phase 0.2 began.

Detailed evidence is recorded in [[Phase 0.1 - Minimal Control Loop Test Record]].

---

## Phase 0.2 — Structured State and Capability Registry

### Objective

Replace raw observation matching and ad-hoc simulated execution with structured engagement data and explicitly registered bounded capabilities while preserving the Phase 0 control boundaries.

Phase 0.2 was developed incrementally so that structure was introduced only where the runtime demonstrated a concrete need for it.

### Structured Observation Model

Phase 0.2 introduced a structured `Observation` model while keeping the model deliberately small.

An observation represents something Sentinel has learned about the engagement. It is not restricted to network services, but may carry optional service metadata when relevant:

- human-readable description;
- service name;
- port;
- protocol.

`EngagementState` owns these structured observations.

Parsing raw operator or tool input remains a separate responsibility so that the state model represents knowledge without becoming responsible for interpreting every input format.

Unknown but non-empty observations can therefore remain useful as description-only observations without Sentinel inventing structure that was not present in the source input.

### Structured Input Boundary

A dedicated observation parser now converts raw operator input into structured `Observation` objects before they enter engagement state.

This establishes a clear separation between:

- raw input;
- interpretation;
- stored engagement knowledge;
- planner reasoning.

The deterministic planner now reasons over structured observation fields rather than matching arbitrary raw observation text.

### Capability Registry

Phase 0.2 also replaced ad-hoc runtime execution with explicitly registered bounded capabilities.

A capability has:

- a stable name;
- a human-readable description;
- a callable handler.

The `CapabilityRegistry` owns the capabilities that Sentinel has deliberately made available.

The current prototype registers bounded simulated capabilities including:

- `enumerate_http`;
- `review_observations`.

Duplicate capability names are rejected.

An action that does not resolve to a registered capability cannot execute.

### Phase 0.2 Control Flow

```text
Raw Operator Input
        ↓
Observation Parser
        ↓
Structured Observation
        ↓
Engagement State
        ↓
Rule-Based Planner
        ↓
Proposed Action
        ↓
Policy Engine
        ↓
Operator Approval
        ↓
Capability Registry
        ↓
Registered Capability
        ↓
Execution
        ↓
Updated Engagement State
```

The control boundaries remain explicit.

A planner recommendation does not create execution authority.

For an action to reach execution it must:

1. pass policy;
2. receive operator approval where required;
3. resolve to an explicitly registered capability.

A policy-denied action is blocked before execution.

An operator-declined action is not executed or recorded as completed.

An action without a matching registered capability is unavailable and is not executed or recorded as completed.

### Phase 0.2 Verification

The final Phase 0.2 regression suite passes:

> **22/22 automated tests**

Coverage verifies behaviour across:

- structured engagement state;
- observation parsing;
- structured service metadata;
- preservation of free-form observations;
- empty-observation rejection;
- planner behaviour over structured observations;
- prevention of repeated HTTP enumeration;
- planner fallback behaviour;
- policy scope enforcement;
- operator approval requirements;
- capability registration;
- capability resolution;
- duplicate-capability rejection;
- unavailable-capability rejection;
- registered handler execution;
- approved runtime execution;
- operator-declined actions;
- policy-denied actions;
- completed-action recording;
- command-line integration.

The primary approval, decline, policy-denial and registered-capability execution paths were also verified manually through the command-line interface.

Detailed evidence is recorded in [[Phase 0.2 - Structured State and Capability Registry Test Record]].

### Outcome

**Phase 0.2 is verified complete at prototype level.**

Structured engagement state and an explicit capability boundary are now integrated into the complete Phase 0 control loop.

The Agent Runtime remains independent of a reasoning model, and neither the deterministic planner nor a future reasoning provider gains execution authority merely by proposing an action.

---

## Phase 0 Completion

Phase 0 is complete when Sentinel's control architecture is sufficiently stable and testable to introduce the first real reasoning-model provider without giving that model ownership of policy or execution.

### Completion Review — 21st August 2026

Phase 0 was reviewed against its original purpose, success criteria, control architecture and current implementation.

The review confirmed that Sentinel can:

- maintain engagement state;
- accept and structure observations;
- propose a next action;
- evaluate that action independently through policy;
- preserve explicit operator approval;
- resolve approved actions through an explicit capability registry;
- invoke bounded registered capabilities;
- refuse unavailable capabilities;
- avoid recording denied, declined or unavailable actions as completed;
- record successfully executed actions in engagement state;
- operate independently of a reasoning model;
- exercise these boundaries through automated and manual testing.

The final regression baseline is:

> **PASS — 22/22 automated tests**

No blocking architectural issues were identified.

Several capabilities remain deliberately deferred, including real security-tool execution, richer capability results, persistent engagement state, mature audit logging, dynamic plugins, vault retrieval and reasoning-model integration.

`EngagementState`-level scope validation is also deliberately deferred. During Phase 0, scope enforcement belongs to the `PolicyEngine`; `EngagementState` stores target and scope information but does not independently validate whether those values are authorised.

These are future architectural capabilities rather than missing Phase 0 requirements.

### Phase 0 Outcome

**Phase 0 — Agent Runtime Prototype: COMPLETE at prototype level.**

**Phase 0.1 — Minimal Control Loop: VERIFIED.**

**Phase 0.2 — Structured State and Capability Registry: VERIFIED.**

The Phase 0 exit criterion has been satisfied.

Sentinel's control architecture is sufficiently stable and testable to introduce the first real reasoning-model provider without transferring ownership of policy or execution to that model.

Development can therefore continue into [[Foundation Release]], where local reasoning, vault retrieval, context management and persistent continuity can be integrated with the proven runtime.

---

## Requirements Traceability

Phase 0 primarily established the control foundations for `REQ-CTL-07` through `REQ-CTL-10`, `REQ-EXT-01`, `REQ-EXT-02` and `REQ-EXT-04`.

## Related Documents

- [[Architecture]]
- [[Core Components]]
- [[Requirements]]
- [[ADR-003 — Permission-Driven Execution]]
- [[ADR-004 — Human-Led, AI-Assisted]]
- [[ADR-005 — Agent Runtime Independent of Reasoning Model]]
- [[Foundation Release]]
- [[Development Log]]
- [[Phase 0.1 - Minimal Control Loop Test Record]]
- [[Phase 0.2 - Structured State and Capability Registry Test Record]]
