
Project Sentinel should evolve through small, understandable increments using the following development cycle:

---

## Design

Define the problem before writing code. Consider the smallest useful change, its architectural boundaries, alternatives, trade-offs, and relevant lessons from successful AI and agent systems.

## Document

Record meaningful architectural intent before implementation. Documentation should explain decisions and rationale without becoming a diary of trivial code changes.

## Implement

Build the smallest coherent increment required to test the design. Avoid speculative abstractions and unnecessary complexity.

## Test

Verify the behaviour of the increment and protect existing behaviour against regression. Tests should establish not only whether the code works, but whether it behaves according to the intended architectural boundaries.

## Review

Compare the implementation with the original design.

Ask:

- What worked?
- What did testing reveal?
- What felt awkward or unnecessarily complex?
- Did our assumptions hold?
- Does the architecture still make sense?
- What should be recorded from what we learned?

Update the project documentation where the implementation produced meaningful new knowledge.

## Grow

Use what was learned to choose the next smallest useful increment.

The cycle then returns to Design and repeats through Document, Implement, Test, Review and Grow.
