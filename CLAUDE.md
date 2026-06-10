# Claude Instructions

Read `AGENTS.md` first.

When using this repository as a Claude plugin, the manifest is `.claude-plugin/plugin.json` and the canonical skill source is `skills/contro-agentic-card/SKILL.md`.

Do not ask users to paste Contro Agent bearer tokens, reveal URLs, card details, OTPs, or provider credentials into chat. Pairing instructions such as `Connect Contro with pairing code: AB2C-45AD` are safe to receive; redeem the Pairing code through the trusted setup flow and save the returned MCP config to the user-level host config or credential store.
