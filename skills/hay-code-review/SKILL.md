---
name: hay-code-review
description: "Review Git diffs, commit ranges, or named PRs/MRs for correctness, security, regressions, and release readiness using the shared deploy rubric. Use when the user invokes $hay-code-review or asks for code review. Read-only: never edit files, stage, commit, push, merge, or post a remote review."
metadata:
  short-description: Read-only code review for local changes and commit ranges
---

# Hay Code Review

Review code changes with concrete, line-level findings. Keep review read-only.

## Deploy Rubric

Read [Deploy rubric (draft v2)](references/deploy-rubric.md) before reviewing. This is a reusable baseline for deployment-focused reviews. Apply relevant rules `R1`-`R13`; do not claim external review results or assume missing merge-request context. For named MRs, read the description, target and linked evidence where available. For local diffs, report unavailable MR-only evidence as not assessed instead of inventing a finding.

- Classify rubric findings as `bad`, `todo`, or `waiting` and cite the rule ID(s) next to concrete evidence. Decide whether code runs automatically at deploy or is a manual `post_deploy` command before classifying. For each manual step, state when it runs, how to verify it, and how to recover. A failure-path weakness in that manual step is `todo`; damage on its normal path is `bad`.
- Record a separate deploy verdict: `NO GO` if any `bad`; otherwise `WAITING` if an R10 prerequisite is confirmed but not deployed; otherwise `GO` if applicable checks have sufficient evidence. Use `NOT ASSESSED` when key evidence is unavailable. `todo` alone is not a deploy blocker. For `waiting`, name the prerequisite and the evidence/link; uncertainty is `todo`, not `waiting`.
- Cite `R13` in addition to the deciding rule for every deploy-setup `bad` or `todo`. If the change edits deploy setup, add a DevOps sign-off `todo` even if the setup looks right. Route the issue to DevOps in the report; describe the fault and impact, but give no CI/deploy setup edits to the developer. The review is read-only, so do not post or tag anyone remotely.
- Preserve ordinary review severity and decision for non-rubric bugs. Do not promote a rubric-only `todo` or `waiting` to a blocking severity for the same evidence. A `bad` blocks the deploy verdict regardless of its ordinary severity. Repo conventions still apply; distinguish an independent merge blocker from an issue classified by the deploy rubric.

## Scope

- Review only code in the requested diff, plus enough surrounding code to verify behavior.
- Treat repository instructions as review requirements. Read applicable `AGENTS.md`, `CLAUDE.md`, contribution guides, and relevant project documentation before judging conventions.
- Do not edit files or mutate Git state. Never stage, commit, amend, reset, rebase, push, merge, or post comments to GitHub/GitLab.
- Do not report hypothetical issues without a plausible failure path and evidence from the code.
- Do not hide a finding because tests pass. Tests are evidence, not proof.

## Review Target

Choose target in this order:

1. Explicit commit range, commit SHA, PR/MR number, or PR/MR URL from the user.
2. Local working-tree changes, including staged and unstaged changes: `git diff HEAD`.
3. Current branch changes against its upstream branch.
4. If no upstream exists, compare against `origin/staging`, then `origin/main`, then `origin/master` when available.
5. If no comparison base exists, review `HEAD~1..HEAD` and state that fallback.

For local working-tree review:

```bash
git status --short
git diff --stat HEAD
git diff --name-status HEAD
git diff HEAD
```

If no files are changed, report `Nothing to review` and stop. Do not invent a review target.

For a commit range:

```bash
git diff --stat <base>..<head>
git diff --name-status <base>..<head>
git diff <base>..<head>
```

For a GitHub PR, use `gh pr view` and `gh pr diff` only when the user supplied a PR target. For a GitLab MR, use `glab mr view` and `glab mr diff` only when the user supplied an MR target. If the requested CLI is unavailable or unauthenticated, report the blocker; do not install tools or publish anything.

## Preflight

1. Capture current branch, status, remotes, and review range.
2. Read applicable repository instructions.
3. List changed files and classify them as source, test, migration, config, dependency, documentation, or generated output.
4. Read each changed source, test, migration, and config file in full. Read deleted files from the base revision when needed.
5. Inspect callers, types, schemas, routes, queries, and tests needed to validate changed behavior.
6. If `graphify-out/graph.json` exists and relationship context is needed, use `graphify query`, `graphify path`, or `graphify explain` before broad raw browsing. Do not update graph output during review.
7. If migrations or schema changes are present, enumerate the full migration chain for each affected table and inspect every `up()`/`down()` path. Model fresh install, existing production table, partially applied migration, rerun after database restore, and migration-record/schema drift states.

## Review Order

Review in this order. Stop searching for additional issues only after each applicable category has evidence:

1. Correctness and regressions
   - Broken control flow, wrong conditions, null or empty handling, off-by-one errors, stale state, race conditions, transaction boundaries, and backward-incompatible behavior.
   - Verify changed callers and consumers, not only changed functions.
2. Security and data protection
   - Authentication and authorization gaps, secret exposure, injection, XSS, CSRF, SSRF, path traversal, unsafe deserialization, tenant isolation, sensitive logging, and unsafe file or command execution.
   - Treat user-controlled input as untrusted until validation or safe parameterization is visible.
3. Data and persistence
   - Incorrect migrations, destructive defaults, missing rollback or compatibility handling, duplicate writes, inconsistent transactions, broken indexes, and invalid state transitions.
   - For every migration, verify table/column/index/constraint creation is idempotent by actual name and definition; reject unconditional `add`, `index`, `unique`, `foreign`, `rename`, or `drop` operations when an existing-schema path is plausible.
   - Check existing data before adding unique keys or constraints, including duplicate values, nullable composite-key behavior, foreign-key orphans, and oversized/invalid values. Migration must fail with an actionable message before destructive DDL; never silently delete or deduplicate production data.
   - Check replay safety after a database restore where the `migrations` table comes from another environment. Confirm behavior when migration records say applied but schema is old, and when schema is new but migration records are missing.
   - Check partial-failure recovery and rollback ownership. Renames must preserve values and detect ambiguous intermediate states; `down()` must not drop columns, indexes, or tables that may predate the migration.
   - Check data-copy migrations for conflicting source/target values, null handling, chunking, transaction boundaries, and safe retry behavior. Do not overwrite existing payloads or business data without an explicit conflict policy.
4. API and integration behavior
   - Contract drift, status-code changes, validation mismatch, serialization errors, retry/idempotency failures, and external-service failure handling.
5. Performance and reliability
   - N+1 queries, unbounded work, memory leaks, blocking operations, missing pagination, unsafe retries, timeout gaps, and noisy or sensitive logs.
6. Tests and completeness
   - Missing tests for changed behavior, weak assertions, untested failure paths, missing migration coverage, missing docs for user-visible behavior, and dead or unreachable code.
7. Maintainability and conventions
   - Violations of established project patterns, unnecessary complexity, unclear names, excessive duplication, magic values, debug output, and avoidable deep nesting.

Do not enforce generic style preferences when repository conventions do not support them. Do not mark a low-value refactor as a merge blocker.

## Severity

- `CRITICAL`: exploitable security issue, data loss/corruption, tenant boundary failure, or severe production outage. Block merge.
- `HIGH`: confirmed functional bug, likely regression, broken authorization, migration failure, or reliability defect affecting normal usage. Request changes.
- `MEDIUM`: meaningful missing validation, error handling, test coverage, performance, or maintainability issue with bounded impact. Fix recommended.
- `LOW`: minor clarity, documentation, style, or optimization suggestion. Optional.

Use highest severity supported by evidence. One finding per root cause. Combine duplicate symptoms when they share one fix.

## Validation

Run only safe, relevant, available checks. Prefer focused checks for changed packages before broader checks. Detect commands from project files and existing scripts; do not invent commands.

- Node/TypeScript: relevant package test, typecheck, lint, and build scripts.
- Python: focused test command and configured linter/type checker.
- Go: focused `go test`, `go vet`, and package build when relevant.
- Rust: focused `cargo test`, `cargo check`, or configured lint.
- PHP/Laravel: relevant PHPUnit/Pest test, PHPStan/Psalm, Pint, and framework checks when configured.
- Database or migration changes: validate migration syntax and relevant schema tests when available.
- Migration changes: run focused compatibility tests that exercise fresh creation, pre-existing tables/indexes, rerun/idempotency, partial states, duplicate-data guards, and payload/data conflicts. Use `php artisan migrate:status` and `php artisan migrate --pretend` against a safe database clone when available; never validate by mutating production.

Do not change dependencies, generated files, caches, lockfiles, environment files, databases, or remote services to make validation pass. If a check is skipped, state why. Record exact command and result. Never claim validation passed without running it.

## Report

Use this format. Keep report factual and concise.

```markdown
# Code Review

**Target**: `<working tree | base..head | PR/MR>`
**Branch**: `<source>`
**Decision**: `APPROVE` | `APPROVE WITH COMMENTS` | `REQUEST CHANGES` | `BLOCK`
**Deploy verdict**: `GO` | `NO GO` | `WAITING` | `NOT ASSESSED`

## Summary
<1-3 sentences describing scope, risk, and overall result>

## Findings

### CRITICAL
<findings or `None`>

### HIGH
<findings or `None`>

### MEDIUM
<findings or `None`>

### LOW
<findings or `None`>

Each finding must include:
- `File:line`
- **Issue**: concrete defect
- **Impact**: why it matters and affected path
- **Fix**: smallest safe correction; for `R13`, use **Owner**: DevOps instead of suggesting setup edits
- **Deploy rubric** (when applicable): `bad` / `todo` / `waiting`, rule ID(s), and evidence (or missing prerequisite for `waiting`)

## Post-deploy
- <manual step, when to run it, verification, and recovery; or `None` / `Not assessed`>

## Validation
- `<command>` — `PASS` / `FAIL` / `SKIPPED` — `<short result>`

## Files Reviewed
- `<path>` — `<Added|Modified|Deleted>`
```

Decision rules:

- Any `CRITICAL` finding: `BLOCK`.
- Any `HIGH` finding or failed relevant validation: `REQUEST CHANGES`.
- Only `MEDIUM`/`LOW` findings with passing relevant validation: `APPROVE WITH COMMENTS`.
- No actionable findings and passing relevant validation: `APPROVE`.
- If validation is unavailable, say so and avoid claiming full approval; use `APPROVE WITH COMMENTS` when no defects are found.

Start report with strengths when useful, but never replace findings with praise. Do not create a review artifact unless the user explicitly requests one. Do not fix findings automatically; hand findings back for implementation.
