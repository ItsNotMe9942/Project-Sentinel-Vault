# Project Sentinel Requirements

---

## Purpose

This document defines what Project Sentinel must be capable of doing.

It describes **what** the system shall achieve rather than **how** it will be implemented.

Implementation decisions belong within the Architecture documentation.

These requirements should remain stable even as the underlying hardware, AI models and software stack evolve over time.

---

## Version 1 Scope

Version 1 focuses on delivering a capable, local-first AI assistant that supports authorised penetration testing and cybersecurity learning.

The objective is not to automate penetration testing.

The objective is to reduce workflow friction while improving methodology, documentation and learning.

---

## Capability 1 — Natural Conversation

Project Sentinel shall be capable of:

- holding natural conversations;
    
- accepting typed input;
    
- supporting voice conversations;
    
- maintaining conversational context throughout a working session;
    
- producing concise spoken responses where appropriate;
    
- producing detailed written responses where appropriate.
    

---

## Capability 2 — Knowledge Retrieval

Project Sentinel shall be capable of retrieving relevant information from approved knowledge sources, including:

- the Obsidian knowledge base;
    
- Standard Operating Procedures (SOPs);
    
- previous reports;
    
- previous machine write-ups;
    
- engineering decisions;
    
- Project Sentinel documentation;
    
- approved offline reference material.
    

Knowledge should be retrieved according to the operator's current task rather than presented indiscriminately.

Project Sentinel shall distinguish curated knowledge from externally authored reference material. Approved offline references may be retained in a machine-managed local corpus, and retrieval shall preserve source provenance and freshness information where available. Comprehensive authoritative documentation may be retained locally, while specialist or community research should be selected deliberately rather than ingested indiscriminately.

---

## Capability 3 — Session Awareness

Project Sentinel shall maintain awareness of the current working session.

This includes:

- current training room or engagement;
    
- current target;
    
- current objective;
    
- completed tasks;
    
- outstanding tasks;
    
- evidence collected;
    
- hypotheses under investigation;
    
- operator reasoning;
    
- pending questions;
    
- proposed next actions and their approval state.
    

The objective is to minimise unnecessary repetition while preserving context throughout extended working sessions.

---

## Capability 4 — Documentation

Project Sentinel shall assist with documentation as part of the normal workflow.

It should be capable of:

- timestamping observations;
    
- recording reasoning;
    
- generating draft notes;
    
- suggesting screenshots;
    
- organising evidence;
    
- creating draft machine write-ups;
    
- creating session summaries.
    

Documentation should be treated as an integral part of the workflow rather than a separate activity.

---

## Capability 5 — Lab Awareness

Project Sentinel shall be capable of verifying that the laboratory environment is correctly configured.

Examples include:

- VPN status;
    
- Kali availability;
    
- Proxmox availability;
    
- Burp Suite status;
    
- SOCKS proxy status;
    
- SSHFS mounts;
    
- Docker services;
    
- Obsidian availability.
    

Verification should remain read-only unless explicit permission has been granted for corrective actions.

---

## Capability 6 — Coaching

Project Sentinel should act as a coach as well as an assistant.

Examples include:

- identifying tunnel vision;
    
- encouraging structured methodology;
    
- suggesting alternative approaches;
    
- asking sanity-check questions;
    
- explaining concepts;
    
- encouraging reflection;
    
- reinforcing good habits.
    
- allowing the operator to adjust the level of guidance provided during a session;


The objective is to develop the operator rather than simply solve technical problems.

---

## Capability 7 — Workspace Assistance

Project Sentinel should assist in organising the working environment.

Future examples include:

- opening relevant notes;
    
- arranging windows;
    
- displaying documentation on selected monitors;
    
- presenting checklists;
    
- displaying previous reports;
    
- opening project files.
    

Workspace management shall remain under operator control.

---

## Capability 8 — Knowledge and Memory

Project Sentinel shall maintain multiple forms of knowledge and memory.

These include:

- permanent project knowledge;
    
- engineering documentation;
    
- Standard Operating Procedures (SOPs);
    
- operator preferences;
    
- session memory;
    
- retrieved contextual knowledge;
    
- persistent interaction history;
    
- learned behavioural preferences;
    
- shared interaction memory;
    
- Sentinel's own factual development history.
    

Project Sentinel shall preserve meaningful continuity across sessions, restarts, model changes and hardware migrations.

Long-term interaction memory shall remain inspectable and correctable by the operator.

Knowledge is a first-class asset.

Language models, tools and implementations may evolve over time, but the accumulated knowledge, memory and continuity of Project Sentinel shall remain durable and independent of any individual model.

Sentinel shall be capable of classifying useful model output into temporary working context, episodic memory and reusable knowledge candidates. Durable promotion shall retain provenance and shall not treat model-generated claims as authoritative without appropriate support.

---

## Capability 9 — Safety

Project Sentinel shall operate according to a permission-driven architecture.

The assistant may:

- observe;
    
- analyse;
    
- explain;
    
- recommend.
    

Potentially significant actions shall require appropriate policy checks and operator approval where applicable.

Reasoning, planning and execution authority shall remain separable so that the reasoning model can be replaced without redefining Sentinel's policy or control boundaries.

Sentinel shall support local reasoning by default and controlled escalation to approved remote reasoning providers. Remote inference shall not grant web, laboratory, tool or vault access implicitly. Context leaving the local trust boundary shall be deliberately selected and subject to data-egress policy.

---

## Capability 10 — Extensibility

Project Sentinel shall be designed for long-term growth.

The architecture should support future domains including, but not limited to:

- home lab management;
    
- automation;
    
- infrastructure;
    
- personal knowledge management;
    
- future specialist assistants.
    

Expansion should not require redesigning the core architecture.

The system shall support deterministic, simulated or mock components where useful so that core control behaviour can be developed and tested independently of the final reasoning model or dedicated hardware.

---

## Definition of Success

Project Sentinel succeeds when it helps the operator become a more capable penetration tester.

Success is measured by:

- improved methodology;
    
- reduced cognitive load;
    
- improved documentation;
    
- increased consistency;
    
- better organisation;
    
- greater understanding;
    

rather than increased automation.

---

## Out of Scope (Version 1)

The following are intentionally excluded from Version 1:

- autonomous penetration testing;
    
- autonomous exploitation;
    
- unrestricted system access;
    
- unrestricted internet access;
    
- permanent cloud dependency;
    
- replacing operator judgement.
    

These capabilities are excluded because they conflict with the principles defined in [[Vision]].

---

## Relationship to the Project

The [[Vision]] defines the principles that guide Project Sentinel.

This document defines the capabilities required to realise those principles.

The organisation and implementation of those capabilities are described in [[Architecture]].
