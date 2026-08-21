# Project Sentinel

**Human-led. AI-assisted. Operator controlled.**

Project Sentinel is the wider engineering project behind **Sentinel**, an experimental cybersecurity assistant designed to support penetration testing, security research and learning without removing the human operator from the decision-making process.

Rather than building an autonomous security agent and attempting to constrain it afterwards, Project Sentinel starts from the opposite assumption:

> **AI may reason, recommend and assist — but authority belongs to the operator.**

The project explores how AI reasoning, local models, security tooling, persistent knowledge and human oversight can be combined into a coherent system while preserving explicit boundaries around state, policy, execution and data egress.

Project Sentinel is also intended to reduce the cognitive overhead surrounding technical work. The long-term system should help maintain engagement context, surface relevant knowledge and methodology, organise evidence, support documentation and assist with repeatable workflows so that the operator can devote more attention to understanding and reasoning about the problem itself.

---

## Project Sentinel and Sentinel

The distinction between **Project Sentinel** and **Sentinel** is intentional.

### Project Sentinel

Project Sentinel is the overall engineering project.

This repository is the **Project Sentinel Vault** and acts as the project's architectural and development record.

It contains:

- vision and guiding principles;
- requirements;
- architecture;
- Architectural Decision Records (ADRs);
- roadmap and release planning;
- development history;
- test records;
- implementation rationale;
- hardware planning;
- security and trust boundaries;
- Standard Operating Procedures;
- future capability design.

The vault is maintained as an Obsidian knowledge base and evolves alongside the software.

### Sentinel

Sentinel is the Python application being built as part of Project Sentinel.

Its repository contains the executable Agent Runtime prototype, structured engagement state, observation parsing, planner, policy engine, capability registry, registered capabilities and automated tests.

Sentinel application repository:

[Sentinel](https://github.com/ItsNotMe9942/Sentinel)

This separation allows the software repository to remain focused on implementation while the Project Sentinel Vault preserves the architectural reasoning and engineering history behind it.

---

## Core Principle

Project Sentinel is based on a simple control principle:

> **A recommendation is not authority to execute.**

Reasoning and execution are deliberately separated.

A planner or reasoning model may propose an action, but Sentinel retains control over whether that action is permitted and whether an executable capability is actually available.

The human operator remains part of that control path.

For an action to execute, it must:

1. pass policy;
2. receive operator approval where required;
3. resolve to an explicitly registered capability.

This principle is intended to remain true as Sentinel evolves from a deterministic prototype into a system incorporating local AI reasoning and, where explicitly permitted, external Frontier reasoning.

---

## Development Approach

Project Sentinel is developed through small, understandable and testable increments.

The working development cycle is:

```text
Design
  |
  v
Document
  |
  v
Implement
  |
  v
Test
  |
  v
Review
  |
  v
Grow
```

Architecture and documentation evolve alongside implementation rather than being reconstructed after the software has already changed.

The objective is not to maximise capability as quickly as possible.

The objective is to ensure that Sentinel remains understandable, testable and operator-controlled as its capabilities grow.

---

## Phase 0 — Agent Runtime Prototype

**Phase 0 is complete at prototype level.**

Phase 0 was designed to validate Sentinel's control architecture independently of AI model quality.

Its purpose was to prove that Sentinel could:

- maintain engagement state;
- accept and structure observations;
- propose a next action;
- evaluate that action independently through policy;
- preserve explicit operator approval;
- invoke bounded executable behaviour;
- record completed actions;
- remain independent of a reasoning model.

Development was divided into two increments.

### Phase 0.1 — Minimal Control Loop

**Status: Verified.**

Phase 0.1 established the first complete deterministic control path:

- engagement state;
- proposed actions;
- deterministic planning;
- policy evaluation;
- explicit operator approval;
- simulated execution;
- completed-action recording;
- automated regression testing.

During verification, testing exposed a repeated HTTP-enumeration recommendation in the deterministic planner.

That behaviour was corrected and regression-tested before development continued.

Phase 0.1 finished with a **10/10 automated test baseline**.

### Phase 0.2 — Structured State and Capability Registry

**Status: Verified.**

Phase 0.2 strengthened the control foundation by introducing:

- structured observations;
- a dedicated raw-input parsing boundary;
- structured service, port and protocol metadata;
- preservation of free-form observations without inventing structure;
- planner reasoning over structured state;
- an explicit capability contract;
- a capability registry;
- bounded registered capabilities;
- separation of capability-specific behaviour from the Agent Runtime;
- refusal to execute unavailable capabilities;
- completed-action recording only after capability resolution and execution;
- dependency injection of the capability registry for isolated testing.

The final Sentinel regression suite passes:

> **22/22 automated tests**

The primary execution paths have also been verified manually through the command-line interface.

---

## Phase 0 Control Architecture

The completed Phase 0 prototype demonstrates the following control flow:

```text
Raw Operator Input
        |
        v
Observation Parser
        |
        v
Structured Observation
        |
        v
Engagement State
        |
        v
Rule-Based Planner
        |
        v
Proposed Action
        |
        v
Policy Engine
        |
        v
Operator Approval
        |
        v
Capability Registry
        |
        v
Registered Capability
        |
        v
Execution
        |
        v
Updated Engagement State
```

The architecture also defines explicit failure paths.

A policy-denied action is blocked.

An operator-declined action is not executed.

An action for which no registered capability exists is unavailable and is not executed.

Denied, declined and unavailable actions are not recorded as completed.

This gives Sentinel several independent boundaries between a recommendation and executable behaviour.

The architecture is deliberately independent of a reasoning model.

Phase 0 therefore establishes an important invariant:

> **Planning does not create execution authority.**

---

## Phase 0 Completion Review

The formal Phase 0 completion review was completed on **21st August 2026**.

The review assessed the prototype against:

- the original Phase 0 purpose;
- Phase 0 success criteria;
- the documented control architecture;
- relevant Architectural Decision Records;
- the implemented runtime;
- automated regression testing;
- manual control-path verification.

The review confirmed that Sentinel can:

- maintain structured engagement state;
- separate raw input from stored engagement knowledge;
- propose actions from current state;
- evaluate proposed actions independently through policy;
- preserve explicit operator approval;
- resolve approved actions through an explicit capability registry;
- invoke bounded registered capabilities;
- fail closed when a capability is unavailable;
- avoid recording denied, declined or unavailable actions as completed;
- record successfully executed actions;
- operate independently of a reasoning model.

The final regression baseline is:

> **PASS — 22/22 automated tests**

No blocking architectural issues were identified.

### Phase 0 Verdict

**Phase 0 — Agent Runtime Prototype: COMPLETE at prototype level.**

**Phase 0.1 — Minimal Control Loop: VERIFIED.**

**Phase 0.2 — Structured State and Capability Registry: VERIFIED.**

**Phase 0 completion review: PASSED.**

The Phase 0 exit criterion has therefore been satisfied.

Sentinel's control architecture is sufficiently stable and testable to introduce the first real reasoning-model provider without transferring ownership of policy or execution to that model.

---

## Deliberately Deferred Capabilities

Phase 0 proves the control architecture rather than attempting to implement the complete Sentinel system.

The current prototype therefore does not yet provide:

- model-driven reasoning;
- real security-tool execution;
- persistent long-term engagement state;
- richer structured capability results;
- mature audit logging;
- dynamic plugin discovery;
- vault and knowledge retrieval;
- Frontier reasoning;
- autonomous offensive execution.

These are not incomplete Phase 0 requirements.

They are capabilities intended to be introduced incrementally behind the control boundaries established during Phase 0.

---

## Beyond Phase 0

With the Agent Runtime foundation established, Project Sentinel can begin introducing intelligence around the runtime without transferring ownership of state, policy or execution to the reasoning layer.

Future capability areas include:

- AI reasoning providers;
- vault and knowledge retrieval;
- memory and continuity;
- context management;
- tool and plugin integration;
- richer structured engagement state;
- Frontier reasoning with controlled egress.

Project Sentinel currently defines three logical reasoning tiers:

- **Local Fast**
- **Local Reasoning**
- **Frontier** — optional and explicitly controlled.

These reasoning providers should operate behind stable interfaces rather than owning state, policy or execution.

Frontier reasoning is also treated as controlled data egress.

Using an external reasoning provider must not automatically grant access to:

- the web;
- the lab;
- local tools;
- the Project Sentinel Vault;
- private engagement data.

The system should deliberately control what context leaves the local environment and what information is later promoted into persistent knowledge.

---

## Foundation Release

The next major Project Sentinel milestone is the **Foundation Release**.

Phase 0 established the deterministic control architecture.

The Foundation Release begins introducing real intelligence and continuity around that proven foundation.

Planned areas include:

- the first real reasoning-model provider;
- vault and knowledge retrieval;
- context management;
- persistent continuity;
- continued evolution of structured engagement state.

These capabilities will be introduced incrementally rather than as a single large integration.

The Phase 0 control boundaries remain authoritative:

> **Models may reason and propose. Sentinel controls whether anything happens.**

---

## Vault Structure

The Project Sentinel Vault is organised around the responsibilities involved in designing, developing and operating the system.

Major areas include:

```text
Project Sentinel
├── Vision
├── Origin
├── Requirements
├── Architecture
├── Decisions
├── Roadmap
├── Development
├── Testing
├── Hardware
├── Models
├── Plugins
├── SOPs
└── Supporting project knowledge
```

The exact structure will continue to evolve as the project grows.

The purpose of the vault is not simply to store notes.

It provides a persistent engineering record of:

- what Project Sentinel is intended to become;
- why architectural decisions were made;
- what has actually been implemented;
- how behaviour was verified;
- what remains experimental or planned;
- how the system should be operated.

---

## Project Status

**Project Sentinel:** Active development
**Phase 0 — Agent Runtime Prototype:** Complete
**Phase 0.1:** Verified
**Phase 0.2:** Verified
**Sentinel regression baseline:** 22/22 tests passing
**Phase 0 completion review:** Passed
**Next major milestone:** Foundation Release

Project Sentinel is deliberately being built from the control architecture outward.

Capability will grow.

The boundaries controlling that capability must grow with it.
