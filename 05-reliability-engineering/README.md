# APPLIED ARCHITECTURE · 05/12 — Reliability Engineering

- **Area:** Reliability
- **Type:** Case Study
- **Status:** Planned
- **Architecture Defense:** Recommended

## Scenario

Design for availability of at least 99.9%, define the service reliability model, and compare the architectural and cost implications with 99.99%.

## Objective

Turn reliability language into measurable SLIs, SLOs, an error budget, RTO, RPO, failure scenarios, and operationally testable recovery.

## Required Deliverables

- Reliability strategy and SLO document
- SLA, SLI, SLO, error budget, RTO, and RPO
- Redundancy, health checks, backup, restore, failover, timeout, retry, and graceful degradation
- Disaster Recovery Plan and architecture
- Failure scenarios and cost comparison

## Validation and Experiments

- Restore from backup
- Dependency timeout and retry behavior
- Instance or failure-domain loss
- Failover and graceful degradation
- Measure recovery rather than assuming it.

Results do not exist yet. Record hypotheses before execution and observations afterward; never rewrite a hypothesis as if it had been a prediction.

## Architecture Defense

The reviewer persona is **SRE Manager**. Use [the challenge prompt](defense/architecture-defense-prompt.md) after the preparation checklist is complete.

Key review questions:

- What failure are we protecting against?
- Which user journey does this SLI represent?
- Who consumes the error budget?
- Can the restore meet the stated RPO and RTO?
- What does the extra nine cost?
- Which common-mode failure survives your redundancy?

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
