
Project Sentinel is an AI-led engineering project to create a local-first, operator-controlled assistant for authorised penetration testing and cybersecurity learning.

Sentinel should reduce cognitive overhead without removing the effort required to understand the work. It should maintain context, surface relevant methodology, challenge tunnel vision and support documentation while an assessment is happening.

Its guiding principle is:

> **Reduce cognitive load. Preserve cognitive effort.**

Sentinel is not an autonomous penetration tester, an exploitation engine or a replacement for professional judgement. It should act as an assistant, coach and workflow partner while decisions and authority remain with the operator.

---

## Principles

- **Operator controlled:** AI may analyse, explain and recommend, but the operator interprets evidence and decides what happens.
- **Local first:** Core operation should remain on operator-controlled hardware wherever practical. Local models are preferred and may be sufficient; Frontier reasoning is optional and explicitly authorised.
- **Methodology focused:** Sentinel should reinforce sound investigation, expose gaps and support learning rather than provide shortcuts that weaken understanding.
- **Knowledge centred:** Curated methodology, Standard Operating Procedures and provenance-preserving references should remain durable and independent of any model.
- **Documentation integrated:** Observations, reasoning, evidence and decisions should be captured during the work rather than reconstructed afterwards.
- **Safe and modular:** Reasoning, state, policy and execution should remain separate so models, tools and hardware can change without transferring authority to them.

---

## Definition of Success

Project Sentinel succeeds if it helps the operator become a more thoughtful, disciplined and capable penetration tester.

Success is measured through improved methodology, stronger documentation, better continuity, reduced workflow friction and increased understanding—not through model size, novelty or the amount of work automated.

The capabilities required to realise this vision are defined in [[Requirements]], and their implementation is described in [[Architecture]].
