---
title: WebMCP Tools Reference
summary: ' WebMCP tools'
tags:
- style-json-rpc-reference-storefront-https-documentation-ixopay-com-modules-docs-payment-agent-reference-webmcp-tools-reference-style-json-rpc-reference-storefront-direct-link-style-json-rpc-reference-storefront
- list-tools-schemas
- call-tool-tool-name-method
- style-tool-call-envelope-consent-tiers-https-documentation-ixopay-com-modules-docs-payment-agent-reference-webmcp-tools-reference-style-tool-call-envelope-consent-tiers-direct-link-style-tool-call-envelope-consent-tiers
- consent-tokens-https-documentation-ixopay-com-modules-docs-payment-agent-reference-webmcp-tools-reference-consent-tokens-direct-link-consent-tokens
- recommended-purchase-flow-https-documentation-ixopay-com-modules-docs-payment-agent-reference-webmcp-tools-reference-recommended-purchase-flow-direct-link-recommended-purchase-flow
- json
- ixopay
- merchant
source_url: https://documentation.ixopay.com/modules/docs/payment-agent/reference/webmcp-tools-reference
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Reference
  * WebMCP tools

# WebMCP Tools Reference
A storefront can expose **Model Context Protocol (MCP)** tools at `/v1/mcp` so agents can shop natively. This chapter is for merchants who expose tools and agent developers who call them. Check `GET /v1/mcp` on a merchant for exactly what it offers.
Two request styles exist.
## Style 1: JSON-RPC 2.0 (reference storefront)[​](https://documentation.ixopay.com/modules/docs/payment-agent/reference/webmcp-tools-reference#style-1-json-rpc-20-reference-storefront "Direct link to Style 1: JSON-RPC 2.0 \(reference storefront\)")
```

## List tools and their schemas  

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'  

  

## Call a tool: the tool name is the method  

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"jsonrpc":"2.0","id":2,"method":"search_catalog","params":{"query":"headphones","maxPrice":150}}'  

````mcp.list_tools` is accepted as an alias for `tools/list`. Errors use JSON-RPC error objects (`-32600` invalid request, `-32603` internal error).  
| Tool  | Required parameters  | Purpose  |  
| --- | --- | --- |  
| `search_catalog`  | none (`query`, `vertical`, `maxPrice` optional)  | Search by keyword, vertical (`groceries`, `tech`, `hotel`), and maximum price in dollars.  |  
| `get_product`  | `id`  | Full specs, stock, variants and pricing for a product ID or handle.  |  
| `add_to_cart`  |  `productId`, `quantity`  | Add an item. `cartId` optional (a new cart is created if omitted); `variantId` optional; hotel stays take `checkIn` / `checkOut` (`YYYY-MM-DD`).  |  
| `get_cart`  | `cartId`  | Cart contents, breakdown and subtotal/tax.  |  
| `confirm_order`  |  `cartId`, `transactionId`  | Confirm fulfillment only after the merchant matches the order with the processor confirmation it requires.  |  
## Style 2: Tool-call envelope with consent tiers[​](https://documentation.ixopay.com/modules/docs/payment-agent/reference/webmcp-tools-reference#style-2-tool-call-envelope-with-consent-tiers "Direct link to Style 2: Tool-call envelope with consent tiers")
```

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"toolName":"search_catalog","arguments":{"query":"headphones"}}'  

```Tools come in three tiers:  
| Tier  | Tools  | Gate  |  
| --- | --- | --- |  
| **Answer**  |  `search_catalog`, `get_product`, `search_shop_policies_and_faqs`  | None  |  
| **Act**  |  `get_cart`, `update_cart`, `cancel_cart`, `browse_store`, `show_variant`, `manage_orders`  | None  |  
| **Transact**  |  `create_checkout`, `transact`, `execute_payment`  | Requires `sessionConsentToken`  |  
Transact-tier call:
```

{ "toolName": "execute_payment", "arguments": { "sessionId": "sess_…" }, "sessionConsentToken": "ctok.…" }  

```### Responses[​](https://documentation.ixopay.com/modules/docs/payment-agent/reference/webmcp-tools-reference#responses "Direct link to Responses")
```

{ "success": true,  "toolName": "search_catalog", "result": { "status": "EXECUTED", "scope": "ANSWER", "data": { … } } }  

{ "success": false, "toolName": "execute_payment", "error": { "code": "USER_CONFIRMATION_REQUIRED", "message": "…" } }  

```
  
| `error.code`  | HTTP  | Meaning  |  
| --- | --- | --- |  
| `USER_CONFIRMATION_REQUIRED`  | 403  | Missing, invalid, expired, mismatched or already-used consent token.  |  
| `INVALID_ARGUMENTS`  | 400  |  `arguments` is missing or not a JSON object.  |  
| `UNKNOWN_TOOL`  | 400  | The tool is not registered.  |  
### Consent tokens[​](https://documentation.ixopay.com/modules/docs/payment-agent/reference/webmcp-tools-reference#consent-tokens "Direct link to Consent tokens")
A transact-tier tool needs proof that **a human approved this purchase**.
  * Tokens look like `ctok..` and are bound to one `sessionId`.
  * A token is valid for **5 minutes** and works **once**.
  * The `sessionId` in `arguments` must match the one the token was issued for.
  * **Agents must obtain the token from the human's approval step. Never create, cache or reuse one.**
  * Static test strings (for example `valid-user-consent-token`) are **rejected**. Only signed, single-use `ctok.…` tokens are accepted.
  * In production [IXOPAY](https://www.ixopay.com) configures the consent-signing secret for your account, and the service refuses consent tokens if it is missing (see [Account Configuration](https://documentation.ixopay.com/modules/docs/payment-agent/reference/configuration-reference)).

## Recommended purchase flow[​](https://documentation.ixopay.com/modules/docs/payment-agent/reference/webmcp-tools-reference#recommended-purchase-flow "Direct link to Recommended purchase flow")
  1. **Discover** : read the manifest, call `tools/list`.
  2. **Search** : `search_catalog`, `get_product`.
  3. **Assemble the cart** : `add_to_cart` / `update_cart`, `get_cart`.
  4. **Lock** : the merchant calls `/v1/negotiate` and returns `sessionId` + `invoiceHash`. The agent recomputes the hash.
  5. **Human consent** : show the human the cart and total; obtain the consent token.
  6. **Pay** : transact-tier tool, or `/v1/transact` directly.
  7. **Confirm** the order after the merchant independently reconciles the payment with the processor.
```

## List tools and their schemas  

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'  

  

## Call a tool: the tool name is the method  

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"jsonrpc":"2.0","id":2,"method":"search_catalog","params":{"query":"headphones","maxPrice":150}}'  

```
```

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"toolName":"search_catalog","arguments":{"query":"headphones"}}'  

```
```

{ "toolName": "execute_payment", "arguments": { "sessionId": "sess_…" }, "sessionConsentToken": "ctok.…" }  

```
```

{ "success": true,  "toolName": "search_catalog", "result": { "status": "EXECUTED", "scope": "ANSWER", "data": { … } } }  

{ "success": false, "toolName": "execute_payment", "error": { "code": "USER_CONFIRMATION_REQUIRED", "message": "…" } }  

```
```

## List tools and their schemas  

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'  

  

## Call a tool: the tool name is the method  

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"jsonrpc":"2.0","id":2,"method":"search_catalog","params":{"query":"headphones","maxPrice":150}}'  

```
```

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"toolName":"search_catalog","arguments":{"query":"headphones"}}'  

```
```

{ "toolName": "execute_payment", "arguments": { "sessionId": "sess_…" }, "sessionConsentToken": "ctok.…" }  

```
```

{ "success": true,  "toolName": "search_catalog", "result": { "status": "EXECUTED", "scope": "ANSWER", "data": { … } } }  

{ "success": false, "toolName": "execute_payment", "error": { "code": "USER_CONFIRMATION_REQUIRED", "message": "…" } }  

```
```

## List tools and their schemas  

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'  

  

## Call a tool: the tool name is the method  

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"jsonrpc":"2.0","id":2,"method":"search_catalog","params":{"query":"headphones","maxPrice":150}}'  

```
```

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"toolName":"search_catalog","arguments":{"query":"headphones"}}'  

```
```

{ "toolName": "execute_payment", "arguments": { "sessionId": "sess_…" }, "sessionConsentToken": "ctok.…" }  

```
```

{ "success": true,  "toolName": "search_catalog", "result": { "status": "EXECUTED", "scope": "ANSWER", "data": { … } } }  

{ "success": false, "toolName": "execute_payment", "error": { "code": "USER_CONFIRMATION_REQUIRED", "message": "…" } }  

```  * [Style 1: JSON-RPC 2.0 (reference storefront)](https://documentation.ixopay.com/modules/docs/payment-agent/reference/webmcp-tools-reference#style-1-json-rpc-20-reference-storefront)
  * [Style 2: Tool-call envelope with consent tiers](https://documentation.ixopay.com/modules/docs/payment-agent/reference/webmcp-tools-reference#style-2-tool-call-envelope-with-consent-tiers)
    * [Responses](https://documentation.ixopay.com/modules/docs/payment-agent/reference/webmcp-tools-reference#responses)
    * [Consent tokens](https://documentation.ixopay.com/modules/docs/payment-agent/reference/webmcp-tools-reference#consent-tokens)
  * [Recommended purchase flow](https://documentation.ixopay.com/modules/docs/payment-agent/reference/webmcp-tools-reference#recommended-purchase-flow)
```

## List tools and their schemas  

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'  

  

## Call a tool: the tool name is the method  

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"jsonrpc":"2.0","id":2,"method":"search_catalog","params":{"query":"headphones","maxPrice":150}}'  

```
```

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"toolName":"search_catalog","arguments":{"query":"headphones"}}'  

```
```

{ "toolName": "execute_payment", "arguments": { "sessionId": "sess_…" }, "sessionConsentToken": "ctok.…" }  

```
```

{ "success": true,  "toolName": "search_catalog", "result": { "status": "EXECUTED", "scope": "ANSWER", "data": { … } } }  

{ "success": false, "toolName": "execute_payment", "error": { "code": "USER_CONFIRMATION_REQUIRED", "message": "…" } }  

```
```

## List tools and their schemas  

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'  

  

## Call a tool: the tool name is the method  

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"jsonrpc":"2.0","id":2,"method":"search_catalog","params":{"query":"headphones","maxPrice":150}}'  

```
```

curl -X POST https://<merchant-host>/v1/mcp -H "Content-Type: application/json" \  

  -d '{"toolName":"search_catalog","arguments":{"query":"headphones"}}'  

```
```

{ "toolName": "execute_payment", "arguments": { "sessionId": "sess_…" }, "sessionConsentToken": "ctok.…" }  

```
```

{ "success": true,  "toolName": "search_catalog", "result": { "status": "EXECUTED", "scope": "ANSWER", "data": { … } } }  

{ "success": false, "toolName": "execute_payment", "error": { "code": "USER_CONFIRMATION_REQUIRED", "message": "…" } }  

```