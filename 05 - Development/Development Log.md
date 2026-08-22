# Development Log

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

Phase 0.2 began with the first structured-state increment. A minimal `Observation` model was introduced with a human-readable description and optional service, port and protocol metadata, and `EngagementState` was updated to represent observations as structured objects.

The model deliberately remains general rather than service-specific so that future observations can represent broader engagement knowledge without requiring network-service metadata. Parsing raw operator or tool output remains outside the state model.

The focused state suite passed **3/3 tests**, including coverage for both service metadata and a description-only observation. The full regression suite also passed **11/11 tests**, but review identified an important transitional detail: Python type hints are not enforced at runtime, so existing planner and runtime tests can still pass raw strings into `add_observation`.

The structured state model is therefore established but not yet integrated end-to-end. The next increment should migrate the planner and its tests from raw text matching to structured observation fields before the CLI input path is changed.

### Structured Planner Migration

The rule-based planner was migrated from raw observation-text matching to structured observation fields.

HTTP enumeration is now proposed when an `Observation` explicitly identifies an HTTP or HTTPS service rather than when arbitrary observation text happens to contain `http`.

A regression test was added to verify that human-readable description text alone does not trigger HTTP enumeration. This establishes an early distinction between descriptive context and structured state intended for machine reasoning.

The planner suite passed **4/4 tests**. Initial full-suite testing exposed three runtime tests that still constructed observations as raw strings. Updating those test fixtures to use the new `Observation` model restored the full suite to **12/12 passing tests** without requiring changes to `runtime.py`.

This confirms that the structured observation model has now reached the planner/runtime boundary successfully. The remaining Phase 0.1 input path still needs to be migrated so that operator input is converted into structured observations before entering `EngagementState`.

### Observation Parser Introduced

A dedicated observation parsing boundary was introduced so raw operator input can be converted into structured `Observation` objects before entering `EngagementState`.

The initial parser remains deliberately narrow. It recognises simple service observations in the form `<port>/<protocol> open <service>` and preserves other non-empty input as a description-only observation rather than discarding it.

This keeps parsing separate from the interface, state model and planner, preserving clear component responsibilities while allowing future parser strategies to evolve independently.

Focused parser tests passed **4/4**, and the full regression suite passed **16/16**.

The next increment is to integrate `main.py` with the parser so operator input follows the complete structured path from input to planner.

### Structured State Increment Completed

The first major Phase 0.2 structured-state increment is now integrated end-to-end.

Raw operator input is parsed into structured `Observation` objects before entering `EngagementState`, and the planner now reasons over structured observation fields rather than raw text matching. Unknown but non-empty observations are preserved as description-only observations rather than being discarded or incorrectly interpreted.

The CLI now handles empty targets and empty observations cleanly, and policy messaging has been made phase-independent.

The full unit test suite passes on the local development environment.

This completes the structured-state portion of Phase 0.2. The next design increment will introduce the capability registry, replacing ad-hoc simulated execution with explicit, bounded capabilities.

Related:

- [[Phase 0 - Agent Runtime Prototype]]
- [[Core Components]]
- [[Development Log]]

---

## 21st August 2026 — Phase 0.2 Capability Registry Design Begins

With the structured-state path integrated end-to-end, Phase 0.2 moved to its second major concern: replacing ad-hoc simulated execution with explicitly registered bounded capabilities.

The initial design separates three responsibilities. A `Capability` provides a stable description of executable behaviour, a `CapabilityRegistry` owns the set of capabilities deliberately available to Sentinel, and the existing Agent Runtime remains responsible for coordinating planning, policy and operator approval. Capability-specific behaviour will remain outside the runtime.

The first registry increment will use structured capability definitions containing metadata and callable handlers rather than either a bare dictionary of functions or a capability inheritance hierarchy. This keeps the implementation small while establishing a stable execution boundary that can later support richer Plugin Manager contracts.

Duplicate registrations will be rejected and unregistered capability names will not resolve. This preserves the principle that a proposed or approved action does not itself create execution authority.

Runtime integration was intentionally deferred until the registry contract had been implemented and tested independently.

### Capability Registry Contract Implemented

A dedicated `capability_registry.py` module now defines the minimal `Capability` contract and `CapabilityRegistry`. The registry rejects duplicate names, refuses to resolve unregistered capabilities and exposes registered callable behaviour through a stable capability definition.

Two bounded simulated capabilities were added in `capabilities.py`: `enumerate_http` and `review_observations`. A default registry builder registers these explicitly without introducing dynamic discovery or a plugin hierarchy.

The focused registry suite passed **4/4 tests**, and the complete regression suite expanded from **16/16 to 20/20 passing tests** without modifying the Agent Runtime. This verified the registry boundary independently before integration.

### Runtime Integration Completed

`SentinelRuntime` now receives a `CapabilityRegistry`, using the default registry when one is not supplied. After policy evaluation and explicit operator approval, the runtime resolves the proposed action through the registry and executes only the matching registered capability.

An approved action that has no registered capability is refused and is not recorded as completed. A dedicated runtime test also verifies that the registered handler is actually invoked, rather than merely confirming that an action name exists.

The focused runtime suite passed **5/5 tests** and the complete regression suite passed **22/22 tests**. Manual CLI verification confirmed both the registered `enumerate_http` and `review_observations` paths.

Review found no need to introduce a capability inheritance hierarchy or structured capability-result object during this increment. The existing contract is sufficient for the current Phase 0.2 objective and leaves those concerns available for later design when execution results, failure handling or richer Plugin Manager contracts require them.

This completes the structured-state and capability-registry objectives of Phase 0.2 at prototype level. Phase 0 itself should now be reviewed against its completion criteria before development moves into the Foundation Release.

Related:

- [[Phase 0 - Agent Runtime Prototype]]
- [[Core Components]]
- [[ADR-003 Permission-Driven Execution]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]


---
## 22nd August 2026 — Foundation 0.1 Model Gateway Boundary Verified

Development of the Foundation Release began by establishing the reasoning-provider boundary independently of any real language model.

A dedicated `model_gateway.py` module now defines structured `ModelRequest` and `ModelResponse` objects, a `ModelProvider` protocol and the initial `ModelGateway`.

The gateway accepts ordinary prompt input, converts it into a structured request and delegates generation through the provider contract. Empty prompts are rejected before reaching the provider.

The boundary was deliberately implemented without connecting a real local or Frontier model and without modifying the existing `RuleBasedPlanner`, `SentinelRuntime`, `PolicyEngine`, approval flow or capability execution path.

A deterministic fake provider was used to verify provider substitution and isolate Sentinel's architecture from model availability or behaviour.

The focused Model Gateway suite passed **3/3 tests**.

The complete regression suite passed **25/25 tests**, preserving the verified Phase 0 baseline while introducing the first Foundation reasoning boundary.

This establishes a provider-independent interface through which Local Fast, Local Reasoning and controlled Frontier providers can later be introduced without giving those providers policy, approval or execution authority.

The next Foundation increment should establish the read-only Vault Adapter and retrieval boundary before retrieved knowledge is combined with model reasoning.

Related:

- [[Foundation Release]]
- [[Architecture]]
- [[Core Components]]
- [[Intelligence Routing and Response Lifecycle]]
- [[ADR-005 Agent Runtime Independent of Reasoning Model]]

---

## Development Logging Principle

Log constraints when they influence a meaningful decision or development direction; do not log every inconvenience.

The Development Log explains **what happened and why it mattered**. Git remains the detailed record of **what changed in the source code**.