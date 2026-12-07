---
title: Developer Console Guide
summary: ' Testing and go-live  Developer console'
tags:
- four-tabs-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-developer-console-four-tabs-direct-link-four-tabs
- run-first-scenario-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-developer-console-run-first-scenario-direct-link-run-first-scenario
- tamper-protection-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-developer-console-tamper-protection-direct-link-tamper-protection
- test-matrix-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-developer-console-test-matrix-direct-link-test-matrix
- embedded-card-form-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-developer-console-embedded-card-form-direct-link-embedded-card-form
- tips-https-documentation-ixopay-com-modules-docs-payment-agent-testing-live-developer-console-tips-direct-link-tips
- api
- tokenex
- ixopay
- iframe
source_url: https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Testing and go-live
  * Developer console

# Developer Console Guide
The **Developer Console** is a browser app served by the Payment Agent at `/console/`. It lets you watch a payment move through every stage and run test scenarios without writing code. It is a learning and diagnostic tool, not part of your production checkout.
**Access:** `https:///console/`. It is protected by a PIN (sent as `X-Console-Pin` by the console itself). Your [IXOPAY](https://www.ixopay.com) integration manager provides the PIN, or tells you if the console is not enabled for your environment. The test-vector generator behind the sandbox scenarios always requires the PIN or the gateway API key, because it produces signed payloads.
## The four tabs[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console#the-four-tabs "Direct link to The four tabs")  
| Tab  | What it is for  |  
| --- | --- |  
| **Executive Overview**  | One-page summary of what the Payment Agent does, its latency and security claims, and live status. Good for stakeholders.  |  
| **Agentic Blueprint**  | A guided, step-by-step walk through a machine purchase: discovery, catalog, cart, parameter lock, transact, confirmation. Switch lenses to see the merchant view, the agent view, trust boundaries, and what runs inside versus outside the Payment Agent.  |  
| **Master E2E Sandbox**  | Runs a complete payment through the seven pipeline stages and shows a four-card telemetry display. Pick a rail (for example Visa TAP or Mastercard Agent Pay) or an attack scenario.  |  
| **Automated Test Matrix**  | A catalog of test cases you can run and inspect. Each shows its input and output schemas and the result.  |  
## Run your first scenario[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console#run-your-first-scenario "Direct link to Run your first scenario")
  1. Open the console and enter the PIN.
  2. Go to **Master E2E Sandbox**.
  3. Click a rail button, for example **Visa Trusted Agent Protocol (TAP)**.
  4. Watch the stages light up in order. When it finishes you will see:
     * **E2E status:** passed or failed, with the stage where it stopped.
     * **Core routing overhead:** the Payment Agent's own processing time (target under 10 ms).
     * **Upstream rail round trip:** time spent waiting on the card network.
     * **Total duration.**
  5. Open the result's **audit report** tabs (receipt, agent report, telemetry, raw) to see what the buyer, agent and merchant each get.

## See the tamper protection[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console#see-the-tamper-protection "Direct link to See the tamper protection")
Click the **Anti-PI2PI Defense (Tamper Attack)** scenario. The console changes the cart after the mandate is signed. Expect the pipeline to stop at mandate validation with `401 INVOICE_HASH_MISMATCH`. This is the same result you will get from a real attempted tampering.
## Use the test matrix[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console#use-the-test-matrix "Direct link to Use the test matrix")
  1. Open **Automated Test Matrix**.
  2. Filter by category (for example cryptographic checks, spending rules, networks).
  3. Click a case to run it, or **Inspect** to see its input and output schemas.
  4. Use the failing case's error code to look up the cause in [Errors & Troubleshooting](https://documentation.ixopay.com/modules/docs/payment-agent/support/errors-and-troubleshooting).

## Embedded card form[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console#embedded-card-form "Direct link to Embedded card form")
The console includes the TokenEx iFrame so you can try card entry end to end with a sandbox test card and see the events it produces. It is the same iFrame described in the [Quickstart](https://documentation.ixopay.com/modules/docs/payment-agent/getting-started/quickstart).
## Tips[​](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console#tips "Direct link to Tips")
  * Use the console to learn the flow, then reproduce it in your own code with the [Hookup Guide](https://documentation.ixopay.com/modules/docs/payment-agent/getting-started/hookup-guide).
  * The console runs against whichever environment you opened it from. Do not enter real card numbers.
  * Give support the scenario name, UTC time, correlation ID and result. Share only redacted evidence that excludes payment material and credentials.

  * [The four tabs](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console#the-four-tabs)
  * [Run your first scenario](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console#run-your-first-scenario)
  * [See the tamper protection](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console#see-the-tamper-protection)
  * [Use the test matrix](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console#use-the-test-matrix)
  * [Embedded card form](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console#embedded-card-form)
  * [Tips](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/developer-console#tips)