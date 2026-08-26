# APPLIED ARCHITECTURE · 06/12 — Incident Engineering

- **Area:** Operations
- **Type:** Case Study
- **Status:** Planned
- **Architecture Defense:** Recommended

## Scenario

Investigate a deliberately introduced incident without reading the answer directly. Candidate causes include database latency, connection-pool exhaustion, memory leak, queue backlog, high CPU, or external dependency timeout.

## Objective

Use dashboards, metrics, structured logs, traces, and alerts to detect, contain, explain, and prevent a production-style incident without hindsight bias.

## Required Deliverables

- Observable system and incident setup
- Incident report with impact, detection, timeline, mitigation, resolution, and root cause
- Supporting telemetry
- Corrective actions
- Blameless postmortem
- Incident Review

## Validation and Experiments

- Inject one undisclosed or separately sealed failure condition.
- Record only information available at each point in the timeline.
- Evaluate alert quality, blast radius, time to detect, and time to mitigate.

Results do not exist yet. Record hypotheses before execution and observations afterward; never rewrite a hypothesis as if it had been a prediction.

## Incident Review

The reviewer persona is **Incident Commander / SRE Lead**. This challenge calls the session an **Incident Review**. Use [the challenge prompt](defense/architecture-defense-prompt.md) after the preparation checklist is complete.

Key review questions:

- What information did you actually have at that moment?
- What was the customer impact?
- Why did this alert fire first?
- How did you constrain the blast radius?
- What evidence separates root cause from correlation?
- Which corrective action prevents recurrence rather than only improving detection?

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
