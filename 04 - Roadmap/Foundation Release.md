## Status

**In progress**

The Foundation Release is the first useful AI-integrated stage of Sentinel. It follows the completed [[Phase 0 - Agent Runtime Prototype]], which established the control architecture independently of any language model.

Foundation is a development milestone, not a semantic software version.

---

## Purpose

Foundation connects local reasoning, bounded knowledge retrieval and operator-facing session state to the Phase 0 runtime without transferring control to the model.

Its objective is not to deliver every planned Sentinel capability. It should establish a dependable local text workflow that can support real learning and authorised assessment sessions while preserving this rule:

> **Models may reason and propose. Sentinel controls whether anything happens.**

---

## Foundation Scope

Foundation should provide:

- a provider-independent model boundary;
- a real local reasoning provider;
- a usable local text interface;
- structured Sentinel-owned session state;
- controlled read-only retrieval from the Obsidian knowledge environment;
- deterministic target and knowledge-domain isolation;
- bounded, provenance-preserving model context;
- session-aware local reasoning;
- local session persistence and resumption; and
- continued separation between reasoning and execution authority.

Detailed component and data flow descriptions belong in [[Architecture]], [[Core Components]] and [[Session Model]].

---

## Delivered Increments

|Increment|Verified|Outcome|Regression baseline|
|---|---|---|---|
|Foundation 0.1 — Model Gateway Boundary|22nd August 2026|Established replaceable provider contracts without altering the Phase 0 control path|25/25|
|Foundation 0.2 — Vault Retrieval and Context Pipeline|23rd August 2026|Added read-only vault access, bounded context and retrieval-to-reasoning coordination|61/61|
|Foundation 0.3 — Usable Local CLI and Local Reasoning|23rd August 2026|Connected live session state, the CLI, `llama.cpp` and the first real local model|107/107|
|Foundation 0.3 — Retrieval Refinement|24th August 2026|Added session-aware retrieval, target isolation, deterministic intent and ranking|137/137 verified on 26th August 2026|

### Foundation 0.1 — Model Gateway Boundary

Foundation began by introducing `ModelRequest`, `ModelResponse`, `ModelProvider` and `ModelGateway`. Fake-provider tests proved that reasoning engines could be substituted without changing planning, policy, approval or capabilities.

### Foundation 0.2 — Vault Retrieval and Context Pipeline

The next increment introduced the read-only Vault Adapter, Context Manager, bounded working context and Reasoning Service. Source paths and Obsidian links were preserved, while the model remained unable to access the vault directly.

Live testing showed that note count alone did not reliably bound prompt size, so the Context Manager also gained a deterministic character budget. The exact budget is an implementation setting rather than a permanent architectural rule.

### Foundation 0.3 — Usable Local CLI and Local Reasoning

Foundation 0.3 connected `SentinelSession`, the local CLI, `LlamaCppProvider`, `llama.cpp` and Qwen3 1.7B Q4_K_M into one usable workflow.

The operator could set session state, record observations, search or open Obsidian notes and ask a local model for guidance grounded in both the active session and selected knowledge. Explicit commands remained deterministic, while ordinary language entered the reasoning path.

The Qwen model is a proving model, not a permanent selection.

### Retrieval Refinement

Early live use showed that topically related notes could still belong to the wrong target or knowledge domain. Findings from an unrelated machine, laboratory notes and Project Sentinel documentation could enter operational reasoning simply because they shared useful terms.

The Context Manager was therefore extended to:

- use session terms during engagement retrieval;
- distinguish engagement, laboratory, Project Sentinel and general intent;
- isolate machine-specific knowledge by target;
- rank eligible notes deterministically; and
- apply the same boundaries when following links.

This changed retrieval from a relevance problem alone into an explicit trust-boundary responsibility.

---

## Current Foundation State

Implemented and verified:

- provider-independent model access;
- local inference through `llama.cpp`;
- a usable local CLI;
- structured live session state;
- read-only wider-vault retrieval;
- session-aware context selection;
- target and domain isolation;
- deterministic ranking and context budgeting;
- source-path visibility; and
- preservation of the Phase 0 execution boundary.

The current complete regression baseline is:

> **PASS — 137/137 automated tests**

Live testing has also demonstrated local model inference, wider-vault retrieval, session-aware guidance and isolation of unrelated engagement, laboratory and Project Sentinel knowledge.

The principal Foundation requirement still outstanding is:

> **Persistent local session continuity**

`SentinelSession` currently exists only in memory. Closing the CLI loses the live session, so Foundation cannot be declared complete until session saving and resumption have been designed, implemented and verified.

---

## Operational Knowledge

Retrieval can now select the appropriate knowledge domain more reliably, but good retrieval cannot compensate for missing or poorly structured methodology.

The first web-enumeration methodology note was added and successfully retrieved during live validation on 24th August 2026. Sentinel produced session-specific guidance without introducing unrelated machine, laboratory or project material. This provided initial evidence that concise operator-curated methodology can improve the output of a small local model without changing the reasoning pipeline.

Operational knowledge remains limited. Its structure should distinguish:

- **Methodology:** how and why an investigation should proceed;
- **Tool knowledge:** what a tool can establish and how it supports the methodology; and
- **Authoritative references:** official or recognised material that supports curated knowledge.

The immediate knowledge task is to define the standard Tool Knowledge structure and use Nmap as the first implementation. This work intentionally precedes session persistence because practical use has exposed knowledge quality as the current workflow limitation.

Controlled internet research may later help discover updated references and methodology, but it is not required to complete Foundation.

---

## Completion Criteria

Foundation is complete when Sentinel can demonstrate the following as one coherent local workflow:

- accept operator interaction through the local CLI;
- maintain structured live session state;
- retrieve bounded knowledge from the configured Obsidian environment;
- distinguish major retrieval domains;
- isolate unrelated engagement knowledge;
- construct bounded, provenance-preserving model context;
- reason through a replaceable local provider;
- preserve the Phase 0 separation between reasoning and execution;
- use operational methodology in a representative live workflow;
- persist a session locally;
- restore or resume a persisted session;
- pass the final complete regression suite; and
- pass a representative end-to-end Foundation completion review.

The existing 137-test baseline is current evidence, but the final regression and manual review must be repeated after persistence is implemented.

---

## Deferred Beyond Foundation

The following are not required to close this milestone:

- mature evidence, audit and progressive write-up workflows;
- mature long-term memory, learned preferences and identity continuity;
- unrestricted or general-purpose tool execution;
- Kali Agent and broader laboratory integration;
- vault writing beyond explicitly designed capabilities;
- voice interaction and dictated reasoning capture;
- workspace or display orchestration;
- controlled external research;
- Frontier integration; and
- broad autonomous operation or exploitation.

These capabilities may build on Foundation, but none should redefine its local, operator-controlled core.

---

## Development Order

Completed development established the Model Gateway, retrieval pipeline, usable local CLI and refined retrieval boundaries.

The remaining order is:

1. Continue the operational knowledge architecture, beginning with the Nmap Tool Knowledge structure.
2. Implement local session persistence and resumption.
3. Rerun the full automated suite and a representative manual workflow.
4. Conduct the Foundation completion review.

---

## Preserved Constraints

Throughout Foundation:

- Sentinel owns authoritative state.
- Models receive only selected context.
- The Context Manager controls retrieval boundaries.
- Unrelated engagements and knowledge domains remain isolated.
- Models may recommend but cannot authorise execution.
- Policy, operator approval and registered capabilities govern actions.
- Durable knowledge remains operator controlled and provenance aware.
- Optional component failure must degrade capability safely.

---

## Related Documents

- [[Phase 0 - Agent Runtime Prototype]]
- [[Architecture]]
- [[Core Components]]
- [[Session Model]]
- [[Requirements]]
- [[Development Log]]

## Requirements Traceability

Foundation principally advances `REQ-SES-01` through `REQ-SES-06`, `REQ-SES-09`, `REQ-KNW-01` through `REQ-KNW-04`, `REQ-CTL-01` through `REQ-CTL-03`, `REQ-CTL-07` through `REQ-CTL-09` and `REQ-EXT-01` through `REQ-EXT-04`.

The remaining blocking requirement is the persistence and resumption portion of `REQ-SES-04`. Documentation, evidence, voice, external research, laboratory integration and Frontier requirements remain beyond the Foundation completion boundary unless explicitly listed in its completion criteria.