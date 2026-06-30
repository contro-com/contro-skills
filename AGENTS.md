# Contro Skills Agent Instructions

This repository is the source package for installable Contro agent skills.

## Scope

- Canonical skills live under `skills/<skill-name>/SKILL.md`.
- Platform metadata lives in `.codex-plugin/`, `.claude-plugin/`, `.cursor-plugin/`, `.codex/`, `.openclaw/`, and `openclaw_template/`.
- Do not put this package under `.agents/skills` unless explicitly installing it for local use.

## Safety

- Never add real Contro OAuth access/refresh tokens, authorization codes, PKCE verifiers, Agent bearer tokens, reveal URLs, PAN, CVV, expiry, OTPs, provider credentials, checkout cookies, auth headers, or user PII.
- The OAuth + QR connect flow exchanges tokens directly between host and Contro; never instruct users to paste OAuth tokens into chat. Pairing instructions and short-lived Pairing codes are safe to mention in examples, but examples must never include real Agent bearer tokens. Use placeholders such as `{MCP_URL_RETURNED_BY_PAIRING_REDEMPTION}` and `{AGENT_BEARER_TOKEN_RETURNED_TO_HOST_CONFIG}` for host config examples.
- Do not hardcode production Contro URLs until the publishing surface is approved.

## Style

- Keep `SKILL.md` concise and move detailed guidance into `references/`.
- Prefer exact Contro terms: Agent, Budget, Budget proposal, Mandate, Approval Request, Connected Agent, OAuth + QR connect, Connect consent, OAuth tokens, Pairing code, Pairing instruction, Agent bearer token, Agentic card readiness.
- Preserve the distinction that a Budget is a policy limit, not stored value.
- Preserve the distinction that a released Mandate is not a completed merchant payment.
- Preserve the distinction that connection is decoupled from Budget: a Connected, no-budget Agent has credentials but zero spend ability.
- Preserve the distinction that an agent's proposed authority levers (silent release, OTP relay) are inert suggestions the user alone enables under passkey step-up.

## Validation

After changing package metadata or examples, run:

```bash
bun run validate
```

If your agent runtime provides a skill or plugin validator, run it against this repository before publishing.
