# Setup Flow

Use this reference when the user asks to set up Contro Agentic Card from scratch, connect a new agent host via OAuth + QR or the Pairing fallback, redeem a Pairing instruction, recover from an expired Pairing code, or understand the user-facing setup sequence.

## Connect Model

Connection and Budget are independent. Connecting an agent makes it authenticated with usable MCP credentials but with zero spend ability; spend is gated separately by Budget assignment, enforced at `request_payment`.

There are two connect paths:

- **OAuth + QR (primary).** The MCP client drives OAuth 2.1 authorization-code + PKCE automatically off a `401` + `WWW-Authenticate` challenge on the Contro MCP endpoint. The user authenticates and consents by scanning the QR on Contro's `/authorize` page with Contro Mobile and approving with setup step-up. The browser page is only a relay; tokens are exchanged by the client. Nothing is pasted into chat.
- **Pairing code (fallback).** For browser-incapable hosts. The user creates an Agent, copies the one-line Pairing instruction, and the agent redeems the Pairing code for MCP configuration.

An agent is **connected** once either path completes. It reaches **Connected, no-budget** until a Budget is assigned or an agent-submitted Budget proposal is approved.

Seeing example Agents or Budgets is not connection completion. A user with any existing Agent should be treated as having a Connected Agent and should use the connected-agent surface, then explicitly start a new connection only when adding another Agent.

## Preconditions

Ask for non-sensitive context only:

- Target agent host: Claude Desktop, Codex, ChatGPT, Cursor, OpenCode, or custom MCP client.
- Whether the user has access to Contro Mobile or passkey-backed Contro web.
- Whether they are signing up, signing in, or adding another Agent.

Do not ask for:

- Contro password, passkey secret, 2FA code, setup token, OAuth access/refresh token, Agent bearer token, PAN, CVV, expiry, OTP, reveal URL, provider credential, or checkout cookie.

Safe to receive in chat:

- A Pairing instruction such as `Connect Contro with pairing code: AB2C-45AD`.
- A Pairing instruction with an explicit API URL, such as `Connect Contro using this {PAIRING_URL}/AB2C-45AD`.

## Readiness Checklist

Guide the user through Contro's trusted first-party surface:

1. Sign up or sign in.
2. Enroll passkey or 2FA so setup step-up can be completed.
3. Review Agentic card readiness.
4. Complete Wallet KYC and card eligibility before Mandate approval, silent release, or card release. Wallet KYC is not required before connecting an agent or creating a Budget.
5. Set up a trusted approval channel. In V1, this normally means Contro Mobile, which is also the device that approves OAuth + QR connections and Budget proposals.

If readiness reports a blocker:

- `kyc_required`: tell the user to complete Wallet KYC in Contro.
- `card_not_eligible`: tell the user to apply for or select an eligible Contro card.
- `approval_channel_required`: tell the user to set up Contro Mobile or another trusted approval channel.

## OAuth + QR Connect Sequence (Primary)

Give these steps to the user as a guided checklist:

1. In the agent host, add the Contro MCP server by its URL (no token). A spec-compliant host detects the `401` + `WWW-Authenticate` challenge and begins OAuth 2.1 + PKCE.
2. The host opens Contro's `/authorize` page, which renders a QR encoding only an opaque pending-connect-authorization id (not a credential, not a magic link).
3. Open Contro Mobile and scan the QR. The app opens the Connect consent for that pending authorization.
4. Review the Connect consent: requesting client name, redirect-target host, connect-only scopes, and — for loopback (`localhost`/`127.0.0.1`) redirects — the localhost-impersonation caveat.
5. Approve with setup step-up (passkey or 2FA). Connect is a setup-level action; it releases no payment authority.
6. The `/authorize` page detects approval and redirects the authorization code back to the host, which exchanges it for OAuth tokens. The host stores and refreshes these itself.
7. Confirm the host can discover the Contro MCP tools and call `list_budgets`.

Important connect boundaries:

- Connection requires no Budget. A freshly connected Agent is Connected, no-budget until a Budget is assigned.
- Approval is cryptographically bound to the exact authorize request (PKCE challenge, `state`, RFC 8707 `resource`). Each pending-connect id is single-use; approving one connection can never release the code for another.
- Only an authenticated Contro Mobile session can act on the QR. Never approve a connection from the agent's own browser or a plain web URL.
- The user reviews the redirect host before approving. If it is unexpected, do not approve — this defeats redirect-phishing / confused-deputy.
- Access tokens are short-lived (~15 min); refresh tokens rotate on each use with a sliding 30-day window. A connection untouched for 30 days requires re-scanning the QR to re-connect.

## Pairing Connect Sequence (Fallback)

For browser-incapable hosts that cannot drive OAuth:

1. Open Contro Mobile or passkey-backed Contro web.
2. Go to the Agentic Card or Agents and Budgets entry and start a new Agent.
3. Complete the setup step-up when Contro asks for passkey or 2FA.
4. Name the Agent after the host, for example "My Claude" or "Work Codex".
5. Copy the Pairing instruction.
6. Paste the Pairing instruction into the intended agent chat or trusted host installer.
7. Confirm the host can discover the Contro MCP tools.

Important Pairing boundaries:

- No Budget assignment is required to issue a Pairing code; connection is decoupled from Budget.
- Mobile/Web copy a Pairing instruction, not the MCP URL, MCP config, or Agent bearer token.
- The Pairing code is short-lived and one-time. Before redemption, the user can generate a new Pairing code for the same Pairing pending Agent. After redemption, there is no same-Agent bearer token retrieval or re-show path.
- A setup-pending Agent can be resumed until the setup window expires.
- If setup expires before Pairing redemption, start a fresh setup.

## Assigning a Budget After Connecting

A Connected Agent has no spend ability until a Budget is assigned. Either:

- The user creates or selects a Budget in Contro and assigns it to the Agent, reviewing amount, currency, window, per-payment cap, expiry, MCC allowlist, silent release state, and 3DS OTP relay state; or
- The agent submits a Budget proposal via `request_budget`, which the user reviews and approves on Contro Mobile. The agent's proposed `silent_release_enabled` and `three_ds_otp_relay_enabled` render OFF and are shown only as informational "agent requested" badges; the user alone enables them, escalating to passkey-backed authority step-up.

## Pairing Instruction Handling

When the user says something like `Connect Contro with pairing code: AB2C-45AD`:

1. Treat it as setup intent, not a payment request.
2. Redeem the Pairing code through the Contro Pairing endpoint. If the instruction includes a URL, use that URL. If it only includes a code, use Contro production defaults.
3. Use the returned MCP configuration to configure the host under the user-level server name `contro`.
4. Do not print, summarize, or ask the user to paste the Agent bearer token. It appears only inside the returned host configuration flow.
5. Verify tool discovery, then call `list_budgets`.

### Agent-Side Pairing Redemption

Redeem a Pairing instruction like a normal MCP host installer:

1. Make exactly one `POST` request to the Pairing URL. Do not use `GET`; do not inspect or modify the Contro API implementation.
2. Read the full response body before declaring success. Some clients can see `201 Created` before they have parsed the JSON body that contains the one-time MCP credential.
3. Parse the returned host config shape directly:
   - `mcpServers.contro.url`
   - `mcpServers.contro.headers.Authorization`
   - fall back to `mcp.url` and `mcp.headers.Authorization` only if the top-level `mcpServers` shape is absent.
4. Store the credential immediately in the host's secure credential store, user environment variable, or user-level MCP config flow. If the host expects a bearer-token environment variable, store only the token value after removing the leading `Bearer ` prefix.
5. Write only non-secret host config to files. For Codex, a safe user-level config shape is:

```toml
[mcp_servers.contro]
url = "{MCP_URL_RETURNED_BY_PAIRING_REDEMPTION}"
bearer_token_env_var = "CONTRO_AGENTIC_CARD_TOKEN"
```

6. Print only non-sensitive confirmation fields such as HTTP status, Agent status, Agent token prefix, MCP URL, and discovered tool names. Never print the full `Authorization` header or Agent bearer token.

If writing a small redemption script, make it boring and deterministic:

- Use a timeout long enough for the Contro API to respond, but do not retry automatically after a timeout. Pairing codes are one-time.
- Prefer normal JSON body reads when they work. If using streaming HTTP, stop as soon as the declared `Content-Length` bytes have been read; do not wait for the TCP connection to close.
- Persist the token before any optional verification. Verification can be retried; Pairing redemption cannot.
- If the API returns success but the client crashes before persisting the token, tell the user to revoke or delete that active Agent in Contro and create a fresh Pairing code. Do not claim the token can be recovered from Agent status, token prefix, logs, or support output.

## Generic MCP Host Configuration

Use the MCP configuration returned by Pairing redemption. Do not invent or override the MCP host.

Generic Streamable HTTP shape:

```json
{
  "mcpServers": {
    "contro": {
      "url": "{MCP_URL_RETURNED_BY_PAIRING_REDEMPTION}",
      "headers": {
        "Authorization": "Bearer {AGENT_BEARER_TOKEN_RETURNED_TO_HOST_CONFIG}"
      }
    }
  }
}
```

If a host has a secure credential store or UI token field, prefer that over editing a JSON file. If a host writes config to a repository file, stop and ask the user to choose a user-level config location instead.

## Verification

After setup, verify only non-sensitive behavior:

1. The MCP server appears as `contro` or `contro-agentic-card`.
2. Tool discovery includes `list_budgets`, `request_budget`, `request_payment`, `get_payment`, and `cancel_payment`.
3. `list_budgets` returns the Budget the user assigned. For a Connected, no-budget Agent it is empty — that is expected until a Budget is assigned or a Budget proposal is approved.
4. No card data, OAuth token, Agent bearer token, or reveal URL is printed during verification.

## Pairing Recovery

If the user lost the Pairing instruction before redemption:

1. Send the user to Contro's trusted surface.
2. Have them choose "Generate new pairing code" for the same Pairing pending Agent.
3. Contro should require fresh setup step-up when the setup window is no longer live.
4. The user copies the new Pairing instruction.

If the host loses configuration after Pairing redemption, tell the user to revoke or reconnect the Agent in Contro. Do not imply that Contro, the agent host, or support can recover the plaintext Agent bearer token.
