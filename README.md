# AI Agent Skills

Reusable, agent-neutral workflows and configuration examples. Skills use the open `SKILL.md` convention and can be adapted for Hermes, Codex, Claude Code, and other agents that support Markdown skill instructions.

## Repository layout

- `skills/<skill-name>/SKILL.md` — portable skill instructions.
- `skills/<skill-name>/references/` — supporting guidance.
- `config/` — safe, documented examples; not a personal config backup.
- `adapters/` — agent-specific installation notes and optional metadata.

## Use with agents

- **Hermes:** install/import skills from the repository or copy skill folders into the active profile's skills directory. See `adapters/hermes.md`.
- **Codex:** copy skills into `$CODEX_HOME/skills/` (commonly `~/.codex/skills/`) and follow `adapters/codex.md`.
- **Claude Code:** place skills in `.claude/skills/<name>/SKILL.md` for a project or `~/.claude/skills/<name>/SKILL.md` for user scope. See `adapters/claude-code.md`.
- **Other agents:** point their skill loader at `skills/` or adapt the Markdown instructions to their conventions.

Each agent may require its own discovery metadata or tool names. The workflow guidance stays portable; adapt tool invocations to available tools and never assume Hermes tool names exist elsewhere.

## Configuration safety

`config/hermes.example.yaml` is a sanitized example, not a drop-in personal backup. Provider names, models, paths, plugins, and keys vary by installation. Keep credentials in environment variables or secret managers; never commit `.env`, tokens, OAuth state, `auth.json`, private keys, session databases, or machine-specific paths. See `config/README.md`.

## Included workflows

- `hay-code-review` — evidence-based, read-only code review.
- `hay-commit` — scoped local commit workflow.
- `hay-commit-pr` — combined staging/production GitLab workflow.
- `hay-plan-prd` — problem-first PRD workflow.
- `hay-pr` — GitLab MR creation/update and verification.
- `hay-re-pr` — controlled production MR replacement.

The `hay-*` workflows retain GitLab-specific behavior and conventions. Review and customize organization-specific assumptions before using them elsewhere.