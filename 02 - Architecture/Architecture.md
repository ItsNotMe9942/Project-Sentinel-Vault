# Project Sentinel Architecture

## Purpose

Project Sentinel is a modular, local-first operating environment for learning and practising professional penetration testing.

At its centre is an AI assistant that provides reasoning, knowledge retrieval, workflow support and documentation assistance while preserving the operator's judgement, methodology and learning.

Its role is to help the operator prepare, reason, retrieve knowledge, follow established procedures, capture evidence and maintain structured documentation. Sentinel supports the operator throughout the workflow without silently taking control of the assessment.

---

# Architectural Principles

- **Local first** — Sensitive notes, evidence, credentials and laboratory context remain local unless explicitly shared.
    
- **Operator controlled** — The operator approves meaningful actions, particularly commands, scans, file changes and external requests.
    
- **Modular** — Voice, reasoning, retrieval, tools, displays and storage remain replaceable components.
    
- **Knowledge centred** — The Obsidian vault is the primary source of durable project knowledge.
    
- **Continuity preserving** — Persistent memory and learned interaction history remain independent of any individual model or hardware generation.
    
- **Continuously present** — Sentinel maintains awareness of the current working session, preserving context and continuity whilst reducing cognitive load, without replacing the operator's judgement.
    
- **Procedure aware** — Sentinel follows documented SOPs and established methodology rather than improvising every workflow.
    
- **Evidence preserving** — Commands, outputs, timestamps, findings and decisions are captured in a repeatable structure.
    
- **Capability separated** — Advisory functions remain distinct from functions that execute commands or modify systems.
    
- **Fail safe** — Unavailable models, tools or services should degrade functionality rather than corrupt notes or trigger unsafe actions.
    

---

# High-Level Architecture

```text
┌──────────────────────────────────────────────────────────────┐
│                        Operator                              │
│          Voice · Keyboard · Dashboard · Approval             │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│                    Interaction Layer                         │
│  Speech-to-text · Text input · Notifications · Displays      │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│                   Sentinel Orchestrator                      │
│ Intent routing · Context assembly · Task planning            │
│ Response coordination · Policy requests                      │
└───────────────┬──────────────────────┬───────────────────────┘
                │                      │
┌───────────────▼──────────────┐  ┌────▼───────────────────────┐
│     Knowledge and Memory     │  │       Capability Layer     │
│  Obsidian vault · Retrieval  │  │  Plugins · Lab adapters    │
│  SOPs · Decisions · Sessions │  │  Read-only and active tools│
└───────────────┬──────────────┘  └────┬───────────────────────┘
                │                      │
┌───────────────▼──────────────────────▼───────────────────────┐
│                      Lab Environment                         │
│  MacBook · Kali VM · Proxmox · Targets · Network services    │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│                 Logging and Evidence Layer                   │
│ Audit log · Command history · Tool output · Findings         │
│ Session records · Evidence · Error records                   │
└──────────────────────────────────────────────────────────────┘
```

---

# Core Layers

## 1. Interaction Layer

Provides the interfaces through which the operator communicates with Sentinel.

Initial interfaces include:

- text-based interaction;
    
- voice input and spoken responses;
    
- one or more displays for notes, status, evidence and task context;
    
- explicit approval prompts for controlled actions.
    

The Interaction Layer contains no penetration-testing logic. Its responsibility is to receive requests and present results.

---

## 2. Sentinel Orchestrator

The central coordination service.

Responsibilities include:

- identifying the operator's intent;
    
- assembling relevant context from the current session;
    
- retrieving knowledge from the vault;
    
- selecting the appropriate model or capability;
    
- distinguishing advice from execution;
    
- requesting policy decisions where required;
    
- coordinating multi-step workflows;
    
- returning results to the chosen interface;
    
- forwarding significant events to the logging layer.
    

The Orchestrator coordinates behaviour. It should remain lightweight, with capability-specific logic implemented by plugins and adapters.

---

## 3. Model Layer

Provides language understanding, reasoning, summarisation and structured output.

The architecture supports interchangeable models, including:

- a local general-purpose model;
    
- a smaller routing or classification model;
    
- optional specialist models for speech, code or retrieval;
    
- an explicitly approved remote model when required.
    

Models never receive unrestricted access to tools.

Models reason.

The Orchestrator coordinates.

The Policy Engine authorises.

Capabilities execute.

---

## 4. Knowledge and Memory Layer

Uses the Obsidian vault as the durable knowledge base.

Knowledge is treated as a first-class asset.

Models, tools and implementations are intentionally replaceable.

The accumulated knowledge, documentation and engineering decisions are not.

Primary knowledge domains include:

- project vision;
    
- requirements;
    
- architecture;
    
- decision records;
    
- laboratory infrastructure;
    
- Standard Operating Procedures;
    
- reusable penetration-testing knowledge;
    
- machine documentation;
    
- session records;
    
- persistent interaction memory;
    
- learned operator preferences and shared interaction history;
    
- Sentinel's factual development history;
    
- future ideas and capabilities.
    

Technical knowledge and experiential memory remain separate information domains but may be retrieved together when relevant.

Persistent memory is managed independently of the active language model as described in [[Long-Term Memory and Identity]].

Retrieval should favour links and source references rather than duplicated content.

---

## 5. Capability Layer

Contains replaceable plugins and adapters that expose narrowly defined capabilities.

Each capability declares:

- purpose;
    
- required inputs;
    
- permitted operations;
    
- approval requirements;
    
- expected outputs;
    
- logging behaviour;
    
- failure behaviour.
    

Capabilities remain intentionally independent of the language model.

---

## 6. Lab Integration Layer

Provides controlled access to the laboratory.

Initial integrations include:

- MacBook Pro;
    
- Kali Linux VM;
    
- Dell OptiPlex running Proxmox;
    
- authorised laboratory targets;
    
- Obsidian via local storage and SSHFS;
    
- approved scripts stored on Kali.
    

Connections should use documented trust boundaries, restricted permissions and appropriate authentication.

---

## 7. Logging and Evidence Layer

Creates an auditable record of significant activity.

Where appropriate, it records:

- operator requests;
    
- Sentinel recommendations;
    
- approvals and denials;
    
- commands executed;
    
- timestamps;
    
- target context;
    
- tool output locations;
    
- generated documentation;
    
- findings;
    
- errors.
    

Conversation history, operational audit data and assessment evidence remain separate information domains.

---

# Control Levels

Sentinel capabilities are classified according to risk.

|Level|Behaviour|Example|
|--:|---|---|
|0|Informational|Explain methodology|
|1|Read local context|Search notes|
|2|Prepare an action|Draft commands or checklists|
|3|Execute bounded actions|Approved enumeration|
|4|Sensitive actions|Exploitation or system modification|

Level 4 actions always require explicit operator approval, validated scope and comprehensive logging.

---

# Data Flow

A typical interaction follows this sequence:

1. The operator submits a voice or text request.
    
2. The Interaction Layer creates a structured request.
    
3. The Orchestrator identifies intent.
    
4. Relevant project context is assembled.
    
5. Knowledge, SOPs and session information are retrieved.
    
6. The selected model produces reasoning or proposes an action.
    
7. Policy determines whether approval is required.
    
8. An approved capability performs the bounded task.
    
9. Results are returned to the operator.
    
10. Relevant evidence, documentation and audit records are updated.
    

---

# Trust Boundaries

Key trust boundaries include:

- operator input versus model output;
    
- local models versus remote providers;
    
- Sentinel versus Kali and Proxmox;
    
- trusted laboratory systems versus assessment targets;
    
- durable vault knowledge versus temporary model context;
    
- read-only capabilities versus execution capabilities;
    
- operational logs versus assessment evidence.
    

Every integration should clearly define authentication, authorisation, logging and revocation.

---

# Initial Deployment

The initial implementation remains deliberately small.

```text
MacBook Pro
├── Sentinel Interface
├── Orchestrator
├── Local Model
├── Vault Retrieval
└── Policy and Audit

Kali VM
├── Restricted Agent
├── Approved Scripts
├── Tool Output
└── SSH Control Channel

Proxmox
└── Read-only Status Integration
```

Execution begins with a small allowlist of low-risk operations.

Automation expands only after approval, logging and recovery behaviour have been proven reliable.

---

# Non-Goals

The initial architecture does **not** attempt to provide:

- autonomous penetration testing;
    
- unrestricted shell access;
    
- automatic exploitation;
    
- replacement of operator judgement;
    
- permanent cloud dependency;
    
- conversational memory as the primary knowledge store;
    
- model-owned identity or memory that cannot survive replacement.
    

---

# Relationship to the Project

The [[Origin]] explains why Project Sentinel exists.

The [[Vision]] defines the principles that guide it.

The [[Requirements]] define what the system must be capable of doing.

This document describes how those requirements are organised into a coherent architecture.

The implementation of that architecture is described in [[Core Components]].

