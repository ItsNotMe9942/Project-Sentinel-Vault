This log records meaningful events, constraints and discoveries encountered while building Project Sentinel.

It is intentionally selective.

Routine code changes belong in Git history; this document records context that may still help explain the project's evolution months or years later.

---

## 15th August 2026 — Phase 0 Development Begins

Development of the dedicated Sentinel hardware platform remained deferred because of current component cost and availability, particularly memory.

Rather than allow hardware availability to block the project, development began with the hardware-independent control components of Sentinel.

This created **Phase 0 — Agent Runtime Prototype**, beginning with **Phase 0.1 — Minimal Control Loop**.

Phase 0.1 validated the basic control path using deterministic and simulated components:

- engagement state;

- proposed actions;

- deterministic planning;

- policy evaluation;

- explicit operator approval;

- simulated capability execution;

- state updates;

- basic automated policy tests.


The hardware constraint did not become a permanent architectural requirement.

Instead, it reinforced a more durable architectural principle: the Sentinel Agent Runtime should remain independent of the reasoning model and dedicated hardware platform so that control behaviour can be developed and tested separately.

This principle is recorded in [[ADR-005 Agent Runtime Independent of Reasoning Model]].

Related:

- [[Phase 0 - Agent Runtime Prototype]]

- [[Architecture]]

- [[Core Components]]

- [[ADR-004 Human-Led, AI-Assisted]]

- [[ADR-005 Agent Runtime Independent of Reasoning Model]]


---

## 16th August 2026 — Phase 0.1 Control Loop Verified

The standalone Phase 0.1 Python prototype was reviewed against the documented Agent Runtime architecture and exercised through its initial automated and manual control-loop tests.

The initial policy suite passed **2/2 tests**.

Manual verification also demonstrated:

- approved-action behaviour;

- operator decline;

- denial of a scoped action when no target is identified.


Testing exposed an important prototype limitation.

The deterministic planner derived its HTTP recommendation from raw observation text without consulting completed actions, allowing repeated runtime steps to recommend `enumerate_http` after that action had already been recorded.

Detailed evidence is recorded in [[Phase 0.1 - Minimal Control Loop Test Record]].

---

## 17th August 2026 — Phase 0.1 Planner Fix and Test Baseline Expanded

The repeated `enumerate_http` recommendation was reproduced, corrected and regression-tested.

`RuleBasedPlanner` was updated to consult `actions_completed` before proposing `enumerate_http`.

Once HTTP enumeration has been recorded, the planner falls back to `review_observations`.

Automated coverage expanded to:

> **PASS — 10/10 tests**

The approval, decline and no-target denial paths were re-exercised manually.

This created a stronger regression baseline before Phase 0.2.

---

## 20th August 2026 — Phase 0.2 Structured Observation Model Begins

Phase 0.2 began with the first structured-state increment.

A minimal `Observation` model was introduced containing:

- human-readable description;

- optional service;

- optional port;

- optional protocol.


`EngagementState` was updated to represent observations as structured objects.

The model remained deliberately general.

Unknown observations could still exist without network-service metadata.

### Structured Planner Migration

The rule-based planner was migrated from raw observation-text matching to structured observation fields.

HTTP enumeration became dependent on explicit service metadata rather than arbitrary text containing the word `http`.

A regression test verified that descriptive text alone does not trigger HTTP enumeration.

### Observation Parser Introduced

A dedicated parser boundary converted raw operator input into structured `Observation` objects.

The parser remained deliberately narrow.

It recognised simple service observations in the form:

```
<port>/<protocol> open <service>
```

Unknown but non-empty input was preserved as a description-only observation.

### Structured State Increment Completed

Raw operator input was then integrated through the complete structured path.

The planner reasoned over structured observations while the interface, parser and state model remained separate responsibilities.

This completed the structured-state portion of Phase 0.2.

---

## 21st August 2026 — Phase 0.2 Capability Registry and Phase 0 Completion

Phase 0.2 next replaced ad-hoc simulated execution with explicitly registered bounded capabilities.

A `Capability` provides a stable description of executable behaviour.

A `CapabilityRegistry` owns the set of capabilities deliberately available to Sentinel.

The Agent Runtime remains responsible for:

- planning;

- policy;

- approval;

- execution coordination.


Capability-specific behaviour remains outside the runtime.

The registry:

- rejects duplicate registrations;

- refuses unregistered capability resolution;

- exposes only deliberately registered handlers.


Approved actions execute only if a matching capability exists.

Unavailable actions are not executed and are not recorded as completed.

The capability registry is injected into the runtime, avoiding hidden global capability state.

Phase 0 concluded with:

> **PASS — 22/22 automated tests**

A formal Phase 0 completion review confirmed the control architecture.

**Phase 0 — Agent Runtime Prototype was declared complete at prototype level.**

The most important invariant remained:

> **Planning does not create execution authority.**

---

## 22nd August 2026 — Foundation 0.1 Model Gateway Boundary Verified

Development moved from the completed Phase 0 prototype into the **Foundation Release**.

The first Foundation increment deliberately avoided connecting a real language model.

Instead, **Foundation 0.1 — Model Gateway Boundary** established the provider-independent contract through which reasoning engines can communicate with Sentinel.

The implementation introduced:

- `ModelRequest`;

- `ModelResponse`;

- `ModelProvider`;

- `ModelGateway`;

- fake-provider substitution;

- empty-prompt validation.


This allows reasoning engines to be exchanged without transferring state, policy or execution responsibility into model-specific integration.

Focused Model Gateway testing passed:

> **PASS — 3/3 tests**

The full regression suite passed:

> **PASS — 25/25 tests**

---

## 23rd August 2026 — Foundation 0.2 Vault Retrieval Boundary Established

Foundation development moved to the knowledge side of the architecture.

The objective was to give Sentinel controlled read-only access to the operator's Obsidian knowledge base without giving a reasoning model direct filesystem access.

A `VaultAdapter` was introduced.

It supports:

- safe Markdown reads;

- nested notes;

- rejection of paths outside the configured root;

- recursive Markdown search;

- case-insensitive matching;

- path and content matching;

- multiple results;

- empty-query rejection;

- basic Obsidian wikilink resolution;

- explicit path links;

- alias and heading normalisation;

- ambiguity rejection;

- wikilink extraction;

- duplicate-link removal.


A significant design clarification was recorded during this work.

The Obsidian vault is intended to become Sentinel's broader knowledge base rather than a Project Sentinel-only datastore.

Project Sentinel documentation may exist alongside:

- lab infrastructure;

- penetration-testing methodology;

- SOPs;

- previous engagements;

- templates;

- other technical knowledge.


The Sentinel software itself remains outside the vault.

Focused Vault Adapter testing reached:

> **PASS — 19/19 tests**

---

## 23rd August 2026 — Foundation 0.2 Context Manager Established

A `ContextManager` was introduced to separate retrieval from context selection.

The Vault Adapter determines how Sentinel retrieves knowledge.

The Context Manager determines which knowledge enters working context.

The initial Context Manager:

- accepts an intentional query;

- retrieves matching notes;

- preserves source paths;

- follows one level of wikilinks;

- avoids duplicate notes;

- records missing or ambiguous links;

- limits the number of context notes;

- avoids recursive vault crawling.


Focused testing passed:

> **PASS — 10/10 tests**

---

## 23rd August 2026 — Foundation 0.2 Retrieval-to-Reasoning Pipeline Verified

A `ReasoningService` connected the Context Manager to the previously verified Model Gateway.

The Reasoning Service:

- accepts an operator query;

- requests bounded context;

- preserves the query;

- includes note content and source paths;

- exposes unresolved vault relationships;

- constructs a model-facing prompt;

- sends that prompt through the Model Gateway;

- returns both context and response.


No real model was required to prove this path.

Focused Reasoning Service testing passed:

> **PASS — 7/7 tests**

The full regression suite reached:

> **PASS — 61/61 tests**

This established **Foundation 0.2 — Vault Retrieval and Context Pipeline**.

---

## 23rd August 2026 — Foundation Documentation Reconciled

Before moving into the first usable CLI, the Project Sentinel vault was reconciled with the actual codebase.

A naming distinction was formalised:

- Phase and Foundation `0.x` labels represent development increments;

- semantic software versions such as `v0.1.0` are reserved for future releases and are not currently in use.


The Foundation roadmap, Development Log, Requirements terminology and Project Sentinel README were updated to reflect the actual state of development.

This prevented the implementation from moving further ahead of its architectural record.

---

## 23rd August 2026 — Sentinel Session Boundary Established

Development of the First Usable Local CLI began by introducing a dedicated session layer rather than placing workflow state directly in the terminal interface.

`SentinelSession` wraps the existing `EngagementState`.

It adds the current operator objective while preserving the Phase 0 state model.

The initial session supports:

- target;

- objective;

- phase;

- structured observations;

- free-form observations;

- findings;

- completed actions;

- evidence.


A frozen `SessionStatus` snapshot allows interfaces and reasoning components to inspect state without owning mutable state lists.

This was an intentional architectural preparation for future interfaces.

The design allows:

```
CLI ─────┐
         ├── SentinelSession
Voice ───┘
```

rather than creating a terminal-specific state model.

Focused session testing passed:

> **PASS — 11/11 tests**

The complete suite reached:

> **PASS — 72/72 tests**

---

## 23rd August 2026 — First Usable Local CLI Implemented

A persistent terminal CLI was introduced.

The interface deliberately uses a hybrid interaction model.

Explicit slash commands perform deterministic operations:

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

Ordinary text is treated as natural-language reasoning.

This establishes a clear operator contract:

> `/command` means perform an explicit Sentinel operation.

> Ordinary text means reason about what was said.

State changes remain explicit rather than being inferred from casual conversation.

The CLI delegates state, retrieval and reasoning rather than implementing those responsibilities itself.

Focused CLI testing initially introduced 18 tests.

---

## 23rd August 2026 — Natural-Language Retrieval Failure Exposes Literal Search Limitation

The first CLI reasoning test asked:

```
What does my vault say about Proxmox?
```

The test expected the Context Manager to retrieve a note containing `Proxmox`.

It failed.

The Vault Adapter was functioning correctly: its search behaviour was intentionally literal.

The failure exposed that conversational retrieval coordination belonged above the Vault Adapter.

Rather than weakening the test to ask only for `Proxmox`, the Context Manager was improved.

It now:

- tries the complete query first;

- extracts meaningful search terms when no direct match exists;

- removes common conversational filler;

- searches useful terms;

- combines results without duplicates.


This preserved the Vault Adapter's simple retrieval responsibility while making conversational retrieval useful.

The Context Manager suite reached:

> **PASS — 12/12 tests**

The CLI suite then passed:

> **PASS — 18/18 tests**

The complete regression suite reached:

> **PASS — 92/92 tests**

This was an important early demonstration that the architectural boundary held while an implementation assumption changed.

---

## 23rd August 2026 — Session-Aware Reasoning Integrated

The next integration step connected live `SentinelSession` state into the reasoning path.

Previously, the Reasoning Service knew:

- the operator query;

- retrieved vault knowledge.


It did not yet know the current live engagement.

The updated Reasoning Service receives the same `SentinelSession` instance used by the CLI.

For each request it obtains a `SessionStatus` snapshot and builds a prompt containing:

```
OPERATOR QUERY

CURRENT SESSION

RETRIEVED KNOWLEDGE

UNRESOLVED VAULT LINKS
```

The current session includes:

- target;

- objective;

- phase;

- observations;

- findings;

- completed actions;

- evidence.


The session snapshot remains read-only from the model's perspective.

Focused Reasoning Service testing reached:

> **PASS — 9/9 tests**

The complete suite reached:

> **PASS — 94/94 tests**

---

## 23rd August 2026 — First Real Local Model Provider Implemented

A real local provider was implemented behind the existing Model Gateway.

`LlamaCppProvider` communicates with a local `llama.cpp` OpenAI-compatible endpoint.

Provider responsibilities include:

- translating `ModelRequest` into the HTTP request;

- selecting the configured model;

- handling connection failures;

- handling HTTP failures;

- validating JSON responses;

- rejecting unexpected response structures;

- returning `ModelResponse`.


Focused provider testing passed:

> **PASS — 8/8 tests**

The complete regression suite reached:

> **PASS — 102/102 tests**

This proved the provider implementation without requiring a live model during automated testing.

---

## 23rd August 2026 — First Local Model Runtime Started

`llama.cpp` was installed on the development Mac.

The first proving model selected was:

```
Qwen3 1.7B Q4_K_M
```

The model server was deliberately bound to:

```
127.0.0.1:8080
```

rather than exposed on the wider network.

A direct HTTP test successfully returned:

```
Sentinel local model working
```

This independently proved:

```
Mac
 ↓
llama.cpp
 ↓
Qwen3 1.7B
 ↓
local HTTP API
```

before Sentinel startup was connected to it.

---

## 23rd August 2026 — Real Provider Wired Into CLI

The CLI startup path was updated to construct the full local reasoning stack.

A single `SentinelSession` instance is shared between the CLI and Reasoning Service.

The resulting startup path became:

```
SentinelSession
      │
      ├── SentinelCLI
      │
      └── ReasoningService
                ↓
         ContextManager
                ↓
          ModelGateway
                ↓
        LlamaCppProvider
```

Tests explicitly verify that live state entered through the CLI reaches the model prompt.

The CLI suite reached:

> **PASS — 20/20 tests**

The complete regression suite reached:

> **PASS — 104/104 tests**

---

## 23rd August 2026 — First Live Model Requests Expose Context-Size Limitation

The first real Sentinel model requests reached Qwen successfully but failed with HTTP 400 responses.

The llama.cpp logs showed:

```
request (8855 tokens) exceeds the available context size (8192 tokens)
```

and later:

```
request (10239 tokens) exceeds the available context size (8192 tokens)
```

The provider, Model Gateway, Reasoning Service, session and retrieval path were all functioning.

The failure was a context-management problem.

The Context Manager limited the number of notes but not their total size.

This demonstrated that:

> **Five notes is not a meaningful context budget if those notes can each be very large.**

Rather than simply increasing the model context window, Sentinel was changed to control its own context.

A hard `max_context_chars` budget was added.

The current default is:

```
12,000 characters
```

The vault files themselves remain untouched.

Only the temporary model-facing note content is truncated when the budget is exhausted.

Three new Context Manager tests verify:

- oversized-note truncation;

- combined context limits;

- invalid budget rejection.


The complete regression suite reached:

> **PASS — 107/107 tests**

The subsequent real model prompt used approximately 2,149 tokens and fit comfortably inside the 8,192-token model context.

---

## 23rd August 2026 — Qwen Reasoning Budget Exposes Empty Visible Response

After the context-size problem was corrected, the complete model request executed successfully but returned no visible Sentinel answer.

The server logs showed exactly:

```
512 generated tokens
```

which matched the provider's `max_tokens=512` allowance.

The earlier direct model test had shown Qwen returning both:

- `content`;

- `reasoning_content`.


The live request had therefore consumed the full generation allowance in model reasoning before producing a visible final response.

For the first Local Fast proving configuration, the server was restarted with:

```
--reasoning off
```

This allowed the small model to spend its response budget on visible operator output.

This is a deployment choice for the current proving model rather than a permanent architectural decision.

A future Local Reasoning tier may deliberately use reasoning budgets.

---

## 23rd August 2026 — First End-to-End Local Sentinel Reasoning Session Succeeds

The full Foundation reasoning path was then exercised successfully.

The live session contained:

```
Target: 10.10.10.10
Objective: web enumeration
Phase: enumeration

Observations:
- 80/tcp open http
- The login page appears to be custom-built
```

The operator asked:

```
Given my current session and the knowledge in my vault, what should I focus on next?
```

Sentinel retrieved:

```
01 - Requirements/Requirements.md
02 - Architecture/Architecture.md
```

and returned a visible locally generated Qwen response.

The successful request used approximately:

```
2,153 prompt tokens
328 generated tokens
```

without truncation.

This verified the complete local path:

```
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

For the first time, Sentinel had become a complete, operator-facing, locally reasoned system rather than a collection of independently verified components.

---

## 23rd August 2026 — First Live Use Clarifies Next Knowledge Problem

The first successful reasoning response also exposed the next practical limitation.

The configured knowledge root was the Project Sentinel documentation directory.

The question concerned web enumeration.

The retrieved notes were therefore Project Sentinel Requirements and Architecture rather than dedicated pentesting methodology.

The model used the supplied context reasonably, but the supplied context was not the operational knowledge the operator ultimately wants.

This distinguishes two questions:

> **Does Sentinel's reasoning pipeline work?**

Yes.

> **Is the current knowledge root useful for real pentesting guidance?**

Not yet meaningfully tested.

The next knowledge milestone is therefore to connect Sentinel to the broader Obsidian vault and begin using real methodology, SOPs, templates and lab documentation.

This should be evaluated through actual use rather than immediately adding more interface polish.

---

## Foundation 0.3 Outcome

**Foundation 0.3 — First Usable Local CLI and Local Reasoning Integration: VERIFIED.**

Current complete regression baseline:

> **PASS — 107/107 automated tests**

Manually verified:

- real terminal CLI;

- real Project Sentinel vault search;

- real Markdown note opening;

- live target/objective/phase state;

- structured observations;

- free-form observations;

- conversational retrieval;

- shared session-aware reasoning;

- hard context budgeting;

- real local `llama.cpp` provider;

- real local Qwen inference;

- source-preserving final response.


The first usable Sentinel remains deliberately limited.

That limitation is now useful: further work can be driven increasingly by real workflow friction rather than hypothetical capability.

---

---

# 24th August 2026 — Session-Aware Retrieval and Deterministic Retrieval Intent

## Summary

Project Sentinel's retrieval pipeline was refined after live CLI testing showed that the local model was sometimes receiving relevant-looking but operationally incorrect vault context.

The Context Manager now uses session state, deterministic ranking, target engagement resolution, and retrieval intent to construct a more appropriate working context before reasoning occurs.

This increment moves responsibility for context isolation away from the model and into Sentinel's deterministic retrieval layer.

## Changes

Implemented:

- session-aware retrieval using the current objective, phase, observations, services, ports, and findings;

- deterministic ranking of candidate notes;

- target engagement resolution for `Machines/<machine>/` notes;

- isolation of unrelated machine engagements;

- deterministic retrieval intents:

    - `ENGAGEMENT`

    - `LAB`

    - `SENTINEL`

    - `GENERAL`

- domain filtering between operational knowledge, lab infrastructure, and Project Sentinel documentation;

- retrieval-boundary enforcement when following linked notes; and

- neutral handling of unclassified root-level notes.


## Live Validation

A representative session was repeatedly tested:

```
Target: 10.10.10.10
Objective: web enumeration
Phase: enumeration

Observations:
- 80/tcp open http
- Login page appears to be custom-built
```

Earlier iterations retrieved inappropriate context from several domains, including:

```
Machines/Jump/
Project Sentinel/
Lab/
```

This caused the model to reason from unrelated machine findings, Sentinel development plans, or lab infrastructure.

Following the retrieval changes, the same class of query produced:

```
Sources:
- Knowledge/Nmap.md
```

This demonstrated substantially cleaner engagement-context isolation.

## Architectural Finding

The latest test exposed an important shift in the current bottleneck.

The primary problem is no longer that Sentinel retrieves knowledge from the wrong domain.

The emerging limitation is that the correct operational knowledge is currently too sparse.

`Knowledge/Nmap.md` can provide useful tool information, but it cannot by itself provide a complete methodology for web enumeration.

Further improvement should therefore focus on the quality and structure of the operational knowledge base rather than continuing to tune retrieval around this single example.

## Vault Cleanup

Several older Obsidian notes had accidentally been created with a duplicated Markdown extension.

Files such as:

```
Knowledge/Nmap.md.md
Machines/Jump/Notes/01 Enumeration.md.md
```

were renamed to their correct `.md` filenames.

The wider vault was checked for remaining `*.md.md` files and explicit `.md.md` references. Neither check returned any results.

## Next Step

The next development increment will design Sentinel's operational knowledge architecture, beginning with:

```
Knowledge/
└── Enumeration/
```

The design should distinguish between:

- methodology;

- tool knowledge; and

- authoritative reference material.


Official upstream documentation and recognised security-testing guidance should be incorporated deliberately rather than copied into the vault without structure.

The aim is for Sentinel's knowledge to explain not only which tool or command might be useful, but why an action is appropriate, what information it should establish, and how the result should influence the next decision.

## Status

**Implemented and live-tested.**

Retrieval is now sufficiently isolated for the project to begin concentrating on structured operational knowledge.

## Automated Validation Record — Corrected 26th August 2026

The 24th August retrieval increment added 30 automated tests across Context Manager behaviour, retrieval ranking, local-provider behaviour and Reasoning Service coordination.

The complete suite was rerun with:

```
python3 -m unittest discover -s tests -v
```

Verified result:

```
Ran 137 tests
OK
```

> **PASS — 137/137 automated tests**

The original 24th August log entry recorded the implementation and live validation but did not record the new regression baseline. The software README also retained the earlier 107-test figure and documented a discovery command that did not explicitly select the `tests` directory. Both omissions were identified during the 26th August documentation review.

This correction preserves 107 tests as the historical Foundation 0.3 baseline while establishing 137 tests as the verified baseline after the session-aware retrieval and deterministic-intent increment.

---

### Web Enumeration Methodology Retrieval Validation — 24th August 2026

Added the first operational web-enumeration methodology to the wider Obsidian knowledge base and repeated the existing Foundation 0.3 live test session.

The Context Manager retrieved only:

- `Knowledge/Enumeration/Web Enumeration/Web Enumeration Methodology.md`


Sentinel then produced session-specific next steps focused on:

- inspecting HTTP behaviour;

- understanding the observed login workflow; and

- identifying application entry points.


The response remained within the active web-enumeration domain and did not introduce unrelated machine findings, Lab knowledge, Project Sentinel documentation, or premature exploitation guidance.

This provides initial live evidence that the combination of deterministic retrieval boundaries and concise operator-oriented methodology can improve local-model reasoning without changing the reasoning pipeline itself.

Some tool recommendations and prioritisation remain imperfect and will be refined through the Tool Knowledge layer.

**Next:** Design the standard Tool Knowledge structure and use Nmap as the first implementation.

---

## Development Logging Principle

Log constraints, discoveries and implementation events when they materially influence Project Sentinel's architecture, capability or development direction.

Routine edits and small implementation details belong in Git history.

The Development Log should preserve enough context to answer:

- what changed;

- why it changed;

- what problem or requirement led to the change;

- what architectural decision resulted;

- how the behaviour was verified;

- what became possible afterwards.


The purpose is to preserve the engineering story rather than create a transcript of every development session.