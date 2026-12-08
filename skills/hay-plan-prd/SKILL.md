---
name: hay-plan-prd
description: "Create a lean, problem-first Product Requirements Document from an idea or product request. Use when the user invokes $hay-plan-prd or asks to define a feature before implementation. Save the approved PRD as a kebab-case file under docs/prds. Use structured option prompts for every decision gate; do not ask decision questions as plain session text."
metadata:
  short-description: Create approved problem-first PRDs in docs/prds
---

# Hay Plan PRD

Create a reviewable Product Requirements Document before implementation. Capture what problem must be solved, for whom, why now, scope, evidence, measurable success, milestones, open questions, and risks. Stop before architecture, file selection, library choice, API design, or implementation task breakdown.

## Output

- Store every approved artifact under `docs/prds/`.
- Use filename `docs/prds/<kebab-case-name>.prd.md`.
- Create `docs/prds/` when needed, only after the user approves saving the draft.
- Keep PRD content in the repository's dominant language unless the user selects another language.
- Write a normal Markdown file that is readable, diffable, and committable.

## Interaction Contract

All decision questions must use the structured `clarify` tool. Do not ask decision questions in ordinary assistant text.

- Group related decisions into one tool call, with no more than 3 questions.
- Each question must have 2–3 mutually exclusive options.
- Put recommended option first and append `(Recommended)` to its label.
- Keep labels short; put consequences in option descriptions.
- Use the automatically provided `Other` option when free-form detail is needed.
- Wait for the tool response before advancing to the next phase.
- Never infer a decision from silence, vague wording, prior defaults, or a branch name.
- If `clarify` is unavailable, stop and state that structured decision input is required; do not silently convert the gate into prose questions.

Free-form facts may be collected through the `Other` option. Do not use plain-text questions for approval, scope, audience, save/update, overwrite, or cancellation decisions.

## Scope Boundary

This skill does:

- Frame the user problem and affected users.
- Capture evidence or explicitly label assumptions.
- Define a testable hypothesis and measurable success metrics.
- Bound MVP and out-of-scope work.
- Record business milestones, open questions, and risks.
- Save an approved PRD to `docs/prds/`.

This skill does not:

- Design architecture or database schema.
- Select files, libraries, frameworks, routes, or implementation patterns.
- Break work into engineering tasks.
- Write production code or tests.
- Create an implementation plan. Use the next planning workflow after the PRD is approved.

If implementation detail appears, move it to `Open Questions` only when it is genuinely unresolved; otherwise remove it and state that implementation planning belongs after the PRD.

## Deploy Knowledge Base

When the request can affect a deployment, read the shared [Deploy rubric (draft v2)](../hay-code-review/references/deploy-rubric.md). Use relevant rule IDs to surface product-level risks, open questions, scope limits, success criteria, and rollout dependencies, not to issue a review verdict. Consider data preservation and rollback, compatibility for existing users and consumers, external prerequisites, acceptance evidence, and manual rollout or recovery responsibilities. Mark unknowns `TBD` with a validation method; route CI/deploy ownership questions to DevOps (`R13`). Do not design CI, migrations, schemas, or engineering tasks in the PRD. Carry applicable risks and unresolved decisions into `/plan`.

## Workflow

### Phase 0 — Inspect Context

1. Read applicable `AGENTS.md`, project instructions, and existing PRDs in `docs/prds/`.
2. Check whether the request names an existing PRD or feature.
3. If an existing PRD with the same or similar slug exists, use `clarify` to offer:
   - Update existing PRD (Recommended)
   - Create a new version/file
   - Stop without changes
4. Do not overwrite an existing PRD without an explicit choice.
5. If repository context is needed, inspect only enough documentation or code to understand product terminology. If `graphify-out/graph.json` exists, prefer `graphify query`, `graphify explain`, or `graphify path` for focused context. Avoid architecture exploration.

### Phase 1 — Frame the Problem

If request contains no usable idea, use `clarify` with options such as:

- New product capability (Recommended)
- Improvement to existing behavior
- Operational or process change

Use `Other` for the user's own description. Do not proceed until a concrete problem statement exists.

Restate the request internally in one sentence, then use `clarify` to confirm:

- Confirm this problem framing (Recommended)
- Adjust problem framing
- Cancel PRD

When adjustment is selected, collect replacement wording through `Other` and repeat confirmation once. If still unclear, stop and ask using structured options.

Collect the framing facts through structured prompts, using `Other` for specifics:

- Primary user or role: internal operator, manager/approver, customer/external user, or another role.
- Observable pain: blocked work, slow work, error-prone work, missing visibility, or another concrete symptom.
- Reason existing behavior is insufficient: no capability, poor reliability, poor usability, missing control, or another cause.
- Why now: urgent incident, business deadline, user demand, compliance need, or no confirmed urgency.

Do not accept generic `users` when a role or segment can be identified. Record unresolved facts as `TBD` instead of guessing.

### Phase 2 — Ground with Evidence

Use `clarify` to select the strongest available evidence:

- Production or analytics data (Recommended)
- User/support/QA reports
- Direct observation or reproducible behavior

Use `Other` for evidence details. If no evidence exists, allow an explicit `No evidence yet` choice and record:

`Assumption — needs validation via <user research | analytics | prototype | support review>`

Do not invent quotes, metrics, users, or business impact.

### Phase 3 — Decide Hypothesis and Scope

Use structured option prompts for each decision gate. Collect details through `Other` when needed:

1. **Hypothesis**: choose the primary expected outcome:
   - Reduce time or effort (Recommended)
   - Reduce errors or operational risk
   - Increase visibility, adoption, or completion
2. **MVP boundary**: choose the smallest deliverable that can test the hypothesis:
   - One primary user journey (Recommended)
   - One operational workflow
   - One measurable outcome without full workflow coverage
3. **Out of scope**: select at least one explicit exclusion:
   - Advanced automation
   - Broad role/channel expansion
   - Reporting, integrations, or polish beyond MVP
4. **Open questions**: choose whether unresolved questions exist:
   - Yes, they may change scope (Recommended when uncertain)
   - Yes, but they do not block MVP
   - No known open questions

The final hypothesis must follow this shape:

`We believe <capability> will <solve the problem> for <specific users>. We'll know we're right when <measurable outcome>.`

If any placeholder cannot be supported, write `TBD — needs validation via <method>`.

### Phase 4 — Milestones and Risks

Define business outcomes, not engineering tasks. Use structured choices to decide milestone granularity:

- One MVP milestone (Recommended for small scope)
- MVP plus rollout/measurement milestone
- Multiple user-visible milestones

For each milestone, capture:

- User-visible outcome.
- Success condition.
- Status: `pending`.
- No file paths, code tasks, or implementation sequence.

Use structured choices to classify risk:

- Low uncertainty; validate during delivery
- Medium uncertainty; validate before implementation (Recommended)
- High uncertainty; validate before committing to scope

Record risk, likelihood, impact, and mitigation. If mitigation is unknown, use `TBD — needs validation via <method>`.

### Phase 5 — Review and Save

Before writing the file, run a final structured approval gate:

- Save PRD draft (Recommended)
- Revise answers
- Cancel without writing

If `Revise answers` is selected, identify the incomplete section and use structured options again. Do not write until `Save PRD draft` is selected.

If the target file exists, use a second structured gate:

- Update existing file (Recommended when same product request)
- Save as a new version
- Cancel

Create the directory and write only after explicit save confirmation.

## PRD Template

Use this template. Preserve `TBD` markers when evidence or decisions are missing.

```markdown
# <Product / Feature Name>

**Status**: DRAFT — requirements only
**Created**: <YYYY-MM-DD>

## Problem
<2–3 sentences: who has what observable problem, and what is the cost of leaving it unsolved?>

## Evidence
- <user quote, data point, support/QA report, or observation>
- <or: Assumption — needs validation via <method>>

## Users
- **Primary**: <specific role or segment, context, and trigger>
- **Not for**: <explicitly excluded role or segment>

## Why Now
<what changed, deadline, risk, or evidence makes this worth doing now; use TBD if unknown>

## Hypothesis
We believe **<capability>** will **<solve the problem>** for **<specific users>**.
We'll know we're right when **<measurable outcome>**.

## Success Metrics
| Metric | Target | How measured |
|---|---|---|
| <primary metric> | <target or TBD> | <measurement method or TBD> |

## Scope
**MVP**
- <minimum user-visible capability needed to test the hypothesis>

**Out of scope**
- <explicit exclusion> — <reason deferred>

## Delivery Milestones
<!-- Business outcomes, not engineering tasks. /plan turns each into an implementation plan. -->

| # | Milestone | Outcome | Status | Plan |
|---|---|---|---|---|
| 1 | <name> | <user-visible outcome> | pending | — |

## Open Questions
- [ ] <question that could change scope, user outcome, or success measurement>

## Risks
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| <risk> | <low/medium/high> | <low/medium/high> | <mitigation or TBD> |

---
*Requirements only. Implementation planning is a separate step.*
```

## Quality Gate

Before saving, verify:

- `PROBLEM_CLEAR`: problem is specific, observable, and evidenced or marked as an assumption.
- `USER_CONCRETE`: primary user is a role or segment, not generic `users`.
- `HYPOTHESIS_TESTABLE`: measurable outcome exists or is explicitly `TBD`.
- `SCOPE_BOUNDED`: MVP and out-of-scope are explicit.
- `MILESTONES_OUTCOME_BASED`: milestones describe user or business outcomes, not code tasks.
- `NO_IMPLEMENTATION_DETAIL`: no file paths, libraries, schemas, routes, or task breakdowns in PRD content.
- `NO_INVENTED_FACTS`: unknown facts use `TBD — needs validation via <method>`.

If any gate fails, use `clarify` to offer:

- Revise failed section (Recommended)
- Save with explicit `TBD`
- Cancel

Do not silently repair missing facts by inventing them.

## Finish

After saving, report:

- Exact file path: `docs/prds/<kebab-case-name>.prd.md`.
- PRD status: `DRAFT`.
- Problem, hypothesis, MVP, and milestone count.
- Evidence status: `validated` or `assumption`.
- Open-question count and risk count.
- Next step: pass the PRD path to the implementation-planning workflow.

Do not ask a follow-up decision in ordinary text after saving. If another decision is needed, use `clarify`.
