---
title: Go-Live Checklist
summary: ' Testing and go-live  Go-live checklist'
tags:
- environment-credentials-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-live-checklist-environment-credentials-direct-link-environment-credentials
- server-side-integration-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-live-checklist-server-side-integration-direct-link-server-side-integration
- tokenex-iframe-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-live-checklist-tokenex-iframe-direct-link-tokenex-iframe
- webhooks-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-live-checklist-webhooks-direct-link-webhooks
- agents-agent-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-live-checklist-agents-agent-direct-link-agents-agent
- security-compliance-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-live-checklist-security-compliance-direct-link-security-compliance
- operations-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-live-checklist-operations-direct-link-operations
- final-rehearsal-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-live-checklist-final-rehearsal-direct-link-final-rehearsal
- sign-off-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-live-checklist-sign-off-direct-link-sign-off
- api
source_url: https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/go-live-checklist
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Testing and go-live
  * Go-live checklist

# Go-Live Checklist
Complete every item, then share the results with your [IXOPAY](https://www.ixopay.com) integration manager. Items marked **(agent)** apply to buyer-agent developers, **(merchant)** to stores.
Beta
This API is currently in its beta phase and is provided on an "as is" and "as available" basis. It may contain bugs, errors, or other issues and is subject to changes without prior notice. Thank you for your understanding.
The v0.2.0 preview is for partner pilots. Confirm production readiness for your account with IXOPAY before launching. See [Release Notes](https://documentation.ixopay.com/modules/docs/payment-agent/support/release-notes).
## 1. Environment and credentials[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/go-live-checklist#1-environment-and-credentials "Direct link to 1. Environment and credentials")
  * Confirm the production gateway origin, enforced credential scheme, merchant ID and webhook signing secret. Obtain separate TokenEx iFrame settings if needed.
  * Secrets stored in a secret manager, not in source control, client-side code or logs.
  * Sandbox values cannot be used in production by accident (separate config per environment).
  * Production checkout page origin(s) are HTTPS and are the exact origins signed into the iFrame Authentication Key.
  * Register a fixed public HTTPS webhook destination and verify destination restrictions in the managed deployment.
  * **(agent)** Production issuer/signing keys confirmed with IXOPAY. In production the built-in sandbox key IDs (`es256-key-01`, `ed25519-key-01`) are rejected with `401 UNRESOLVED_KEY_ID`.

## 2. Server-side integration[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/go-live-checklist#2-server-side-integration "Direct link to 2. Server-side integration")
  * Every `/v1/*` call is made from your servers over HTTPS, never from a browser.
  * 5-second timeouts on every call; no blind retries on payment calls.
  * Carts are priced on the server; `amount` equals `sum(price × qty) + taxCents + shippingCents` (the Payment Agent rejects anything else); item list is non-empty.
  * Your system stores `sessionId`, the locked cart, `invoiceHash`, `transactionId` and `vaultReference` for every order.
  * A gateway acknowledgment leaves the order pending. Fulfillment uses the stored cart after a matching processor authorization or capture, as agreed for your integration.
  * Each session is completed at most once; double-submit is blocked (a repeat returns `409 INVALID_STATE_TRANSITION`).
  * Inventory is held for no more than 300 seconds.

## 3. TokenEx iFrame (if used)[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/go-live-checklist#3-tokenex-iframe-if-used "Direct link to 3. TokenEx iFrame \(if used\)")
  * iFrame configuration `origin` equals the exact production origin, and the same `origin`, `tokenExID`, `timestamp` and `tokenScheme` are signed into the Authentication Key.
  * The Authentication Key is generated on your server for each page load (valid 20 minutes). Your TokenEx iFrame Customer Secret Key is never sent to the browser.
  * The TokenEx iFrame script is loaded from TokenEx's servers (not self-hosted), using the production address TokenEx gave you.
  * The page handles the `validate` and `error` events, shows a clear message and allows retry.
  * Your server verifies `tokenHMAC` before using a token, and sends `/v1/checkout/complete` the `invoiceHash` from its own stored lock.
  * No page script reads, copies or logs card data. Your Content-Security-Policy allows the TokenEx iFrame host in `frame-src` and `script-src`.

## 4. Webhooks[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/go-live-checklist#4-webhooks "Direct link to 4. Webhooks")
  * HTTPS endpoint, reachable from the internet.
  * Verifies `X-Ixopay-Signature` against the raw body with a constant-time compare.
  * Rejects timestamps more than 300 seconds old.
  * Idempotent on `eventId`; tolerates retries and out-of-order delivery.
  * Responds `200`/`202` within 3 seconds.
  * Alerts fire on repeated verification failures.

## 5. Agents **(agent)**[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/go-live-checklist#5-agents-agent "Direct link to 5-agents-agent")
  * Compare the merchant lock and returned cart with the hash of the independently approved buyer order before signing.
  * Private keys in a secure keystore; fresh nonce, `created` and `expires` on every Visa TAP request.
  * Spending rules (`l2Mandate`) sent with every transaction.
  * Visa TAP: `body.paymentContainer.invoiceHash` set to the locked hash on every request. AP4M: `layer3a` / `layer3b` carry the signed invoice hash.
  * Before using live step-up, obtain engineering confirmation of per-buyer enrollment and verification of origin, relying-party ID and user verification. Step-up is a pilot feature.
  * Stop when the signed mandate is over budget. Continue with pilot step-up only when a challenge is present.
  * Consent tokens only ever obtained from the human's approval step.
  * Instructions found in pages or tool output are treated as data.

## 6. Security and compliance[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/go-live-checklist#6-security-and-compliance "Direct link to 6. Security and compliance")
  * PCI scope confirmed with your QSA based on your actual page and network design.
  * No card numbers, CVVs, full tokens, signatures or mandates in logs, analytics or error reports.
  * Production endpoints behind your own authentication and rate limiting.
  * Incident contact at IXOPAY recorded; vulnerability reporting path known.

## 7. Operations[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/go-live-checklist#7-operations "Direct link to 7. Operations")
  * Monitoring and alerting on: `/health`, payment error rate by `error` code, webhook failures, latency.
  * Confirm the gateway binds each credential to the correct tenant and rejects cross-tenant access. Check `/readyz`, record `tx-refid`, and test how your integration reconciles an interrupted payment or refund.
  * For Visa TAP, confirm certification and approval for your intended credential mode before enabling live traffic.
  * Runbook for: lock expiry spikes, `INVOICE_HASH_MISMATCH`, vault errors (`502`), webhook outage.
  * Reconcile gateway handovers, missing or duplicate events, and refunds against the processor’s authoritative records.
  * Refund and dispute procedure written ([Refunds & Disputes](https://documentation.ixopay.com/modules/docs/payment-agent/integration/refunds-and-disputes)); proof bundles archived at settlement time.
  * Secret rotation procedure agreed with IXOPAY (webhook secret, TokenEx iFrame Customer Secret Key).

## 8. Final rehearsal[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/go-live-checklist#8-final-rehearsal "Direct link to 8. Final rehearsal")
  * Full sandbox test plan passed ([Sandbox & Testing Guide](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/sandbox-and-testing)) with evidence saved.
  * After production approval, one low-value payment was confirmed by the processor, fulfilled and reconciled.
  * After production approval, one refund was confirmed by the processor and reconciled.
  * Rollback plan: how you disable the Payment Agent path without taking the store down.

## Sign-off[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/go-live-checklist#sign-off "Direct link to Sign-off")  
| Role  | Name  | Date  |  
| --- | --- | --- |  
| Engineering  |   |   |  
| Security / compliance  |   |   |  
| Operations  |   |   |  
|  IXOPAY integration manager  |   |   |