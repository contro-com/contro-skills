# Setup Flow

Use this reference when the user asks to set up Contro Agentic Card from scratch, connect a new agent host, recover a lost setup token, or understand the user-facing setup sequence.

## Setup Model

Agentic card setup is complete only when the wallet user has:

1. Created an Agent.
2. Created or selected a Budget.
3. Assigned that Budget to the Agent during setup.
4. Revealed the copy-once setup token.
5. Installed the MCP URL and token into the user's chosen agent host.

Seeing example Agents or Budgets is not setup completion. A user with any existing Agent should be treated as having a Connected Agent and should use the connected-agent surface, then explicitly start setup again only when adding another Agent.

## Preconditions

Ask for non-sensitive context only:

- Target agent host: Claude Desktop, Codex, ChatGPT, Cursor, OpenCode, or custom MCP client.
- Whether the user has access to Contro Mobile or passkey-backed Contro web.
- Whether they are signing up, signing in, or adding another Agent.

Do not ask for:

- Contro password, passkey secret, 2FA code, setup token, agent token, PAN, CVV, expiry, OTP, reveal URL, provider credential, or checkout cookie.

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
9. Choose "Show setup token".
10. Copy the MCP URL and setup token directly into the agent host.
11. Confirm the host can discover the Contro MCP tools.

Important setup boundaries:

- Setup token reveal requires exactly one setup Budget assignment plus explicit "Show setup token".
- The setup token is shown once. There is no same-Agent token retrieval, regeneration, or re-show path.
- A setup-pending Agent can be resumed until the setup window expires.
- If setup expires before token issuance, start a fresh setup.
- Additional Budget assignments for active Agents are outside the first setup slice unless Contro exposes that UI.

## Generic MCP Host Configuration

Use the exact MCP URL and token shown by Contro. Do not invent a production host.

Generic Streamable HTTP shape:

```json
{
  "mcpServers": {
    "contro": {
      "url": "{MCP_URL_SHOWN_BY_CONTRO}",
      "headers": {
        "Authorization": "Bearer {SETUP_TOKEN_SHOWN_ONCE_BY_CONTRO}"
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
4. No card data, setup token, or reveal URL is printed during verification.

## Lost Token Recovery

If the user lost the setup token:

1. State that the old token cannot be retrieved or shown again.
2. Send the user to Contro's trusted surface.
3. Have them choose the lost-token or start-over recovery path.
4. Contro should require fresh setup step-up.
5. Contro revokes the active Agent with reason `lost_setup_token`.
6. The user starts a fresh Agent setup. Existing Agent name and Budget may be suggested, but the Budget must be reviewed and assigned again.

Do not imply that Contro, the agent host, or support can recover the plaintext token.
