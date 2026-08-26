# AI-Assisted Development and Authorship

## Purpose

This note explains how Project Sentinel has been developed and clarifies the respective contributions of OpenAI and me.

The origins, intended purpose and guiding principles of Project Sentinel are documented separately in [[Origin]] and [[Vision]].

I am documenting the development process because I do not want the repositories to imply that I independently designed and wrote every component without assistance.

---

## How the Project Has Been Developed

I have developed Project Sentinel through extensive conversations with ChatGPT using its standard conversational interface.

I provide detailed prompts describing:

- the problems I want to solve;

- how I want Sentinel to fit into my workflow;

- my current technical understanding;

- the constraints the system should respect;

- the behaviour I want to achieve; and

- the areas I need explained.


OpenAI has played a leading role in translating that information into:

- system architecture;

- component boundaries;

- requirements and design documents;

- Architectural Decision Records;

- development plans;

- Python implementation;

- automated tests;

- technical reviews; and

- explanations of the concepts involved.


Substantial parts of Project Sentinel’s architecture, documentation, code and tests are therefore AI-generated or AI-guided.

I am not presenting the project as evidence that I independently authored every design, document or line of code.

---

## My Role

I originated the project and remain responsible for its purpose, direction and use.

My role is to:

- define the problems and intended outcomes;

- provide the practical and technical context;

- establish priorities and constraints;

- question proposals and request explanations;

- decide what is accepted, rejected or changed;

- run and review the implementation;

- test the system in my own environment;

- identify problems through practical use; and

- develop my understanding throughout the process.


OpenAI has led much of the technical design and implementation. I have directed what the project is intended to achieve and retained the final decision over what becomes part of it.

This is a collaborative development process, but our contributions have been different: I have directed what Sentinel should become, while OpenAI has led much of the technical work required to build it.

---

## Exploring AI Beyond a Chatbot

Another reason for developing Project Sentinel this way was that I wanted to understand what could actually be achieved with AI.

I did not want to use ChatGPT only as a question-and-answer chatbot. I wanted to explore whether sustained prompting, detailed context and iterative discussion could help turn a practical idea into a coherent, documented and tested system.

This involved using AI across an extended engineering process rather than for isolated answers:

- discussing an idea over time;

- maintaining architectural consistency;

- breaking development into understandable increments;

- generating and reviewing implementation;

- building regression tests;

- diagnosing problems;

- maintaining documentation alongside code; and

- adapting the design when practical use exposed new requirements.


Part of Project Sentinel’s purpose is therefore experimental.

It explores what a learner can accomplish when AI is treated as a technical development partner rather than simply as a chatbot or a source of disconnected code snippets.

The project is being published openly so that other people can see both what this approach can produce and how the work was actually carried out.

---

## Learning and Understanding

I have used Project Sentinel as a structured learning process.

My aim is not merely to obtain a finished codebase. I want to improve my understanding of Python, testing, software architecture, state management, retrieval, model integration, permissions and the wider computer-science principles behind the system.

I do not claim to understand every component at the same depth. Where OpenAI proposes or generates something unfamiliar, I use the project as an opportunity to ask questions, examine the behaviour and develop that understanding incrementally.

The distinction matters:

> AI assistance can accelerate implementation, but it does not automatically create understanding.

Developing that understanding remains my responsibility.

---

## Development Control and Operational Control

The way Project Sentinel is developed and the way Sentinel is intended to operate are related but distinct.

### Development

During development:

- I define the purpose, requirements and intended outcome;

- OpenAI provides substantial technical leadership and implementation assistance;

- I decide what is adopted;

- I run and review the work; and

- automated tests and practical use help determine whether an increment is accepted.


### Operation

When Sentinel is operating:

- the human operator defines the objective;

- the operator remains responsible for interpreting evidence;

- an AI model may assist or recommend;

- a recommendation does not authorise execution;

- policy and capability controls remain outside the reasoning model; and

- the operator retains authority over actions.


This is what the project principle means:

> **Human-led. AI-assisted. Operator controlled.**

That principle describes Sentinel’s intended operation. It should not be interpreted as concealing the leading role OpenAI has played in developing the project.

---

## Authorship Statement

I originated Project Sentinel, define its purpose and requirements, provide its operating context, determine its direction and remain responsible for its use.

OpenAI, through my conversations with ChatGPT, has led much of the technical design, documentation, implementation and testing.

I am publishing the project as a transparent record of that collaboration and as an exploration of what can be achieved when AI is used as a sustained technical development partner rather than only as a chatbot.

Project Sentinel is not presented as unaided software authorship.