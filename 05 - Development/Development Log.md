# Development Log

This log records meaningful events, constraints and discoveries encountered while building Project Sentinel.

It is intentionally selective. Routine code changes belong in Git history; this document records context that may still help explain the project's evolution months or years later.

---

## 2026-08-15 — Phase 0 Development Begins

Development of the dedicated Sentinel hardware platform remains deferred because of current component cost and availability, particularly memory.

Rather than allow hardware availability to block the project, development begins with the hardware-independent control components of Sentinel.

This creates **Phase 0 — Agent Runtime Prototype**, beginning with **Phase 0.1 — Minimal Control Loop**.

Phase 0.1 validates the basic control path using deterministic and simulated components:

- engagement state;
- proposed actions;
- deterministic planning;
- policy evaluation;
- explicit operator approval;
- simulated capability execution;
- state updates;
- basic automated policy tests.

The hardware constraint did not become a permanent architectural requirement. Instead, it reinforced a more durable architectural principle: the Sentinel Agent Runtime should remain independent of the reasoning model and dedicated hardware platform so that control behaviour can be developed and tested separately.

This principle is recorded in [[ADR-005 Agent Runtime Independent of Reasoning Model]].

Related:

- [[Phase 0 - Agent Runtime Prototype]]
- [[Architecture]]
- [[Core Components]]
- [[ADR-004 Human-Led, AI-Assisted]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]

---

## 2026-08-16 — Phase 0.1 Control Loop Verified

The standalone Phase 0.1 Python prototype was reviewed against the documented Agent Runtime architecture and exercised through its initial automated and manual control-loop tests.

The initial policy suite passed **2/2 tests**. Manual verification also demonstrated the approved-action path, operator-decline path and denial of a scoped action when no target is identified.

The prototype therefore satisfied the eight Phase 0.1 success criteria at prototype level. Phase 0 remained in progress, with Phase 0.2 intended to continue the move toward structured state and explicitly registered bounded capabilities.

Testing also exposed a prototype limitation: the deterministic planner derived its HTTP recommendation from raw observation text without consulting completed actions, allowing repeated runtime steps to recommend `enumerate_http` after that action had already been recorded.

Detailed test evidence is recorded in [[Phase 0.1 - Minimal Control Loop Test Record]].

Related:

- [[Phase 0 - Agent Runtime Prototype]]
- [[Core Components]]
- [[ADR-003 Permission-Driven Execution]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]

---

## 2026-08-17 — Phase 0.1 Planner Fix and Test Baseline Expanded

The repeated `enumerate_http` recommendation identified during the initial Phase 0.1 verification was reproduced, corrected and regression-tested.

`RuleBasedPlanner` now consults `actions_completed` before proposing `enumerate_http`. Once HTTP enumeration has been recorded, the planner falls back to `review_observations` rather than recommending the same action again.

Automated coverage was expanded from the initial **2/2 policy tests** to **10/10 passing tests** across planner, policy, runtime and engagement-state behaviour.

The expanded suite now verifies:

- HTTP observations produce an `enumerate_http` recommendation;
- completed HTTP enumeration is not recommended repeatedly;
- non-HTTP observations fall back to `review_observations`;
- actions requiring scope are denied when no target is identified;
- offensive actions require operator approval;
- approved runtime actions are recorded;
- declined runtime actions are not recorded;
- policy-denied actions do not prompt for approval or mutate completed actions;
- observations are recorded in engagement state;
- completed actions are recorded in engagement state.

The approval, decline and no-target denial paths were also re-exercised manually through the CLI.

This establishes a stronger Phase 0.1 regression baseline before Phase 0.2 begins. The planner remains intentionally simple and rule-based; richer relationships between observations, findings, evidence and completed actions remain Phase 0.2 work.

Detailed test evidence is recorded in [[Phase 0.1 - Minimal Control Loop Test Record]].

Related:

- [[Phase 0 - Agent Runtime Prototype]]
- [[Core Components]]
- [[ADR-003 Permission-Driven Execution]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]

---

## Development Logging Principle

Log constraints when they influence a meaningful decision or development direction; do not log every inconvenience.

The Development Log explains **what happened and why it mattered**. Git remains the detailed record of **what changed in the source code**.
