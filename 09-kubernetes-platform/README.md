# APPLIED ARCHITECTURE · 09/12 — Kubernetes Production Platform

- **Area:** Platform engineering
- **Type:** ⭐ Flagship
- **Status:** Planned
- **Architecture Defense:** Mandatory

## Scenario

Make a workload genuinely operable on Kubernetes, preferably reusing Challenge 03, and justify why the platform complexity is necessary.

## Objective

Design deployment, recovery, resource management, observability, delivery, infrastructure, security boundaries, and developer operations as one production platform.

## Required Deliverables

- Ingress, Services, Deployments, configuration, and secrets
- HPA, PDB, requests, limits, probes, and network policies
- Observability, rolling deployment, backup, CI/CD, and IaC
- Manifests or Helm and deployment architecture
- SLO, runbook, disaster recovery, and experiments
- Architecture Review and Live Architecture Defense

## Validation and Experiments

- Terminate a pod
- Remove a node
- Increase load
- Deploy a broken release
- Make the database unavailable
- Observe detection, rescheduling or failover, and recovery.

Results do not exist yet. Record hypotheses before execution and observations afterward; never rewrite a hypothesis as if it had been a prediction.

## Architecture Defense

The reviewer persona is **Platform Engineering Manager**. Use [the challenge prompt](defense/architecture-defense-prompt.md) after the preparation checklist is complete.

Key review questions:

- Why Kubernetes at all?
- Why is Docker Compose not enough?
- What does the platform team now need to operate?
- What happens if a node disappears?
- How do deployments fail safely?
- How do you detect resource starvation?
- How would a developer debug this in production?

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

## Flagship Definition of Done

- [ ] Discovery post idea
- [ ] Build-in-public evidence
- [ ] Technical case study
- [ ] Implementation
- [ ] Architecture diagrams
- [ ] ADRs
- [ ] Experiments and metrics
- [ ] Architecture Review
- [ ] Live Architecture Defense in English
- [ ] AI Architecture Defense Review
- [ ] Post-defense retrospective
- [ ] Final LinkedIn publication, if evidence supports one
