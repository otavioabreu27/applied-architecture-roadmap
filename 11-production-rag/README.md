# APPLIED ARCHITECTURE · 11/12 — Production RAG

- **Area:** AI engineering
- **Type:** ⭐ Flagship
- **Status:** Planned
- **Architecture Defense:** Mandatory

## Scenario

Build a retrieval-augmented generation system whose ingestion, retrieval, response quality, safety, latency, and cost can be measured.

## Objective

Replace subjective 'looks good' evaluation with a reproducible dataset and evidence for retrieval quality, answer correctness, faithfulness, safety, latency, and cost.

## Required Deliverables

- AI architecture for ingestion, chunking, embeddings, storage, retrieval, reranking, context, generation, and guardrails
- Evaluation dataset and pipeline
- Recall@K, Precision@K, answer correctness, faithfulness, latency, tokens/request, and cost/request
- Prompt-injection, malicious-document, PII-leakage, unsupported-question, and hallucination tests
- Threat model, observability, ADRs, Architecture Review, and Live Architecture Defense

## Validation and Experiments

- Build and version an evaluation dataset.
- Vary retrieval and context choices without assuming the outcome.
- Test questions with no supported answer.
- Run the defined safety test set.
- Measure latency and cost under a documented workload.

Results do not exist yet. Record hypotheses before execution and observations afterward; never rewrite a hypothesis as if it had been a prediction.

## Architecture Defense

The reviewer persona is **Head of AI Engineering**. Use [the challenge prompt](defense/architecture-defense-prompt.md) after the preparation checklist is complete.

Key review questions:

- How do you know?
- What is your evaluation dataset?
- What does Recall@K tell us here?
- What happens when the answer does not exist?
- How do you measure hallucination?
- What happens after the knowledge base changes?
- Why RAG instead of a simpler search system?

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
