# Project Sentinel

**Human-led. AI-assisted. Operator controlled.**

Project Sentinel is the wider engineering project behind **Sentinel**, an experimental cybersecurity assistant designed to support penetration testing, security research and learning without removing the human operator from the decision-making process.

Rather than building an autonomous security agent and attempting to constrain it afterwards, Project Sentinel starts from the opposite assumption:

> **AI may reason, recommend and assist — but authority belongs to the operator.**

The project explores how AI reasoning, local models, security tooling, persistent knowledge and human oversight can be combined into a coherent system while preserving explicit boundaries around state, policy, execution and data egress.

Project Sentinel is also intended to reduce the cognitive overhead surrounding technical work.

The long-term system should help maintain engagement context, surface relevant knowledge and methodology, organise evidence, support documentation and assist with repeatable workflows so that the operator can devote more attention to understanding and reasoning about the problem itself.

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

The Project Sentinel Vault is maintained in Obsidian and evolves alongside the software.

Project Sentinel may form one part of the operator's wider Obsidian knowledge base.

### Sentinel

Sentinel is the Python application being built as part of Project Sentinel.

The Sentinel software repository remains separate from the Obsidian vault.

Its current implementation contains:

- structured engagement state;
- observation parsing;
- deterministic planning;
- policy evaluation;
- explicit operator approval;
- capability registration and bounded execution;
- a provider-independent Model Gateway;
- a read-only Obsidian Vault Adapter;
- bounded context management;
- a retrieval-to-reasoning coordination layer;
- automated regression tests.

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

This principle remains authoritative as Sentinel evolves from a deterministic prototype into a system incorporating local AI reasoning and, where explicitly permitted, external Frontier reasoning.

---

## Development Naming

Project Sentinel distinguishes development increments from software release versions.

Development work is organised under named phases or release milestones.

Examples include:

```text
Phase 0
├── Phase 0.1 — Minimal Control Loop
└── Phase 0.2 — Structured State and Capability Registry

Foundation Release
├── Foundation 0.1 — Model Gateway Boundary
└── Foundation 0.2 — Vault Retrieval and Context Pipeline