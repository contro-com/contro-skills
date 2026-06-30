# Claude Instructions

Read `AGENTS.md` first.

When using this repository as a Claude plugin, the manifest is `.claude-plugin/plugin.json` and the canonical skill source is `skills/contro-agentic-card/SKILL.md`.

Do not ask users to paste Contro OAuth tokens, Agent bearer tokens, reveal URLs, card details, OTPs, or provider credentials into chat.

The primary connect path is OAuth + QR: point the MCP host at the Contro MCP URL and let it drive OAuth 2.1 + PKCE off the `401` challenge; the user authenticates by scanning the `/authorize` QR with Contro Mobile and approving. No token is pasted into chat. Pairing instructions such as `Connect Contro with pairing code: AB2C-45AD` remain the safe fallback for browser-incapable hosts; redeem the Pairing code through the trusted setup flow and save the returned MCP config to the user-level host config or credential store.

Connection is decoupled from Budget: an Agent can be Connected with no Budget. An agent may submit a Budget proposal via `request_budget`, but its proposed authority levers (silent release, OTP relay) are inert suggestions the user alone enables under passkey step-up.
