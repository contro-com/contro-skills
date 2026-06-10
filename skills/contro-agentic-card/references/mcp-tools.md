# MCP Tools

Use this reference when an agent is connected to Contro MCP and needs to discover Budgets, request payment authority, poll Mandates, cancel Mandates, or handle payment state.

## Server

The implemented MCP server name is `contro-agentic-card`. In user-facing host configs it is usually registered as `contro`.

The implemented route path is `/v1/mcp` on the Contro API host. Use the MCP URL returned by Pairing redemption; do not hardcode an environment-specific host.

The server uses an Agent bearer token issued during Pairing redemption. Treat that token as sensitive and keep it in the host config or credential store.

## Tool Index

Tools:

- `list_budgets`: read-only. Lists Budgets assigned to the active Agent token.
- `request_payment`: side-effectful. Creates or replays a Mandate for a specific purchase intent.
- `get_payment`: read-only. Gets current Mandate state and may expose a sensitive reveal handle when released.
- `cancel_payment`: side-effectful. Cancels a pending or unrevealed released Mandate where possible.

Read scope is required for `list_budgets` and `get_payment`. Pay scope is required for `request_payment` and `cancel_payment`.

## Money and Intent Fields

For current MCP `request_payment`, money must be a canonical decimal string with a decimal point and 1 to 4 fractional digits, such as `"25.0000"`. Do not pass numbers or implicit cents.

Use stable identifiers:

- `cart_hash`: stable for the same purchase intent. Change it only when the user materially changes merchant, amount cap, currency, item, quantity, date, seller, or subscription terms.
- `idempotency_key`: stable for retries of the same Contro request attempt. Reuse it when retrying after pre-Mandate blockers are fixed.

## `list_budgets`

Call before `request_payment`.

Input: no arguments.

Important output fields:

- `budget_id`
- `name`
- `amount`
- `currency`
- `window`
- `mcc_allowlist`
- `per_payment_cap`
- `expires_at`
- `silent_release_enabled`
- `three_ds_otp_relay_enabled`
- `status`

If no active assigned Budget is available, do not request payment authority. Ask the user to create or assign a Budget in Contro.

## `request_payment`

Call only after the user asked for a specific purchase and the agent has enough checkout context.

Current input fields:

```json
{
  "merchant_hint": "merchant.example",
  "amount_max": "25.0000",
  "currency": "USD",
  "cart_description": "Human-readable cart summary",
  "cart_hash": "stable-hash-for-this-user-intent",
  "idempotency_key": "stable-idempotency-key-for-this-attempt",
  "mcc": "5812"
}
```

Field rules:

- `merchant_hint`: merchant domain or normalized merchant name.
- `amount_max`: maximum authorized amount, not a settlement guarantee.
- `currency`: ISO 4217 code shown by checkout.
- `cart_description`: item or service, quantity, date, and relevant constraints.
- `cart_hash`: stable identifier for this purchase intent.
- `idempotency_key`: stable retry key for this request attempt.
- `mcc`: optional; include only when known from a trusted source.

Expected outcomes:

- `released`: Contro released bounded credential authority. Fetch reveal only when ready to fill checkout.
- `pending_approval`: Contro is waiting for trusted user approval. Wait or poll `get_payment`; do not retry with a new `cart_hash`.
- `replayed`: Contro returned an existing active Mandate for the same intent.
- Tool error with safe reason: stop or ask the user to fix the blocker in Contro.

## `get_payment`

Use after `pending_approval`, missed notifications, host reconnect, checkout uncertainty, or before deciding whether a Mandate is terminal.

Input:

```json
{
  "mandate_id": "{MANDATE_ID_FROM_CONTRO}"
}
```

The response may include:

- `payment.mandate_id`
- `payment.state`
- `payment.merchant_hint`
- `payment.amount_max`
- `payment.currency`
- `payment.cart_hash`
- `payment.cart_description`
- `payment.budget_id`
- `payment.consent_source`
- `payment.expires_at`
- `payment.reveal_url`, only when available and sensitive
- `payment.reveal_expires_at`, only when available
- `payment.three_ds_otp`, only when Contro explicitly enabled OTP relay for the Budget and window

If a reveal URL appears, treat it as a secret handle. Fetch it only when ready to fill checkout. Do not show it to the user, log it, paste it into chat, or save it in files.

## `cancel_payment`

Use when:

- The user cancels the purchase.
- Checkout is abandoned.
- Merchant, amount, currency, item, quantity, date, seller, or subscription terms materially change before authorization.
- The agent cannot safely finish checkout after a released but unrevealed Mandate.

Input:

```json
{
  "mandate_id": "{MANDATE_ID_FROM_CONTRO}",
  "reason": "User cancelled checkout before authorization"
}
```

Cancellation is forward-only. It can revoke a pending approval or freeze an unused released virtual credential where supported. It cannot reverse a merchant authorization that already happened.

## State Handling

- `pending_approval`: wait for trusted approval or poll `get_payment`.
- `released`: fetch reveal only at checkout fill time; released is not paid.
- `consumed`: checkout/card use has been attributed; report the merchant outcome.
- `rejected`: stop unless the user changes intent.
- `expired`: stop; ask before a fresh request.
- `revoked`: stop; tell the user to reconnect or update Contro if intended.
- `failed`: follow the safe reason; do not loop.

## Denial Handling

Common safe reasons:

- `kyc_required`: user must complete Wallet KYC in Contro.
- `card_not_eligible`: user needs an eligible Contro card.
- `approval_channel_required`: user must set up a trusted approval channel.
- `budget_not_assigned`: user must assign a Budget to the Agent.
- `budget_paused`: user must resume the Budget.
- `per_payment_cap`: lower the amount or have the user raise the cap in Contro.
- `mcc_not_allowed`: use an allowed merchant category or have the user update the Budget.
- `insufficient_balance`: user must add funds before payment can be requested.
- `duplicate_active_mandate`: reuse the existing active Mandate or wait for it to resolve.

Do not create a new Mandate to work around a denial.
