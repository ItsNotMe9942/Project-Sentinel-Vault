## Status

Accepted

---

## Context

Sentinel should reduce workflow friction, preserve context and reinforce penetration-testing methodology without transferring judgement to an AI system.

Excessive automation could make the operator passive, weaken understanding and conceal errors behind confident model output. This would conflict with the project's aim of developing the operator.

Project Sentinel is AI-led in development, as documented in [[AI-Assisted Development and Authorship]]. This ADR addresses **Sentinel's operation**, not how the project is designed or implemented.

---

## Decision

Sentinel shall use a **human-led, AI-assisted operating model**.

The operator shall define the scope and objective, interpret evidence, test hypotheses, evaluate recommendations and retain authority over state changes and executable actions.

Sentinel may maintain context, retrieve knowledge, explain methodology, identify gaps and tunnel vision, challenge assumptions, recommend next steps and assist with documentation.

A recommendation does not authorise execution. Policy, approval and executable capabilities shall remain outside the reasoning model.

---

## Rationale

Keeping the operator at the centre preserves critical thinking, methodological understanding and responsibility for conclusions. Sentinel can reduce cognitive overhead through context, retrieval, coaching and documentation without taking ownership of the investigation.

---

## Consequences

Positive consequences include:

- stronger methodology and operator understanding;
- improved continuity, documentation and reflection; and
- clear responsibility for decisions and actions.

Trade-offs include:

- some tasks may take longer or require more interaction; and
- the operator must evaluate AI-generated guidance.

These trade-offs are accepted because operator development and accountable decision-making are primary project objectives.

---

## Alternative Considered

### Autonomous or Model-Led Operation

Allow Sentinel to perform substantial assessment activity independently, with the operator reviewing the result afterwards. Rejected because it would reduce active learning, obscure methodology and risk making the operator an approver of conclusions they did not develop or fully understand.

---

## Related Documents

- [[Vision]]
- [[Requirements]]
- [[Architecture]]
- [[Core Components]]
- [[AI-Assisted Development and Authorship]]
- [[ADR-003 — Permission-Driven Execution]]
- [[ADR-005 — Agent Runtime Independent of Reasoning Model]]

Related requirements include `REQ-SES-05`, `REQ-SES-06`, `REQ-SES-07`, `REQ-SES-09`, `REQ-DOC-06`, `REQ-CTL-07`, `REQ-CTL-08` and `REQ-CTL-10`.

---

## Principle

> **AI can support the investigation. The operator remains responsible for understanding it and deciding what happens.**
