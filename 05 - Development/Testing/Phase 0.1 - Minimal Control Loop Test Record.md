# Phase 0.1 — Minimal Control Loop Test Record

## Purpose

Record verification of the Phase 0.1 control loop against the success criteria defined in [[Phase 0 - Agent Runtime Prototype]].

This record captures test evidence and implementation limitations. Routine source changes remain in the Sentinel source repository's Git history; only development-significant outcomes are promoted to [[Development Log]].

---

## Test Session — 2026-08-16

### Scope

Test the standalone Phase 0.1 Python prototype without network access, external tools, a reasoning model or real capability execution.

### Components Reviewed

- `EngagementState`
- `ProposedAction`
- `RuleBasedPlanner`
- `PolicyEngine`
- `SentinelRuntime`
- command-line operator approval flow
- initial policy unit tests

### Automated Tests

Command:

```bash
python3 -m unittest discover -s tests -v
```

Result: **PASS — 2/2 tests**

Verified:

- an action requiring scope is denied when no target is identified;
- an offensive action requires explicit operator approval.

### Control-Loop Verification

| Scenario | Expected Result | Actual Result | Status |
| --- | --- | --- | --- |
| In-scope target + HTTP observation + approval | Propose `enumerate_http`, require approval, simulate execution, record action | Action proposed, approved, simulated and recorded | PASS |
| In-scope target + HTTP observation + operator decline | Do not execute or record action | Operator decline stopped execution; state remained unchanged | PASS |
| No target + HTTP observation | Policy denies scoped action before approval/execution | Action denied with `Action requires an in-scope target.` | PASS |

### Phase 0.1 Success Criteria

All eight Phase 0.1 success criteria were demonstrated at prototype level:

1. engagement created with an identified target;
2. observation accepted;
3. logical next action proposed;
4. action evaluated through policy;
5. operator approval required;
6. approved action simulated;
7. completed action recorded in engagement state;
8. initial automated policy tests passed.

---

## Limitations Identified

### Planner does not consult completed actions

`RuleBasedPlanner` states that HTTP has "not yet been enumerated" when proposing `enumerate_http`, but the current rule only checks observation text. It does not inspect `actions_completed`.

A subsequent runtime step over the same state can therefore propose `enumerate_http` again after it has already been recorded.

This does not invalidate Phase 0.1. It should be addressed as state/planning becomes more structured in Phase 0.2.

### Automated coverage is intentionally minimal

The current test suite verifies two policy behaviours but does not yet automatically test:

- the normal non-offensive approval path;
- operator decline behaviour;
- planner selection;
- state mutation after approved execution;
- the complete runtime control loop.

These behaviours were manually exercised during this test session. Automated coverage should expand as the runtime interfaces stabilise.

---

## Outcome

**Phase 0.1 minimal control loop: VERIFIED at prototype level.**

The implementation matches the documented control architecture closely enough to proceed with Phase 0.2 work without redesigning the Phase 0 architecture.

Phase 0 as a whole remains in progress.

---

## Related Documents

- [[Phase 0 - Agent Runtime Prototype]]
- [[Development Log]]
- [[Core Components]]
- [[ADR-003 Permission-Driven Execution]]
- [[ADR-004 Human-Led, AI-Assisted]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]
