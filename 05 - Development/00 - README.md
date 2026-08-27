## Purpose

This section records meaningful events encountered while building Project Sentinel.

It exists to preserve development context that explains how implementation evolved without duplicating the responsibilities of the roadmap, architecture or architectural decision records.

Development notes should answer questions such as:

- What significant implementation work began or changed?
- What constraint or discovery influenced the direction of development?
- What did implementation teach us about the design?
- Did that discovery require a lasting architectural decision, roadmap change or requirement?

Minor implementation activity should remain in Git history rather than being duplicated here.

---

## Documentation Boundaries

- **Vision** explains why Project Sentinel exists.
- **Requirements** define what Sentinel must do.
- **Architecture** defines how Sentinel is structured.
- **Decisions** explain significant lasting architectural choices.
- **Roadmap** defines planned development stages and outcomes.
- **Development** records meaningful events and constraints encountered while building the system.
- **Git** records the detailed history of source-code changes.

A development-log entry should be promoted to the appropriate permanent document when it creates a lasting change to architecture, requirements or roadmap.

---

## Naming

The following naming is used throughout development:

- **Project Sentinel** — the overarching project, including its documentation, software, infrastructure and supporting knowledge.
- **Sentinel** — the application and primary software system being built.
- **Sentinel Agent Runtime** — the control layer responsible for state, planning coordination, policy and approved capability execution.
- **Sentinel source repository** — the software repository containing the implementation of Sentinel. The source repository remains separate from the Obsidian project vault.

Development phases such as Phase 0 describe stages in the evolution of the same Sentinel application; they are not separate applications or permanent repositories.

---

## Current Records

- [[Development Log]]
- [[Phase 0.1 - Minimal Control Loop Test Record]]
- [[Phase 0.2 - Structured State and Capability Registry Test Record]]