---
title: Account Configuration
summary: ' Account configuration'
tags:
- ixopay-gives-https-documentation-ixopay-com-modules-docs-payment-agent-reference-configuration-reference-ixopay-gives-direct-link-ixopay-gives
- give-ixopay-https-documentation-ixopay-com-modules-docs-payment-agent-reference-configuration-reference-give-ixopay-direct-link-give-ixopay
- ixopay-configures-https-documentation-ixopay-com-modules-docs-payment-agent-reference-configuration-reference-ixopay-configures-direct-link-ixopay-configures
- checking-service-https-documentation-ixopay-com-modules-docs-payment-agent-reference-configuration-reference-checking-service-direct-link-checking-service
- before-live-https-documentation-ixopay-com-modules-docs-payment-agent-reference-configuration-reference-before-live-direct-link-before-live
- api
- json
- webhook
- tokenization
- tokenex
source_url: https://documentation.ixopay.com/modules/docs/payment-agent/reference/configuration-reference
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Reference
  * Account configuration

# Account Configuration
[IXOPAY](https://www.ixopay.com) runs the Payment Agent for you and configures it for your account. This page lists what IXOPAY gives you, what you give IXOPAY, and the endpoints you can use to check the service.
## What IXOPAY gives you[​](https://documentation.ixopay.com/modules/docs/payment-agent/reference/configuration-reference#what-ixopay-gives-you "Direct link to What IXOPAY gives you")  
| Item  | Used for  |  
| --- | --- |  
|  **Base URL** (sandbox, later production)  | Every API call and the iFrame address.  |  
| **Merchant ID**  |  `cartParams.merchantId` and your discovery manifest.  |  
| **Gateway credential**  | Confirm the managed authentication scheme and HTTPS gateway origin for your environment. The application accepts `X-API-Key` or a Bearer gateway key when key authentication is configured.  |  
| **TokenEx iFrame credentials**  | Your checkout server uses the TokenEx ID and Customer Secret Key to configure the iFrame and verify the returned token.  |  
| **Webhook signing secret**  | Verifying the `X-Ixopay-Signature` header on webhooks.  |  
| **Sandbox test cards**  | Testing the TokenEx iFrame.  |  
| **Sandbox signing keys and test mandates**  | Agent developers testing Mastercard Agent Pay and Visa TAP.  |  
|  **Developer Console PIN** (if enabled)  | Opening the [Developer Console](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console).  |  
Store every secret in your secret manager. Never place them in source control, a web page or client-side code.
## What you give IXOPAY[​](https://documentation.ixopay.com/modules/docs/payment-agent/reference/configuration-reference#what-you-give-ixopay "Direct link to What you give IXOPAY")  
| Item  | Why  |  
| --- | --- |  
| **Checkout origins**  | TokenEx uses the origins signed into your iFrame configuration. Make authenticated gateway requests from your server.  |  
| **Default webhook URL**  | Register a fixed public HTTPS endpoint that you control with your integration manager.  |  
## What IXOPAY configures for you[​](https://documentation.ixopay.com/modules/docs/payment-agent/reference/configuration-reference#what-ixopay-configures-for-you "Direct link to What IXOPAY configures for you")
You don't set these. Ask your IXOPAY integration manager to confirm them before you go live:
  * Production keys for verifying Mastercard Agent Pay and Visa TAP mandates. Built-in sandbox keys are rejected in production.
  * Vault credentials for the TokenEx iFrame and tokenization.
  * Production secrets for webhooks and consent tokens.
  * Safeguards that turn off demo and simulated behavior in production.

## Checking the service[​](https://documentation.ixopay.com/modules/docs/payment-agent/reference/configuration-reference#checking-the-service "Direct link to Checking the service")  
| Endpoint  | Use  |  
| --- | --- |  
|  `GET /health` (also `/api/health`, `/readyz`)  | Readiness. Returns HTTP 200 or 503 with storage health, service version and build.  |  
|  `GET /health/live` (also `/livez`)  | Process liveness independent of storage health.  |  
| `GET /.well-known/ai-payments.json`  | Which protocols and endpoints your environment advertises.  |  
| `GET /.well-known/jwks.json`  | Which public keys the Payment Agent signs and verifies with.  |  
Response headers on payment calls include `X-Gateway-Routing-Latency-Ms`.
## Before you go live[​](https://documentation.ixopay.com/modules/docs/payment-agent/reference/configuration-reference#before-you-go-live "Direct link to Before you go live")
  * You have verified the production gateway origin and credential, including rejection of missing or incorrect credentials.
  * Your production browser origins are registered.
  * Your webhook endpoint and signing secret are set up and tested.
  * IXOPAY has confirmed production keys for Mastercard and Visa mandates.
  * IXOPAY has confirmed your vault credentials.

Then work through the [Go-Live Checklist](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/go-live-checklist).