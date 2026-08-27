## Status

Accepted

---

## Context

Project Sentinel is intended to become a long-term assistant for authorised penetration testing, cybersecurity learning and home laboratory operations.

Many modern AI systems rely heavily on cloud-based services, externally hosted language models or permanent internet connectivity.

Whilst these services may provide additional capabilities, they also introduce dependencies outside the operator's control.

Project Sentinel is intended to remain available, predictable and usable regardless of internet connectivity, commercial providers or individual language models.

A clear architectural direction was therefore required.

---

## Decision

Project Sentinel adopts a **Local First** architecture.

The system should operate locally by default.

Core capabilities, including knowledge retrieval, reasoning, documentation and workflow assistance, should remain functional without requiring permanent cloud connectivity.

External services may be used where they provide clear value, but they are enhancements rather than architectural dependencies.

---

## Rationale

A Local First architecture provides:

- greater operator control;
- improved privacy;
- reduced dependence on external services;
- improved resilience;
- predictable long-term availability;
- the ability to operate within isolated laboratory environments.

It also provides greater control over the reasoning environment.

Different language models exhibit different behaviours, strengths, limitations and biases as a result of their training, fine-tuning and safety policies.

Rather than becoming dependent upon the behaviour of a particular model or provider, Project Sentinel should allow reasoning models to be evaluated, compared and replaced whilst preserving the same durable knowledge and architectural principles.

The architecture should therefore remain independent of any individual reasoning engine.

---

## Consequences

Positive outcomes include:

- reduced external dependencies;
- improved privacy;
- greater portability;
- improved resilience;
- increased freedom to evaluate and replace reasoning models;
- preservation of architectural independence from individual AI providers.

Trade-offs include:

- greater responsibility for managing local hardware;
- local compute requirements;
- responsibility for software updates and maintenance.

These trade-offs are considered acceptable because they align with the long-term objectives of Project Sentinel.

---

## Alternatives Considered

### Cloud-First

Operate primarily through externally hosted AI services.

Rejected because:

- availability depends on third-party providers;
- privacy is reduced;
- internet connectivity becomes a requirement;
- provider-specific policies and behavioural constraints are outside the operator's control;
- replacing providers may require changes to the surrounding system.

Cloud services remain acceptable where they provide additional value without becoming architectural dependencies.

---

## Related Documents

- [[Vision]]
- [[Requirements]]
- [[Architecture]]
- [[Core Components]]
- [[ADR-001 — Knowledge First]]

Related requirements include `REQ-KNW-04`, `REQ-CTL-01`, `REQ-CTL-04`, `REQ-EXT-02` and `REQ-EXT-03`.

---

## Principle

> **Local by default. External by choice.**
