
## Purpose

This note provides a transparent account of how Project Sentinel has been developed and distinguishes my contribution from OpenAI's.

Project Sentinel is not presented as a project that I independently designed and implemented without assistance. Substantial parts of its architecture, documentation, Python code and automated tests are AI-generated or AI-guided.

The project's personal origins are described in [[Origin]], while its intended purpose and principles are defined in [[Vision]].

---

## Development Method

I have developed Project Sentinel through sustained conversations with ChatGPT rather than through isolated requests for code. I describe the workflow problems I want to solve, the intended behaviour, my practical environment, my current understanding and the boundaries the system should respect.

OpenAI has played a leading role in translating that direction into:

- requirements and architectural designs;
- component boundaries and Architectural Decision Records;
- development plans and implementation increments;
- Python code and automated tests;
- technical reviews and fault diagnosis; and
- explanations of unfamiliar concepts.

The work is iterative. Proposals are discussed, implemented in small increments, tested and revised when practical use exposes a problem or a new requirement. Documentation is maintained alongside the implementation so that the reasoning behind the system is preserved.

Part of Project Sentinel's purpose is to explore what a learner can build when AI is used as a sustained technical development partner rather than only as a chatbot or a source of disconnected code snippets.

---

## Contributions and Responsibility

|Area|My contribution|OpenAI's contribution|
|---|---|---|
|Purpose and direction|I originated the project, define the problems it should solve and determine its priorities and boundaries.|OpenAI helps translate that direction into technical requirements and development plans.|
|Architecture and implementation|I provide practical context, question proposals and decide what is accepted or changed.|OpenAI leads much of the architecture, component design, Python implementation and test generation.|
|Verification|I run the software and tests in my environment, report failures and assess whether the behaviour is useful.|OpenAI helps design tests, interpret results, diagnose failures and propose corrections.|
|Learning|I ask for explanations, examine the behaviour and develop my understanding through use.|OpenAI explains relevant Python, testing, architecture and computer-science concepts.|
|Final responsibility|I decide what becomes part of the project and remain responsible for its use.|OpenAI provides technical assistance but does not own the project or its operational decisions.|

Our contributions are collaborative but different. I direct what Sentinel should become and provide the practical judgement that shapes it; OpenAI leads much of the technical work required to build it.

---

## Learning and Understanding

I use Project Sentinel as a structured learning process. My aim is not merely to obtain a finished codebase, but to improve my understanding of Python, testing, software architecture, state management, retrieval, model integration and permission-driven systems.

I do not claim to understand every component at the same depth. AI assistance can accelerate implementation, but it does not automatically create understanding. Developing that understanding remains my responsibility, and the project is built in small increments so I can examine and test how it works.

---

## Development and Operational Control

Project Sentinel is **AI-led in development**. OpenAI provides substantial technical leadership, while I establish the purpose, context, priorities and constraints and decide what is adopted.

Sentinel is **human-controlled in operation**. The operator defines the objective, interprets evidence and retains authority over actions. A model may assist or recommend, but a recommendation does not authorise execution. Policy, approval and executable capabilities remain outside the reasoning model.

These statements describe different responsibilities and are not contradictory.

---

## Authorship Statement

I originated Project Sentinel and remain responsible for its purpose, direction, acceptance and use. OpenAI, through my conversations with ChatGPT, has led much of the technical design, documentation, implementation and testing.

I am publishing the project as a transparent record of that collaboration and as an exploration of AI-supported learning and engineering. It is not presented as unaided software authorship.
