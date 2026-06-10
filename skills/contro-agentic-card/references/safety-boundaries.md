# Safety Boundaries

Use this reference for sensitive data handling, refusal decisions, host retention questions, reveal behavior, 3DS, cancellations, and troubleshooting.

## Sensitive Data

Never request, display, log, store, paste, summarize, screenshot, or commit:

- Setup tokens or Agent bearer tokens.
- Reveal URLs or reveal token payloads.
- PAN, CVV, expiry, billing address, or primary card details.
- OTPs or 3DS codes, unless Contro explicitly relays an OTP for a live Mandate and the agent uses it immediately for that checkout.
- Provider credentials, raw provider payloads, checkout cookies, session cookies, or auth headers.
- User documents or PII beyond what the trusted Contro surface asks the user to provide.

Safe to discuss:

- Agent display name.
- Budget name and policy limits.
- Mandate ID.
- Merchant name or domain.
- Amount cap and currency.
- Safe reason codes.
- Non-sensitive audit or support references.
- Pairing instructions and short-lived Pairing codes.

## Refusal Rules

Refuse or stop when the user asks the agent to:

- Bypass Contro approval, Budget limits, MCC limits, card-network controls, provider declines, or 3DS.
- Split a purchase to avoid Budget or per-payment caps.
- Store card details, setup tokens, Agent bearer tokens, reveal URLs, OTPs, checkout cookies, or provider credentials.
- Reuse an old reveal URL, consumed reveal, expired approval, revoked Agent, revoked Budget, or terminal Mandate.
- Approve a Mandate from an untrusted surface controlled by the agent or merchant.

Use this wording pattern:

> I cannot bypass Contro's payment controls or handle card secrets in chat. I can help you update the trusted Contro setup or retry after Contro says the blocker is fixed.

## Clarify Before Payment

Ask a follow-up question before `request_payment` if any of these are unclear:

- Merchant identity or seller.
- Maximum total amount, including tax, shipping, fees, preauthorization buffer, and tip policy.
- Currency.
- Exact item or service.
- Quantity, dates, delivery, seat, or plan tier.
- Subscription, trial, renewal, cancellation, refundability, or recurring charge terms.
- Whether a material change happened after an earlier Mandate.

Do not call `request_payment` for vague intent such as "buy something good" or "use my Contro card if needed."

## Reveal Handling

Reveal is a single-fetch, short-lived sensitive handle that returns payment credential details outside the MCP transcript.

Agent behavior:

1. Fetch reveal only when the checkout form is ready.
2. Fill the merchant checkout immediately.
3. Do not echo returned card data to the user.
4. Do not save card data in memory beyond the immediate checkout task when host controls allow cleanup.
5. Do not retry reveal after it is consumed or expired.
6. If reveal fails, call `get_payment` and follow the state or safe reason.

If the user asks to see the card details, decline and explain that Contro handles card data through the reveal flow for checkout only.

## 3DS Handling

Default V1 behavior is user-phone 3DS completion. Do not ask the user to paste OTPs into chat.

If Contro explicitly returns a live `three_ds_otp` for the current Mandate:

- Use it only for that checkout and before expiry.
- Never log it.
- Never display it unless the host requires visible user confirmation and no safer path exists.
- Do not reuse it for another merchant, amount, or Mandate.

If 3DS is required and no OTP relay is present, tell the user to complete the challenge on the trusted device.

## Duplicate and Retry Rules

- Same purchase intent: reuse the same `cart_hash`.
- Same request attempt after a pre-Mandate blocker is fixed: reuse the same `idempotency_key`.
- Materially changed purchase: cancel the old Mandate where possible, then create a new `cart_hash`.
- Existing pending or released Mandate: poll or reuse it. Do not create a second request to get another approval push or reveal.
- Terminal denial or rejection: stop unless the user changes the purchase intent or fixes the exact blocker in Contro.

## Host Configuration Safety

Guide users toward user-level or app-level MCP config, not repository files.

If a host only supports project-local config:

1. Warn that Agent bearer tokens must not be committed or shared.
2. Recommend a user-level config, secret manager, or OS credential store if available.
3. If the user insists on project config, do not ask them to paste the token into chat. Give placeholder config only and tell them to fill it locally.

## Troubleshooting Decision Tree

- Tool discovery missing: confirm MCP URL, server enabled, and host supports Streamable HTTP.
- Unauthorized: token may be missing, expired, revoked, or pasted into the wrong host field. Do not ask the user to share it.
- `budget_not_assigned`: send user to Contro setup to assign a Budget.
- `kyc_required`: send user to Wallet KYC.
- `card_not_eligible`: send user to card eligibility or application flow.
- `approval_channel_required`: send user to Contro Mobile or trusted approval-channel setup.
- `per_payment_cap`: ask whether the user wants to lower the purchase amount or update the Budget in Contro.
- `mcc_not_allowed`: explain that this merchant category is outside the Budget policy.
- `insufficient_balance`: send user to add funds before requesting payment.
- `duplicate_active_mandate`: call `get_payment` for the existing Mandate and continue from its state.
- Reveal consumed or expired: do not fetch again; inspect Mandate state and merchant outcome before asking for a fresh request.
