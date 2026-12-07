---
title: IXOPAY Payment Agent API
summary: ' Payment Agent  Payment Agent API'
tags:
- authentication-https-documentation-ixopay-com-modules-api-payment-agent-ixopay-payment-agent-api-authentication-direct-link-authentication
- api
- tokenex
- ixopay
- payment-gateway
- refund
- authorization
- iframe
- gateway
source_url: https://documentation.ixopay.com/modules/api/payment-agent/ixopay-payment-agent-api
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Payment Agent
  * Payment Agent API
  * Introduction

Version: 0.2.0
# IXOPAY Payment Agent API
Machine-to-machine payment gateway for AI shopping agents. Amounts are integers in minor units (4200 = $42.00). Send credentialed requests from your server to the gateway origin provisioned for your environment. Confirm the authentication scheme with your integration manager. Keep the TokenEx iFrame Customer Secret Key on the checkout server. Gateway handover and refund acknowledgments require separate downstream processor confirmation before fulfillment or customer refund confirmation. Try it is not available yet. It needs the sandbox, which is coming soon.
## Authentication[​](https://documentation.ixopay.com/modules/api/payment-agent/ixopay-payment-agent-api#authentication "Direct link to Authentication")
  * API Key: gatewayKey
  * HTTP: Bearer Auth

Gateway credential issued for the provisioned origin when key authentication is configured.  
| Security Scheme Type:  | apiKey  |  
| --- | --- |  
| Header parameter name:  | X-API-Key  |  
Alternative header for the same gateway credential.  
| Security Scheme Type:  | http  |  
| --- | --- |  
| HTTP Authorization Scheme:  | bearer  |  
Version: 0.2.0