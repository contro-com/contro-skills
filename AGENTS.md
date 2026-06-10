# Contro Skills Agent Instructions

This repository is the source package for installable Contro agent skills.

## Scope

- Canonical skills live under `skills/<skill-name>/SKILL.md`.
- Platform metadata lives in `.codex-plugin/`, `.claude-plugin/`, `.cursor-plugin/`, `.codex/`, `.openclaw/`, and `openclaw_template/`.
- Do not put this package under `.agents/skills` unless explicitly installing it for local use.

## Safety

- Never add real Contro setup tokens, agent tokens, reveal URLs, PAN, CVV, expiry, OTPs, provider credentials, checkout cookies, auth headers, or user PII.
- Examples must use placeholders such as `{MCP_URL_SHOWN_BY_CONTRO}` and `{SETUP_TOKEN_SHOWN_ONCE_BY_CONTRO}`.
- Do not hardcode production Contro URLs until the publishing surface is approved.

## Style

- Keep `SKILL.md` concise and move detailed guidance into `references/`.
- Prefer exact Contro terms: Agent, Budget, Mandate, Approval Request, Connected Agent, Agentic card readiness.
- Preserve the distinction that a Budget is a policy limit, not stored value.
- Preserve the distinction that a released Mandate is not a completed merchant payment.

## Validation

After changing package metadata or examples, run:

```bash
bun run validate
```

If your agent runtime provides a skill or plugin validator, run it against this repository before publishing.
