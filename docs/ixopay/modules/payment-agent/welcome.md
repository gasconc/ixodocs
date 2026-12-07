---
title: Welcome
summary: ' Getting started'
tags:
- start-here-https-documentation-ixopay-com-modules-docs-payment-agent-welcome-start-here-direct-link-start-here
- guide-mine-https-documentation-ixopay-com-modules-docs-payment-agent-welcome-guide-mine-direct-link-guide-mine
- ixopay-gives-https-documentation-ixopay-com-modules-docs-payment-agent-welcome-ixopay-gives-direct-link-ixopay-gives
- conventions-https-documentation-ixopay-com-modules-docs-payment-agent-welcome-conventions-direct-link-conventions
- getting-help-https-documentation-ixopay-com-modules-docs-payment-agent-welcome-getting-help-direct-link-getting-help
- api
- json
- pci
- tokenex
- ixopay
source_url: https://documentation.ixopay.com/modules/docs/payment-agent/welcome
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Getting started
  * Welcome

# Welcome
The **[IXOPAY](https://www.ixopay.com) Payment Agent** lets a merchant accept payments from customers and from AI shopping agents. The cart is locked with a cryptographic hash, so its price and items can't be altered. Card entry happens inside IXOPAY's TokenEx iFrame, so card numbers never touch the merchant's systems. Agents can instead pay with signed mandates (Mastercard Agent Pay or Visa TAP).
Beta
This API is currently in its beta phase and is provided on an "as is" and "as available" basis. It may contain bugs, errors, or other issues and is subject to changes without prior notice. Thank you for your understanding.
These guides cover the **v0.2.0 sandbox and partner-pilot preview**. Check the version returned by `/health` in your environment. A successful handover records the checkout at the gateway. Confirm the downstream processor outcome before fulfilling an order or confirming a refund. Read [Release Notes & Operational Considerations](https://documentation.ixopay.com/modules/docs/payment-agent/support/release-notes) before planning a production launch.
## Start here[​](https://documentation.ixopay.com/modules/docs/payment-agent/welcome#start-here "Direct link to Start here")  
| If you want to…  | Read  |  
| --- | --- |  
| Understand what the Payment Agent is and how the pieces fit  | [Overview & Concepts](https://documentation.ixopay.com/modules/docs/payment-agent/getting-started/overview)  |  
| **Submit a sandbox card checkout with the TokenEx iFrame**  | [Quickstart](https://documentation.ixopay.com/modules/docs/payment-agent/getting-started/quickstart)  |  
| **Hook the Payment Agent up to your store or agent**  | [Integration Guide](https://documentation.ixopay.com/modules/docs/payment-agent/integration/integration-guide)  |  
| Build or operate a buyer agent  | [Agent Developer Guide](https://documentation.ixopay.com/modules/docs/payment-agent/integration/agent-developer-guide)  |  
| Follow a worked example  | [Payment Agent recipes](https://documentation.ixopay.com/modules/docs/payment-agent/recipes)  |  
| Look up an endpoint, field or response  |  [API Reference](https://documentation.ixopay.com/modules/api/payment-agent/api-reference) and [openapi.yaml](https://documentation.ixopay.com/modules/specs/payment-agent-OpenApiSpecification.yml)  |  
| Receive and verify settlement notifications  | [Webhooks](https://documentation.ixopay.com/modules/docs/payment-agent/integration/webhooks)  |  
| Review the security model and PCI scope  | [Security & PCI](https://documentation.ixopay.com/modules/docs/payment-agent/security-and-compliance/security-and-pci)  |  
| Diagnose an error code  | [Errors & Troubleshooting](https://documentation.ixopay.com/modules/docs/payment-agent/support/errors-and-troubleshooting)  |  
| Get a quick answer  | [FAQ](https://documentation.ixopay.com/modules/docs/payment-agent/support/faq)  |  
| Check release scope and production requirements  | [Release Notes & Operational Considerations](https://documentation.ixopay.com/modules/docs/payment-agent/support/release-notes)  |  
## Which guide is mine?[​](https://documentation.ixopay.com/modules/docs/payment-agent/welcome#which-guide-is-mine "Direct link to Which guide is mine?")
  * **Merchant / platform engineer:** [Quickstart](https://documentation.ixopay.com/modules/docs/payment-agent/getting-started/quickstart), then [Integration Guide, Part A](https://documentation.ixopay.com/modules/docs/payment-agent/integration/integration-guide#a1-publish-your-discovery-manifest), then [Webhooks](https://documentation.ixopay.com/modules/docs/payment-agent/integration/webhooks).
  * **Agent developer:** [Integration Guide, Part B](https://documentation.ixopay.com/modules/docs/payment-agent/integration/integration-guide#b1-discover-the-merchant), then the [Agent Developer Guide](https://documentation.ixopay.com/modules/docs/payment-agent/integration/agent-developer-guide).
  * **Security / compliance reviewer:** [Security & PCI](https://documentation.ixopay.com/modules/docs/payment-agent/security-and-compliance/security-and-pci), then [Release Notes](https://documentation.ixopay.com/modules/docs/payment-agent/support/release-notes).

## What IXOPAY gives you[​](https://documentation.ixopay.com/modules/docs/payment-agent/welcome#what-ixopay-gives-you "Direct link to What IXOPAY gives you")
Your IXOPAY integration manager provides: the **base URL** of the Payment Agent, your **merchant ID** , sandbox **test cards** , and confirmation of which page **origin(s)** may embed the iFrame. These docs write the base URL as `https://`.
## Conventions[​](https://documentation.ixopay.com/modules/docs/payment-agent/welcome#conventions "Direct link to Conventions")
  * **Amounts are integers in the currency's minor unit** (cents for USD). `4200` means $42.00.
  * All request and response bodies are JSON.
  * Server-side calls (`/v1/*`) should come from your servers, not from browsers.

## Getting help[​](https://documentation.ixopay.com/modules/docs/payment-agent/welcome#getting-help "Direct link to Getting help")
Contact your IXOPAY integration manager. Include the error code, the approximate UTC time, the `sessionId`, and never any card data, tokens or private keys.