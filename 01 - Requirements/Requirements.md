## Purpose and Scope

This document defines **what Sentinel should achieve**, not its current implementation or internal architecture.

Current status belongs in the README, Roadmap and Development Log. Architectural responses belong in [[Architecture]] and the relevant Architectural Decision Records.

**Shall** identifies a required target capability, **should** identifies important behaviour that may evolve through testing, and **may** identifies an optional capability. Requirement identifiers should remain stable so designs and tests can refer to them.

---

## 1. Interaction, Sessions and Coaching

- **REQ-SES-01:** Sentinel shall accept typed natural-language interaction alongside explicit commands for deterministic operations.
- **REQ-SES-02:** The operator shall be able to define and inspect the current target, scope, objective and methodology phase.
- **REQ-SES-03:** Sentinel shall maintain structured session state containing observations, hypotheses, decisions, findings, completed actions, outstanding questions and evidence references.
- **REQ-SES-04:** Sessions shall remain owned by Sentinel, be inspectable and correctable, and support local persistence and resumption across restarts or model changes.
- **REQ-SES-05:** Sentinel should compare the current session with relevant methodology to identify incomplete steps, neglected evidence and possible tunnel vision.
- **REQ-SES-06:** Recommendations should explain why a step is relevant and how its result could affect the investigation.
- **REQ-SES-07:** The operator shall be able to select Guided, Balanced, Challenge or Review coaching intensity.
- **REQ-SES-08:** Sentinel shall eventually accept dictated input through the same Session Model and control path used by typed interaction.
- **REQ-SES-09:** The operator shall retain final authority over decisions, state changes and actions.

---

## 2. Knowledge and Research

- **REQ-KNW-01:** Sentinel shall retrieve relevant information from approved sources, including the Obsidian vault, methodology, Standard Operating Procedures, laboratory documentation, previous write-ups and approved references.
- **REQ-KNW-02:** Retrieval shall distinguish operator-curated knowledge, engagement-specific material and externally authored references while preserving source provenance.
- **REQ-KNW-03:** Engagement-specific knowledge shall remain isolated from unrelated targets and sessions.
- **REQ-KNW-04:** Durable knowledge shall remain independent of any individual model, provider or runtime.
- **REQ-KNW-05:** Sentinel may perform controlled, operator-configured periodic searches for official documentation, useful technical articles and changes in recognised methodology.
- **REQ-KNW-06:** Internet research shall use an explicit, bounded capability and shall not be implied by access to a reasoning model.
- **REQ-KNW-07:** Discovered material shall retain its source, publisher, retrieval date and publication or update date where available.
- **REQ-KNW-08:** Externally discovered material shall remain untrusted until reviewed and shall not be silently promoted into the operator-curated knowledge base.

---

## 3. Documentation and Evidence

- **REQ-DOC-01:** Sentinel shall capture observations, hypotheses, decisions and operator reasoning during an assessment.
- **REQ-DOC-02:** Captured information shall be timestamped and associated with the correct session and target.
- **REQ-DOC-03:** Typed and dictated input shall feed the same documentation workflow.
- **REQ-DOC-04:** Sentinel should progressively assemble draft notes, session summaries and machine write-ups from recorded session history.
- **REQ-DOC-05:** Sentinel shall organise references to supporting evidence such as command output, scans, screenshots, captured traffic and proof-of-concept material.
- **REQ-DOC-06:** Documentation shall distinguish recorded evidence, operator hypotheses and model suggestions. Durable changes shall remain reviewable and attributable.

---

## 4. Reasoning, Safety and Execution

- **REQ-CTL-01:** Local reasoning shall be the default and preferred mode. Sentinel's core workflow shall remain usable without Frontier when local models provide sufficient guidance.
- **REQ-CTL-02:** Reasoning providers shall be replaceable and shall not own authoritative state, memory, policy, approval or execution.
- **REQ-CTL-03:** Sentinel shall select and bound the session and knowledge context supplied to any model.
- **REQ-CTL-04:** Frontier may be supported as an optional capability, shall be capable of being disabled completely and shall require an explicitly approved minimal context package.
- **REQ-CTL-05:** Frontier inference shall not implicitly grant internet, vault, laboratory, tool or target access. External data sharing shall remain subject to explicit egress controls.
- **REQ-CTL-06:** Model output shall be treated as analysis rather than authoritative evidence and shall retain appropriate provenance when stored.
- **REQ-CTL-07:** Sentinel shall support only authorised activity within an explicitly defined scope.
- **REQ-CTL-08:** A model may recommend an action but shall not authorise it. Execution shall require policy approval, operator approval where applicable and an explicitly registered capability.
- **REQ-CTL-09:** Capabilities shall be bounded and deny execution when required context or permission is absent.
- **REQ-CTL-10:** Significant requests, approvals, actions and results shall be auditable. Failure in an optional component shall degrade capability safely rather than corrupt authoritative state.

---

## 5. Laboratory and Workspace Assistance

- **REQ-LAB-01:** Sentinel should inspect approved laboratory state, including relevant VPN, virtualisation, proxy, mount and service availability.
- **REQ-LAB-02:** Laboratory inspection shall be read-only by default; corrective or state-changing actions shall use the normal policy and approval process.
- **REQ-LAB-03:** Sentinel may open approved notes, checklists, reports and workspace resources under operator control.
- **REQ-LAB-04:** Knowledge of the laboratory shall not grant unrestricted control over it.

---

## 6. Extensibility and Portability

- **REQ-EXT-01:** Components shall communicate through explicit interfaces with clearly defined responsibilities.
- **REQ-EXT-02:** Models, providers, tools and hardware should be replaceable without redesigning the complete system.
- **REQ-EXT-03:** Durable knowledge, sessions and project records shall remain portable across model and hardware changes.
- **REQ-EXT-04:** Core control behaviour shall support automated testing through deterministic, fake or simulated components where appropriate.

---

## Traceability

|Requirement group|Primary design documents|Governing decisions|
|---|---|---|
|`REQ-SES-01` through `REQ-SES-09`|[[Session Model]], [[Core Components]]|[[ADR-004 — Human-Led, AI-Assisted]], [[ADR-005 — Agent Runtime Independent of Reasoning Model]]|
|`REQ-KNW-01` through `REQ-KNW-04`|[[Architecture]], [[Core Components]], [[Long-Term Memory and Identity]]|[[ADR-001 — Knowledge First]], [[ADR-007 — Local Reference Corpus and Provenance-Aware Retrieval]]|
|`REQ-KNW-05` through `REQ-KNW-08`|[[Intelligence Routing and Response Lifecycle]], [[Security Model]]|[[ADR-002 — Local First]], [[ADR-003 — Permission-Driven Execution]], [[ADR-007 — Local Reference Corpus and Provenance-Aware Retrieval]]|
|`REQ-DOC-01` through `REQ-DOC-06`|[[Session Model]], [[Evidence Architecture]], [[Core Components]]|[[ADR-004 — Human-Led, AI-Assisted]], [[ADR-005 — Agent Runtime Independent of Reasoning Model]]|
|`REQ-CTL-01` through `REQ-CTL-06`|[[Intelligence Routing and Response Lifecycle]], [[Security Model]]|[[ADR-002 — Local First]], [[ADR-006 — Tiered Intelligence and Controlled Frontier Escalation]]|
|`REQ-CTL-07` through `REQ-CTL-10`|[[Architecture]], [[Security Model]], [[Core Components]]|[[ADR-003 — Permission-Driven Execution]], [[ADR-004 — Human-Led, AI-Assisted]], [[ADR-005 — Agent Runtime Independent of Reasoning Model]]|
|`REQ-LAB-01` through `REQ-LAB-04`|[[Deployment Architecture]], [[Security Model]], [[Plugin Architecture]]|[[ADR-002 — Local First]], [[ADR-003 — Permission-Driven Execution]], [[ADR-005 — Agent Runtime Independent of Reasoning Model]]|
|`REQ-EXT-01` through `REQ-EXT-04`|[[Architecture]], [[Core Components]], [[Plugin Architecture]]|[[ADR-001 — Knowledge First]], [[ADR-002 — Local First]], [[ADR-005 — Agent Runtime Independent of Reasoning Model]]|

Traceability identifies where a requirement is principally addressed. It does not imply that every listed requirement is already implemented.

---

## Definition of Success

These requirements support the criteria defined in [[Vision]]: improved methodology, stronger documentation, better continuity, reduced workflow friction and increased operator understanding.

The system is successful when it helps the operator become more capable without transferring judgement or authority to the AI.

---

## Out of Scope

Project Sentinel is not intended to provide:

- autonomous penetration testing or exploitation;
- a general-purpose novel exploit-generation engine;
- unrestricted access to targets, tools, the laboratory, the vault or the internet;
- silent collection or promotion of external material;
- permanent dependence on cloud reasoning; or
- replacement of operator judgement, curiosity or methodological learning.
