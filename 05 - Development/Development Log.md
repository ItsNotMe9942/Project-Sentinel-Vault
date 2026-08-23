
This log records meaningful events, constraints and discoveries encountered while building Project Sentinel.

It is intentionally selective. Routine code changes belong in Git history; this document records context that may still help explain the project's evolution months or years later.

---

## 15th August 2026 — Phase 0 Development Begins

Development of the dedicated Sentinel hardware platform remains deferred because of current component cost and availability, particularly memory.

Rather than allow hardware availability to block the project, development begins with the hardware-independent control components of Sentinel.

This creates **Phase 0 — Agent Runtime Prototype**, beginning with **Phase 0.1 — Minimal Control Loop**.

Phase 0.1 validates the basic control path using deterministic and simulated components:

- engagement state;
- proposed actions;
- deterministic planning;
- policy evaluation;
- explicit operator approval;
- simulated capability execution;
- state updates;
- basic automated policy tests.

The hardware constraint did not become a permanent architectural requirement. Instead, it reinforced a more durable architectural principle: the Sentinel Agent Runtime should remain independent of the reasoning model and dedicated hardware platform so that control behaviour can be developed and tested separately.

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

The initial policy suite passed **2/2 tests**. Manual verification also demonstrated the approved-action path, operator-decline path and denial of a scoped action when no target is identified.

The prototype therefore satisfied the eight Phase 0.1 success criteria at prototype level. Phase 0 remained in progress, with Phase 0.2 intended to continue the move toward structured state and explicitly registered bounded capabilities.

Testing also exposed a prototype limitation: the deterministic planner derived its HTTP recommendation from raw observation text without consulting completed actions, allowing repeated runtime steps to recommend `enumerate_http` after that action had already been recorded.

Detailed test evidence is recorded in [[Phase 0.1 - Minimal Control Loop Test Record]].

Related:

- [[Phase 0 - Agent Runtime Prototype]]
- [[Core Components]]
- [[ADR-003 Permission-Driven Execution]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]

---

## 17th August 2026 — Phase 0.1 Planner Fix and Test Baseline Expanded

The repeated `enumerate_http` recommendation identified during the initial Phase 0.1 verification was reproduced, corrected and regression-tested.

`RuleBasedPlanner` now consults `actions_completed` before proposing `enumerate_http`. Once HTTP enumeration has been recorded, the planner falls back to `review_observations` rather than recommending the same action again.

Automated coverage was expanded from the initial **2/2 policy tests** to **10/10 passing tests** across planner, policy, runtime and engagement-state behaviour.

The expanded suite now verifies:

- HTTP observations produce an `enumerate_http` recommendation;
- completed HTTP enumeration is not recommended repeatedly;
- non-HTTP observations fall back to `review_observations`;
- actions requiring scope are denied when no target is identified;
- offensive actions require operator approval;
- approved runtime actions are recorded;
- declined runtime actions are not recorded;
- policy-denied actions do not prompt for approval or mutate completed actions;
- observations are recorded in engagement state;
- completed actions are recorded in engagement state.

The approval, decline and no-target denial paths were also re-exercised manually through the CLI.

This establishes a stronger Phase 0.1 regression baseline before Phase 0.2 begins. The planner remains intentionally simple and rule-based; richer relationships between observations, findings, evidence and completed actions remain Phase 0.2 work.

Detailed test evidence is recorded in [[Phase 0.1 - Minimal Control Loop Test Record]].

Related:

- [[Phase 0 - Agent Runtime Prototype]]
- [[Core Components]]
- [[ADR-003 Permission-Driven Execution]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]

---

## 20th August 2026 — Phase 0.2 Structured Observation Model Begins

Phase 0.2 began with the first structured-state increment.

A minimal `Observation` model was introduced with a human-readable description and optional service, port and protocol metadata, and `EngagementState` was updated to represent observations as structured objects.

The model deliberately remains general rather than service-specific so that future observations can represent broader engagement knowledge without requiring network-service metadata.

Parsing raw operator or tool output remains outside the state model.

The focused state suite passed **3/3 tests**, including coverage for both service metadata and a description-only observation.

The full regression suite also passed **11/11 tests**, but review identified an important transitional detail: Python type hints are not enforced at runtime, so existing planner and runtime tests could still pass raw strings into `add_observation`.

The structured state model was therefore established but not yet integrated end-to-end.

The next increment was to migrate the planner and its tests from raw text matching to structured observation fields before changing the CLI input path.

### Structured Planner Migration

The rule-based planner was migrated from raw observation-text matching to structured observation fields.

HTTP enumeration is now proposed when an `Observation` explicitly identifies an HTTP or HTTPS service rather than when arbitrary observation text happens to contain `http`.

A regression test was added to verify that human-readable description text alone does not trigger HTTP enumeration.

This establishes an early distinction between descriptive context and structured state intended for machine reasoning.

The planner suite passed **4/4 tests**.

Initial full-suite testing exposed three runtime tests that still constructed observations as raw strings. Updating those test fixtures to use the new `Observation` model restored the full suite to **12/12 passing tests** without requiring changes to `runtime.py`.

This confirmed that the structured observation model had reached the planner/runtime boundary successfully.

The remaining Phase 0.1 input path still needed to be migrated so that operator input was converted into structured observations before entering `EngagementState`.

### Observation Parser Introduced

A dedicated observation parsing boundary was introduced so raw operator input could be converted into structured `Observation` objects before entering `EngagementState`.

The initial parser remained deliberately narrow.

It recognises simple service observations in the form `<port>/<protocol> open <service>` and preserves other non-empty input as a description-only observation rather than discarding it.

This keeps parsing separate from the interface, state model and planner, preserving clear component responsibilities while allowing future parser strategies to evolve independently.

Focused parser tests passed **4/4**, and the full regression suite passed **16/16**.

The next increment was to integrate `main.py` with the parser so operator input followed the complete structured path from input to planner.

### Structured State Increment Completed

The first major Phase 0.2 structured-state increment was then integrated end-to-end.

Raw operator input is parsed into structured `Observation` objects before entering `EngagementState`, and the planner reasons over structured observation fields rather than raw text matching.

Unknown but non-empty observations are preserved as description-only observations rather than being discarded or incorrectly interpreted.

The CLI handles empty targets and empty observations cleanly, and policy messaging was made phase-independent.

The full unit test suite passed on the local development environment.

This completed the structured-state portion of Phase 0.2.

The next design increment was the capability registry, replacing ad-hoc simulated execution with explicit, bounded capabilities.

Related:

- [[Phase 0 - Agent Runtime Prototype]]
- [[Core Components]]

---

## 21st August 2026 — Phase 0.2 Capability Registry and Phase 0 Completion

With the structured-state path integrated end-to-end, Phase 0.2 moved to its second major concern: replacing ad-hoc simulated execution with explicitly registered bounded capabilities.

The design separates three responsibilities.

A `Capability` provides a stable description of executable behaviour.

A `CapabilityRegistry` owns the set of capabilities deliberately available to Sentinel.

The existing Agent Runtime remains responsible for coordinating planning, policy and operator approval.

Capability-specific behaviour remains outside the runtime.

The registry uses structured capability definitions containing metadata and callable handlers rather than either a bare dictionary of functions or a capability inheritance hierarchy.

Duplicate registrations are rejected and unregistered capability names do not resolve.

This preserves the principle that a proposed or approved action does not itself create executable authority.

The runtime was then integrated with the registry.

Approved actions execute only when a corresponding registered capability exists.

Unavailable capabilities are not executed and are not recorded as completed.

The capability registry is injected into the runtime, preserving isolated testing and avoiding hidden global capability state.

Phase 0.2 concluded with a complete **22/22 automated regression baseline** and successful manual verification of the primary execution paths.

A formal Phase 0 completion review confirmed that the prototype satisfies the intended Phase 0 control architecture.

**Phase 0 — Agent Runtime Prototype was therefore declared complete at prototype level.**

The most important invariant established during Phase 0 remains:

> **Planning does not create execution authority.**

Related:

- [[Phase 0 - Agent Runtime Prototype]]
- [[Core Components]]
- [[ADR-003 Permission-Driven Execution]]
- [[ADR-004 Human-Led, AI-Assisted]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]

---

## 22nd August 2026 — Foundation 0.1 Model Gateway Boundary Verified

Development moved from the completed Phase 0 prototype into the **Foundation Release**.

The first Foundation increment deliberately avoided connecting a real language model.

Instead, **Foundation 0.1 — Model Gateway Boundary** established the provider-independent contract through which reasoning engines can communicate with Sentinel.

The implementation introduced:

- `ModelRequest`;
- `ModelResponse`;
- a `ModelProvider` protocol;
- `ModelGateway`;
- fake-provider substitution for deterministic testing;
- empty-prompt validation at the gateway boundary.

This allows future Local Fast, Local Reasoning and controlled Frontier implementations to be exchanged without transferring state, policy or execution responsibility into a model-specific integration.

The existing Phase 0 runtime remained unchanged.

Focused Model Gateway testing passed:

> **PASS — 3/3 automated tests**

The complete regression suite passed:

> **PASS — 25/25 automated tests**

This verified the first Foundation reasoning boundary without requiring a real reasoning engine.

Related:

- [[Foundation Release]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]
- [[ADR-006 Tiered Intelligence and Controlled Frontier Escalation]]

---

## 23rd August 2026 — Foundation 0.2 Vault Retrieval Boundary Established

Foundation development moved next to the knowledge side of the architecture.

The objective was to give Sentinel controlled read-only access to the operator's Obsidian knowledge base without giving a reasoning model direct filesystem access.

A `VaultAdapter` was introduced as the explicit boundary between Sentinel and the configured vault.

The adapter was developed and verified independently before being connected to reasoning.

It now supports:

- safe reading of Markdown notes;
- nested notes;
- rejection of paths outside the configured vault;
- recursive Markdown search;
- case-insensitive matching;
- note-path and content matching;
- multiple search results;
- empty-query rejection;
- basic Obsidian wikilink resolution;
- explicit path wikilinks;
- alias and heading normalisation at note level;
- ambiguity rejection;
- wikilink extraction;
- duplicate-link removal.

A significant design clarification was made during this work.

The Obsidian vault is intended to become Sentinel's broader knowledge base rather than a Project Sentinel-only datastore.

Project Sentinel documentation may exist within the vault alongside lab infrastructure, penetration-testing knowledge, SOPs, previous engagements and other operator knowledge.

The Sentinel software itself remains outside the vault.

Focused Vault Adapter testing reached:

> **PASS — 19/19 automated tests**

The adapter remains deliberately read-only at this stage.

It retrieves knowledge but does not decide what knowledge should enter a reasoning context.

Related:

- [[Foundation Release]]
- [[ADR-001 Knowledge First]]
- [[ADR-002 Local First]]
- [[ADR-007 Local Reference Corpus and Provenance-Aware Retrieval]]

---

## 23rd August 2026 — Foundation 0.2 Context Manager Established

With vault retrieval working independently, a `ContextManager` was introduced to separate **retrieval** from **context selection**.

This boundary answers a different question from the Vault Adapter.

The Vault Adapter determines how Sentinel safely retrieves knowledge.

The Context Manager determines which retrieved knowledge is allowed into the current working context.

The first implementation deliberately remains bounded.

It:

- accepts an intentional query;
- retrieves matching vault notes;
- preserves source paths;
- follows one level of explicit wikilinks;
- avoids duplicate notes;
- records missing or ambiguous links as unresolved;
- enforces a configurable maximum number of notes;
- does not recursively crawl the wider vault.

This avoids an early design in which one relevant note could cause uncontrolled expansion through large portions of the knowledge base.

The limit is currently note-based rather than token-based.

That is an implementation choice rather than a permanent architectural requirement.

Future Context Manager strategies may use token budgets, relevance scoring, semantic retrieval, current engagement state or other signals while preserving the same responsibility boundary.

Focused Context Manager testing passed:

> **PASS — 10/10 automated tests**

Related:

- [[Foundation Release]]
- [[Architecture]]
- [[Core Components]]
- [[ADR-001 Knowledge First]]

---

## 23rd August 2026 — Foundation 0.2 Retrieval-to-Reasoning Pipeline Verified

A `ReasoningService` was introduced to connect the Context Manager to the previously verified Model Gateway.

This completes the first end-to-end retrieval-to-reasoning boundary.

The Reasoning Service:

- accepts the operator query;
- requests bounded working context;
- preserves the query;
- includes retrieved note content;
- includes source paths;
- exposes unresolved vault relationships;
- constructs a model-facing prompt;
- passes that prompt through the Model Gateway;
- returns both the working context and the provider response.

This keeps model-facing formatting outside the Vault Adapter and Context Manager while preventing the Model Gateway from becoming responsible for knowledge retrieval.

The resulting architecture is:

```text
Operator Query
      |
      v
Context Manager
      |
      v
Vault Adapter
      |
      v
Bounded Working Context
      |
      v
Reasoning Service
      |
      v
Model Gateway
      |
      v
Model Provider