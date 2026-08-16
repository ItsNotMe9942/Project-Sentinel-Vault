# Phase 0 — Agent Runtime Prototype

## Purpose

Phase 0 begins implementation of Project Sentinel before the dedicated Sentinel hardware and final local reasoning model are available.

Its objective is to validate the control architecture independently of AI model quality.

Phase 0 proves that Sentinel can maintain engagement state, propose a next action, enforce policy, obtain operator approval, invoke a bounded capability and record the result.

The phase deliberately uses deterministic or simulated components where appropriate.

---

# Phase 0.1 — Minimal Control Loop

## Objective

Build the smallest executable Sentinel runtime that demonstrates the complete control path.

## Included

- basic `EngagementState`;
- structured `ProposedAction`;
- deterministic `RuleBasedPlanner`;
- `PolicyEngine`;
- explicit operator approval;
- simulated capability execution;
- recording of completed actions;
- basic policy tests.

## Control Flow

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

## Success Criteria

Phase 0.1 is successful when Sentinel can:

1. create an engagement with an identified target;
2. accept an observation;
3. propose a logical next action;
4. evaluate that action through policy;
5. require operator approval;
6. simulate the approved action;
7. record the action in engagement state;
8. pass the initial automated policy tests.

---

# Phase 0.2 — Structured State and Capability Registry

Phase 0.2 will replace raw observation matching and ad-hoc simulated execution with structured engagement data and explicitly registered bounded capabilities.

The exact implementation details should be recorded as they are designed rather than specified prematurely here.

---

# Phase 0 Completion

Phase 0 is complete when Sentinel's control architecture is sufficiently stable and testable to introduce the first real reasoning-model provider without giving that model ownership of policy or execution.

At that point development continues into [[Foundation Release]], where local reasoning, vault retrieval, context management and persistent continuity are integrated with the proven runtime.

---

# Related Documents

- [[Architecture]]
- [[Core Components]]
- [[Requirements]]
- [[ADR-003 Permission-Driven Execution]]
- [[ADR-004 Human-Led, AI-Assisted]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]
- [[Foundation Release]]
- [[Development Log]]
