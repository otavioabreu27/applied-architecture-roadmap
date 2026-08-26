# Applied Architecture Roadmap

> Turning ambiguous business requirements into defensible architectural decisions—and testing whether those decisions survive contact with reality.

Applied Architecture Roadmap is a public, twelve-challenge laboratory for software architecture, solution architecture, and AI architecture. It complements formal architecture and AI study with realistic problems, explicit constraints, decision records, experiments, and architecture reviews conducted in English.

This is not a collection of academic assignments or a learning diary. Each challenge begins with a tension worth resolving:

```text
Problem → Constraint → Hypothesis → Decision → Experiment → Result → Learning
```

Technology choices are intentionally left open. The work is to identify architectural drivers, compare credible alternatives, make a decision, gather evidence, and communicate the trade-offs without overstating what has been proved.

## Roadmap

| # | Challenge | Area | Type | Status |
|---:|---|---|---|---|
| 01 | [Architecture Kata](01-architecture-kata/) | Architecture fundamentals | Case Study | Planned |
| 02 | [Architecture Assessment](02-architecture-assessment/) | Architecture review | Case Study | Planned |
| 03 | [Distributed Transactions](03-distributed-transactions/) | Distributed systems | ⭐ Flagship | Planned |
| 04 | [High-Throughput Architecture](04-high-throughput/) | Performance and scale | Case Study | Planned |
| 05 | [Reliability Engineering](05-reliability-engineering/) | Reliability | Case Study | Planned |
| 06 | [Incident Engineering](06-incident-engineering/) | Operations | Case Study | Planned |
| 07 | [Security Architecture](07-security-architecture/) | Security | Case Study | Planned |
| 08 | [Multi-Tenant SaaS](08-multitenant-saas/) | SaaS architecture | Case Study | Planned |
| 09 | [Kubernetes Production Platform](09-kubernetes-platform/) | Platform engineering | ⭐ Flagship | Planned |
| 10 | [Architecture Modernization](10-architecture-modernization/) | Modernization | Case Study | Planned |
| 11 | [Production RAG](11-production-rag/) | AI engineering | ⭐ Flagship | Planned |
| 12 | [Enterprise AI Architecture](12-enterprise-ai-architecture/) | Enterprise AI | ⭐ Flagship | Planned |

The flagship projects—03, 09, 11, and 12—require implementation, experiments, metrics, an architecture review, and a Live Architecture Defense.

## How a challenge works

1. Frame the business problem, stakeholders, requirements, constraints, and assumptions.
2. Rank the architecture characteristics and extract measurable architectural drivers.
3. Compare at least two viable alternatives without selecting technology by habit.
4. Record consequential decisions and their trade-offs in ADRs.
5. Design only enough architecture to address the drivers.
6. Test important assumptions where the challenge permits implementation.
7. Record actual evidence separately from hypotheses.
8. Present the case study and defend the decisions in English.
9. Revise weak decisions and write a retrospective.

Templates in [`templates/`](templates/) provide a consistent starting point while allowing each challenge to evolve independently.

## Evaluation

A challenge is evaluated on reasoning and evidence, not diagram count or technology novelty. Reviewers should look for:

- traceability from business outcomes to requirements, drivers, and decisions;
- explicit assumptions, constraints, uncertainty, and rejected alternatives;
- trade-offs that state both the benefit gained and the cost accepted;
- proportional attention to security, reliability, operations, and cost;
- experiments whose method can falsify a meaningful hypothesis;
- honest separation of planned, observed, and inferred results;
- clear technical and executive communication in English.

See the [general Definition of Done](#general-definition-of-done) and each challenge README for specific criteria.

## Public content protocol

Public content starts with an architectural tension—not with progress reporting. A challenge may produce:

- **Discovery content:** a difficult question, failure, constraint, unexpected consequence, or controversial decision.
- **Build in public:** a hypothesis, experiment, failed attempt, surprising result, changed decision, or evidence-based comparison.
- **Architecture case study:** problem, constraints, drivers, options, decision, architecture, trade-offs, experiments, results, and lessons.
- **Architecture review:** a deeper presentation required for flagship projects.

No benchmark, outage, cost, latency, throughput, failure, disagreement, or conclusion is published before it exists. Untested claims remain clearly labeled as hypotheses. LinkedIn is optional when there is nothing useful to communicate.

## Live Architecture Defenses

A Live Architecture Defense is a 10–20 minute architecture review in English; complex challenges may run for 20–30 minutes. An AI reviewer plays a technical or executive stakeholder, challenges assumptions and trade-offs one question at a time, and changes position when the evidence is strong. It is not trivia, a scripted interview, or a contest.

Before a defense, prepare the business context, requirements, constraints, drivers, C4 container diagram, key ADRs, rejected alternatives, trade-offs, available experiment results, relevant metrics, and cost estimates. Do not prepare scripted answers.

Each defense produces reviewer notes and a post-defense retrospective. The central question is: **Are the architectural decisions actually defensible?**

## General Definition of Done

- [ ] Business context is documented.
- [ ] Requirements are defined.
- [ ] Constraints are identified.
- [ ] Assumptions are explicit.
- [ ] Architectural drivers and characteristics are identified and prioritized.
- [ ] At least two alternatives are evaluated.
- [ ] Major decisions are recorded in ADRs.
- [ ] Diagrams are sufficient for the intended audience.
- [ ] Security, operations, and relevant costs are considered.
- [ ] Important hypotheses are tested where applicable.
- [ ] Results clearly distinguish observations from inference.
- [ ] Retrospective and case study are complete.
- [ ] Challenge and root status are updated.

### Additional flagship criteria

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

## Repository principles

- Prefer simple, reversible decisions until a driver requires otherwise.
- Connect every major technology or pattern to a requirement.
- Treat unknowns as unknowns; never manufacture evidence.
- Make examples explicit with: **Example only — not an architectural recommendation.**
- Optimize for learning through decisions, experiments, and revision—not for performative certainty.

Contributions and review comments are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a change.
