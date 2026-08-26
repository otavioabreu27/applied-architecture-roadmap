# APPLIED ARCHITECTURE · 07/12 — Security Architecture

- **Area:** Security
- **Type:** Case Study
- **Status:** Planned
- **Architecture Defense:** Recommended

## Scenario

Perform security design before implementation by modeling data flows, assets, entry points, trust boundaries, identities, threats, and residual risk.

## Objective

Apply STRIDE and risk-based reasoning to authentication, authorization, secrets, encryption, auditability, rate limiting, and data exposure.

## Required Deliverables

- Data Flow Diagram with trust boundaries
- Assets, actors, entry points, and identity model
- STRIDE threat model
- Risks, mitigations, and residual risks
- Authentication and authorization architecture
- Secrets, encryption, audit, and rate-limiting design

## Validation and Experiments

- Plan abuse cases and security validation for the highest-priority threats.
- Do not claim a mitigation works until its validation has been executed.

Results do not exist yet. Record hypotheses before execution and observations afterward; never rewrite a hypothesis as if it had been a prediction.

## Architecture Defense

The reviewer persona is **CISO / Principal Security Architect**. Use [the challenge prompt](defense/architecture-defense-prompt.md) after the preparation checklist is complete.

Key review questions:

- What are you trusting here?
- Why should this component trust that identity?
- What happens if this credential leaks?
- What data is exposed if this service is compromised?
- Which threat did you consciously accept?
- What is the residual risk after this mitigation?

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
