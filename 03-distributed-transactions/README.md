# APPLIED ARCHITECTURE · 03/12 — Distributed Transactions

- **Area:** Distributed systems
- **Type:** ⭐ Flagship
- **Status:** Planned
- **Architecture Defense:** Mandatory

## Scenario

Design and implement an order flow spanning Order, Payment, Inventory, and Notification services without distributed ACID transactions.

## Objective

Make partial failure, eventual consistency, duplicate delivery, retries, timeouts, idempotency, outbox processing, dead-letter handling, compensation, and recovery explicit and testable.

## Required Deliverables

- Implementation and C4 context, container, and component diagrams
- Sequence diagrams and event flow
- ADRs and ownership of truth
- RED metrics, distributed tracing, and operational guidance
- Failure experiment report
- Architecture Review, Live Architecture Defense, and retrospective

## Validation and Experiments

- Payment service unavailable
- Database unavailable
- Cache unavailable, if a cache is selected
- Broker unavailable, if a broker is selected
- Worker terminates during processing
- Duplicate event delivery
- Timeout and delayed response

Results do not exist yet. Record hypotheses before execution and observations afterward; never rewrite a hypothesis as if it had been a prediction.

## Architecture Defense

The reviewer persona is **Principal Distributed Systems Engineer**. Use [the challenge prompt](defense/architecture-defense-prompt.md) after the preparation checklist is complete.

Key review questions:

- What happens if the process crashes here?
- What happens if the acknowledgment is lost?
- What if the message is delivered twice?
- What happens after five retries?
- How do you reconcile inconsistent state?
- Which service owns the truth?
- Can this operation safely execute twice?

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
