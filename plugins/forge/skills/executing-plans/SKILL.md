---
name: executing-plans
description: 'Use when executing or resuming an existing plan whose dependencies, coordination, or recovery state need attention. Triggers: "계획 실행", "구현 진행", "다음 태스크", "중단 작업 재개", execute the plan.'
---

# Executing Plans

Complete authorized work using the existing plan as the work record. Respond in the user's language. A plan organizes execution; it does not override the user or approved Canonical Specs.

## Execute and adapt

Read the goal, unfinished tasks, relevant contracts, and recorded evidence. Confirm the resume point against current files and changes. Reuse completed work and applicable evidence; investigate conflicting state rather than blindly trusting either memory or a checkbox.

Use the forge using-forge skill's task-context guidance when handing work to another agent or resuming from a summary. Inspect relevant conditions and exceptions at their source. A saved packet may help detect changed files, but its hashes cannot establish that all dependencies were selected or that previous conclusions remain correct.

Before implementing a plan or resuming planned work, confirm that the plan was reviewed under the forge writing-plans skill and applicable findings were incorporated. Reuse a review that still covers the current plan. For an unreviewed plan or material changes outside the prior review, follow the forge writing-plans skill before implementing the affected steps.

Choose an order that respects dependencies and user priorities. Correct stale paths, commands, or implementation steps within the authorized scope and record changes that matter for recovery. A changed product outcome or unresolved contract conflict needs a user decision; independent authorized work can continue.

When the user redirects work in progress, revisit the affected step using “Choosing a direction together” in the forge using-forge skill. Resume that step once the intended result is clear.

Perform each bounded outcome and verify it using suitable existing tests, additional regression protection, or direct observation. TDD is optional unless requested or required by the project. Inspect worker results and confirm their evidence applies to the integrated state; rerun only missing or invalidated checks.

If individual fixes keep passing while the requested completion conditions remain blocked, reassess task boundaries, dependencies and verification order. Use the forge systematic-debugging skill for recurring failure patterns, and revise the plan around the next demonstrable outcome or decisive uncertainty. Preserve the full requested scope and required project gates; neither patch counts nor a fixed retry limit determines progress.

Apply the forge using-forge skill's terminology guidance when implementation introduces or changes names. Check affected code, tests and documentation against the owning definitions rather than inventing synonyms during execution. Use the forge writing-tone skill for progress and completion replies.

When changing DB or external API access, apply the forge using-forge skill's data-access guidance to the affected call path. Preserve valid reuse boundaries and correctness, and collect comparable evidence before claiming a performance improvement.

When implementing or changing UI, apply the forge using-forge skill's UI guidance to the affected task and verify the resulting reading and interaction path. Preserve the product's concept, intentional role differences, relevant state and safe confirmation behavior.

Keep enough progress to resume safely: completed outcomes, unresolved decisions, useful evidence, and the next step. Use the plan's checklist or the app's existing record; no duplicate todos, per-task route scores, fixed ledger format, or mandatory commit cadence. Commit only with authorization.

Report meaningful progress through demonstrated user outcomes, remaining blockers and the next assumption or result to verify. Test and PR results support those claims; they do not replace them. Include required decisions when present. A status update does not pause execution. Continue through safe work until the requested outcome is complete or a necessary user decision remains.

## Delegation

Apply the forge using-forge skill's execution-selection policy when starting or resuming work. `references/adaptive-routing.md` gives task examples and coordination details. Root retains integration and final judgment; resolve dependent outcomes and overlapping writes before parallel work.

## Authority and completion

Reuse authorization for concrete work already approved. Pause dependent actions only for a new product or scope decision, unresolved Canonical conflict, or an effect outside existing permissions. The forge writing-specs skill handles durable contract changes; a mechanical plan correction needs no new approval.

Use the forge verifying-work skill when assessing completion or Canonical lifecycle status. Match the claim to the requested scope; finishing tasks does not imply an entire Spec Bundle is implemented.

Visual Docs are derived outputs. Read-only inspection may answer a relevant freshness question, but a plan or source change does not authorize generation or refresh. A requested visualization of Forge sources uses the forge visual-docs skill; general diagrams use current app capabilities. Distinguish confirmed staleness from uninspected uncertainty.

Keep a retained plan in the project's chosen location, with separate progress or task files only when useful. Interpret its outcomes, dependencies and unfinished work without requiring particular heading tokens or numbering. Promote durable decisions before removing the plan. Requested local views default to `.forge/visual-docs/`; a project handbook follows the user's path or project convention and remains derived output, never an execution source.
