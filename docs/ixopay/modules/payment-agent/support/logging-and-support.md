---
title: Logging and Support
summary: ' Logging and support'
tags:
- ixopay-logs-https-documentation-ixopay-com-modules-docs-payment-agent-support-logging-support-ixopay-logs-direct-link-ixopay-logs
- identify-request-https-documentation-ixopay-com-modules-docs-payment-agent-support-logging-support-identify-request-direct-link-identify-request
- keep-own-records-https-documentation-ixopay-com-modules-docs-payment-agent-support-logging-support-keep-own-records-direct-link-keep-own-records
- contact-support-https-documentation-ixopay-com-modules-docs-payment-agent-support-logging-support-contact-support-direct-link-contact-support
- api
- json
- webhook
- ixopay
- refund
- authorization
source_url: https://documentation.ixopay.com/modules/docs/payment-agent/support/logging-and-support
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Support
  * Logging and support

# Logging and Support
## What IXOPAY logs[​](https://documentation.ixopay.com/modules/docs/payment-agent/support/logging-and-support#what-ixopay-logs "Direct link to What IXOPAY logs")
[IXOPAY](https://www.ixopay.com) writes structured log entries for Payment Agent activity. Each entry has a timestamp, a level (`DEBUG`, `INFO`, `WARN` or `ERROR`), the module, a message, a **correlation ID** and W3C trace identifiers.
The structured logger masks some recognized fields. Checkout logs can contain a full token reference. Treat logs as sensitive and redact them before sharing.
  * Card numbers keep only the first six and last four digits.
  * CVV values are replaced with `***`.
  * Any field named like a secret, password or private key is replaced with `[REDACTED_SECRET]`.

You can't read IXOPAY's logs. If you need a request looked up, contact support and quote the identifiers below.
## Identify a request[​](https://documentation.ixopay.com/modules/docs/payment-agent/support/logging-and-support#identify-a-request "Direct link to Identify a request")
Save the `tx-refid` response header. The gateway also includes it as `ReferenceNumber` in JSON objects on `/v1/*`. You may supply a `tx-refid` request header. If you omit it, the gateway generates a 21-digit reference. Treat it as a string so you preserve every digit.
Send your own unique `X-Correlation-Id` header on each call. The Payment Agent logs it and returns it in the `X-Correlation-ID` response header. If you don't send one, the Payment Agent generates one and still returns it.
The Payment Agent also supports W3C Trace Context. If you send a valid `traceparent` header, it continues your trace. The `traceparent` and `tracestate` values come back in the response headers either way.
Payment responses also include `X-Gateway-Routing-Latency-Ms`, which separates the Payment Agent's own processing time from card-network time.
## Keep your own records[​](https://documentation.ixopay.com/modules/docs/payment-agent/support/logging-and-support#keep-your-own-records "Direct link to Keep your own records")
For every payment and refund, store:
  * Your order ID, the `sessionId` and the `transactionId`.
  * The `invoiceHash` and the amount and currency you locked.
  * The reference number, correlation ID, the HTTP status, and any error code.
  * UTC timestamps for each call.
  * The `eventId`, event type and reconciliation result for each webhook.
  * A reference to the access-controlled gateway audit record. Retain original authorization and processor evidence in their appropriate systems.

Never log card numbers, CVVs, full tokens, signatures, mandates, your API key or your webhook signing secret.
## Contact support[​](https://documentation.ixopay.com/modules/docs/payment-agent/support/logging-and-support#contact-support "Direct link to Contact support")
Contact your IXOPAY integration manager. Include:
  * The error code.
  * The approximate UTC time.
  * The `sessionId` or `transactionId`.
  * The request reference (`tx-refid`) and correlation ID.

Never send card data, tokens, signatures or private keys.