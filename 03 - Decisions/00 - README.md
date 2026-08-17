# Architecture Decision Records (ADRs)

## Purpose

Architecture Decision Records (ADRs) capture the significant technical and architectural decisions made during the development of Project Sentinel.

Rather than relying on memory or searching through previous conversations, each important decision is recorded with its rationale, consequences and any alternatives that were considered.

ADRs are intended to answer one simple question:

> **Why was this decision made?**

As Project Sentinel evolves, implementation details may change. Hardware may be upgraded, language models may be replaced, and software components may be redesigned. The reasoning behind important architectural decisions, however, should remain available.

---

# Principles

Each ADR should:

- describe one decision only;
    
- explain why the decision was made;
    
- record any significant alternatives that were considered;
    
- describe the consequences of adopting the decision;
    
- remain immutable once accepted.
    

If a future decision replaces an earlier one, a new ADR should be created rather than rewriting history.

---

# Naming Convention

Architecture Decision Records should follow a simple sequential naming convention.

Examples:

```text
ADR-001 Knowledge First
ADR-002 Local First
ADR-003 Permission-Driven Execution
ADR-004 Human-Led, AI-Assisted
ADR-005 Agent Runtime Independent of Reasoning Model
ADR-006 Tiered Intelligence and Controlled Frontier Escalation
ADR-007 Local Reference Corpus and Provenance-Aware Retrieval
```

The numbering reflects the order in which decisions were accepted rather than their importance.

---

# Relationship to the Project

The [[Architecture]] document describes how Project Sentinel is organised.

The [[Core Components]] document describes the services that implement that architecture.

Architecture Decision Records explain **why** important architectural decisions were made.

Together, these documents provide both the structure of Project Sentinel and the reasoning behind its design.