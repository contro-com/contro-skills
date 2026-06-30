# MCP Tools

Use this reference when an agent is connected to Contro MCP and needs to discover Budgets, request payment authority, poll Mandates, cancel Mandates, or handle payment state.

## Server

The implemented MCP server name is `contro-agentic-card`. In user-facing host configs it is usually registered as `contro`.

The implemented route path is `/v1/mcp` on the Contro API host. Use the MCP URL the host obtained at connect time; do not hardcode an environment-specific host.

Credentials come from one of two connect paths:

- **OAuth + QR (primary):** the host obtains short-lived opaque OAuth access tokens (and rotating refresh tokens) via OAuth 2.1 + PKCE, discovered off a `401` + `WWW-Authenticate: Bearer resource_metadata=...` challenge on `/v1/mcp`. Discovery documents are served at `/.well-known/oauth-protected-resource/v1/mcp` and `/.well-known/oauth-authorization-server/v1`. The host manages token refresh; the access token is presented on every MCP call.
- **Pairing (fallback):** an Agent bearer token issued during Pairing redemption.

Treat any of these credentials as sensitive and keep them in the host config or credential store; never print them.

## Tool Index

Tools:

- `list_budgets`: read-only. Lists Budgets assigned to the active Agent. Empty for a Connected, no-budget Agent.
- `request_budget`: side-effectful. Submits a Budget proposal for the user to approve on Contro Mobile. Use when the Agent has no usable Budget and the user wants the agent to suggest one.
- `request_payment`: side-effectful. Creates or replays a Mandate for a specific purchase intent.
- `get_payment`: read-only. Gets current Mandate state and may expose a sensitive reveal handle when released.
- `cancel_payment`: side-effectful. Cancels a pending or unrevealed released Mandate where possible.

Read scope is required for `list_budgets` and `get_payment`. Pay scope is required for `request_budget`, `request_payment`, and `cancel_payment`. Holding `pay` does not grant spend: spend is gated entirely by Budget assignment, checked at `request_payment`.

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

If no active assigned Budget is available, do not request payment authority. Ask the user to create or assign a Budget in Contro, or offer to submit a Budget proposal with `request_budget`.

## `request_budget`

Submits a Budget proposal: an agent-originated, user-pending request to create and assign a Budget. Use it when the Agent is Connected with no usable Budget and the user wants the agent to propose one. It is not a Budget and does not grant spend; the user must approve it on Contro Mobile.

Current input fields:

```json
{
  "name": "Groceries",
  "amount": "200.0000",
  "currency": "USD",
  "window": "month",
  "per_payment_cap": "50.0000",
  "expires_at": "2026-12-31T00:00:00.000Z",
  "mcc_allowlist": ["5411"],
  "rationale": "Weekly grocery runs"
}
```

Field rules:

- `name`, `amount`, `currency`, `expires_at` are required. `amount` and `per_payment_cap` are canonical decimal strings (1–4 fractional digits).
- `window`: one of `day`, `week`, `month`, `none`.
- `mcc_allowlist`: optional list of 4-digit MCCs, or `null`.
- `card_id`: optional suggested card; the user confirms the rail, it is not an agent-set binding.
- `rationale`: optional short justification shown to the user.
- `silent_release_enabled` / `three_ds_otp_relay_enabled`: may be proposed, but are **inert**. They render OFF on the approval screen and appear only as informational "agent requested" badges. The user alone enables them, which escalates approval to passkey-backed authority step-up. Do not imply the agent can turn them on.

Outcome: a `pending` Budget proposal delivered to the user's trusted approval channel. Approval is out-of-band on the user's phone — **you will not be notified**. After submitting, tell the user to approve on Contro Mobile, then poll `list_budgets` for the result (see State Handling) rather than blocking on a chat reply. Do not assume approval, do not retry payment until the Budget shows up, and submit one proposal per stable intent — do not resubmit to nudge the user.

## `request_payment`

Call only after the user asked for a specific purchase and the agent has enough checkout context.

Sequence it late: first fill every non-card checkout field (contact, shipping, shipping method, billing address, coupons) so only the card fields remain, then call `request_payment`. The released reveal is short-lived and single-fetch; requesting it before the rest of the form is done burns the window on form-filling and is a common cause of reveal expiry and `request_payment`/checkout timeouts.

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

**Record the `mandate_id` from the response the moment `request_payment` returns** — on any outcome that carries one (`released`, `pending_approval`, `replayed`, or a `duplicate_active_mandate` error that echoes the existing Mandate). You need it to poll `get_payment` or `cancel_payment`, and it is the only handle to the Mandate — there is no list-Mandates tool, and the mobile app may not display the ID. Losing it strands the Mandate until it expires.

Expected outcomes:

- `released`: Contro released bounded credential authority. Fetch reveal only when ready to fill checkout.
- `pending_approval`: Contro is waiting for trusted user approval on Contro Mobile. Approval is out-of-band — **you will not be notified**. Tell the user to approve, then poll `get_payment` with the `mandate_id` for the result (see State Handling); proceed when `released`. Do not retry with a new `cart_hash` or resubmit to nudge the user.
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

- `pending_approval`: tell the user to approve, then actually poll (`get_payment`, or `list_budgets` for a Budget proposal) yourself in the same turn — sleep an unobtrusive interval (~10–15s), re-check, and keep looping until `released`/terminal or a few minutes pass. Do not announce "I'll check back shortly" and then stop and wait for a chat reply — that is not polling; either loop now using your wait/sleep capability, or, only if the host truly gives you no way to sleep, say plainly "let me know once you've approved." Polling promptly also preserves the short single-fetch reveal window.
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
- `budget_not_assigned`: the Agent is Connected with no Budget. Ask the user to assign a Budget, or offer to submit a Budget proposal with `request_budget`.
- `budget_paused`: user must resume the Budget.
- `per_payment_cap`: lower the amount or have the user raise the cap in Contro.
- `mcc_not_allowed`: use an allowed merchant category or have the user update the Budget.
- `insufficient_balance`: user must add funds before payment can be requested.
- `duplicate_active_mandate`: an active Mandate already exists for this intent. The error carries the existing `mandate_id` (in `error.mandate_id`) — use it to `get_payment` (reuse it) or `cancel_payment`. Do not ask the user for the ID; it is in the error. Only if it is somehow absent, tell the user to cancel or revoke the Mandate/Budget on Contro Mobile, then retry.

Do not create a new Mandate to work around a denial.
