## Purpose

This document provides the high-level architecture of Sentinel: the major responsibilities, the boundaries between them and the current shape of the system.

Detailed component behaviour belongs in [[Core Components]]. Session structure, memory, intelligence routing, evidence, deployment, plugins and security are documented in their dedicated architecture notes.

Sentinel is designed to support authorised penetration testing without becoming an autonomous penetration tester or transferring judgement to a language model.

---

## Architectural Principles

- **Local first:** Core operation and sensitive context should remain on operator-controlled hardware wherever practical.
- **Operator controlled:** The operator defines the objective, interprets evidence and retains authority over actions.
- **Sentinel-owned state:** Models receive selected snapshots; they do not own sessions, memory, policy or evidence.
- **Reasoning separated from execution:** A recommendation does not create authority to act.
- **Bounded context:** Sentinel selects relevant context before inference rather than exposing the complete knowledge base.
- **Knowledge isolated by scope:** Reusable methodology, engagement evidence, laboratory knowledge and project documentation are not interchangeable.
- **Modular and replaceable:** Interfaces, models, tools, storage and hardware communicate through explicit contracts.
- **Deterministic where practical:** Scope, policy, approval, filtering and other inspectable decisions should remain outside the model.
- **Fail safe:** Optional components should degrade functionality rather than corrupt state or trigger unintended actions.

---

## System Overview

```mermaid
flowchart TD
    O["Operator"] --> I["Interaction layer"]
    I --> S["Session and coordination"]
    S --> C["Context and reasoning"]
    C --> K["Obsidian knowledge"]
    C --> M["Local model provider"]
    S --> R["Agent runtime"]
    R --> P["Policy and approval"]
    P --> X["Registered capability"]
    X --> L["Lab environment"]
```

The Session and Coordination layer connects two deliberately separate paths.

|Path|Responsibility|Authority|
|---|---|---|
|Knowledge and reasoning|Select context, retrieve knowledge, analyse, explain and recommend|Advisory only|
|Control and capability|Evaluate an explicit action through policy, approval and capability resolution|Authoritative for bounded execution|

The reasoning path cannot bypass the control path. Any future model-generated action must enter the same policy and capability architecture as an operator-requested action.

---

## Current Foundation Architecture

The current implementation provides a usable local reasoning path alongside the Phase 0 control architecture.

A reasoning request currently proceeds as follows:

1. The operator enters ordinary language through the local CLI.
2. `SentinelSession` supplies a read-only snapshot of the active session.
3. The Context Manager determines retrieval intent and applies target and knowledge-domain boundaries.
4. Eligible vault notes are ranked deterministically and constrained by note-count and character budgets.
5. The Vault Adapter reads the selected Markdown content without modifying the vault.
6. The Reasoning Service separates the operator query, session state, retrieved knowledge and unresolved links.
7. The Model Gateway sends the bounded request to the configured provider and returns the response with source paths.

The first live provider is `LlamaCppProvider`, connected to a loopback-only `llama.cpp` server using Qwen3 1.7B Q4_K_M as a proving model. These are replaceable deployment choices rather than permanent architectural dependencies.

Executable behaviour remains in the separate Agent Runtime established during Phase 0. Planning, policy evaluation, operator approval and capability resolution occur outside the language model.

Implementation history and verification evidence are maintained in [[Foundation Release]], [[Phase 0 - Agent Runtime Prototype]] and [[Development Log]] rather than repeated here.

---

## Major Responsibilities

|Area|Architectural responsibility|Current state|
|---|---|---|
| Interaction                | Accept operator input without owning session or assessment logic                          | Local CLI implemented; voice and other interfaces planned         |
| Session and coordination   | Own active engagement context and coordinate requests                                     | Live in-memory `SentinelSession` implemented; persistence planned |
| Context management         | Determine intent, isolate domains and targets, rank knowledge and enforce context budgets | Implemented deterministically                                     |
| Knowledge access           | Provide controlled access to operator-approved Markdown knowledge                         | Read-only Vault Adapter implemented                               |
| Reasoning                  | Assemble bounded requests and delegate them through a provider-independent gateway        | Local reasoning path implemented                                  |
| Agent runtime              | Own planning, policy, approval and capability resolution for executable behaviour         | Phase 0 control path verified                                     |
| Capabilities               | Perform narrow, registered actions with explicit authority                                | Simulated Foundation capabilities only                            |
| Documentation and evidence | Timestamp reasoning, organise evidence and build draft write-ups                          | Planned                                                           |
| Laboratory integration     | Inspect or act through bounded interfaces to approved lab systems                         | Planned; read-only inspection should come first                   |

Detailed ownership and interfaces are defined in [[Core Components]].

---

## Session and Interaction Boundary

The operator currently uses explicit slash commands for deterministic state changes and ordinary text for reasoning requests. This prevents conversational text from silently mutating authoritative state.

The Session Model represents the active target, objective, methodology phase, observations, findings, completed actions and evidence references. It will expand to support hypotheses, decisions, outstanding questions and operator reasoning.

Sessions are currently held in memory. Local persistence and resumption are required before the Foundation Release is complete.

Future voice dictation shall feed the same Session Model and control path as typed input. It should capture and timestamp observations and reasoning without creating a parallel architecture. See [[Session Model]].

---

## Context, Knowledge and Trust

Sentinel must distinguish information by both relevance and authority.

|Information class|Meaning|
|---|---|
|Session state|What is currently recorded about the active work|
|Reusable knowledge|General methodology, procedures and technical knowledge|
|Engagement knowledge|Evidence and notes belonging to a specific target or exercise|
|Laboratory knowledge|Information about the operator's own infrastructure|
|Project knowledge|Documentation about Project Sentinel itself|
|External references|Third-party material retaining source and freshness information|

Topical similarity does not make these classes interchangeable. A note about another machine may be useful methodology but cannot become evidence about the current target. A Project Sentinel document mentioning enumeration is not necessarily relevant to an operational enumeration question.

The Context Manager therefore applies retrieval intent, target isolation, deterministic ranking and a hard context budget before model inference. The model does not choose unrestricted vault content for itself.

The current operational knowledge base is still sparse. The next knowledge increment begins with enumeration and should distinguish:

- **Methodology:** how and why an investigation should proceed;
- **Tool knowledge:** what a tool can establish and how it supports the methodology; and
- **Authoritative references:** official or recognised external material with preserved provenance.

Controlled internet research may later identify updated documentation, articles and methodology. Research access is a separate capability; discovered material remains untrusted until reviewed and deliberately promoted.

---

## Reasoning and Intelligence

The Model Gateway separates Sentinel from any particular model family, provider or runtime.

Local reasoning is preferred and may be sufficient for every ordinary Sentinel workflow. The architecture recognises Local Fast, Local Reasoning and Frontier as logical roles, but they are not mandatory stages. One local model may fill both local roles, and Frontier may be omitted completely.

If Frontier is ever used, it receives only an approved minimal context package. It receives no implicit access to the vault, internet, laboratory, tools or targets, and its output remains untrusted analysis.

Routing and response handling are defined in [[Intelligence Routing and Response Lifecycle]]. The governing decision is [[ADR-006 — Tiered Intelligence and Controlled Frontier Escalation]].

---

## Control and Execution

The Agent Runtime is the authority for executable behaviour. An action may proceed only when it:

1. is valid within the active scope and session;
2. passes policy;
3. receives operator approval where required; and
4. resolves to an explicitly registered capability.

Informational and read-only operations carry less risk than state-changing or intrusive actions, but no model receives unrestricted shell, tool or laboratory access. Sensitive actions may remain permanently manual.

Significant requests, approvals, actions and results should eventually be recorded by an append-only Audit Logger and linked to supporting evidence. The mature Evidence Manager and Audit Logger are not yet implemented.

Security and permission boundaries are expanded in [[Security Model]], [[ADR-003 — Permission-Driven Execution]] and [[ADR-004 — Human-Led, AI-Assisted]].

---

## Deployment Boundary

The current development deployment consists of:

- the Sentinel Python application on the operator's Mac;
- a local `llama.cpp` model server bound to loopback;
- the wider local Obsidian knowledge vault; and
- separate Proxmox, Kali and authorised target systems.

The model runtime may later move to dedicated local hardware without changing the Session, Context Manager or Model Gateway contracts. Hardware selection, RAM constraints and service placement belong in [[Deployment Architecture]] and the Hardware documentation rather than in this overview.

Knowledge of a system does not grant authority over it. The application, model runtime, knowledge vault, lab infrastructure and assessment targets remain separate trust zones even when they share a physical network.

---

## Current Limitations and Next Direction

The architecture is usable but incomplete. Important limitations include:

- session state is not yet persistent;
- operational methodology remains limited;
- the Vault Adapter is read-only;
- evidence and audit services are not mature;
- voice capture and progressive write-up generation are not implemented; and
- laboratory capabilities remain simulated or planned.

The immediate architectural focus is the operational knowledge structure, beginning with enumeration. Persistent session saving and resumption follow as the remaining Foundation requirement.

Broader tool execution, voice interaction, workspace orchestration and Frontier reasoning are later capabilities. None is required merely to make the core local assistant useful.

---

## Related Architecture Notes

- [[Core Components]]
- [[Session Model]]
- [[Long-Term Memory and Identity]]
- [[Intelligence Routing and Response Lifecycle]]
- [[Deployment Architecture]]
- [[Evidence Architecture]]
- [[Security Model]]
- [[Plugin Architecture]]
- [[Foundation Release]]

## Requirements Traceability

|Architectural area|Primary requirements|
|---|---|
|Interaction, sessions and coaching|`REQ-SES-01` through `REQ-SES-09`|
|Knowledge, retrieval and research|`REQ-KNW-01` through `REQ-KNW-08`|
|Documentation and evidence|`REQ-DOC-01` through `REQ-DOC-06`|
|Reasoning, safety and execution|`REQ-CTL-01` through `REQ-CTL-10`|
|Laboratory and workspace assistance|`REQ-LAB-01` through `REQ-LAB-04`|
|Extensibility and portability|`REQ-EXT-01` through `REQ-EXT-04`|

Detailed mappings are maintained in [[Requirements]], the specialist architecture notes and the relevant ADRs.
