---
title: Release Notes & Operational Considerations
summary: ' Release notes'
tags:
- partner-pilot-preview-https-documentation-ixopay-com-modules-docs-payment-agent-support-release-notes-current-release-v016-direct-link-partner-pilot-preview
- release-provides-https-documentation-ixopay-com-modules-docs-payment-agent-support-release-notes-release-provides-direct-link-release-provides
- operational-boundaries-pre-production-requirements-https-documentation-ixopay-com-modules-docs-payment-agent-support-release-notes-operational-boundaries-pre-production-requirements-direct-link-operational-boundaries-pre-production-requirements
- change-log-https-documentation-ixopay-com-modules-docs-payment-agent-support-release-notes-change-log-direct-link-change-log
- preview-https-documentation-ixopay-com-modules-docs-payment-agent-support-release-notes-preview-direct-link-preview
- https-documentation-ixopay-com-modules-docs-payment-agent-support-release-notes-direct-link
- api
- webhook
- jwt
- tokenex
source_url: https://documentation.ixopay.com/modules/docs/payment-agent/support/release-notes
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Support
  * Release notes

# Release Notes & Operational Considerations
## v0.2.0 partner-pilot preview[​](https://documentation.ixopay.com/modules/docs/payment-agent/support/release-notes#current-release-v016 "Direct link to v0.2.0 partner-pilot preview")
These guides cover the Payment Agent v0.2.0 preview. Check `version` and `buildSha` at `/health` for your environment. The discovery manifest has its own schema version, `0.0.4`.
Beta
This API is currently in its beta phase and is provided on an "as is" and "as available" basis. It may contain bugs, errors, or other issues and is subject to changes without prior notice. Thank you for your understanding.
This is a **sandbox and partner-pilot release**. Read the operational boundaries below before you process live card traffic.
## What the release provides[​](https://documentation.ixopay.com/modules/docs/payment-agent/support/release-notes#what-the-release-provides "Direct link to What the release provides")
**Cart binding**
  * `/v1/negotiate` locks a cart and returns an RFC 8785 JCS + SHA-256 Invoice Hash. It rejects non-positive amounts, empty item lists, and carts where `amount` is not `sum(price × qty) + taxCents + shippingCents` (`400 INVALID_CART_STRUCTURE`).
  * `/v1/transact` and `/v1/checkout/complete` verify the submitted cart against the negotiated session hash and end the session on any difference (`401 INVOICE_HASH_MISMATCH`).
  * `/v1/checkout/complete` requires a pre-negotiated `sessionId` and refuses a second completion of the same session or token (`409 INVALID_STATE_TRANSITION`).

**Mastercard Agent Pay (AP4M)**
  * Four-layer ES256 SD-JWT verification, with issuer keys configured for your account.
  * `layer3a` and `layer3b` must carry a signed invoice-hash claim that matches the canonical cart hash. The same applies to `/v1/transact/split`.
  * A settled mandate cannot be replayed (`401 NONCE_REPLAY_DETECTED`).

**Visa Trusted Agent Protocol (TAP)**
  * RFC 9421 signatures (Ed25519, RSA-PSS), with nonce replay protection and clock-skew checks. Sign the method, host and path you actually call.
  * `body.paymentContainer.invoiceHash` is required inside the signed body and must equal the canonical cart hash.

**Spending rules and step-up**
  * L2 mandate rules: `validUntil`, currency, merchant and item allow-lists, and a budget cap, including rules carried in the signed AP4M `layer2` token.
  * A request-level budget denial can include a pilot step-up challenge. A budget denial from the signed AP4M mandate can end the session without one.

**Settlement records**
  * Every settled transaction is recorded for `/v1/audit/proof` (`404 TRANSACTION_NOT_FOUND` for unknown IDs).
  * `POST /v1/refund` enforces a cumulative balance per transaction and returns `404 ORIGINAL_TRANSACTION_NOT_FOUND` for unknown IDs.
  * A canonical receipt is returned with each settlement.

**Webhooks**
  * The gateway queues events for registered tenant destinations. For a request-supplied or default URL it attempts delivery in process. Register a fixed public HTTPS receiver and reconcile missing events. Delivery and destination restrictions depend on the environment.

**Security controls**
  * The application supports a configured gateway key via `X-API-Key` or Bearer authentication. Confirm the authentication enforced at your managed gateway origin. TokenEx iFrame credentials remain on the merchant server.
  * In production, built-in sandbox signing keys are rejected, and the webhook and consent secrets are specific to your account.
  * WebMCP transact-tier tools require single-use, session-bound consent tokens.
  * `TOKENEX_REST` rejects raw card numbers and requires an authenticated agent ID and a formatted vault token.

* * *
## Operational boundaries and pre-production requirements[​](https://documentation.ixopay.com/modules/docs/payment-agent/support/release-notes#operational-boundaries-and-pre-production-requirements "Direct link to Operational boundaries and pre-production requirements")
  1. **Gateway and processor records.** Checkout and refund success codes acknowledge gateway records. `authCode`, `payment.settled` and `refund.settled` do not establish a processor outcome. Agree with your processor which confirmation permits fulfillment or confirms a customer credit, and match it to your order before acting.
  2. **Session lifetime.** A locked cart lasts 300 seconds and a session settles once. If you receive an expired-lock or `INVALID_STATE_TRANSITION` error, start again from `/v1/negotiate`. Archive audit proof bundles yourself when a transaction settles, and ask your [IXOPAY](https://www.ixopay.com) integration manager how long audit records are retained.
  3. **Passkey pilot.** The challenge and signature checks use a configured credential. Require engineering confirmation of per-buyer enrollment, origin, relying-party ID and user verification before using a live passkey approval flow.
  4. **Production configuration.** IXOPAY configures production keys, vault credentials and secrets for your account. Before go-live, confirm with your integration manager that the keys for verifying Mastercard and Visa mandates, your vault credentials and your webhook signing secret are in place. See [Account Configuration](https://documentation.ixopay.com/modules/docs/payment-agent/reference/configuration-reference).
  5. **Your own validation.** The Payment Agent does not know your catalog. Price carts on your server, and keep your own order and refund ledgers.

Work through the [Go-Live Checklist](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/go-live-checklist) before launch.
* * *
## Change log[​](https://documentation.ixopay.com/modules/docs/payment-agent/support/release-notes#change-log "Direct link to Change log")
### 0.2.0 preview[​](https://documentation.ixopay.com/modules/docs/payment-agent/support/release-notes#020-preview "Direct link to 0.2.0 preview")
  * Visa TAP adds browsing authentication for discovery and negotiation and advertises credential modes in the discovery manifest. Confirm Visa certification and production availability with your integration manager.
  * Tenant-scoped storage supports sessions, replay checks, transaction records and registered webhook deliveries. Confirm storage and retention for your environment.
  * Readiness checks the configured store. Payment API responses include a request reference for support.

### 0.1.6[​](https://documentation.ixopay.com/modules/docs/payment-agent/support/release-notes#016 "Direct link to 0.1.6")
First documented sandbox release.