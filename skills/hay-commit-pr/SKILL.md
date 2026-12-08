---
name: hay-commit-pr
description: Run the Hay commit and GitLab MR workflow for staging and production from a production-based branch. Use when the user invokes $hay-commit-pr, with or without an option number, production MR IID, or runbook type.
metadata:
  short-description: Commit and prepare staging and production MRs in one workflow
---

# Hay Commit + PR

Run the combined workflow using [Hay Commit](../hay-commit/SKILL.md) and [Hay PR](../hay-pr/SKILL.md). Read both before acting. This wrapper selects the workflow; it does not replace their scope, validation, or safety checks.

## Options

| Option | Production MR | Runbook | Ask only if missing |
|---|---|---|---|
| 1 | Create if absent; reuse a matching open MR | None | Nothing |
| 2 | Update only the named open MR | None | Production MR IID or URL |
| 3 | Create if absent; reuse a matching open MR | Create one: DevOps or QA | Runbook type |
| 4 | Update only the named open MR | Create one: DevOps or QA | Runbook type and production MR IID or URL |

Staging always creates an MR if absent or updates a matching open one. Never create a duplicate. If the user explicitly requires a new MR only, stop that route if one already matches.

## Resolve Input

- Accept `opsi` or `option` followed by `1`-`4`. Accept `MR!123`, `MR !123`, `!123`, or a GitLab MR URL for the production MR. Recognize `DevOps` and `QA` case-insensitively. Read details from the current request or a reply to this workflow's prompts; do not reuse an IID from unrelated work.
- If no option or equivalent complete instructions are given, present the option menu and request a number before making changes. Use structured choices when allowed: if the dialog supports only three options, first group by no runbook vs. with runbook, then offer the matching pair (`1`/`2` or `3`/`4`). When structured input is unavailable, show the numbered menu as a reference and ask for the desired option number with one open-ended question.
- Once the option is known, ask only for missing fields. For `2`, ask which production MR to update. For `3`, ask which runbook type to create. For `4`, request both missing details together when possible; do not re-ask a detail already given. Keep the DevOps/QA choice structured when allowed; otherwise ask for the runbook type without a plain-text multiple-choice question.
- Complete execution instructions need no repeat confirmation. Examples: `opsi 1`; `opsi 2 MR!123`; `opsi 3 QA`; `opsi 4 DevOps MR!123`. Reject conflicting details rather than silently changing options. Do not mutate in planning-only requests.

## Execute

1. Confirm from repository evidence that the original source is the intended production-based feature branch and identify intended changes. For options `2` and `4`, verify the named GitLab MR is open, in the right project, targets `production`, and uses the intended source. Never retarget or replace it. If invalid, stop the production route and report the mismatch.
2. Apply agreed review fixes when requested, limited to the known findings and scope; do not launch a separate review automatically. For options `3` and `4`, prepare only the selected runbook before committing so it travels with the same work. Follow repo conventions and use verified procedures. If essential operational facts are missing, stop and report them. For options `1` and `2`, skip runbook lookup and creation.
3. Use `$hay-commit` once on the original branch for intended uncommitted changes. If all intended work is already committed, use only the verified existing commit range and do not create an empty or duplicate commit. Apply Graphify exclusions only when the user requests them, and honor target-specific scope independently. When user specifies an exact MR file scope, compare full target diff (including commit history and deletions) against that allowlist before push; `.gitignore` alone does not untrack already tracked files, so stage only the ignore-rule hunk unless user explicitly wants generated-file deletions. If a pushed source commit mixes intended changes with out-of-scope generated deletions, do not force-push or reuse it for a narrow MR: create a fresh target-based source with only allowed file hunks/commits, verify its complete diff, then update/replace the MR as explicitly authorized. Graphify queries or rebuilds can mutate tracked cache artifacts such as `graphify-out/cache/last_query_stamp`; before staging/committing, inspect `git status` and reset or omit every generated Graphify path, then verify aggregate target diff and every commit patch—not only the latest commit—contain no out-of-scope Graphify artifacts. If the user excludes Graphify from staging but not production, prepare a staging-based source without Graphify and use the original production-based source for production only if its full diff meets the production scope. If both targets are excluded, omit Graphify from both routes.
4. Run `$hay-pr` for staging first, then production. For staging, use a separate staging-based source and transfer only intended file hunks/commits; recheck its full diff against the user's exact file allowlist, including existing target-side changes such as `.gitignore`, before push. Never cherry-pick a mixed-purpose Graphify commit just to obtain one intended ignore-rule hunk; apply that hunk cleanly instead. For production, use the original production-based source only if its full diff meets scope; otherwise create a clean production-based source with only allowed hunks, without rewriting a pushed branch. Pass selected runbook and MR policy to each route; named IID applies only to production. Do not wait for staging merge to prepare production MR.
5. In an execution request, push only verified source branches after the `$hay-pr` checks, without asking again for already-given decisions. Never force-push, merge, or deploy. Report blockers per route; continue another route only if it is independent and safe. Report the original commit SHA and each target's MR link and status.
