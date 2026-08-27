---

---

> **Status:** Initial Foundation implementation established — 23rd August 2026

## Purpose

The Session Model defines Sentinel's operator-facing working context. It allows the CLI, future voice input and any later interface to work with the same authoritative session rather than maintaining separate copies of engagement state.

Sentinel owns the session. A reasoning model may receive a selected, read-only snapshot, but it does not own or directly mutate the underlying state.

## Current Implementation

`SentinelSession` is the current session boundary. It adds the operator's objective and wraps the Phase 0 `EngagementState`, preserving the already-tested control model rather than redesigning it prematurely.

|Field|Current purpose|Implementation state|
|---|---|---|
|Target|Identifies the active engagement or learning target|Implemented|
|Objective|Records what the operator is trying to achieve|Implemented|
|Phase|Records the current methodology phase|Implemented|
|Observations|Stores structured or free-form information deliberately recorded by the operator|Implemented|
|Findings|Represents meaningful conclusions|Exposed through session status; dedicated workflow planned|
|Completed actions|Records actions completed through the Agent Runtime|Implemented in the Phase 0 control path|
|Evidence|Stores references to supporting artefacts|Basic state exists; richer workflow planned|
|Scope|Defines authorised boundaries beyond the target value|Planned|
|Hypotheses, decisions and questions|Preserves the operator's developing reasoning|Planned|

Objective and phase remain separate. An objective describes what the operator wants to achieve, while the phase describes where the work currently sits within the methodology.

## Observations

The current Observation Parser recognises simple service observations such as:

```text
80/tcp open http
```

Non-empty text that does not match that structure is retained without inventing unsupported fields. For example:

```text
The HTTP service redirects unauthenticated requests to /login
```

This preserves useful operator knowledge while distinguishing a recorded observation from a model-generated inference.

## Read-Only Session Status

Interfaces and reasoning services receive a frozen `SessionStatus` snapshot rather than the mutable state container. Mutable state lists are represented as tuples in that snapshot.

This establishes a clear rule:

> **Interfaces may inspect session state without owning session state.**

The current snapshot contains the target, objective, phase, observations, findings, completed actions and evidence references.

## Explicit State Changes

Authoritative changes currently require explicit commands:

```text
/target 10.10.10.10
/objective enumerate exposed services
/phase enumeration
/observe 80/tcp open http
```

Ordinary language is treated as a reasoning request and does not silently modify the session. A future model may help interpret a proposed change, but Sentinel must validate it and request confirmation where appropriate before mutating authoritative state.

## Session-Aware Reasoning and Retrieval

For each reasoning request, the Reasoning Service obtains the current `SessionStatus`. The model-facing request keeps four information classes visibly separate:

- the operator's question;
- current session state;
- retrieved knowledge and its source paths; and
- unresolved vault links.

The Context Manager also uses the session to determine retrieval intent, exclude unrelated engagements and rank eligible knowledge. Session state therefore helps select context without giving the model control over retrieval boundaries.

## Persistence and Resumption

Sessions currently exist only for the lifetime of the running process. Closing Sentinel loses the active session.

Persistent local session continuity is the principal outstanding Foundation requirement. It should be implemented behind the session boundary through a `SessionStore`, not directly inside the CLI.

The first persistence increment should support:

- saving the complete supported session state locally;
- restoring a saved session;
- identifying and selecting sessions safely;
- preserving timestamps and target separation;
- detecting invalid or incompatible stored data;
- allowing operator inspection and correction; and
- remaining independent of the active model and interface.

The storage format should be chosen during implementation and documented once its practical requirements are understood.

## Dictation and Documentation

Future dictated input should enter the same Session Model as typed input. Voice is intended primarily to capture observations and reasoning without forcing the operator to interrupt technical work.

Raw dictation must remain distinguishable from interpreted or model-generated content. A tentative statement must not become a confirmed observation merely because a model can classify it.

Timestamping, progressive write-up generation and evidence workflows should consume structured session history rather than create a separate voice-specific record.

## Authority Rules

- Sentinel owns authoritative session state.
- Interfaces receive controlled methods and snapshots.
- Models receive only selected context.
- Natural-language interpretation may propose, but not silently apply, a change.
- Completed actions are recorded only through the control path.
- Engagement data must remain isolated from unrelated sessions and targets.
- Persistence failure must not corrupt the active or previously saved session.

## Verification

The dedicated session suite currently passes **11/11 tests**. Additional CLI and Reasoning Service tests confirm that state commands update the live session, the same session reaches the reasoning path and snapshots do not expose mutable state lists.

The complete current regression baseline is maintained in the software README and [[Development Log]].

## Requirements Traceability

The Session Model primarily addresses `REQ-SES-01` through `REQ-SES-09`, `REQ-DOC-01` through `REQ-DOC-04`, `REQ-CTL-02`, `REQ-CTL-03` and `REQ-CTL-09`.

Persistent saving and resumption will complete the outstanding Foundation work associated with `REQ-SES-04`.

## Related Documents

- [[Requirements]]
- [[Architecture]]
- [[Core Components]]
- [[Foundation Release]]
- [[ADR-004 — Human-Led, AI-Assisted]]
- [[ADR-005 — Agent Runtime Independent of Reasoning Model]]
