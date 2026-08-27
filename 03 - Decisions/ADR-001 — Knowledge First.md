## Status

Accepted

---

## Context

Project Sentinel is intended to become a long-term AI assistant for authorised penetration testing, cybersecurity learning and home laboratory operations.

During the early design of the project, it became clear that language models, software frameworks and hardware platforms will continue to evolve.

Any architecture that treats the language model as the primary source of durable knowledge would become increasingly dependent on a particular model or implementation.

A more durable foundation was required.

---

## Decision

Project Sentinel adopts a **Knowledge First** architecture.

The Obsidian vault is the authoritative source of operator-curated durable knowledge for Project Sentinel.

This includes:

- methodology;
- Standard Operating Procedures (SOPs);
- engineering documentation;
- machine write-ups;
- laboratory documentation;
- architecture decisions;
- operator knowledge;
- reusable reference material.

Language models do not become the permanent storage location for this knowledge. Externally authored reference material, session history, evidence and experiential memory may use separate Sentinel-managed stores, but they remain distinct from curated knowledge and retain their own provenance and authority rules.

Instead, relevant context is retrieved from the vault and supplied to the model for reasoning.

Knowledge therefore remains durable even as models, hardware and software evolve.

---

## Rationale

Knowledge represents the long-term value of Project Sentinel.

Language models will change.

Hardware will be upgraded.

Software implementations may be replaced.

The accumulated knowledge of the operator should remain independent of those changes.

By separating durable knowledge from the reasoning engine, Project Sentinel can adopt improved technology without losing the methodology, documentation and experience accumulated over time.

---

## Consequences

Positive outcomes include:

- durable knowledge remains independent of individual models;
- models become replaceable components;
- migration to future hardware and software becomes simpler;
- documentation becomes a long-term asset;
- the architecture remains less dependent on any single implementation.

Trade-offs include:

- the knowledge base must be maintained deliberately;
- context retrieval becomes a critical architectural capability;
- documentation quality directly influences the quality of Sentinel's assistance.

These trade-offs are considered acceptable because they support the long-term objectives defined in [[Vision]].

---

## Alternatives Considered

### Model-Centric Knowledge

Store durable knowledge primarily within the language model through prompting, model memory or fine-tuning.

Rejected because:

- knowledge becomes tied more closely to a particular model;
- replacing models becomes more difficult;
- knowledge becomes less transparent and portable;
- documentation risks becoming fragmented;
- long-term maintainability is reduced.

---

## Related Documents

- [[Vision]]
- [[Requirements]]
- [[Architecture]]
- [[Core Components]]

Related requirements include `REQ-KNW-01`, `REQ-KNW-02`, `REQ-KNW-04` and `REQ-EXT-03`.

---

## Principle

> **Knowledge is a first-class asset. Models, tools and implementations are replaceable.**