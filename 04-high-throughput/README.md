# APPLIED ARCHITECTURE · 04/12 — High-Throughput Architecture

- **Area:** Performance and scale
- **Type:** Case Study
- **Status:** Planned
- **Architecture Defense:** Recommended

## Scenario

Design a system for approximately 10,000 events per second, then determine through measurement where and how it degrades.

## Objective

Connect capacity planning, benchmark design, bottleneck analysis, scaling limits, and cost to measurable requirements.

## Required Deliverables

- Capacity plan covering RPS, events/s, payload, bandwidth, retention, storage, and read/write ratio
- Architecture and ADRs
- Reproducible benchmark methodology
- p50, p95, p99, throughput, error rate, CPU, memory, network, and connections
- Graphs, bottleneck analysis, and observed results

## Validation and Experiments

- Approximately 1k events/s
- Approximately 5k events/s
- Approximately 10k events/s
- Approximately 20k events/s
- Document workload shape, warm-up, duration, environment, and confidence limits.

Results do not exist yet. Record hypotheses before execution and observations afterward; never rewrite a hypothesis as if it had been a prediction.

## Architecture Defense

The reviewer persona is **Performance Engineering Lead**. Use [the challenge prompt](defense/architecture-defense-prompt.md) after the preparation checklist is complete.

Key review questions:

- Why are you designing for 10k events per second?
- What is the average payload and expected peak?
- How did you reproduce production traffic?
- Where is backpressure applied?
- Which resource saturates first?
- What happens at 20k?
- What does horizontal scaling cost?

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
