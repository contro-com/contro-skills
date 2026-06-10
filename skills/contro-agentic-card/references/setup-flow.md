# Setup Flow

Use this reference when the user asks to set up Contro Agentic Card from scratch, connect a new agent host, redeem a Pairing instruction, recover from an expired Pairing code, or understand the user-facing setup sequence.

## Setup Model

Agentic card setup is complete only when the wallet user has:

1. Created an Agent.
2. Created or selected a Budget.
3. Assigned that Budget to the Agent during setup.
4. Copied the one-line Pairing instruction.
5. The intended agent redeemed the Pairing code and installed the returned MCP configuration into the user's chosen agent host.

Seeing example Agents or Budgets is not setup completion. A user with any existing Agent should be treated as having a Connected Agent and should use the connected-agent surface, then explicitly start setup again only when adding another Agent.

## Preconditions

Ask for non-sensitive context only:

- Target agent host: Claude Desktop, Codex, ChatGPT, Cursor, OpenCode, or custom MCP client.
- Whether the user has access to Contro Mobile or passkey-backed Contro web.
- Whether they are signing up, signing in, or adding another Agent.

Do not ask for:

- Contro password, passkey secret, 2FA code, setup token, Agent bearer token, PAN, CVV, expiry, OTP, reveal URL, provider credential, or checkout cookie.

Safe to receive in chat:

- A Pairing instruction such as `Connect Contro with pairing code: AB2C-45AD`.
- A non-production Pairing instruction such as `Connect Contro using this http://localhost:3001/v1/agentic-card/pairing/AB2C-45AD`.

## Readiness Checklist

Guide the user through Contro's trusted first-party surface:

1. Sign up or sign in.
2. Enroll passkey or 2FA so setup step-up can be completed.
3. Review Agentic card readiness.
4. Complete Wallet KYC and card eligibility before Mandate approval, silent release, or card release. Wallet KYC is not required before creating the Agent and Budget.
5. Set up a trusted approval channel for non-silent Mandates. In V1, this normally means Contro Mobile.

If readiness reports a blocker:

- `kyc_required`: tell the user to complete Wallet KYC in Contro.
- `card_not_eligible`: tell the user to apply for or select an eligible Contro card.
- `approval_channel_required`: tell the user to set up Contro Mobile or another trusted approval channel.

## Trusted Setup Sequence

Give these steps to the user as a guided checklist:

1. Open Contro Mobile or passkey-backed Contro web.
2. Go to the Agentic Card or Agents and Budgets setup entry.
3. Start a new Agent setup.
4. Complete the setup step-up when Contro asks for passkey or 2FA.
5. Name the Agent after the host, for example "My Claude" or "Work Codex".
6. Create or select one Budget.
7. Review Budget amount, currency, window, per-payment cap, expiry, MCC allowlist if present, silent release state, and 3DS OTP relay state.
8. Choose "Use this Budget" to assign the setup Budget to the Agent.
9. Copy the Pairing instruction.
10. Paste the Pairing instruction into the intended agent chat or trusted host installer.
11. Confirm the host can discover the Contro MCP tools.

Important setup boundaries:

- Pairing code issuance requires exactly one setup Budget assignment plus an explicit connect action.
- Mobile/Web copy a Pairing instruction, not the MCP URL, MCP config, or Agent bearer token.
- The Pairing code is short-lived and one-time. Before redemption, the user can generate a new Pairing code for the same Pairing pending Agent. After redemption, there is no same-Agent bearer token retrieval or re-show path.
- A setup-pending Agent can be resumed until the setup window expires.
- If setup expires before Pairing redemption, start a fresh setup.
- Additional Budget assignments for active Agents are outside the first setup slice unless Contro exposes that UI.

## Pairing Instruction Handling

When the user says something like `Connect Contro with pairing code: AB2C-45AD`:

1. Treat it as setup intent, not a payment request.
2. Redeem the Pairing code through the Contro Pairing endpoint. If the instruction includes a URL, use that URL because it identifies a non-production API host. If it only includes a code, use Contro production defaults.
3. Use the returned MCP configuration to configure the host under the user-level server name `contro`.
4. Do not print, summarize, or ask the user to paste the Agent bearer token. It appears only inside the returned host configuration flow.
5. Verify tool discovery, then call `list_budgets`.

## Generic MCP Host Configuration

Use the MCP configuration returned by Pairing redemption. Do not invent a non-production host.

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
2. Tool discovery includes `list_budgets`, `request_payment`, `get_payment`, and `cancel_payment`.
3. `list_budgets` returns the Budget the user assigned.
4. No card data, Agent bearer token, or reveal URL is printed during verification.

## Pairing Recovery

If the user lost the Pairing instruction before redemption:

1. Send the user to Contro's trusted surface.
2. Have them choose "Generate new pairing code" for the same Pairing pending Agent.
3. Contro should require fresh setup step-up when the setup window is no longer live.
4. The user copies the new Pairing instruction.

If the host loses configuration after Pairing redemption, tell the user to revoke or reconnect the Agent in Contro. Do not imply that Contro, the agent host, or support can recover the plaintext Agent bearer token.
