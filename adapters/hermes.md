# Hermes

Hermes skills are Markdown `SKILL.md` files in named skill directories. Import the repository through Hermes' skill manager when supported by the installed version, or copy selected directories under the active profile's `skills/` directory.

Use the profile-aware path for installation; avoid hardcoding another user's home directory. Verify each skill appears in the skill list after installation (a new session may be needed for loader refresh).

Hermes clarification timeout is a config setting, not a skill feature. Set `agent.clarify_timeout: 0` in the active profile's config; platform UI lifetimes may be separate. Keep the portable example in `config/hermes.example.yaml` as reference, not a wholesale replacement.