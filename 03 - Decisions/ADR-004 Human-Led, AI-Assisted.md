## Status

Accepted

---

## Context

Project Sentinel is intended to support authorised penetration testing, cybersecurity learning and home laboratory operations.

As the capabilities of reasoning engines continue to improve, there is an increasing temptation to automate larger parts of technical workflows.

Whilst automation can improve efficiency, excessive automation risks reducing operator understanding, weakening methodology and encouraging over-reliance on AI-generated conclusions.

Project Sentinel is intended to develop the operator rather than replace them.

---

## Decision

Project Sentinel adopts a **Human-Led, AI-Assisted** operating model.

The operator remains responsible for all objectives, decisions and actions.

The reasoning engine exists to assist the operator by providing guidance, retrieving relevant knowledge, identifying alternative approaches, challenging assumptions and reducing unnecessary cognitive load.

Project Sentinel is not intended to replace professional judgement or practical experience.

---

## Rationale

The long-term objective of Project Sentinel is not simply to complete technical tasks.

Its primary objective is to help the operator become a more capable penetration tester.

By keeping the operator at the centre of every workflow, the system reinforces learning, encourages critical thinking and develops sound methodology.

The reasoning engine should act as a knowledgeable assistant, coach and reviewer rather than an autonomous decision-maker.

---

## Consequences

Positive outcomes include:

- continuous development of operator knowledge and experience;
    
- improved methodology;
    
- stronger critical thinking;
    
- reduced cognitive load without reducing understanding;
    
- improved documentation and reflection;
    
- greater confidence in technical decisions.
    

Trade-offs include:

- some workflows may require more operator interaction;
    
- certain tasks may take longer than fully automated alternatives;
    
- greater responsibility remains with the operator.
    

These trade-offs are considered acceptable because learning and professional development are primary objectives of Project Sentinel.

---

## Alternatives Considered

### Autonomous Operation

Allow Project Sentinel to perform significant assessment activities independently.

Rejected because:

- operator understanding may decrease;
    
- methodology becomes less transparent;
    
- errors become more difficult to identify and challenge;
    
- the operator becomes increasingly dependent upon automation.
    

Automation should support the operator rather than replace them.

---

## Related Documents

- [[Vision]]
    
- [[Requirements]]
    
- [[Architecture]]
    
- [[Core Components]]
    
- [[ADR-001 Knowledge First]]
    
- [[ADR-002 Local First]]
    

---

## Principle

> **The objective is not to replace the operator. The objective is to develop them.**