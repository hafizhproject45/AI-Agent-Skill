# OpenAI Codex

For Codex CLI versions supporting Agent Skills, install selected skill folders in `$CODEX_HOME/skills/<skill-name>/` (often `~/.codex/skills/`). Each folder must contain `SKILL.md`. Project-scoped skills may be placed in the supported project skill directory for the installed Codex version.

Check current Codex documentation for discovery rules and reload behavior. Translate tool-specific steps (for example, Hermes `clarify`, `terminal`, or `read_file`) to Codex capabilities; do not assume tool names or interaction interfaces are identical.