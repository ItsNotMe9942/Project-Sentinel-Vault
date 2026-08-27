## Status

Accepted

---

## Context

Project Sentinel is intended to operate effectively without unrestricted internet access while still following current, professional penetration-testing methodology and consulting detailed technical references.

Authoritative bodies and projects such as OWASP publish reference material that is too extensive to duplicate manually into curated Obsidian notes. High-value specialist research, technical write-ups and community articles may also contain useful techniques that are worth retaining for offline consultation, but they do not carry the same authority as primary documentation.

Treating all downloaded material as durable Sentinel knowledge would pollute the human-curated vault, blur the distinction between learned knowledge and external claims, increase duplication and make source quality difficult to assess. Relying only on model training data or live web access would weaken provenance, offline capability and reproducibility.

Sentinel therefore requires a distinct information domain for externally authored reference material.

---

## Decision

Project Sentinel shall maintain a **local Reference Corpus** that is separate from curated Knowledge, Memory and Evidence.

The Reference Corpus may contain comprehensive approved authoritative material where broad local coverage is valuable, and selectively retained high-value specialist or community research.

Reference material shall remain attributable to its source. Ingestion and indexing should preserve sufficient provenance to identify, where available:

- title and source;
- author or publishing organisation;
- source type or authority class;
- original location;
- version or publication date;
- retrieval date;
- content hash or equivalent integrity identifier;
- lifecycle state such as current, stale, superseded or archived.

Retrieval shall be **provenance-aware**. Retrieved passages must not become anonymous context: the Context Manager and reasoning layer should be able to distinguish authoritative documentation, community research, curated Sentinel knowledge, episodic memory and target evidence.

The human-curated Obsidian vault shall not be used as the bulk storage location for the Reference Corpus. The corpus, indexes, embeddings and cached source material should live in Sentinel-managed data storage, while durable human-quality knowledge remains in the vault.

Saving or retrieving a reference does not make its claims accepted Sentinel knowledge. Reusable conclusions derived from reference material may become Knowledge Candidates and may be promoted only through the normal provenance, evidence and operator-governed knowledge lifecycle.

Sentinel may later support controlled retrieval or refresh of approved external sources. This capability shall be distinct from general LLM web access and shall not grant reasoning models unrestricted internet access.

---

## Rationale

This separation allows Sentinel to maintain a large offline technical library without turning the curated knowledge base into a document mirror.

It provides:

- comprehensive offline access to approved authoritative references;
- selective retention of valuable specialist research;
- clear separation between external reference, Sentinel knowledge, memory and target evidence;
- source-aware reasoning and citations;
- versioning and freshness controls;
- reproducibility of the material used during an assessment or learning session;
- a path for useful external material to inform, but not silently become, durable knowledge;
- future controlled updating without requiring autonomous web browsing.

---

## Consequences

Positive outcomes include:

- the Obsidian vault remains concise and human-maintainable;
- large documentation sets can be indexed without manual note organisation;
- Sentinel can reason about source authority and freshness rather than treating all retrieved text equally;
- offline operation remains useful even for extensive methodology and technical documentation;
- historical reasoning can retain the version and source material that informed it.

Trade-offs include:

- Sentinel requires corpus ingestion, indexing and lifecycle management;
- duplicate and superseded material must be detected or deprioritised;
- retrieval quality must account for provenance, authority and freshness as well as semantic relevance;
- storage requirements may grow substantially;
- controlled source refresh introduces a separate network-facing capability that must be governed by policy.

These trade-offs are acceptable because the Reference Corpus is machine-managed rather than manually curated and because provenance is necessary for trustworthy retrieval.

---

## Alternatives Considered

### Store All References in Obsidian

Rejected because comprehensive documentation mirrors and saved articles would overwhelm the human-curated knowledge base, create duplication and make the vault harder to maintain.

### Rely on Model Training Knowledge

Rejected because model memory does not provide reliable provenance, version control or guaranteed coverage and may be stale.

### Retrieve Everything Live from the Internet

Rejected as the default because it would undermine offline operation, reproducibility and Sentinel's controlled-network-access principles.

### Store Only Authoritative Documentation

Rejected as too restrictive because carefully selected specialist and community research can contain valuable practical techniques not yet represented in primary documentation. Such material is permitted but must retain a lower or distinct authority classification.

---

## Related Documents

- [[Architecture]]
- [[Core Components]]
- [[Long-Term Memory and Identity]]
- [[Intelligence Routing and Response Lifecycle]]
- [[ADR-001 — Knowledge First]]
- [[ADR-002 — Local First]]
- [[ADR-003 — Permission-Driven Execution]]
- [[ADR-006 — Tiered Intelligence and Controlled Frontier Escalation]]

Related requirements include `REQ-KNW-01`, `REQ-KNW-02`, `REQ-KNW-04` through `REQ-KNW-08` and `REQ-DOC-06`.

---

## Principle

> **Reference broadly. Preserve provenance. Promote knowledge deliberately.**