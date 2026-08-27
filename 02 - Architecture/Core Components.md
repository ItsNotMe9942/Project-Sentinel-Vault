## Purpose

This document defines the primary responsibility, authority and implementation state of Sentinel's major components.

It does not repeat detailed algorithms, test history or roadmap milestones. Those belong in the specialist Architecture notes, [[Foundation Release]] and [[Development Log]].

Component names describe architectural responsibilities. Planned responsibilities do not require one Python class each; closely related behaviour may later be implemented together where the boundary remains clear.

---

## Component Catalogue

|Component|Primary responsibility|Current state|
|---|---|---|
|Operator Interface|Accept requests and present state, sources and responses|Local CLI implemented|
|Sentinel Session|Own active operator-facing engagement context|In-memory implementation complete|
|Session Store|Persist and restore sessions across restarts|Planned Foundation work|
|Agent Runtime|Coordinate planning, policy, approval and bounded execution|Phase 0 prototype verified|
|Context Manager|Select, isolate, rank and bound model-facing context|Implemented|
|Vault Adapter|Search and read approved Obsidian Markdown knowledge|Read-only implementation complete|
|External Research Capability|Discover approved external material with provenance|Planned; final component boundary undecided|
|Reasoning Service|Combine the query, session and retrieved knowledge|Implemented|
|Model Gateway|Isolate Sentinel from model providers and runtimes|Implemented|
|Local Model Provider|Connect the gateway to local inference|`LlamaCppProvider` implemented|
|Policy and Approval Engine|Decide whether a proposed action may proceed|Phase 0 prototype verified|
|Capability Registry|Register and resolve bounded executable behaviour|Phase 0 prototype verified|
|Plugin Manager|Manage richer capability lifecycle and permissions|Planned|
|Kali Agent|Perform narrowly authorised operations on Kali|Planned|
|Lab Monitor|Report approved infrastructure and service state|Planned|
|Workspace Controller|Open approved notes, checklists and workspace resources|Planned|
|Evidence Manager|Organise artefacts and durable evidence references|Planned|
|Documentation Workflow|Timestamp reasoning and develop draft notes and write-ups|Planned|
|Audit Logger|Record requests, approvals, actions and results|Planned|
|Memory Manager|Classify and promote durable memory under operator control|Planned|
|Speech Services|Capture dictated reasoning and provide spoken interaction|Planned|

---

## 1. Interaction and Session Components

### Operator Interface

The Operator Interface translates human input into Sentinel requests and presents results. The current CLI distinguishes explicit commands, which perform deterministic operations, from ordinary language, which enters the reasoning path.

The interface does not own assessment logic or authoritative state. Future voice, desktop or display interfaces should use the same Session and service boundaries rather than create separate workflow state.

### Sentinel Session

`SentinelSession` is the active working-session boundary. It currently exposes the objective and wraps `EngagementState`, which owns the target, phase, observations, findings, completed actions and evidence references.

Consumers receive read-only `SessionStatus` snapshots. The session will expand to represent hypotheses, decisions, outstanding questions and operator reasoning as those requirements are implemented.

### Session Store

The current session exists only in memory. The Session Store will persist Sentinel-owned state locally and restore it without depending on a particular model or interface.

Persistence must preserve inspectability, correction and engagement isolation. Detailed session behaviour is defined in [[Session Model]].

---

## 2. Context and Knowledge Components

### Context Manager

The Context Manager creates the minimum useful working context for a reasoning request. It uses the operator query and current session to:

- determine retrieval intent;
- apply target and knowledge-domain boundaries;
- rank eligible knowledge deterministically;
- follow permitted links without bypassing those boundaries; and
- enforce model-facing size limits.

The current intents distinguish engagement, laboratory, Project Sentinel and general knowledge. Machine-specific notes from unrelated engagements are excluded from active target context.

The Context Manager determines what may enter a model request. The model does not select unrestricted vault content for itself.

### Vault Adapter

The Vault Adapter provides controlled access to a configured Obsidian knowledge root. It can search and read nested Markdown notes, preserve relative source paths, resolve appropriate wikilinks and prevent access outside the configured root.

The adapter is currently read-only. Any future create, append or update operation should be introduced as a separate permissioned capability rather than silently expanding read authority.

### External Research Capability

Periodic or task-specific internet research is separate from model inference. This planned capability may discover official documentation, useful technical articles and changes in recognised methodology within operator-approved boundaries.

It must preserve source and freshness metadata, treat discovered material as untrusted and require deliberate review before promotion into curated knowledge. Access to a local or Frontier model does not grant this capability.

### Memory Manager

The future Memory Manager will distinguish temporary working context, session history, operator preferences and reusable knowledge candidates. It will preserve provenance and allow the operator to inspect, correct or reject durable memory.

Memory design is expanded in [[Long-Term Memory and Identity]].

---

## 3. Reasoning Components

### Reasoning Service

The Reasoning Service coordinates the operator query, a read-only session snapshot and the bounded knowledge selected by the Context Manager. It preserves source paths and keeps session state, retrieved knowledge and unresolved links visibly distinct in the model-facing request.

It does not provide direct vault, filesystem, network or tool access to the model.

### Model Gateway

The Model Gateway validates requests and delegates generation through a stable provider contract. Callers depend on the gateway rather than a particular model family or runtime.

The gateway does not own state, policy, memory or execution. Local models are preferred and may be sufficient for all normal use. Frontier remains optional, explicitly approved and capable of being absent or disabled.

### Local Model Provider

`LlamaCppProvider` is the first real provider. It connects to a loopback-only `llama.cpp` service using Qwen3 1.7B Q4_K_M as the current proving model.

The provider and model are replaceable deployment choices. Their capabilities do not redefine Sentinel's authority boundaries.

Reasoning tiers and response handling are described in [[Intelligence Routing and Response Lifecycle]].

---

## 4. Control and Capability Components

### Agent Runtime

The Agent Runtime owns the control loop for executable behaviour. It coordinates engagement state, planning, policy evaluation, operator approval, capability resolution, execution and completed-action recording.

It remains independent of the reasoning model. A proposed action must enter the Agent Runtime rather than execute directly from a model response.

### Policy and Approval Engine

This component evaluates scope, target identity, capability risk, data sharing and required operator approval. Its decision is independent of model confidence.

Missing scope, permission or required context should result in denial rather than an inferred assumption.

### Capability Registry

`CapabilityRegistry` resolves only explicitly registered behaviour. A capability has a stable identity and a bounded handler that can be tested independently.

The current capabilities are simulated. Future capabilities should remain narrow, inspectable and unavailable unless deliberately registered.

### Plugin Manager

The future Plugin Manager may add versioning, permission declarations, timeouts, logging and lifecycle management around the capability boundary. A plugin should perform one bounded responsibility rather than contain an autonomous assessment workflow.

---

## 5. Documentation, Evidence and Audit Components

### Evidence Manager

The Evidence Manager will organise references to scans, command output, screenshots, captured traffic, proof-of-concept files, findings and remediation material. Large artefacts may remain outside Obsidian while the vault stores durable references and metadata.

### Documentation Workflow

The Documentation Workflow will turn typed or dictated session material into timestamped observations, reasoning records, summaries and progressive draft write-ups.

It must distinguish observed evidence, operator hypotheses and model suggestions. Draft generation does not authorise silent alteration of operator-curated notes; durable changes remain reviewable and attributable.

### Audit Logger

The Audit Logger will preserve an append-only operational record of significant requests, policy decisions, approvals, capabilities, results, errors and evidence references.

Tests, console output and Git history are development evidence, not substitutes for the future operational audit record.

---

## 6. Laboratory, Workspace and Speech Components

### Kali Agent and Lab Monitor

The Kali Agent will provide a restricted execution point for narrowly allowlisted and operator-approved operations. It must not expose a general unauthenticated shell or accept arbitrary model-generated commands.

The Lab Monitor will provide read-only information about approved infrastructure such as Proxmox, virtual machines, networking and service health. Knowledge of the lab does not grant control over it.

### Workspace Controller

The Workspace Controller may open approved notes, reports, checklists or other resources under operator control. It should improve focus without becoming an unrestricted desktop automation service.

### Speech Services

Speech Services will support dictated observations, hypotheses, decisions, questions and operator reasoning. Spoken input must feed the same Session Model, documentation workflow and permission boundaries as typed input.

Voice is deferred until the text, session and persistence workflow is dependable.

---

## Component Rules

- Components communicate through explicit interfaces and do not acquire authority merely by receiving data.
- Sentinel owns authoritative state; models and interfaces receive selected views.
- The Context Manager controls retrieval and model-facing context.
- Policy and approval determine whether executable behaviour may proceed.
- Capabilities perform bounded work and must be explicitly registered.
- Engagement-specific knowledge remains isolated from unrelated targets.
- Durable knowledge and memory remain operator controlled and provenance aware.
- Optional component failure degrades capability rather than corrupting state.

---

## Current Gaps

The most important unimplemented responsibilities are:

- persistent session storage and resumption;
- structured operational knowledge, beginning with enumeration;
- documentation, evidence and audit workflows;
- controlled external research;
- voice capture;
- bounded laboratory and workspace integrations; and
- mature memory management.

The next implementation order remains operational knowledge architecture followed by persistent session continuity. Broader integrations should build on those foundations rather than bypass them.

---

## Related Documents

- [[Architecture]]
- [[Session Model]]
- [[Long-Term Memory and Identity]]
- [[Intelligence Routing and Response Lifecycle]]
- [[Evidence Architecture]]
- [[Security Model]]
- [[Plugin Architecture]]
- [[Foundation Release]]

## Requirements Traceability

|Component group|Primary requirements|
|---|---|
|Operator Interface, Sentinel Session and Session Store|`REQ-SES-01` through `REQ-SES-09`|
|Context Manager, Vault Adapter, research and memory|`REQ-KNW-01` through `REQ-KNW-08`|
|Evidence Manager, Documentation Workflow and Audit Logger|`REQ-DOC-01` through `REQ-DOC-06`, `REQ-CTL-10`|
|Reasoning Service, Model Gateway and providers|`REQ-CTL-01` through `REQ-CTL-06`|
|Agent Runtime, policy, approval and capabilities|`REQ-CTL-07` through `REQ-CTL-10`|
|Kali Agent, Lab Monitor and Workspace Controller|`REQ-LAB-01` through `REQ-LAB-04`|
|Interfaces, registries and replaceable components|`REQ-EXT-01` through `REQ-EXT-04`|
