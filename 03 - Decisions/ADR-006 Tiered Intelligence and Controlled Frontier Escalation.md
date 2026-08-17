## Status

Accepted

---

## Context

Project Sentinel is local-first, but some difficult reasoning tasks may benefit from frontier hosted models that exceed the capability practical on Sentinel's local hardware.

Using a remote model for every interaction would introduce unnecessary cost, external dependency and data exposure. Refusing remote reasoning entirely would unnecessarily limit Sentinel when deeper independent analysis would materially improve an assessment or engineering decision.

Sentinel also requires continuity across model changes. Reasoning providers must therefore consume Sentinel-owned context rather than becoming the owner of memory, evidence or engagement state.

---

## Decision

Project Sentinel shall use a **tiered intelligence architecture** with three logical reasoning tiers:

1. **Local Fast** — the default tier for routine conversation, retrieval, summarisation and low-complexity reasoning;
2. **Local Reasoning** — a stronger local model used when deeper analysis is required but the task should remain local;
3. **Frontier** — an explicitly controlled remote reasoning provider used for exceptional tasks where additional capability justifies external inference.

The Model Gateway shall expose these tiers without coupling Sentinel to a particular model family or provider.

Frontier escalation shall use a deliberately assembled context package rather than unrestricted access to Sentinel's systems. The package should distinguish objective evidence from previous actions, retrieved knowledge and Sentinel's current hypotheses.

Local hypotheses must be labelled as unverified and Frontier should be asked to analyse the evidence independently rather than merely continue the local model's conclusion.

Frontier inference does not imply internet research. Web access, external tools, laboratory access and direct vault access remain denied unless separately and explicitly authorised.

Frontier responses are treated as untrusted analysis. Sentinel may use them immediately as working context, but durable knowledge requires provenance and the normal memory or knowledge-promotion process.

---

## Rationale

This architecture preserves the advantages of Local First while allowing Sentinel to use stronger reasoning selectively.

It provides:

- effectively unmetered routine local interaction;
- local handling of sensitive assessment context by default;
- a stronger local reasoning path before external escalation;
- optional frontier capability without permanent cloud dependency;
- provider and model replaceability;
- explicit control over data leaving the local trust boundary;
- independent review of local reasoning rather than automatic reinforcement of local mistakes;
- continuity because Sentinel, not the model, owns context and memory.

---

## Consequences

Positive outcomes include:

- most interactions can remain local;
- frontier usage can be rare, deliberate and auditable;
- local and remote models can be evaluated or replaced independently;
- external reasoning can benefit from Sentinel's accumulated context without receiving direct system access;
- the architecture supports future cost, privacy and reasoning-budget controls.

Trade-offs include:

- the Model Gateway requires routing and provider abstraction;
- the Context Manager must construct bounded reasoning packages;
- data-egress policy becomes an explicit system responsibility;
- model responses require classification and provenance before durable retention;
- multiple reasoning tiers increase testing and observability requirements.

These trade-offs are acceptable because they preserve operator control while improving reasoning capability.

---

## Alternatives Considered

### Local Models Only

Rejected as the sole architecture because it would prevent optional use of substantially stronger hosted reasoning when the operator judges that capability worthwhile.

### Frontier Model for All Reasoning

Rejected because it would create unnecessary cost, external dependency and data exposure for routine interactions that can be handled locally.

### Automatic Unrestricted Frontier Escalation

Rejected because model selection must not silently become permission to export sensitive context or access the internet.

---

## Related Documents

- [[Architecture]]
- [[Core Components]]
- [[Long-Term Memory and Identity]]
- [[ADR-002 Local First]]
- [[ADR-003 Permission-Driven Execution]]
- [[ADR-004 Human-Led, AI-Assisted]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]

---

## Principle

> **Local by default. Reason deeper locally. Escalate deliberately.**
