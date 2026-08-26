# APPLIED ARCHITECTURE · 12/12 — Enterprise AI Architecture

- **Area:** Enterprise AI
- **Type:** ⭐ Flagship
- **Status:** Planned
- **Architecture Defense:** Mandatory

## Scenario

A company with two million customers, CRM, ERP, knowledge base, support tickets, customer data, and payments wants to introduce generative AI into customer service.

## Objective

Recommend a defensible enterprise AI strategy across value, build versus buy, deployment, integration, data governance, safety, operability, cost, lock-in, and organizational impact.

## Required Deliverables

- Business, integration, security, data, and AI architecture
- Requirements and decision drivers
- Cost-optimized, balanced, and high-reliability options
- Decision matrix, cost estimate, risk register, and ADRs
- Recommended and migration architecture
- Executive recommendation and Architecture Review
- Executive Architecture Defense

## Validation and Experiments

- Validate the customer problem and smallest useful scope.
- Evaluate behavior, safety, latency, and cost using representative data.
- Test fallback, human escalation, audit reconstruction, and provider failure assumptions.
- Model adoption and provider-pricing sensitivity.

Results do not exist yet. Record hypotheses before execution and observations afterward; never rewrite a hypothesis as if it had been a prediction.

## Executive Architecture Defense

The reviewer persona is **CTO representing the Executive Architecture Board**, representing CTO, CFO, CISO, VP Engineering, Head of AI, and Product concerns as one person. Use [the challenge prompt](defense/architecture-defense-prompt.md) after the preparation checklist is complete.

Key review questions:

- Why build this instead of buying it?
- Why do we need an LLM here?
- What customer problem does this solve?
- What happens to our data?
- What is the monthly cost at full adoption?
- What is our exit strategy from this model provider?
- How do we audit a response six months later?
- What is the smallest architecture we could launch first?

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
