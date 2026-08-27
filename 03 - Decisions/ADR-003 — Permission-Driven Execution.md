## Status

Accepted

---

## Context

Project Sentinel is intended to assist authorised penetration testing, cybersecurity learning and home laboratory operations.

As the system evolves, it will gain the ability to interact with external systems, execute approved tools, retrieve information and automate parts of established workflows.

Whilst automation can improve efficiency and reduce cognitive load, unrestricted execution introduces unnecessary risk and reduces operator oversight.

A clear execution model was therefore required.

---

## Decision

Project Sentinel adopts a **Permission-Driven Execution** model.

The reasoning engine may observe, analyse, retrieve approved information and recommend actions within the active scope and information boundaries.

Any action that changes the state of a system, executes commands, modifies files or interacts with external resources shall require explicit operator approval unless explicitly authorised by an approved policy.

Execution authority belongs to the operator, not the reasoning engine.

---

## Rationale

The objective of Project Sentinel is to increase operator capability rather than reduce operator responsibility.

Separating reasoning from execution provides a clear trust boundary.

The reasoning engine remains free to explore ideas, suggest approaches and analyse information, whilst the operator retains control over actions that may affect systems, data or evidence.

This approach improves transparency, accountability and operational safety whilst maintaining flexibility for future automation where appropriate.

---

## Consequences

Positive outcomes include:

- clear separation between reasoning and execution;
- improved operator control;
- reduced risk of unintended actions;
- consistent approval workflows;
- greater trust in automated assistance;
- simplified auditing of executed actions.

Trade-offs include:

- some workflows require explicit confirmation;
- automation may be slightly slower than unrestricted execution;
- approval mechanisms require additional implementation effort.

These trade-offs are considered acceptable because maintaining operator control is a fundamental architectural principle of Project Sentinel.

---

## Alternatives Considered

### Autonomous Execution

Allow the reasoning engine to execute commands and perform actions without explicit operator approval.

Rejected because:

- unintended actions become more difficult to prevent;
- operator oversight is reduced;
- accountability becomes less clear;
- the architecture becomes increasingly dependent on the correctness of the reasoning engine.

Automation should remain an assistant to the operator rather than an autonomous actor.

---

## Related Documents

- [[Vision]]
- [[Requirements]]
- [[Architecture]]
- [[Core Components]]
- [[ADR-001 — Knowledge First]]
- [[ADR-002 — Local First]]

Related requirements include `REQ-KNW-06`, `REQ-CTL-05`, `REQ-CTL-07` through `REQ-CTL-10` and `REQ-LAB-02` through `REQ-LAB-04`.

---

## Principle

> **Reasoning may be automatic. Execution is deliberate.**
