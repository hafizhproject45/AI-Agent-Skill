---
name: hay-commit
description: Create a local Git commit for the requested changes on the current branch. Use when the user invokes $hay-commit or asks to commit. Code review and GitLab merge requests are separate workflows.
---

# Hay Commit

Create a local commit only. Do not check or create runbooks, run review or validation, push, create or update an MR, merge, or deploy as part of this skill. If the user also requests review or an MR, run `$hay-code-review` or `$hay-pr` separately as requested.

1. Read applicable project instructions. Inspect `git status --short`, current branch, and staged and unstaged diffs.
2. Identify intended files and hunks. Stage only requested work. Do not include credentials, unrelated user edits, or generated artifacts such as `graphify-out/`. When the task explicitly asks to stop tracking a generated file, check whether it is tracked: `.gitignore` does not untrack existing files. Stage only the requested index removal (for example, `git rm --cached -- path`) and verify any local runtime copy remains intact. When the user says not to bring Graphify, also exclude Graphify-specific hooks, config, dependencies, and docs changes. Preserve unrelated staged and unstaged work; stop if the exact intended content cannot be committed without disturbing it.
3. Inspect the exact content the commit will include, including any previously staged changes. If no intended changes exist, stop and report that. Do not guess when scope is ambiguous.
4. Create one commit unless the user requests a different split. Use `type: imperative lowercase description`, at most 72 characters, with no final period. Use `fix`, `feat`, `refactor`, `test`, `docs`, `chore`, or the repository's established type. Preserve the current branch; do not create a branch, amend, or reset as part of this skill.
5. Report the branch, commit SHA, and subject. Do not imply that review, validation, or push ran.
