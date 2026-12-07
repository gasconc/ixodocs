---
title: Glossary
summary: '| Term  | Meaning  | | --- | --- | | Agent  | Software that shops and pays
  on behalf of a person. | | Agent ID  | The identifier your agent sends in /v1/negotiate.'
tags:
- json
- webhook
- jwt
- pci
- pci-dss
- tokenex
- ixopay
- settlement
- iframe
- hosted-payment-page
source_url: https://documentation.ixopay.com/modules/docs/payment-agent/appendix/glossary
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Appendix
  * Glossary

# Glossary  
| Term  | Meaning  |  
| --- | --- |  
| **Agent**  | Software that shops and pays on behalf of a person.  |  
| **Agent ID**  | The identifier your agent sends in `/v1/negotiate`.  |  
| **AP4M**  | Mastercard Agent Pay for Merchants. Submitted as `protocol: "AP4M"`.  |  
| **Audit proof**  | Gateway record linking the transaction ID, timestamp and cart hash. Fetched from `/v1/audit/proof`.  |  
| **Base URL**  | The address [IXOPAY](https://www.ixopay.com) gives you for the Payment Agent, written `https://`.  |  
| **Budget cap**  | Maximum authorized amount. Exceeding it can either end the attempt or trigger a pilot step-up challenge.  |  
| **Cart**  | The merchant, currency, amount and line items being bought. Also called `cartParams`.  |  
| **Consent token**  | A single-use token proving a human approved a WebMCP transact-tier action. Looks like `ctok.…`.  |  
| **Content-Digest**  | RFC 9421 header component: SHA-256 of the request body, used in Visa TAP signatures.  |  
| **Correlation ID**  | An identifier carried through logs for one request, for support.  |  
| **CustomData1–4**  | Audit fields written into the vault record: invoice hash, agent ID, session/mandate ID, proof digest.  |  
| **DPAN**  | Device PAN: a network token that stands in for the real card number.  |  
| **Discovery manifest**  | JSON at `/.well-known/ai-payments.json` listing supported protocols and endpoints.  |  
| **FIDO2 / WebAuthn / passkey**  | Phishing-resistant device or biometric sign-in used to approve a purchase above the cap.  |  
| **FSM**  | The session state machine: `PARAMETER_NEGOTIATION` → `SIGNATURE_VERIFICATION` → `PPCB_VALIDATION` → `VAULT_MAPPING` → `SETTLEMENT_HANDOVER`, or `FAILED_TERMINATE`.  |  
| **HPP**  | Hosted Payment Page. IXOPAY's hosted card entry, delivered as an iFrame.  |  
| **Idempotent**  | Safe to process more than once with the same result. Required of webhook handlers.  |  
| **Invoice Hash**  | SHA-256 over the RFC 8785 canonical cart. Binds a mandate to an exact cart.  |  
| **JCS**  | JSON Canonicalization Scheme, RFC 8785. Gives one exact byte form for a JSON object.  |  
| **JWKS**  | JSON Web Key Set. Public keys published at `/.well-known/jwks.json`.  |  
| **L1 / L2 / L3**  | Layers of a Mastercard Agent Pay delegation chain: issuer (L1), user mandate (L2), network and checkout (L3a, L3b).  |  
| **L2 mandate**  | The buyer's spending rules: cap, allowed merchants, allowed items, expiry.  |  
| **Mandate**  | A signed statement of what the buyer authorized.  |  
| **MCP**  | Model Context Protocol. How AI systems call tools.  |  
| **Minor unit**  | Smallest currency unit: cents for USD. `4200` = $42.00.  |  
| **Nonce**  | A value used once per request to prevent replay.  |  
| **Origin**  | Scheme, host and port of a web page, for example `https://shop.example.org`.  |  
| **PAN**  | Primary Account Number: the card number. Never handled by merchants or agents here.  |  
| **PCI SAQ-A**  | The lightest PCI-DSS self-assessment, available when card entry is fully outsourced.  |  
| **PI2PI**  | Prompt Injection to Payment Injection: tricking an agent into paying the wrong amount or items.  |  
| **PPCB**  | Protocol Parameter Cryptographic Binding: the Invoice Hash mechanism that defeats PI2PI.  |  
| **Postback / webhook**  | A signed HTTPS notification of a payment event sent to your server.  |  
| **Receipt**  | The `CryptographicReceipt` returned with a settlement, including auth code and hash.  |  
| **Rail**  | A payment route: Mastercard Agent Pay, Visa TAP, TokenEx iFrame token, and others.  |  
| **SD-JWT**  | Selective-Disclosure JSON Web Token. The format of Mastercard Agent Pay layers.  |  
| **Session**  | A 300-second locked cart created by `/v1/negotiate`. Settles once.  |  
| **Step-up**  | Pilot challenge available for some budget denials.  |  
| **TAP**  | Visa Trusted Agent Protocol. Agents sign requests with RFC 9421 HTTP Message Signatures.  |  
| **Token / UT**  | A vault token that stands in for a card: a Universal Token (UT), prefixed `utt_`.  |  
| **UAPP**  | Unified Agentic Payment Payload: the internal normalized form of a verified mandate.  |  
| **Vault**  | The PCI-isolated store that holds card data. You only see tokens.  |  
| **VTS**  | Visa Token Service.  |  
| **WebMCP**  | Model Context Protocol tools exposed by a storefront at `/v1/mcp`.  |