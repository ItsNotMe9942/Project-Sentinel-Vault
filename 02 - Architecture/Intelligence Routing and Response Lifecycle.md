# Intelligence Routing and Response Lifecycle

## Purpose

This document defines how Sentinel selects reasoning capability, prepares controlled Frontier requests and processes model responses into working context, episodic memory and reusable knowledge candidates.

It complements [[Architecture]], [[Core Components]] and [[Long-Term Memory and Identity]].

---

# Intelligence Tiers

Sentinel exposes three logical tiers through the Model Gateway:

| Tier | Default Role | Data Location |
|---|---|---|
| Local Fast | Routine conversation, retrieval support, summarisation and low-complexity reasoning | Local |
| Local Reasoning | Deeper analysis, planning and difficult reasoning | Local |
| Frontier | Exceptional independent review when stronger hosted reasoning is justified | Approved remote provider |

The tiers are roles, not permanent model selections.

---

# Routing Principle

Sentinel should use the least externally dependent tier that can reasonably satisfy the task.

A typical path is:

```text
Operator request
      │
      ▼
Local Fast
      │
      ├── sufficient ──► response
      │
      ▼
Local Reasoning
      │
      ├── sufficient ──► response
      │
      ▼
Frontier candidate
      │
      ▼
Policy + data-egress check
      │
      ▼
Approved Frontier request
```

Automatic routing must not bypass operator or policy controls for external data sharing.

---

# Frontier Context Package

Frontier receives a bounded context package rather than direct access to Sentinel.

A package should contain only what is required for the reasoning task and should distinguish:

```text
objective:
scope_summary:
evidence:
actions_performed:
relevant_knowledge:
local_analysis:
local_confidence:
unresolved_questions:
frontier_task:
data_handling_constraints:
```

`local_analysis` is explicitly unverified. Frontier should be asked to challenge it and identify alternatives using the supplied evidence.

Credentials, sensitive evidence or other restricted data should remain local unless policy and the operator explicitly permit their inclusion.

---

# Frontier Trust Boundary

Frontier inference is not equivalent to internet research.

By default Frontier receives:

- the approved context package;
- permission to reason over that package;
- no direct vault access;
- no laboratory access;
- no Sentinel tool access;
- no implicit web search or external research permission.

Any future external research capability is a separate capability and policy decision.

---

# Response Lifecycle

All model responses return to Sentinel before affecting persistent state.

```text
Model response
      │
      ▼
Response Processor
      │
      ├── Working context
      ├── Episodic-memory candidate
      ├── Reusable-knowledge candidate
      ├── Proposed action ──► Agent Runtime / Policy
      └── Discard
```

## Working Context

Information useful to the current task but not expected to remain valuable after the session.

## Episodic Memory

Meaningful records of what happened, including important hypotheses, decisions, outcomes and lessons from a session.

## Reusable Knowledge Candidate

A potentially durable insight that may remain useful beyond the current engagement.

A knowledge candidate should retain:

- the originating model or source;
- source session or evidence references;
- whether the claim is observed, inferred or externally proposed;
- confidence or support status where useful;
- links to related existing knowledge.

Before creating a new vault note, Sentinel should search for an appropriate existing note and prefer updating or linking rather than duplicating knowledge.

## Discard

Material that is transient, duplicated, unsupported, irrelevant or otherwise not worth retaining.

---

# Promotion Principle

Model output is not authoritative knowledge merely because a strong model produced it.

A useful lifecycle is:

```text
Model claim
    │
    ▼
Knowledge candidate
    │
    ▼
Evidence / operator / repeated support
    │
    ▼
Supported reusable knowledge
    │
    ▼
Vault promotion or existing-note update
```

The practical test remains:

> **Would this still be useful six months from now?**

If not, keep it in session or episodic memory rather than the reusable knowledge base.

---

# Operator Overrides

The operator may explicitly override automatic routing or retention, including instructions equivalent to:

- keep this local;
- use Local Reasoning;
- use Frontier;
- do not retain this;
- remember this interaction;
- promote this as reusable knowledge;
- keep this specific to the current machine.

Operator instructions remain subject to safety, scope and data-handling policy.

---

# Relationship to the Project

The decision to adopt this model is recorded in [[ADR-006 Tiered Intelligence and Controlled Frontier Escalation]].

Memory behaviour is defined further in [[Long-Term Memory and Identity]].

Component ownership is defined in [[Core Components]].
