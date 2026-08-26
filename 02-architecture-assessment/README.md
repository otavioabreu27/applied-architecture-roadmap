# APPLIED ARCHITECTURE · 02/12 — Architecture Assessment

- **Area:** Architecture review
- **Type:** Case Study
- **Status:** Planned
- **Architecture Defense:** Recommended

## Scenario

Assess an existing architecture before proposing a redesign. The current architecture and available evidence must be documented as inputs.

## Objective

Identify and prioritize material risks across reliability, security, performance, scalability, maintainability, observability, operations, cost, and sustainability.

## Required Deliverables

- Current architecture
- Evidence-based assessment report
- Critical, high, and medium risks
- Risk register
- Prioritized recommendations and estimated effort
- A proposed architecture only where evidence makes change necessary

## Validation and Experiments

- Confirm whether each suspected issue exists before recommending change.
- Use interviews, telemetry, code or configuration evidence, and scenario analysis as available.

Results do not exist yet. Record hypotheses before execution and observations afterward; never rewrite a hypothesis as if it had been a prediction.

## Architecture Defense

The reviewer persona is **CTO reviewing an external architecture consultancy**. Use [the challenge prompt](defense/architecture-defense-prompt.md) after the preparation checklist is complete.

Key review questions:

- Is this actually a problem?
- What evidence supports this risk rating?
- Is fixing this worth the cost?
- What business outcome changes if we do nothing?
- Why is this recommendation higher priority than the others?
- Can we reduce the risk without replacing the technology?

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
