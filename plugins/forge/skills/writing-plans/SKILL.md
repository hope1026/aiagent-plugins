---
name: writing-plans
description: 'Use when execution complexity is high and implementation, migration, operational, or research work needs an explicit task-level Execution Plan. Triggers: "구현 계획", "계획 작성", "복잡한 작업", "plan", "implementation plan", "plan-only".'
---

# Writing Plans

Plan to resolve uncertainty, coordinate dependencies, or preserve a recovery point. Use the user's language. Link to the relevant source when the implementer needs to inspect an exact condition or decision.

## Choose useful detail

Start with the requested outcome, relevant constraints, and known dependencies. Inspect repository facts. If the user still needs to choose a direction, follow “Choosing a direction together” in the forge using-forge skill: present the viable directions that matter for this decision and explain your recommendation, then wait for their reply before drafting the plan. Plan directly from choices already made or delegated. A technical unknown can become an investigation with a concrete question and exit evidence.

Use an existing session plan, issue, or checklist when it is sufficient. Save a standalone plan when independent review, handoff, or resumption needs one. Several files or steps alone do not require a new document. Do not write the implementation twice.

Define outcomes and how to verify them. Name files, interfaces, ordering, or recovery actions where the implementer needs that precision. Include examples or algorithms only when they remove real ambiguity. Let the implementer choose appropriate tests when the observable result is clear; an unbounded task still needs a result to aim for.

For work spanning several components, choose an early bounded outcome that crosses the critical boundaries and demonstrates a usable result. Preserve the full requested scope and its isolation, preservation and recovery constraints; this first outcome orders the work rather than reducing acceptance. Check assumptions that could change the implementation direction before building broadly on them. When an assumption depends on actual external responses, permissions or execution limits, seek early evidence in an authorized representative environment. Include interruption and resumption when they are material to the outcome; ordinary local changes need no external-environment exercise.

Write so a new worker can tell what to do next and a person can understand what will change. Include the relevant source locations and conditions rather than copying entire Specs. Distinguish confirmed facts, implementation choices and unresolved decisions. The plan's detail should come from dependencies and uncertainty, not from filling every field in an example.

Apply the forge using-forge skill's terminology guidance to new concepts and names, and the forge writing-tone skill to the explanation. Reuse the owning source's terms and link definitions where needed; mark a new concept as proposed instead of silently establishing its meaning in the plan. A plan-local reading aid remains derived.

Retain the referenced Spec's preferred names for the same concepts; do not substitute synonyms, abbreviations or translations. Map more specific implementation names to those concepts without collapsing different responsibilities. Resolve ambiguous or changed meaning in the owning Spec within authorization before the plan relies on it.

For work affecting DB or external API access, apply the forge using-forge skill's data-access guidance. Include reuse boundaries, preserved correctness and comparable measurements where they affect the planned outcome; unrelated tasks need no performance checklist.

When any part of the work changes the UI, apply the forge using-forge skill's UI guidance. In the working plan, identify the existing screen or component to reuse where available, any improvement the user's task calls for, and what the user should notice first in the affected states. Specify how to check those choices in the rendered UI and link an adopted mockup when one exists. Include prerequisites and high-risk confirmation where relevant. A brief decision in the current task is sufficient for a small change.

For example, specify that duplicate requests produce one persisted charge, rather than prescribing the test file's internal structure. Diagrams and milestones are optional and should explain actual relationships.

## Preserve contracts and progress

When related Canonical Specs govern the work, read the affected statements and relevant consumers. Confirm authorized meaning through the forge writing-specs skill. A plan does not create authority or expand scope.

Use a bundle's Acceptance statements for Canonical verification when present, otherwise its Requirement statements. Match planned verification to the claim: affected contracts and regression for a partial change, the full required set only for a full bundle implementation claim. An existing test may cover several statements. Use a coverage table when it helps review; do not duplicate traceability already clear in task links and evidence.

Keep progress in the existing record. Add separate progress or task files only when the history or independent ownership needs them. Before deleting a plan, promote permanent decisions to a Canonical Spec, ADR, or `docs/research/`.

## Save a plan when it helps

Use the project's plan location or a descriptive file under `docs/plans/` when a file helps handoff or resumption. Choose headings, checklists and task granularity from the work. Forge requires no numbered directory, `Task N` or `Step N` grammar, mandatory `Related Specs` block, or per-task repetition of full requirement headings. Put useful source links near the decisions they support, with concise readable labels. Check that the linked scope is sufficient and current; reusing a shared source reference is fine when its applicability is clear.

When a requested review needs relationships or diagrams, use the forge visual-docs skill and select the form from the actual plan. Visual Docs generation and refresh require an explicit user request; Markdown or an app plan is sufficient for ordinary review. A requested plan visualization can use that existing source and the current app's capabilities without creating a structured file plan.

## Review before implementation

Review every execution plan, including a session plan, before implementing it. When a separate agent is available, give an agent who did not author the plan the user's request, the plan, and relevant sources. Follow the forge using-forge skill to select a reviewer model with the capabilities and context capacity the review needs, and reasoning effort suited to the uncertainty and consequences of a missed issue. Honor user settings. If model selection is unavailable, use the separate agent with its inherited settings. If a separate agent is unavailable, the plan author performs the same review directly.

Check scope, dependencies, assumptions, and whether the planned checks demonstrate the requested outcome. Before implementing any planned step, check the findings against the sources, revise the plan for supported issues, and briefly record the outcome in the existing work record. Resolve user-owned decisions before the affected work.

Continue authorized execution through the forge executing-plans skill without another go-ahead just because a plan was saved.
