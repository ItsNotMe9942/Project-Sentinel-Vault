## Purpose

This note defines the main components of Project Sentinel and the responsibility of each one.

Detailed implementation belongs in linked component, roadmap or decision notes.

The catalogue distinguishes between:

- implemented components;

- partially implemented boundaries;

- accepted future components.


---

## Component Map

|Component|Primary responsibility|Current state|
|---|---|---|
|Operator Interface|Accept requests and present results|First usable terminal CLI implemented|
|Sentinel Session|Own operator-facing live session context|Initial in-memory implementation complete|
|Agent Runtime|Coordinate state, planning, policy, approval and capability execution|Phase 0 prototype verified|
|Context Manager|Select and bound relevant working context|Session-aware deterministic retrieval implemented|
|Reasoning Service|Combine session context and retrieved knowledge for reasoning|Initial Foundation implementation complete|
|Model Gateway|Provide a stable interface to reasoning providers|Implemented|
|Local Model Provider|Connect Model Gateway to local inference runtime|`llama.cpp` provider implemented|
|Vault Adapter|Safely search and read Obsidian knowledge|Read-only implementation complete|
|Policy and Approval Engine|Enforce scope and operator approval|Phase 0 implementation verified|
|Capability Registry|Register and resolve bounded executable behaviour|Phase 0 implementation verified|
|Plugin Manager|Future richer capability lifecycle and discovery|Planned|
|Kali Agent|Perform approved actions on the attack VM|Planned|
|Lab Monitor|Report Proxmox, VM, network and service state|Planned|
|Evidence Manager|Store and reference output, screenshots and findings|Planned|
|Audit Logger|Record requests, decisions, approvals and executions|Planned beyond current prototype logging|
|Display Controller|Place relevant context on designated screens|Planned|
|Speech Services|Speech-to-text, text-to-speech and spoken workflow input|Planned|

---

## Operator Interface

The Operator Interface translates human interaction into Sentinel requests and displays results.

The first usable interface is the terminal CLI.

It supports explicit commands including:

```
/help
/target
/objective
/phase
/observe
/status
/search
/open
/ask
/quit
/exit
```

Ordinary text is treated as a reasoning question.

The slash-command boundary deliberately distinguishes deterministic operator instructions from natural-language reasoning.

The interface must not contain pentesting logic or own authoritative state.

Future interfaces may include:

- voice;

- desktop UI;

- multi-monitor views;

- local web UI.


These should use the same session and service boundaries rather than duplicate workflow state.

---

## Sentinel Session

The `SentinelSession` is the operator-facing working-session boundary.

It currently owns:

- objective;

- access to the underlying `EngagementState`.


The wrapped `EngagementState` owns:

- target;

- phase;

- observations;

- findings;

- completed actions;

- evidence.


The session provides immutable `SessionStatus` snapshots to consumers.

The current session is in-memory only.

Persistence and automatic session resumption remain future work.

See [Session Model](https://chatgpt.com/c/Session%20Model).

---

## Agent Runtime

The Agent Runtime coordinates the proven execution control loop.

It is responsible for:

- engagement state;

- planner coordination;

- policy evaluation;

- operator approval;

- capability resolution;

- approved execution;

- recording completed actions.


The Agent Runtime remains independent of the language model.

Phase 0 proved that deterministic planning and simulated capabilities can exercise the control architecture without model availability.

The introduction of Foundation reasoning does not transfer execution authority into the model.

---

## Context Manager

The Context Manager creates the minimum useful working context for each reasoning request.

It sits between Sentinel's durable knowledge sources and the Reasoning Service and is responsible for deciding which information is relevant enough to enter the model-facing context.

Its current implementation can use:

- the operator query;

- the current `SessionStatus`;

- target;

- objective;

- workflow phase;

- recorded observations;

- matching vault notes;

- note paths;

- note contents;

- meaningful terms extracted from conversational queries;

- directly linked notes; and

- unresolved vault links.


### Session-Aware Retrieval

For engagement-oriented requests, the Context Manager uses the current session to enrich retrieval.

This allows a broad operator question such as:

> What should I investigate next?

to be interpreted alongside known session state such as:

```
Target: 10.10.10.10
Objective: web enumeration
Phase: enumeration

Observations:
- 80/tcp open http
- Login page appears to be custom-built
```

The operator therefore does not need to restate the complete engagement context in every natural-language question.

### Deterministic Retrieval Intent

Before constructing working context, Sentinel distinguishes between the major knowledge domains currently present in the wider Obsidian vault.

The initial retrieval intents are:

```
ENGAGEMENT
LAB
SENTINEL
GENERAL
```

`ENGAGEMENT` is used for active authorised assessment and training work.

Typical eligible knowledge includes:

```
Knowledge/
Templates/
Machines/<resolved current engagement>/
```

`LAB` is used for questions about the operator's own lab infrastructure and primarily retrieves from:

```
Lab/
```

`SENTINEL` is used for questions about Project Sentinel itself and primarily retrieves from:

```
Project Sentinel/
```

`GENERAL` provides a less restrictive fallback when a request cannot be confidently assigned to one of the explicit domains.

Explicit query intent takes priority over the presence of an active engagement.

An active pentesting session therefore does not cause unrelated Lab or Project Sentinel questions to be treated automatically as engagement requests.

### Target Engagement Resolution

Machine-specific knowledge is isolated by engagement.

Notes beneath:

```
Machines/<machine>/
```

are treated as belonging to a particular target engagement.

When the current session contains a target, the Context Manager attempts to resolve that target against available machine documentation.

Notes belonging to unrelated machine engagements are excluded from engagement context.

This prevents historical findings from one target from silently influencing reasoning about another.

Target engagement resolution therefore acts as a trust boundary as well as a relevance mechanism.

### Deterministic Ranking

Eligible candidate notes are ranked deterministically before the working context is assembled.

Ranking can consider signals including:

- operator-query terms;

- session-derived terms;

- title matches;

- path matches;

- content matches;

- objective relevance;

- phase relevance;

- observed services;

- target association; and

- knowledge domain.


The current ranking mechanism is deliberately simple and inspectable.

Its purpose is to provide predictable retrieval behaviour rather than delegate relevance decisions entirely to the language model.

### Linked-Note Boundaries

The Context Manager can include directly linked Obsidian notes, but retrieval boundaries continue to apply when links are followed.

A permitted engagement note cannot bypass domain or target isolation merely by linking to:

```
Lab/
Project Sentinel/
Machines/<unrelated engagement>/
```

Linked-note expansion therefore remains subject to the same retrieval boundaries as directly discovered candidates.

### Context Budget

The Context Manager currently enforces both:

```
max_notes
```

and:

```
max_context_chars
```

The current default context-content budget is:

```
12,000 characters
```

Note count alone is not a reliable proxy for model context size, so the character budget provides an additional deterministic boundary.

The current budget remains intentionally simple.

Future strategies may include:

- tokenizer-aware budgeting;

- semantic similarity;

- BM25-style ranking;

- richer source weighting;

- metadata-aware retrieval;

- recency;

- confidence;

- section extraction;

- embeddings; and

- more sophisticated intent classification.


The responsibility remains the same:

> **The Context Manager decides what information is relevant enough to enter working context.**

It should never load the entire vault merely because the configured model supports a large context window.

The language model reasons over the bounded context selected by Sentinel; it does not determine Sentinel's retrieval boundaries.

---

## Reasoning Service

The Reasoning Service coordinates prepared context with the Model Gateway.

It currently:

- accepts the operator query;

- requests knowledge context from the Context Manager;

- obtains a read-only snapshot of the current `SentinelSession`;

- clearly separates session state from retrieved knowledge;

- preserves source paths;

- exposes unresolved vault links;

- constructs the model-facing prompt;

- submits it through the Model Gateway;

- returns the session snapshot, working context and model response.


The current model prompt distinguishes:

```
OPERATOR QUERY

CURRENT SESSION

RETRIEVED KNOWLEDGE

UNRESOLVED VAULT LINKS
```

The Reasoning Service does not give the model direct vault access.

---

## Model Gateway

The Model Gateway isolates Sentinel from a specific reasoning provider or inference runtime.

The current implementation defines:

- `ModelRequest`;

- `ModelResponse`;

- `ModelProvider`;

- `ModelGateway`.


It validates prompts and delegates generation through the configured provider contract.

The current Model Gateway does not yet implement:

- automatic model routing;

- multiple live reasoning tiers;

- Frontier escalation;

- performance-based provider selection.


Those capabilities can be introduced later without changing the callers that already use the gateway.

Models do not receive direct shell, filesystem or network access merely by being connected to the gateway.

---

## Local Model Provider

The first real local provider is `LlamaCppProvider`.

It communicates with a local `llama.cpp` server using the OpenAI-compatible chat-completions endpoint on:

```
127.0.0.1:8080
```

The first proving model is:

```
Qwen3 1.7B Q4_K_M
```

This is a replaceable development model.

It is not a permanent architecture decision.

The initial local server is deliberately bound to loopback rather than exposed to the wider network.

The initial Qwen deployment currently uses reasoning disabled so the small model spends its generation allowance producing visible operator responses.

Future Local Reasoning providers may use different inference behaviour.

---

## Vault Adapter

The Vault Adapter is the controlled read-only interface to the configured Obsidian knowledge root.

Current operations include:

- search Markdown notes;

- read a selected Markdown note;

- search nested directories;

- preserve relative source paths;

- prevent path traversal outside the configured vault;

- resolve unique Obsidian wikilinks;

- resolve explicit path wikilinks;

- normalise note aliases and headings at note level;

- detect ambiguous links;

- extract wikilinks.


The current Foundation implementation deliberately does **not** provide automatic note creation, append or silent rewriting.

Future write capabilities should be introduced separately and explicitly rather than expanding read access into write authority by accident.

---

## Policy and Approval Engine

This component decides whether a proposed executable action is allowed.

Checks include or will include:

- active authorised scope;

- target identity;

- capability risk;

- required operator approval;

- allowed behaviour;

- data-sharing restrictions.


Its decision is independent of model confidence.

The current Phase 0 implementation is intentionally small but verifies the separation between recommendation and execution authority.

---

## Capability Registry

The current Phase 0 execution boundary is provided by `CapabilityRegistry`.

A capability has a stable name, description and callable handler.

The registry:

- rejects duplicate registrations;

- resolves only explicitly registered capabilities;

- prevents unavailable actions from executing;

- allows capability behaviour to be tested independently.


The current simulated capabilities include:

```
enumerate_http
review_observations
```

The future Plugin Manager may grow around this boundary rather than replacing the principle it establishes.

---

## Plugin Manager

The future Plugin Manager will provide richer lifecycle and capability management.

A mature plugin definition may include:

```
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

Plugins should perform one bounded responsibility rather than contain complete assessment workflows.

Dynamic plugin discovery is not part of the current Foundation implementation.

---

## Kali Agent

The Kali Agent will provide a restricted execution point on the attack VM.

Potential initial responsibilities include:

- report agent health;

- confirm current user and environment;

- inspect approved files or tool output;

- run narrowly allowlisted, operator-approved commands;

- return stdout, stderr, exit status and output locations;

- send execution records to the audit layer.


The agent must not expose a general unauthenticated shell or accept arbitrary model-generated commands.

This component is not yet implemented.

---

## Lab Monitor

The Lab Monitor will expose bounded infrastructure state to Sentinel.

Potential sources include:

- Proxmox;

- virtual machines;

- networking;

- services;

- host health.


Knowledge of infrastructure should not imply unrestricted control over it.

This component is planned.

---

## Evidence Manager

The Evidence Manager will organise assessment artefacts.

It should manage references to:

- raw command output;

- scans and exported tool data;

- screenshots;

- request and response captures;

- proof-of-concept files;

- findings and remediation notes;

- timestamps;

- target metadata.


Large raw artefacts may live outside the vault, with durable references stored in Obsidian.

This component is planned.

---

## Audit Logger

The Audit Logger will preserve the operational history of Sentinel.

Likely event fields include:

```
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

Audit records should remain append-only during ordinary Sentinel workflows.

The existing tests and console output do not yet constitute the final Audit Logger.

---

## Speech Services

Speech Services are deliberately deferred until the text/session workflow is sufficiently established.

The long-term goal is not simply voice commands.

A particularly important use case is real-time capture of operator reasoning while an assessment is happening.

Spoken input may eventually be classified into:

- observations;

- hypotheses;

- decisions;

- questions;

- operator notes;

- documentation candidates.


Speech should feed the same Session Model used by the CLI.

It should not create a parallel workflow architecture.

---

## Component Rules

- Components communicate through explicit interfaces.

- Interfaces do not own authoritative session state.

- Sentinel owns state; models receive selected context.

- The Context Manager controls model-facing context size and retrieval boundaries.

- Models reason and may propose.

- Policy determines whether executable behaviour may proceed.

- Capabilities perform bounded executable behaviour.

- A provider contract does not grant filesystem, vault, network or tool authority.

- Active operations require appropriate target and scope context.

- Machine-specific knowledge must remain isolated to the appropriate engagement.

- Durable knowledge belongs in the operator-controlled knowledge system.

- Failure in an optional component should degrade capability rather than corrupt durable state.


---

## Current Verified Reasoning Path

The current implemented Foundation path is:

```
Operator
    ↓
Sentinel CLI
    ↓
SentinelSession
    ↓
Context Manager
    ↓
Retrieval Intent
    ↓
Target and Domain Isolation
    ↓
Deterministic Ranking
    ↓
Vault Adapter
    ↓
Bounded Working Context
    ↓
Reasoning Service
    ↓
Model Gateway
    ↓
LlamaCppProvider
    ↓
llama.cpp
    ↓
Qwen3 1.7B
    ↓
Sentinel Response
```

The existing Phase 0 execution path remains a separate control path rather than being bypassed by the model.

---

## Current Verification

Current complete Sentinel regression baseline:

> **PASS — 137/137 automated tests**

The local reasoning path has also been exercised manually against the real wider Obsidian knowledge vault.

Live retrieval testing has demonstrated:

- session-aware retrieval;

- deterministic candidate ranking;

- isolation of unrelated machine engagements;

- separation between engagement, Lab and Project Sentinel knowledge; and

- substantially cleaner model-facing context for engagement reasoning.


The latest representative web-enumeration test retrieved:

```
Sources:
- Knowledge/Nmap.md
```

rather than unrelated machine, lab or Project Sentinel documentation.

This exposed the next limitation: operational knowledge quality and structure are now becoming more significant constraints than retrieval-domain isolation.

---

## Suggested Follow-on Notes

- [Security Model](https://chatgpt.com/c/Security%20Model)

- [Plugin Architecture](https://chatgpt.com/c/Plugin%20Architecture)

- [Session Model](https://chatgpt.com/c/Session%20Model)

- [Evidence Architecture](https://chatgpt.com/c/Evidence%20Architecture)

- [Deployment Architecture](https://chatgpt.com/c/Deployment%20Architecture)

- [Foundation Release](https://chatgpt.com/c/Foundation%20Release)


---

## Decisions Still Required

Important remaining decisions include:

- persistent session storage format;

- broader Obsidian vault configuration;

- knowledge-root scoping;

- future evolution of deterministic relevance ranking;

- operational knowledge architecture;

- authoritative Reference Corpus implementation;

- first safe vault write capability;

- Kali Agent transport and authentication;

- audit-log storage;

- first real bounded security-tool integrations;

- first useful voice-capture workflow;

- eventual Local Reasoning model;

- criteria for controlled Frontier escalation.