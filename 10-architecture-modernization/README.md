# APPLIED ARCHITECTURE · 10/12 — Architecture Modernization

- **Area:** Modernization
- **Type:** Case Study
- **Status:** Planned
- **Architecture Defense:** Mandatory

## Scenario

A ten-year-old monolith serves 500,000 users, has a large relational database and twenty developers, deploys every two weeks, and has rising maintenance cost. Leadership asks for microservices.

## Objective

Compare doing nothing, improving the monolith, adopting a modular monolith, and moving toward microservices based on business value and migration risk.

## Required Deliverables

- Current-state and problem analysis
- Business and architectural drivers
- Option comparison
- Target and transition architecture
- Incremental migration roadmap
- Risk register, cost analysis, and ADRs
- Live Architecture Defense

## Validation and Experiments

- Validate the claimed maintenance and delivery bottlenecks with evidence.
- Test risky migration mechanisms with bounded spikes where useful.
- Identify leading indicators for value during transition.

Results do not exist yet. Record hypotheses before execution and observations afterward; never rewrite a hypothesis as if it had been a prediction.

## Architecture Defense

The reviewer persona is **CTO / VP of Engineering**. Use [the challenge prompt](defense/architecture-defense-prompt.md) after the preparation checklist is complete.

Key review questions:

- What business problem does this migration solve?
- What happens if we do nothing?
- How long until we see value?
- Why not improve the monolith?
- How many teams do we actually have?
- Who will own each service?
- How do we roll back this strategy?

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
