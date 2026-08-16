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

The prototype therefore satisfies the eight Phase 0.1 success criteria at prototype level. Phase 0 remains in progress; Phase 0.2 will continue the move toward structured state and explicitly registered bounded capabilities.

Testing also exposed an expected prototype limitation: the deterministic planner currently derives its HTTP recommendation from raw observation text without consulting completed actions, so repeated runtime steps can recommend `enumerate_http` after that action has already been recorded. This should be resolved as state and planning become more structured in Phase 0.2 rather than treated as a Phase 0.1 architectural failure.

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
