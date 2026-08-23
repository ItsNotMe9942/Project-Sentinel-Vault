## Purpose

The Foundation Release is the first AI-integrated working implementation of Project Sentinel.

It follows [[Phase 0 - Agent Runtime Prototype]], which validated the core control loop without requiring a reasoning model.

Its objective is not to demonstrate every planned capability.

Its objective is to integrate the reasoning, retrieval, context and continuity capabilities required to turn the proven Phase 0 runtime into the first useful AI-assisted Sentinel release.

A successful Foundation Release proves that the core architecture functions correctly and that Project Sentinel can assist the operator during real learning sessions.

---

## Development Naming

Project Sentinel uses phase and release increment numbers to describe development progress.

Examples include:

- **Phase 0.1 — Minimal Control Loop**
- **Phase 0.2 — Structured State and Capability Registry**
- **Foundation 0.1 — Model Gateway Boundary**
- **Foundation 0.2 — Vault Retrieval and Context Pipeline**
- **Foundation 0.3 — First Usable Local CLI and Local Reasoning Integration**

These are development increments within a named phase or release.

They are not semantic software versions.

Software version numbers such as `v0.1.0` or `v1.0.0` are reserved for future formal software releases and are not currently in use.

---

## Success Criteria

The Foundation Release is considered successful when the following capabilities operate together as a single system:

- natural text-based conversation;
- retrieval of relevant knowledge from the Obsidian vault;
- context-aware responses using the current working session;
- persistent continuity across separate sessions;
- operator-controlled interaction;
- local execution using configurable reasoning engines;
- a Model Gateway interface capable of representing Local Fast, Local Reasoning and Frontier tiers without requiring Frontier to be enabled.

Voice interaction, automation, multi-monitor displays and advanced plugins are intentionally excluded.

---

## Scope

The Foundation Release includes only the capabilities required to validate the architecture.

### Operator Interface

The first operator interface is deliberately small:

- terminal-based interaction;
- explicit slash commands for state-changing operations;
- ordinary natural-language text for reasoning requests;
- text output;
- visible source paths for retrieved knowledge.

The command boundary is intentional.

Commands such as `/target`, `/observe`, `/search` and `/open` have deterministic meaning.

Ordinary text is treated as a reasoning request rather than silently mutating authoritative state.

This preserves a clean path for future voice or graphical interfaces to use the same underlying session and reasoning boundaries.

---

### Reasoning Engine

The Foundation Release supports:

- a configurable Local Fast reasoning engine;
- an interface for a stronger Local Reasoning tier;
- interchangeable implementations with no dependency on a specific model;
- Model Gateway contracts that can later support controlled Frontier escalation.

The first real local provider uses `llama.cpp` as the inference runtime and Qwen3 1.7B Q4_K_M as the initial proving model.

This is a development deployment choice rather than a permanent model decision.

The provider remains replaceable behind the existing Model Gateway.

The Foundation Release does not require paid Frontier inference to be operational.

Reasoning providers remain downstream consumers of deliberately selected context.

Connecting a model through the Model Gateway does not grant that model authority over:

- policy;
- approval;
- execution;
- engagement-state mutation;
- vault access;
- capability registration;
- laboratory systems.

---

### Vault Integration

The Foundation Release provides a read-only boundary into the operator's Obsidian knowledge base.

Current behaviour includes:

- reading known Markdown notes;
- recursively searching Markdown notes;
- retrieving relevant documentation;
- searching note content and note paths;
- reading nested notes;
- understanding basic Obsidian wikilinks;
- resolving explicit linked notes;
- identifying ambiguous or unresolved links rather than guessing;
- preserving the source path of retrieved knowledge;
- returning referenced knowledge through bounded retrieval.

The Obsidian vault is treated as Sentinel's broader long-term knowledge base.

Project Sentinel documentation may live within that vault, but the Sentinel software itself remains a separate application outside the vault.

The first live CLI verification used the Project Sentinel documentation directory as a deliberately controlled knowledge root.

The intended direction remains retrieval across the broader operator-controlled Obsidian vault, including methodology, SOPs, lab documentation, templates, previous engagements and other relevant technical knowledge.

No automatic editing or rewriting is required during the Foundation Release.

---

### Reference Retrieval Boundary

Establish the architectural boundary for a machine-managed local Reference Corpus that remains separate from the Obsidian knowledge base.

The Foundation Release should define enough interface behaviour to support provenance-aware retrieval of approved offline references without requiring a complete documentation mirror, automated source refresh or unrestricted internet access.

Reference retrieval should preserve source identity and information class so later reasoning can distinguish Reference from Knowledge, Memory and Evidence.

This remains separate from the current Vault Adapter, which retrieves operator-curated knowledge from the Obsidian vault.

---

### Session and Context Management

Sentinel now maintains an initial operator-facing session containing:

- target;
- objective;
- methodology phase;
- observations;
- findings;
- completed actions;
- evidence references.

The session layer wraps the proven Phase 0 `EngagementState` rather than replacing it.

`objective` currently belongs to the operator session layer while the Phase 0 engagement state continues to own target, phase, observations, findings, completed actions and evidence.

The current session is intentionally in-memory only.

Persistence and automatic resumption remain later Foundation work.

State mutation is explicit.

For example:

```text
/target 10.10.10.10
/objective web enumeration
/phase enumeration
/observe 80/tcp open http
```

Ordinary conversation does not silently become authoritative engagement state.

The current Context Manager combines session-aware reasoning with bounded knowledge retrieval.

It:

- retrieves directly matching notes;
- falls back to meaningful query terms when a natural-language question does not directly match a note;
- preserves source paths;
- follows one level of explicit wikilinks;
- avoids duplicate notes;
- records missing or ambiguous links as unresolved;
- enforces a configurable maximum number of notes;
- enforces a hard model-context character budget;
- does not recursively crawl the entire vault.

The current context budget is character-based rather than tokenizer-based.

This is deliberately simple and can later evolve into token-aware budgeting, relevance scoring, section extraction, embeddings or other retrieval strategies without changing the Context Manager's responsibility.

---

### Retrieval-to-Reasoning Boundary

Retrieved knowledge reaches reasoning providers through an explicit coordination layer rather than giving a model direct access to the vault.

The Foundation architecture currently separates:

- the `VaultAdapter`, which retrieves knowledge;
- the `ContextManager`, which determines what retrieved knowledge enters working context;
- the `SentinelSession`, which owns operator-facing live session state;
- the `ReasoningService`, which prepares session and knowledge context for reasoning;
- the `ModelGateway`, which communicates with a configured reasoning provider;
- the provider implementation, which communicates with the actual model runtime.

The Reasoning Service sends clearly separated model context:

```text
OPERATOR QUERY

CURRENT SESSION

RETRIEVED KNOWLEDGE

UNRESOLVED VAULT LINKS
```

This distinction ensures that the model can tell live engagement state apart from durable retrieved knowledge.

The model receives a read-only snapshot of session state.

It cannot directly mutate the session.

---

### Operator Control

The operator remains responsible for all decisions.

Project Sentinel may:

- explain;
- recommend;
- retrieve knowledge;
- assist documentation.

Project Sentinel shall not perform significant actions without explicit operator approval.

The Phase 0 control architecture remains authoritative as reasoning capability is introduced.

> **Models may reason and propose. Sentinel controls whether anything happens.**

---

## Out of Scope

The following capabilities are intentionally excluded from the current Foundation implementation:

- autonomous execution;
- unrestricted model tool access;
- unrestricted vault write access;
- automatic engagement-state mutation by a model;
- advanced plugin discovery;
- multi-monitor workspace management;
- broad laboratory monitoring;
- distributed components;
- advanced automation;
- cloud-dependent operation;
- automatic Frontier escalation;
- unrestricted model web access.

Voice remains a target capability but is intentionally deferred until the text/session workflow is sufficiently useful to define what spoken input should become.

---

# Foundation Development

## Foundation 0.1 — Model Gateway Boundary

**Status: VERIFIED — 22nd August 2026**

The first Foundation increment established a provider-independent reasoning boundary without integrating a real language model or modifying the proven Phase 0 control loop.

The increment introduced:

- structured `ModelRequest` and `ModelResponse` objects;
- a `ModelProvider` protocol;
- a `ModelGateway`;
- deterministic provider substitution through a fake provider used during testing;
- validation that empty prompts are rejected before reaching a reasoning provider.

The Model Gateway establishes the contract through which future Local Fast, Local Reasoning and controlled Frontier providers can communicate with Sentinel.

A reasoning provider does not gain policy, approval or execution authority by satisfying the Model Gateway contract.

The existing `RuleBasedPlanner`, `SentinelRuntime`, `PolicyEngine`, operator-approval path and capability execution path remain unchanged.

Focused Model Gateway testing passed:

> **PASS — 3/3 automated tests**

The complete regression suite passed:

> **PASS — 25/25 automated tests**

No real reasoning model was connected at this stage.

---

## Foundation 0.2 — Vault Retrieval and Context Pipeline

**Status: VERIFIED — 23rd August 2026**

Foundation 0.2 established the first knowledge-retrieval and retrieval-to-reasoning path.

### Vault Adapter

A read-only `VaultAdapter` provides the controlled filesystem boundary into the configured Obsidian vault.

The adapter supports:

- reading known Markdown notes;
- reading notes in nested directories;
- rejecting path traversal outside the configured vault;
- recursively searching Markdown notes;
- case-insensitive search;
- searching both note content and note paths;
- returning multiple matching notes;
- rejecting empty searches;
- resolving unique Obsidian wikilinks;
- resolving explicit path wikilinks;
- normalising aliases and heading references at note level;
- rejecting ambiguous wikilinks rather than guessing;
- extracting wikilinks from retrieved notes;
- avoiding duplicate extracted links.

The adapter deliberately does not provide automatic write access to the vault.

Focused Vault Adapter testing passed:

> **PASS — 19/19 automated tests**

### Context Manager

A bounded `ContextManager` coordinates which retrieved notes enter a working reasoning context.

The initial implementation:

- retrieves directly matching notes;
- preserves source paths;
- follows one level of explicit wikilinks;
- avoids duplicate notes;
- records missing or ambiguous links as unresolved;
- enforces a configurable maximum number of notes;
- does not recursively crawl the wider vault.

Focused Context Manager testing initially passed:

> **PASS — 10/10 automated tests**

### Reasoning Service

A `ReasoningService` connects bounded working context to the Model Gateway.

It:

- accepts an operator query;
- requests bounded context;
- preserves the query;
- includes retrieved note content and source paths;
- exposes unresolved vault links;
- constructs the model-facing prompt;
- sends the prompt through the Model Gateway;
- returns both working context and provider response.

Focused Reasoning Service testing initially passed:

> **PASS — 7/7 automated tests**

At the end of the first retrieval-to-reasoning increment, the complete Sentinel regression suite passed:

> **PASS — 61/61 automated tests**

---

## Foundation 0.3 — First Usable Local CLI and Local Reasoning Integration

**Status: VERIFIED — 23rd August 2026**

Foundation 0.3 moves Sentinel from independently verified architectural components to its first genuinely usable local operator workflow.

### Sentinel Session Boundary

A `SentinelSession` now provides the operator-facing session boundary.

It wraps the existing Phase 0 `EngagementState` and adds the current operator objective without changing the proven Phase 0 state model.

The session supports:

- target;
- objective;
- phase;
- structured observations;
- free-form observations;
- findings;
- completed actions;
- evidence references;
- immutable status snapshots for interfaces and reasoning consumers.

Session state remains owned by Sentinel rather than the model.

The session suite passes:

> **PASS — 11/11 automated tests**

### First Usable Local CLI

A persistent terminal interface now exposes the current Foundation capabilities.

The CLI uses a hybrid interaction design.

Explicit slash commands perform deterministic operations:

```text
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

Ordinary text is treated as a natural-language reasoning request.

This creates a deliberate distinction:

```text
/command
    = explicit operator instruction

ordinary language
    = reasoning request
```

The CLI does not own state, retrieval or model logic.

It delegates to the corresponding Sentinel components.

Focused CLI testing passes:

> **PASS — 20/20 automated tests**

### Conversational Retrieval Improvement

Live CLI testing exposed that literal full-sentence retrieval was too restrictive for ordinary conversation.

For example:

```text
What does my vault say about Proxmox?
```

did not directly match a note containing only the term `Proxmox`.

The Context Manager was therefore extended to:

- attempt the full query first;
- extract meaningful retrieval terms when no direct match exists;
- ignore common conversational filler words;
- combine term matches;
- remove duplicate note results.

This preserves the Vault Adapter as a simple retrieval boundary while allowing the Context Manager to own retrieval coordination.

### Session-Aware Reasoning

The Reasoning Service now accepts the same live `SentinelSession` used by the CLI.

The model-facing prompt contains:

- operator query;
- target;
- objective;
- phase;
- observations;
- findings;
- completed actions;
- evidence;
- retrieved vault knowledge;
- unresolved vault links.

The session is represented through a read-only `SessionStatus` snapshot.

The model cannot directly mutate authoritative session state.

Focused Reasoning Service testing passes:

> **PASS — 9/9 automated tests**

### Real Local Model Provider

A real `LlamaCppProvider` now satisfies the existing `ModelProvider` contract.

The provider communicates with a local OpenAI-compatible `llama.cpp` server through:

```text
http://127.0.0.1:8080/v1/chat/completions
```

The first proving model is:

> **Qwen3 1.7B — Q4_K_M**

The model runs locally on the development Mac.

This is not a permanent architectural model choice.

It proves that a real model can be substituted behind the Model Gateway without changing Sentinel's state, retrieval, policy or execution boundaries.

Focused provider testing passes:

> **PASS — 8/8 automated tests**

### Hard Context Budget

The first live model request exposed a practical limitation in the Context Manager.

Bounding retrieval by note count alone was insufficient because several large notes could exceed the model's available context window.

The first live failures produced requests larger than the configured 8,192-token llama.cpp context.

Rather than simply increasing the model context window, Sentinel was changed to control its own working-context size.

The Context Manager now enforces:

- `max_notes`;
- `max_context_chars`.

The current default model-facing content budget is:

```text
12,000 characters
```

This is a conservative approximation rather than a permanent token-management strategy.

Retrieved source files remain unchanged on disk.

Only the temporary model-facing `WorkingContext` is truncated.

Focused Context Manager testing now passes:

> **PASS — 15/15 automated tests**

### Local Reasoning Behaviour

Initial Qwen testing also exposed a distinction between hidden model reasoning and visible final output.

With Qwen reasoning enabled, the provider's 512-token generation allowance could be consumed by reasoning before a visible answer was produced.

The initial local deployment therefore runs Qwen with:

```text
--reasoning off
```

This is a deployment configuration choice for the small Local Fast proving model.

It is not an architectural restriction on future Local Reasoning providers.

### Live Manual Verification

The first end-to-end local Sentinel session was successfully exercised against the real Project Sentinel documentation vault.

A live session was created containing:

```text
Target: 10.10.10.10
Objective: web enumeration
Phase: enumeration

Observations:
- 80/tcp open http
- The login page appears to be custom-built
```

The operator then asked:

```text
Given my current session and the knowledge in my vault, what should I focus on next?
```

Sentinel:

1. accepted the ordinary-language reasoning request;
2. preserved the live session;
3. searched the real vault;
4. selected bounded knowledge;
5. built the model request;
6. sent it through the Model Gateway;
7. invoked the real local Qwen provider;
8. returned a visible answer with source paths.

The successful model request contained approximately 2,153 prompt tokens within the configured 8,192-token model context.

This verified the complete local path:

```text
Operator
    ↓
Sentinel CLI
    ↓
SentinelSession
    ↓
Context Manager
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

### Verification Baseline

The complete Sentinel regression suite now passes:

> **PASS — 107/107 automated tests**

Foundation 0.3 therefore establishes Project Sentinel's first genuinely usable local operator-facing implementation.

---

## Current Foundation Position

The Foundation Release now has a working local vertical slice.

Sentinel can:

- maintain an in-memory operator session;
- accept explicit state changes;
- preserve structured and free-form observations;
- search and read real Obsidian Markdown;
- resolve basic Obsidian links;
- coordinate conversational retrieval;
- bound model-facing context;
- preserve source provenance;
- combine live session state with retrieved knowledge;
- communicate through a provider-independent Model Gateway;
- use a real local model;
- return a locally generated response through the terminal.

The architecture is therefore no longer only a collection of independently tested boundaries.

The principal reasoning and workflow path has been exercised end to end.

---

## Known Limitation From First Live Use

The first live reasoning test used only the Project Sentinel documentation directory as its configured vault root.

The retrieved sources were therefore Project Sentinel requirements and architecture documents rather than dedicated web-enumeration methodology.

The resulting model response was technically grounded in the supplied sources but was not yet the kind of operational pentesting guidance Sentinel is ultimately intended to provide.

This is expected.

The next knowledge milestone is to connect Sentinel to the broader operator-controlled Obsidian knowledge base and begin curating useful methodology, SOPs, templates and lab documentation.

Retrieval quality should then be evaluated against real pentesting workflows rather than Project Sentinel's own engineering documentation.

---

## Remaining Foundation Work

The Foundation Release is not complete.

Important remaining work includes:

- broader Obsidian knowledge-base integration;
- meaningful pentesting methodology and SOP retrieval;
- write-up and workflow templates;
- persistent sessions;
- automatic resumption of active work where appropriate;
- richer session context;
- minimal Memory Manager behaviour;
- improved relevance ranking;
- token-aware context management;
- section/excerpt retrieval rather than beginning-of-note truncation;
- Reference Corpus retrieval;
- continued integration between reasoning and the proven Agent Runtime where appropriate;
- continued verification that model reasoning cannot bypass policy or execution boundaries.

Voice is a likely early usability extension after the text workflow has been exercised enough to define how spoken reasoning should be classified and preserved.

---

## Guiding Principle

The Foundation Release exists to validate the architecture rather than maximise functionality.

A small, reliable foundation is more valuable than a large, incomplete system.

The first usable Sentinel does not need to be highly intelligent.

It needs to be understandable, useful and trustworthy enough to assist the operator without obscuring:

- where its context came from;
- which information is authoritative state;
- what the model merely inferred;
- what authority the model possesses;
- what remains under operator control.

---

## Completion

The Foundation Release is complete when Project Sentinel can participate naturally in a penetration-testing learning session by retrieving durable knowledge, maintaining context and persistent continuity, and assisting the operator whilst remaining local, human-led and permission-driven.

At that point, future development can focus increasingly on capability and usability rather than establishing the fundamental system boundaries.