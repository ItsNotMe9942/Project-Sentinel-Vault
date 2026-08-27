
> **Status:** Planned beyond Foundation

## Purpose

This document defines the intended boundary for continuity that must survive changes in sessions, models and hardware.

The active language model is replaceable. Sentinel's durable knowledge, operator-approved preferences and recorded history must not depend on one model's hidden state or context window.

> **The model may contribute reasoning. Sentinel owns continuity.**

## Memory Domains

Different information requires different lifetimes and trust rules.

|Domain|Purpose|Likely authority|
|---|---|---|
|Working context|Information selected for the current request|Temporary and reconstructable|
|Session state and history|What happened during an engagement, including observations, decisions and outcomes|Sentinel-owned and target-specific|
|Curated knowledge|Methodology, procedures and human-maintained technical knowledge|Operator-controlled Obsidian knowledge|
|Reference Corpus|Externally authored material retained with source and freshness metadata|Sentinel-managed reference storage|
|Episodic memory|Important lessons or events retained from completed work|Provenance-preserving and reviewable|
|Operator preferences|Explicit or repeatedly confirmed working and coaching preferences|Operator-correctable|
|Project history|Factual milestones in Sentinel's own development|Project documentation and verified records|

These domains must not be treated as interchangeable. A model suggestion is not evidence, an external article is not automatically curated knowledge and information from one engagement is not evidence about another.

## Identity and Behavioural Continuity

Sentinel should begin with a small, stable identity defined by accepted project principles rather than an elaborate artificial persona.

Stable behaviour includes:

- operator control;
- local-first operation;
- knowledge and provenance awareness;
- honest uncertainty;
- permission-driven execution; and
- support for learning rather than replacement of judgement.

Communication style may adapt gradually through explicit preferences and repeated use. A model change must not silently redefine project principles or convert a temporary interaction into a permanent preference.

The Guided, Balanced, Challenge and Review assistance levels are coaching controls rather than personality traits. A session-specific choice may override the normal preference without changing long-term identity.

## Memory Lifecycle

Durable memory should follow an inspectable process:

1. An interaction, event or result is recorded with its source.
2. Sentinel identifies information that may remain useful.
3. The information is classified as session history, episodic memory, a preference or a reusable knowledge candidate.
4. Provenance, target association and confidence are retained where relevant.
5. Operator review or repeated supporting evidence may promote, revise or reject it.
6. The Context Manager retrieves it only when relevant and permitted.
7. The operator can inspect, correct, export or remove it.

Repeated summaries should not replace source records when those records can be retained safely. Durable memories should point back to their origin wherever practical.

## Model Output and Promotion

Model output is analysis, not durable memory by default. It may become:

- temporary working context;
- an episodic-memory candidate;
- a reusable-knowledge candidate;
- a proposed state change requiring validation; or
- material that is discarded.

A stronger local or Frontier model does not receive greater authority over memory merely because its output appears more capable. Frontier-derived claims retain their external provenance and remain subject to the same review rules.

Before adding reusable knowledge, Sentinel should search for an appropriate existing note and prefer a reviewed update or link over unnecessary duplication.

## Component Ownership

The future Memory Manager will coordinate persistent experiential memory and operator preferences. It will not replace:

- `SentinelSession`, which owns active engagement state;
- the Session Store, which persists and restores sessions;
- the Vault Adapter, which accesses curated Markdown knowledge;
- the Reference Corpus, which stores external material;
- the Evidence Manager, which organises assessment artefacts; or
- the Audit Logger, which records significant operational events.

The Context Manager remains responsible for deciding which permitted memories enter a reasoning request.

## Foundation Boundary

Mature long-term memory and identity are not Foundation completion requirements.

Foundation must establish persistent local session saving and resumption. That work should preserve model independence and target isolation, creating a dependable base for later episodic memory, preferences and longer-term continuity.

The first dedicated memory increment should be designed only after session persistence has been implemented and exercised. It should begin with simple, inspectable local records rather than speculative personality or autonomous memory consolidation.

## Safety and Portability

- Reasoning failure must not corrupt durable memory.
- A model must not silently rewrite core principles or authoritative history.
- Sensitive memory remains local by default.
- Engagement-specific records remain isolated by target and session.
- Contradictory memories must retain their sources rather than being merged into false certainty.
- Memory changes should be attributable and recoverable where practical.
- Durable records must remain portable across model, runtime, operating-system and hardware changes.

## Requirements Traceability

This planned architecture primarily supports `REQ-SES-04`, `REQ-KNW-02` through `REQ-KNW-04`, `REQ-DOC-01`, `REQ-DOC-02`, `REQ-DOC-06`, `REQ-CTL-02`, `REQ-CTL-06` and `REQ-EXT-03`.

## Related Documents

- [[Vision]]
- [[Requirements]]
- [[Architecture]]
- [[Core Components]]
- [[Session Model]]
- [[Intelligence Routing and Response Lifecycle]]
- [[ADR-001 — Knowledge First]]
- [[ADR-004 — Human-Led, AI-Assisted]]
- [[ADR-007 — Local Reference Corpus and Provenance-Aware Retrieval]]
