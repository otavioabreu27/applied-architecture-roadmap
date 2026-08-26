# APPLIED ARCHITECTURE · 08/12 — Multi-Tenant SaaS

- **Area:** SaaS architecture
- **Type:** Case Study
- **Status:** Planned
- **Architecture Defense:** Recommended

## Scenario

Design a B2B SaaS system where one tenant must never access another tenant's data. Compare database per tenant, schema per tenant, and shared database with tenant identifier.

## Objective

Balance isolation, cost, operational complexity, scale, compliance, developer experience, migration, and enterprise needs.

## Required Deliverables

- Tenant isolation strategy and comparison matrix
- C4 diagrams
- Security, identity, RBAC, and audit model
- Noisy-neighbor, backup, deletion, and migration analysis
- LGPD considerations
- ADR and threat model

## Validation and Experiments

- Design cross-tenant authorization and data-access tests.
- Validate backup, restore, deletion, and tenant migration boundaries.
- Measure noisy-neighbor behavior if implementation is included.

Results do not exist yet. Record hypotheses before execution and observations afterward; never rewrite a hypothesis as if it had been a prediction.

## Architecture Defense

The reviewer persona is **CTO of a B2B SaaS company**. Use [the challenge prompt](defense/architecture-defense-prompt.md) after the preparation checklist is complete.

Key review questions:

- How do you prove Tenant A can never read Tenant B's data?
- Where is tenant context established and enforced?
- What happens during backup and restore?
- How do you delete one tenant's data?
- How does isolation change for an enterprise customer?
- Which operational cost grows with tenant count?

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
