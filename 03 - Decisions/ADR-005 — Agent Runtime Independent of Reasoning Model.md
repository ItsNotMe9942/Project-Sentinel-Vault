## Status

Accepted

---

## Context

Project Sentinel requires reasoning, planning, policy enforcement, operator approval and controlled capability execution.

A language model can provide useful interpretation and planning, but allowing the model to own the complete control loop would couple Sentinel's behaviour to a particular model and make policy, testing and failure handling more difficult to reason about.

Project Sentinel must also be able to begin development before the final dedicated hardware and local reasoning model are available.

---

## Decision

Project Sentinel shall implement an **Agent Runtime that is independent of the reasoning model**.

The Agent Runtime owns the controlled decision cycle:

1. receive current engagement state;
2. obtain a proposed action;
3. evaluate the proposal through policy;
4. request operator approval where required;
5. invoke an approved bounded capability;
6. record the result and update state.

The reasoning model is a replaceable provider used for interpretation and planning. It does not own policy, engagement state or execution authority.

During Phase 0, deterministic planners, simulated capabilities and mock providers may be used to validate the runtime before LLM integration.

---

## Rationale

Separating the runtime from the reasoning model provides a stable control boundary around AI behaviour.

It allows Sentinel to:

- develop and test core behaviour before dedicated AI hardware is available;
- replace language models without redesigning policy or capability execution;
- test control flow deterministically;
- keep scope and approval decisions outside model control;
- simulate offensive workflows without requiring live execution;
- audit the difference between a model proposal and an executed action.

---

## Consequences

Positive outcomes include:

- reduced coupling to any individual model or inference runtime;
- safer and more testable execution boundaries;
- clearer failure handling;
- easier introduction of mock and deterministic components;
- a development path that does not depend on the final Sentinel hardware.

Trade-offs include:

- additional implementation work for state, planner interfaces and runtime control;
- structured model outputs must be validated before use;
- some logic exists outside the language model rather than being expressed only through prompts.

These trade-offs are considered acceptable because Sentinel is intended to remain modular, permission-driven and operator controlled.

---

## Alternatives Considered

### Model-Owned Agent Loop

Allow the language model or an agent framework to own planning, tool selection and execution flow directly.

Rejected because it would increase coupling between reasoning and control, make deterministic testing harder and weaken the architectural boundary established by [[ADR-003 — Permission-Driven Execution]].

---

## Related Documents

- [[Vision]]
- [[Requirements]]
- [[Architecture]]
- [[Core Components]]
- [[ADR-003 — Permission-Driven Execution]]
- [[ADR-004 — Human-Led, AI-Assisted]]
- [[Phase 0 - Agent Runtime Prototype]]
- [[Foundation Release]]

Related requirements include `REQ-CTL-02`, `REQ-CTL-08` through `REQ-CTL-10`, `REQ-EXT-01`, `REQ-EXT-02` and `REQ-EXT-04`.

---

## Principle

> **The model reasons. Sentinel controls.**
