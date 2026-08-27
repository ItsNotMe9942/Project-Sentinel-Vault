## Status

Accepted

---

## Context

Sentinel is local-first and does not require the most capable available model to fulfil its purpose. A suitable local model may be sufficient for maintaining context, retrieving knowledge, reinforcing methodology, identifying gaps and supporting documentation.

Frontier models may offer useful independent analysis in exceptional cases, but introduce external dependency, cost and data-egress risk. The architecture should preserve that option without making it a required destination or granting wider system access.

---

## Decision

Sentinel shall expose up to three logical reasoning roles through the Model Gateway:

1. **Local Fast** for routine conversation, retrieval support and summarisation;
2. **Local Reasoning** for tasks that benefit from stronger local analysis; and
3. **Frontier** for exceptional, explicitly approved remote analysis.

These are optional roles, not mandatory deployment stages. One model may fill both local roles, and Frontier may be omitted completely.

Local reasoning shall be preferred. Sentinel shall not escalate merely because Frontier might produce a more sophisticated answer. If local guidance is sufficient, the task should remain local.

Frontier shall:

- be optional and capable of being disabled completely;
- require explicit operator approval and data-egress checks;
- receive only a deliberately assembled, minimal context package;
- receive no direct access to the vault, laboratory, tools or targets; and
- return analysis that Sentinel treats as untrusted until evaluated.

Frontier inference does not imply internet research. External research is a separate bounded capability with its own permissions, provenance and knowledge-promotion rules.

Sentinel shall continue to own state, memory, evidence, policy and execution regardless of which provider performs the reasoning.

---

## Rationale

This preserves local privacy, availability and control while keeping reasoning providers replaceable. The Model Gateway retains future flexibility without making remote inference part of the core workflow.

---

## Consequences

Sentinel can operate without cloud reasoning, local models remain independently replaceable, and any Frontier use is deliberate and auditable.

The trade-off is maintaining provider abstraction, context packaging and egress policy for a capability that may never be used. This is accepted because it preserves future choice without creating present dependency.

---

## Alternatives Considered

### Permanently Prohibit Frontier

Not adopted as a permanent architectural restriction. Local-only deployment remains fully supported and preferred, while approved remote analysis remains available for an exceptional future need.

### Frontier as the Default

Rejected because it would create unnecessary external dependency, cost and data exposure.

### Automatic Frontier Escalation

Rejected because routing must not silently become permission to export context.

---

## Related Documents

- [[Vision]]
- [[Requirements]]
- [[Architecture]]
- [[Intelligence Routing and Response Lifecycle]]
- [[ADR-002 — Local First]]
- [[ADR-003 — Permission-Driven Execution]]
- [[ADR-004 — Human-Led, AI-Assisted]]
- [[ADR-005 — Agent Runtime Independent of Reasoning Model]]

Related requirements include `REQ-CTL-01` through `REQ-CTL-06`.

---

## Principle

> **Use local reasoning when it is sufficient. Use Frontier only by explicit choice.**
