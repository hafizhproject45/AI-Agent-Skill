# Configuration examples

Examples are intentionally minimal and contain no secrets or machine-specific paths. Hermes reads user settings from its config file; use `hermes config set` to change active settings rather than copying this file over an existing setup.

## Scope

- Config is per agent/profile unless the agent documents shared global configuration.
- Hermes `agent.clarify_timeout: 0` disables its clarify wait timeout where supported by the running version/platform.
- Chat platforms may impose separate UI/button lifetimes. A platform's button expiry does not necessarily cancel the underlying Hermes wait.
- Do not assume settings transfer across agents: Codex, Claude Code, and other products have separate configuration schemas.

Copy only applicable, supported settings. Validate against the exact installed agent version and surface. Never add credentials to YAML; reference environment variables or a secret manager.