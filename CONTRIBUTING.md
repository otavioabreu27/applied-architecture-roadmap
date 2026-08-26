# Contributing

Contributions should improve the quality of the architectural exercise without solving a challenge in advance.

## Good contributions

- clarify a business scenario, constraint, or acceptance criterion;
- add a credible question, failure scenario, or evaluation method;
- improve a template or the traceability between artifacts;
- correct inaccurate, ambiguous, inaccessible, or unprofessional language;
- propose a review concern while leaving the architectural choice open.

## Out of scope

- selecting a cloud, database, broker, model, pattern, or architectural style for an unfinished challenge;
- adding invented benchmarks, incidents, costs, results, or conclusions;
- presenting an example as a recommendation;
- replacing reasoning with generic best-practice checklists;
- publishing promotional progress updates without technical substance.

## Workflow

1. Open an issue describing the gap and why it matters.
2. Keep changes focused on one concern.
3. Write in clear professional English.
4. Label hypothetical values and examples explicitly.
5. Preserve placeholders for evidence that does not yet exist.
6. Verify Markdown links and checklists.
7. Explain how the change improves architectural reasoning or reviewability.

## Artifact conventions

- Use ADR filenames such as `0001-short-decision-title.md`.
- Place editable diagram sources in `diagrams/`; do not commit only a rendered image.
- Put experiment methods and raw observations in `experiments/` before summarizing them elsewhere.
- Keep secrets, production data, personal data, and proprietary material out of the repository.
- Mark examples with: **Example only — not an architectural recommendation.**

## Status language

Use `Planned`, `In Progress`, `In Review`, or `Complete`. A challenge is `Complete` only when its Definition of Done is satisfied. LinkedIn publication is optional unless a flagship has evidence worth publishing.

## Reviews

Review the reasoning before the chosen technology. Ask whether the decision follows from the business context, whether alternatives were compared fairly, what evidence exists, and what would invalidate the decision.
