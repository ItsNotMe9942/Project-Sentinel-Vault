# Project Sentinel Core Components

## Purpose

This document defines the primary components of Project Sentinel, the responsibility of each component, and the boundaries between them.

It complements [[Architecture]] by describing **which** services implement the architecture, while leaving implementation details to individual component notes and decision records.

---

# Component Map

| Component                  | Primary Responsibility                                            | Initial State                                |
| -------------------------- | ----------------------------------------------------------------- | -------------------------------------------- |
| Operator Interface         | Accept requests and present results                               | Text first, voice later                      |
| Orchestrator               | Route requests and coordinate workflows                           | Required from Phase 0                        |
| Agent Runtime              | Control the observe-plan-policy-approve-execute-update cycle      | Phase 0 core component                       |
| Engagement State           | Maintain structured state for the active assessment               | Phase 0 core component                       |
| Planner                    | Produce a proposed next action from current state                 | Deterministic in Phase 0, model-backed later |
| Context Manager            | Assemble target, session, SOP and project context                 | Required for the Foundation Release          |
| Memory Manager             | Preserve persistent interaction memory and behavioural continuity | Basic version for the Foundation Release     |
| Reference Manager          | Maintain approved external reference material and provenance      | Interface/design boundary for Foundation     |
| Retrieval Engine           | Retrieve source-aware context across approved information domains | Basic version for the Foundation Release     |
| Model Gateway              | Route requests across Local Fast, Local Reasoning and Frontier tiers | Required for the Foundation Release          |
| Response Processor         | Classify model output into working, episodic and knowledge candidates | Foundation architecture, staged implementation |
| Vault Adapter              | Search, read, link and create Obsidian notes                      | Required for the Foundation Release          |
| Policy and Approval Engine | Enforce scope, risk levels and operator approval                  | Required before execution                    |
| Plugin Manager             | Register and invoke bounded capabilities                          | Basic version for the Foundation Release     |
| Kali Agent                 | Perform approved actions on the attack VM                         | Read-only or narrow allowlist first          |
| Lab Monitor                | Report Proxmox, VM, network and service state                     | Future Release                               |
| Evidence Manager           | Store and reference output, screenshots and findings              | Required for operational use                 |
| Audit Logger               | Record requests, decisions, approvals and executions              | Required before execution                    |
| Display Controller         | Place relevant context on designated displays                     | Future Release                               |
| Speech Services            | Speech-to-text, text-to-speech and wake interaction               | Future Release                               |

---

# Operator Interface

The Operator Interface translates interaction into structured Sentinel requests and presents results back to the operator.

It may support:

- terminal or desktop chat;
    
- push-to-talk voice input;
    
- spoken responses;
    
- approval prompts;
    
- session and target selection;
    
- multi-monitor views.
    

It must never execute laboratory actions directly.

---

# Orchestrator

The Orchestrator is the central coordination service.

Its responsibilities include:

- determining the requested task;
    
- requesting context from the Context Manager;
    
- selecting the appropriate reasoning tier, model and capabilities;
- treating Frontier escalation as a controlled external request;
    
- dividing complex work into bounded steps;
    
- requesting policy decisions where appropriate;
    
- coordinating approvals and execution;
    
- returning structured results;
    
- emitting audit events.
    

The Orchestrator coordinates behaviour.

It does not contain capability-specific logic, which belongs within plugins and adapters.

---

# Agent Runtime

The Agent Runtime implements Sentinel's controlled decision loop.

Its responsibilities include:

- receiving the current engagement state;
- obtaining a proposed action from the Planner;
- submitting proposed actions to the Policy and Approval Engine;
- requesting explicit operator approval where required;
- invoking only approved capabilities;
- recording observations and action outcomes back into state;
- stopping safely when an action is denied, declined or cannot be completed.

The Agent Runtime does not depend upon a specific language model. During Phase 0 it can operate with deterministic planning and simulated capabilities.

---

# Engagement State

Engagement State is the structured working representation of the current assessment or learning session.

Initial state should be capable of representing:

- authorised target and scope;
- current methodology phase;
- observations;
- findings;
- completed actions;
- evidence references;
- proposed or pending actions.

State is owned by Sentinel rather than the reasoning model. Models receive only the context required for the current reasoning step.

---

# Planner

The Planner produces a structured proposed action from the current engagement state and relevant context.

Phase 0 begins with a deterministic planner so that the control loop can be tested without model variability. A later implementation may use the Model Gateway to provide LLM-backed planning without changing the surrounding Agent Runtime, policy or capability interfaces.

A proposed action should include enough structured information for policy evaluation, including its purpose, reason, capability and approval requirements.

---

# Context Manager

The Context Manager assembles the minimum useful context required for each interaction.

Context may include:

- active project and objective;
    
- authorised target and scope;
    
- current methodology phase;
    
- recent commands and observations;
    
- relevant SOPs;
    
- linked knowledge notes;
    
- applicable decision records;
    
- unresolved questions and next actions.
    

Retrieved context should retain its information class and provenance so the model can distinguish curated Knowledge, external Reference, Memory and target Evidence.

For Frontier escalation, the Context Manager should construct a bounded reasoning package that separates evidence, completed actions, retrieved knowledge, local hypotheses and the requested independent review. Sensitive or unnecessary context should be excluded before egress.

Context should be assembled deliberately rather than exhaustively.

The objective is to provide the model with the information it needs—not every piece of information contained within the vault.

The quality of Sentinel's assistance depends primarily on the quality of the assembled context rather than the size or sophistication of the underlying language model.

---


# Reference Manager and Retrieval Engine

The Reference Manager owns Sentinel-managed external reference material that should remain available locally without becoming curated vault knowledge.

Its responsibilities include:

- ingesting approved authoritative documentation and selected high-value research;
- retaining source, author/publisher, version or publication date, retrieval date and integrity metadata where available;
- assigning source/authority and lifecycle classifications;
- detecting or managing duplicate, stale and superseded material;
- maintaining corpus material outside the human-curated Obsidian vault;
- supporting controlled refresh of approved sources when that capability is introduced.

The Retrieval Engine searches across approved information domains and returns bounded, source-aware material to the Context Manager. Semantic relevance alone is insufficient: retrieval should also consider provenance, authority, freshness and task relevance.

Reference retrieval does not promote a source claim into Sentinel knowledge. Reusable conclusions follow the normal Knowledge Candidate and promotion lifecycle.

Controlled external retrieval, when implemented, is a separate network capability from Frontier reasoning and does not grant a language model unrestricted web access.

Detailed architectural rationale is recorded in [[ADR-007 Local Reference Corpus and Provenance-Aware Retrieval]].

---

# Memory Manager

The Memory Manager preserves Sentinel's experiential continuity independently of the active language model. It also owns the lifecycle of classified model output after the Response Processor has identified material worth retaining.

Its responsibilities include:

- storing meaningful interaction memories with provenance;
    
- maintaining explicit and learned operator preferences;
    
- preserving shared interaction history and recurring references;
    
- recording significant milestones in Sentinel's own development;
    
- exposing relevant memories to the Context Manager;
    
- allowing the operator to inspect, correct or remove stored memories;
    
- preserving continuity across model and hardware changes.
    

Sentinel should begin with only a small stable identity based on accepted project principles.

Tone, humour and other conversational characteristics should be allowed to develop gradually through real interaction rather than being defined by a large personality configuration.

The Memory Manager does not replace the Obsidian vault, Session Manager, Context Manager or Audit Logger.

Detailed behaviour is described in [[Long-Term Memory and Identity]].

---

# Model Gateway

The Model Gateway isolates Sentinel from any specific model provider or runtime.

It exposes three logical reasoning tiers:

- **Local Fast**;
- **Local Reasoning**;
- **Frontier**.

It provides:

- reasoning-tier and model selection;
- prompt and context formatting;
- structured response validation;
- timeout and failure handling;
- local-versus-remote routing;
- usage, cost and performance metrics where applicable;
- a stable provider interface so models can be replaced independently.

Frontier routing must pass through policy and data-egress controls. Selecting a remote reasoning provider does not grant that provider access to the web, Sentinel tools, the laboratory or the vault.

Models provide reasoning—not authority.

They never determine policy or execute capabilities directly.

---

# Response Processor

The Response Processor converts model output into structured material Sentinel can use safely.

Its responsibilities include:

- separating recommendations, claims, hypotheses, observations and proposed actions where practical;
- identifying material relevant only to the active working context;
- producing episodic-memory candidates for meaningful session events;
- producing reusable-knowledge candidates with source provenance;
- identifying duplicated, transient or unsupported material that should not be retained;
- forwarding proposed actions through the normal Agent Runtime and policy path rather than executing them directly.

The Response Processor does not decide that a model-generated claim is true. Durable promotion remains governed by the Memory Manager, Vault Adapter and applicable evidence or operator rules.

---

# Vault Adapter

The Vault Adapter provides the controlled interface to the Obsidian knowledge base.

The vault is treated as the durable knowledge base of Project Sentinel.

Components retrieve and contribute knowledge through the Vault Adapter rather than interacting directly with vault storage.

Initial operations include:

- searching notes;
    
- reading notes;
    
- following internal links;
    
- creating notes from templates;
    
- appending to session or machine notes;
    
- adding evidence references and source links.
    

Deletion, bulk modification and silent rewriting should not be enabled during the initial implementation.

---

# Policy and Approval Engine

The Policy and Approval Engine determines whether proposed actions are permitted.

Checks include:

- authorised scope;
    
- capability risk level;
    
- target identity;
    
- approved command allowlists;
    
- required operator approval;
    
- credential handling rules;
    
- local and remote data-sharing restrictions.
    

Policy decisions remain independent of language-model confidence.

---

# Plugin Manager

The Plugin Manager exposes capabilities through stable, well-defined contracts.

Each plugin definition should include:

```text
name:
version:
purpose:
risk_level:
inputs:
outputs:
permissions:
approval_required:
timeout:
logging:
failure_mode:
```

Plugins should perform one bounded responsibility rather than implement complete assessment workflows.

---

# Kali Agent

The Kali Agent provides a restricted execution point on the attack virtual machine.

Initial responsibilities include:

- reporting agent health;
    
- confirming the current environment;
    
- inspecting approved files and tool output;
    
- executing narrowly allowlisted, operator-approved commands;
    
- returning stdout, stderr, exit status and output locations;
    
- forwarding execution records to the Audit Logger.
    

The agent must never expose unrestricted shell access or execute arbitrary model-generated commands.

---

# Evidence Manager

The Evidence Manager organises assessment artefacts.

It manages references to:

- raw command output;
    
- exported scan data;
    
- screenshots;
    
- request and response captures;
    
- proof-of-concept files;
    
- findings;
    
- remediation notes;
    
- timestamps;
    
- target metadata.
    

Large artefacts may remain outside the vault, with durable references stored in Obsidian.

---

# Audit Logger

The Audit Logger records Sentinel's operational history.

Minimum event fields include:

```text
timestamp:
session_id:
operator:
target:
request:
capability:
risk_level:
approval:
action:
result:
evidence_reference:
error:
```

Audit records should remain append-only during normal Sentinel operation.

---

# Component Rules

- Components communicate through documented interfaces.
    
- The Orchestrator coordinates but does not absorb every responsibility.
    
- Models reason and may propose; the Agent Runtime controls the decision cycle; policy decides; capabilities execute.
    
- Active operations require an identified session and authorised target.
    
- All executed actions produce both a result and an audit event.
    
- Durable knowledge belongs in the vault; bulky evidence may be referenced externally.
    
- Context should be assembled deliberately using only the information required for the current task.
    
- Persistent memory must remain independent of any individual language model or hardware generation.
    
- Failure in an optional component must never damage stored knowledge or evidence.
    

---

# Suggested Follow-on Notes

- [[Long-Term Memory and Identity]]
    
- [[Session Model]]
    
- [[Security Model]]
    
- [[Plugin Architecture]]
    
- [[Evidence Architecture]]
    
- [[Deployment Architecture]]
    

---

# Decisions Still Required

- Orchestrator host and implementation language;
    
- production persistence format for Engagement State;
    
- planner interface and structured action schema;
    
- context assembly strategy;
    
- local model runtimes and Model Gateway interface;
- tier-selection and Frontier-escalation policy;
- Frontier context-package schema and data-egress classification;
- response-classification schema and knowledge-promotion thresholds;
- Reference Corpus storage, ingestion and lifecycle format;
- provenance/authority classification and retrieval-ranking policy;
- controlled reference-refresh policy and approved-source mechanism;
    
- vault access method;
    
- Kali Agent transport and authentication;
    
- audit log storage format;
    
- active session and scope representation;
    
- initial approved plugins and command allowlists.
    

---

# Relationship to the Project

The [[Architecture]] document defines the overall structure of Project Sentinel.

This document identifies the components that implement that architecture and the responsibility of each one.

Detailed implementation, interfaces and technical decisions belong within the individual component and decision documents as the project evolves.