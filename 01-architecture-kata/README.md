# APPLIED ARCHITECTURE · 01/12 — Architecture Kata

- **Area:** Architecture fundamentals
- **Type:** Case Study
- **Status:** Planned
- **Architecture Defense:** Mandatory

## Scenario

Solve a realistic architecture kata without implementing the system. The scenario itself must be selected and documented before analysis begins.

## Objective

Practice translating business context into requirements, architectural drivers, characteristics, constraints, trade-offs, ADRs, and clear communication.

## Required Deliverables

- Business context and stakeholders
- Functional and non-functional requirements
- Constraints and assumptions
- Prioritized architecture characteristics and drivers
- C4 context and container diagrams, plus a deployment diagram
- At least five ADRs
- A roughly ten-minute Architecture Review
- Live Architecture Defense and retrospective

## Validation and Experiments

- No implementation is allowed in this challenge.
- Validate reasoning through reviews, scenario walkthroughs, and decision matrices.

Results do not exist yet. Record hypotheses before execution and observations afterward; never rewrite a hypothesis as if it had been a prediction.

## Architecture Defense

The reviewer persona is **CTO / Principal Architect**. Use [the challenge prompt](defense/architecture-defense-prompt.md) after the preparation checklist is complete.

Key review questions:

- Why does this system need to be distributed?
- Which requirement drove this decision?
- What would happen if we started with a modular monolith?
- Which characteristic has the highest architectural priority?
- What did you deliberately optimize against?
- Which assumption would invalidate your architecture if it proved false?

## Public Content

The [content worksheet](content/linkedin.md) contains possible angles, not a finished post. Publish only when a real decision, experiment, or disagreement provides useful evidence.

## Workspace

| Path | Purpose |
|---|---|
| [docs/](docs/) | Context, requirements, drivers, architecture, and retrospective |
| [diagrams/](diagrams/) | Editable diagram sources and exports |
| [adr/](adr/) | Consequential architecture decisions |
| [security/](security/) | Threats, controls, and residual risk |
| [operations/](operations/) | Observability, deployment, recovery, and runbooks |
| [cost/](cost/) | Assumptions, demand model, estimates, and sensitivity |
| [experiments/](experiments/) | Hypotheses, methods, raw observations, and results |
| [implementation/](implementation/) | Code or configuration where implementation is in scope |
| [defense/](defense/) | Live review prompt, notes, and retrospective |
| [content/](content/) | Evidence-gated public content ideas |

## Definition of Done

Use the [repository-wide Definition of Done](../README.md#general-definition-of-done) plus the deliverables above. The status remains **Planned** until work begins.
