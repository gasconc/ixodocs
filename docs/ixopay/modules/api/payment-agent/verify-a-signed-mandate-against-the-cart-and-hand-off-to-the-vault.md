---
title: Verify a signed mandate against the cart and hand off to the vault
summary: ' Payment Agent  Payment Agent API  Verify a signed mandate against the cart
  and hand off to the vault'
tags:
- https-ixopay-payment-agent-host-transact
- request-https-documentation-ixopay-com-modules-api-payment-agent-verify-signed-mandate-against-cart-hand-off-vault-request-direct-link-request
- header-parameters
- bodyrequired
- api
- json
- webhook
- tokenex
- ixopay
- authorization
source_url: https://documentation.ixopay.com/modules/api/payment-agent/verify-a-signed-mandate-against-the-cart-and-hand-off-to-the-vault
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Payment Agent
  * Payment Agent API
  * [Payments](https://documentation.ixopay.com/modules/api/payment-agent/payments)
  * Verify a signed mandate against the cart and hand off to the vault

# Verify a signed mandate against the cart and hand off to the vault
```
POST 
## https://ixopay-payment-agent-host/v1/transact

```For protocol VISA_TAP also send the `Signature-Input` and `Signature` headers (RFC 9421).
## Request[​](https://documentation.ixopay.com/modules/api/payment-agent/verify-a-signed-mandate-against-the-cart-and-hand-off-to-the-vault#request "Direct link to request")
### Header Parameters
**tx-refid** string
Optional client request reference. If omitted, the gateway generates a 21-digit reference.
**Example:**`202611252205001234567`
**tx-tokenex-id** string
Provisioned tenant ID for this environment. Required when tenant headers are enforced.
**Signature-Input** string
Visa TAP only.
**Signature** string
Visa TAP only.

  * application/json

  * Body
  * Example (auto)

### Body**required**
**protocol** stringrequired
AP4M or MASTERCARD_AP4M, VISA_TAP or VISA, TOKENEX_REST or TOKENEX (case-insensitive)
**sessionId** string
**agentId** string
Required for TOKENEX_REST
**cartParams** object
**merchantId** stringrequired
**currency** stringrequired
**Example:**`USD`
**amount** integerrequired
Total in minor units. Must equal the sum of price x qty over the items plus taxCents and shippingCents.
**Example:**`4200`
**items** object[]required
  * Array [
**id** stringrequired
**name** stringrequired
**price** integerrequired
Unit price in minor units
**qty** integerrequired
  * ]
**taxCents** integer
Hashed only when present
**shippingCents** integer
Hashed only when present
**shippingMethod** string
Hashed only when present
**destinationPostalCode** string
Hashed only when present
**cart** object
Alias for cartParams
**merchantId** stringrequired
**currency** stringrequired
**Example:**`USD`
**amount** integerrequired
Total in minor units. Must equal the sum of price x qty over the items plus taxCents and shippingCents.
**Example:**`4200`
**items** object[]required
  * Array [
**id** stringrequired
**name** stringrequired
**price** integerrequired
Unit price in minor units
**qty** integerrequired
  * ]
**taxCents** integer
Hashed only when present
**shippingCents** integer
Hashed only when present
**shippingMethod** string
Hashed only when present
**destinationPostalCode** string
Hashed only when present
**credentials** object
Ap4mCredentials for AP4M, TokenExRestCredentials for TOKENEX_REST
oneOf
    * Ap4mCredentials
    * TokenExRestCredentials
**layer1** stringrequired
**layer2** stringrequired
**layer3a** stringrequired
**layer3b** stringrequired
**mandateInvoiceHash** stringrequired
**ap4mCredentials** object
Alias for credentials (AP4M)
**layer1** stringrequired
**layer2** stringrequired
**layer3a** stringrequired
**layer3b** stringrequired
**mandateInvoiceHash** stringrequired
**body** object
Visa TAP signed body. Include the invoice hash from the cart lock. Use only the credential mode approved for your environment.
**paymentContainer** object
**invoiceHash** string
**encryptedPayload** string
Compact JWE using RSA-OAEP-256 and A256GCM for encrypted TAVV.
**credentialMode** string
**Possible values:** [`ENCRYPTED_TAVV`, `DYNAMIC_CVV_HASH`]
**property name*** any
Visa TAP signed body. Include the invoice hash from the cart lock. Use only the credential mode approved for your environment.
**l2Mandate** object
**mandateId** string
**userFidoPubkeyId** string
**maxAmountCents** integer
**currency** string
**allowedMerchantIds** string[]
**allowedSkus** string[]
**validUntil** string
**webhookUrl** string
Optional receiver for the signed payment.settled webhook
**webhookSecret** string
Optional secret that signs the webhook delivery for this request
```

{  

  "protocol": "string",  

  "sessionId": "string",  

  "agentId": "string",  

  "cartParams": {  

    "merchantId": "string",  

    "currency": "USD",  

    "amount": 4200,  

    "items": [  

      {  

        "id": "string",  

        "name": "string",  

        "price": 0,  

        "qty": 0  

      }  

    ],  

    "taxCents": 0,  

    "shippingCents": 0,  

    "shippingMethod": "string",  

    "destinationPostalCode": "string"  

  },  

  "cart": {  

    "merchantId": "string",  

    "currency": "USD",  

    "amount": 4200,  

    "items": [  

      {  

        "id": "string",  

        "name": "string",  

        "price": 0,  

        "qty": 0  

      }  

    ],  

    "taxCents": 0,  

    "shippingCents": 0,  

    "shippingMethod": "string",  

    "destinationPostalCode": "string"  

  },  

  "credentials": {  

    "layer1": "string",  

    "layer2": "string",  

    "layer3a": "string",  

    "layer3b": "string",  

    "mandateInvoiceHash": "string"  

  },  

  "ap4mCredentials": {  

    "layer1": "string",  

    "layer2": "string",  

    "layer3a": "string",  

    "layer3b": "string",  

    "mandateInvoiceHash": "string"  

  },  

  "body": {  

    "paymentContainer": {  

      "invoiceHash": "string",  

      "encryptedPayload": "string",  

      "credentialMode": "ENCRYPTED_TAVV"  

    }  

  },  

  "l2Mandate": {  

    "mandateId": "string",  

    "userFidoPubkeyId": "string",  

    "maxAmountCents": 0,  

    "currency": "string",  

    "allowedMerchantIds": [  

      "string"  

    ],  

    "allowedSkus": [  

      "string"  

    ],  

    "validUntil": "2024-07-29T15:51:28.071Z"  

  },  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```## Responses[​](https://documentation.ixopay.com/modules/api/payment-agent/verify-a-signed-mandate-against-the-cart-and-hand-off-to-the-vault#responses "Direct link to Responses")
  * 200
  * 400
  * 401
  * 409
  * 502
  * 503

Gateway handover recorded. Confirm the processor outcome before fulfillment.
**Response Headers**
**tx-refid**
Request reference echoed in the response (`ReferenceNumber` in `/v1/*` JSON bodies).
**X-Gateway-Routing-Latency-Ms**
In-process core routing and verification latency in milliseconds

  * Schema
  * Example (auto)

**Schema**
**status** string
**Example:**`SETTLEMENT_HANDOVER`
**sessionId** string
**transactionId** string
**vaultReference** string
**tokenExUttReference** string
Alias of vaultReference
**authCode** string
**receipt** object
**receiptId** string
**authCode** string
**invoiceHash** string
Prefixed with sha256
**settlementRail** string
**tokenExUttReference** string
**tokenExUtt** string
**settledAt** string
**latencyMs** number
**pciScope** string
**Example:**`SAQ_A_ISOLATED`
**networkReference** string
**merkleLeaf** string
**credentialMode** string
**Possible values:** [`ENCRYPTED_TAVV`, `DYNAMIC_CVV_HASH`]
**consumerRecognition** object
**property name*** any
**routingLatencyMs** number
**dpan** string
AP4M and Visa TAP only
**cryptogram** string
AP4M and Visa TAP only
**credentialMode** string
Visa TAP only
**Possible values:** [`ENCRYPTED_TAVV`, `DYNAMIC_CVV_HASH`]
**consumerRecognition** object
Visa TAP only
**property name*** any
Visa TAP only
**token** string
TOKENEX_REST only
**maskedCard** string
TOKENEX_REST only
**ReferenceNumber** string
**Example:**`202611252205001234567`
```

{  

  "status": "SETTLEMENT_HANDOVER",  

  "sessionId": "string",  

  "transactionId": "string",  

  "vaultReference": "string",  

  "tokenExUttReference": "string",  

  "authCode": "string",  

  "receipt": {  

    "receiptId": "string",  

    "authCode": "string",  

    "invoiceHash": "string",  

    "settlementRail": "string",  

    "tokenExUttReference": "string",  

    "tokenExUtt": "string",  

    "settledAt": "2024-07-29T15:51:28.071Z",  

    "latencyMs": 0,  

    "pciScope": "SAQ_A_ISOLATED",  

    "networkReference": "string",  

    "merkleLeaf": "string",  

    "credentialMode": "ENCRYPTED_TAVV",  

    "consumerRecognition": {}  

  },  

  "routingLatencyMs": 0,  

  "dpan": "string",  

  "cryptogram": "string",  

  "credentialMode": "ENCRYPTED_TAVV",  

  "consumerRecognition": {},  

  "token": "string",  

  "maskedCard": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```INVALID_REQUEST_STRUCTURE, INVALID_CART_STRUCTURE, UNSUPPORTED_PROTOCOL or PCI_SCOPE_VIOLATION_RAW_PAN_PROHIBITED
  * application/json

**Schema**
**error** string
**Example:**`INVOICE_HASH_MISMATCH`
**errorCategory** string
**Possible values:** [`POLICY_DENIAL`, `AUTH_FAILURE`]
**message** string
**stepUpChallenge** object
**status** string
**Example:**`STEP_UP_REQUIRED`
**sessionId** string
**challenge** string
**rpId** string
**allowCredentials** object[]
  * Array [
**id** string
**type** string
**Example:**`public-key`
  * ]
**expiresInSeconds** integer
**Example:**`300`
**ReferenceNumber** string
**Example:**`202611252205001234567`
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```Authentication (UNAUTHORIZED_API_KEY), verification, JWE/dCVV credential validation, session, token (UNAUTHORIZED_INTENT) or spending-rule failure. A request-level budget denial may include a stepUpChallenge. A signed mandate denial may end the session.
  * application/json
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```INVALID_STATE_TRANSITION (reuse of a failed or settled session)
  * application/json
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```Vault mapping failed
  * application/json
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```DATABASE_UNAVAILABLE (configured store unreachable)
  * application/json
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```#### Authorization: X-API-Key
```
**name:** X-API-Key[](https://documentation.ixopay.com/modules/api/payment-agent/ixopay-payment-agent-api#authentication)**type:** apiKey**in: **header**description: **Gateway credential issued for the provisioned origin when key authentication is configured.
```  * curl
  * python
  * go
  * nodejs
  * php
  * java

  * CURL
```
curl -L 'https://ixopay-payment-agent-host/v1/transact' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "protocol": "string",  
  "sessionId": "string",  
  "agentId": "string",  
  "cartParams": {  
    "merchantId": "string",  
    "currency": "USD",  
    "amount": 4200,  
    "items": [  
      {  
        "id": "string",  
        "name": "string",  
        "price": 0,  
        "qty": 0  
      }  
    ],  
    "taxCents": 0,  
    "shippingCents": 0,  
    "shippingMethod": "string",  
    "destinationPostalCode": "string"  
  },  
  "cart": {  
    "merchantId": "string",  
    "currency": "USD",  
    "amount": 4200,  
    "items": [  
      {  
        "id": "string",  
        "name": "string",  
        "price": 0,  
        "qty": 0  
      }  
    ],  
    "taxCents": 0,  
    "shippingCents": 0,  
    "shippingMethod": "string",  
    "destinationPostalCode": "string"  
  },  
  "credentials": {  
    "layer1": "string",  
    "layer2": "string",  
    "layer3a": "string",  
    "layer3b": "string",  
    "mandateInvoiceHash": "string"  
  },  
  "ap4mCredentials": {  
    "layer1": "string",  
    "layer2": "string",  
    "layer3a": "string",  
    "layer3b": "string",  
    "mandateInvoiceHash": "string"  
  },  
  "body": {  
    "paymentContainer": {  
      "invoiceHash": "string",  
      "encryptedPayload": "string",  
      "credentialMode": "ENCRYPTED_TAVV"  
    }  
  },  
  "l2Mandate": {  
    "mandateId": "string",  
    "userFidoPubkeyId": "string",  
    "maxAmountCents": 0,  
    "currency": "string",  
    "allowedMerchantIds": [  
      "string"  
    ],  
    "allowedSkus": [  
      "string"  
    ],  
    "validUntil": "2024-07-29T15:51:28.071Z"  
  },  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```RequestCollapse all
Base URL
Edit
Auth
Security SchemegatewayKey gatewayBearer
gatewayKey
Parameters
Show optional parameters
tx-refid — header
tx-tokenex-id — header
Signature-Input — header
Signature — header
Body required
```
{
  "protocol": "string",
  "sessionId": "string",
  "agentId": "string",
  "cartParams": {
    "merchantId": "string",
    "currency": "USD",
    "amount": 4200,
    "items": [
      {
        "id": "string",
        "name": "string",
        "price": 0,
        "qty": 0
      }
    ],
    "taxCents": 0,
    "shippingCents": 0,
    "shippingMethod": "string",
    "destinationPostalCode": "string"
  },
  "cart": {
    "merchantId": "string",
    "currency": "USD",
    "amount": 4200,
    "items": [
      {
        "id": "string",
        "name": "string",
        "price": 0,
        "qty": 0
      }
    ],
    "taxCents": 0,
    "shippingCents": 0,
    "shippingMethod": "string",
    "destinationPostalCode": "string"
  },
  "credentials": {
    "layer1": "string",
    "layer2": "string",
    "layer3a": "string",
    "layer3b": "string",
    "mandateInvoiceHash": "string"
  },
  "ap4mCredentials": {
    "layer1": "string",
    "layer2": "string",
    "layer3a": "string",
    "layer3b": "string",
    "mandateInvoiceHash": "string"
  },
  "body": {
    "paymentContainer": {
      "invoiceHash": "string",
      "encryptedPayload": "string",
      "credentialMode": "ENCRYPTED_TAVV"
    }
  },
  "l2Mandate": {
    "mandateId": "string",
    "userFidoPubkeyId": "string",
    "maxAmountCents": 0,
    "currency": "string",
    "allowedMerchantIds": [
      "string"
    ],
    "allowedSkus": [
      "string"
    ],
    "validUntil": "2024-07-29T15:51:28.071Z"
  },
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/transact

```
```

{  

  "protocol": "string",  

  "sessionId": "string",  

  "agentId": "string",  

  "cartParams": {  

    "merchantId": "string",  

    "currency": "USD",  

    "amount": 4200,  

    "items": [  

      {  

        "id": "string",  

        "name": "string",  

        "price": 0,  

        "qty": 0  

      }  

    ],  

    "taxCents": 0,  

    "shippingCents": 0,  

    "shippingMethod": "string",  

    "destinationPostalCode": "string"  

  },  

  "cart": {  

    "merchantId": "string",  

    "currency": "USD",  

    "amount": 4200,  

    "items": [  

      {  

        "id": "string",  

        "name": "string",  

        "price": 0,  

        "qty": 0  

      }  

    ],  

    "taxCents": 0,  

    "shippingCents": 0,  

    "shippingMethod": "string",  

    "destinationPostalCode": "string"  

  },  

  "credentials": {  

    "layer1": "string",  

    "layer2": "string",  

    "layer3a": "string",  

    "layer3b": "string",  

    "mandateInvoiceHash": "string"  

  },  

  "ap4mCredentials": {  

    "layer1": "string",  

    "layer2": "string",  

    "layer3a": "string",  

    "layer3b": "string",  

    "mandateInvoiceHash": "string"  

  },  

  "body": {  

    "paymentContainer": {  

      "invoiceHash": "string",  

      "encryptedPayload": "string",  

      "credentialMode": "ENCRYPTED_TAVV"  

    }  

  },  

  "l2Mandate": {  

    "mandateId": "string",  

    "userFidoPubkeyId": "string",  

    "maxAmountCents": 0,  

    "currency": "string",  

    "allowedMerchantIds": [  

      "string"  

    ],  

    "allowedSkus": [  

      "string"  

    ],  

    "validUntil": "2024-07-29T15:51:28.071Z"  

  },  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "status": "SETTLEMENT_HANDOVER",  

  "sessionId": "string",  

  "transactionId": "string",  

  "vaultReference": "string",  

  "tokenExUttReference": "string",  

  "authCode": "string",  

  "receipt": {  

    "receiptId": "string",  

    "authCode": "string",  

    "invoiceHash": "string",  

    "settlementRail": "string",  

    "tokenExUttReference": "string",  

    "tokenExUtt": "string",  

    "settledAt": "2024-07-29T15:51:28.071Z",  

    "latencyMs": 0,  

    "pciScope": "SAQ_A_ISOLATED",  

    "networkReference": "string",  

    "merkleLeaf": "string",  

    "credentialMode": "ENCRYPTED_TAVV",  

    "consumerRecognition": {}  

  },  

  "routingLatencyMs": 0,  

  "dpan": "string",  

  "cryptogram": "string",  

  "credentialMode": "ENCRYPTED_TAVV",  

  "consumerRecognition": {},  

  "token": "string",  

  "maskedCard": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```
**name:** X-API-Key[](https://documentation.ixopay.com/modules/api/payment-agent/ixopay-payment-agent-api#authentication)**type:** apiKey**in: **header**description: **Gateway credential issued for the provisioned origin when key authentication is configured.
```
```
curl -L 'https://ixopay-payment-agent-host/v1/transact' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "protocol": "string",  
  "sessionId": "string",  
  "agentId": "string",  
  "cartParams": {  
    "merchantId": "string",  
    "currency": "USD",  
    "amount": 4200,  
    "items": [  
      {  
        "id": "string",  
        "name": "string",  
        "price": 0,  
        "qty": 0  
      }  
    ],  
    "taxCents": 0,  
    "shippingCents": 0,  
    "shippingMethod": "string",  
    "destinationPostalCode": "string"  
  },  
  "cart": {  
    "merchantId": "string",  
    "currency": "USD",  
    "amount": 4200,  
    "items": [  
      {  
        "id": "string",  
        "name": "string",  
        "price": 0,  
        "qty": 0  
      }  
    ],  
    "taxCents": 0,  
    "shippingCents": 0,  
    "shippingMethod": "string",  
    "destinationPostalCode": "string"  
  },  
  "credentials": {  
    "layer1": "string",  
    "layer2": "string",  
    "layer3a": "string",  
    "layer3b": "string",  
    "mandateInvoiceHash": "string"  
  },  
  "ap4mCredentials": {  
    "layer1": "string",  
    "layer2": "string",  
    "layer3a": "string",  
    "layer3b": "string",  
    "mandateInvoiceHash": "string"  
  },  
  "body": {  
    "paymentContainer": {  
      "invoiceHash": "string",  
      "encryptedPayload": "string",  
      "credentialMode": "ENCRYPTED_TAVV"  
    }  
  },  
  "l2Mandate": {  
    "mandateId": "string",  
    "userFidoPubkeyId": "string",  
    "maxAmountCents": 0,  
    "currency": "string",  
    "allowedMerchantIds": [  
      "string"  
    ],  
    "allowedSkus": [  
      "string"  
    ],  
    "validUntil": "2024-07-29T15:51:28.071Z"  
  },  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "protocol": "string",
  "sessionId": "string",
  "agentId": "string",
  "cartParams": {
    "merchantId": "string",
    "currency": "USD",
    "amount": 4200,
    "items": [
      {
        "id": "string",
        "name": "string",
        "price": 0,
        "qty": 0
      }
    ],
    "taxCents": 0,
    "shippingCents": 0,
    "shippingMethod": "string",
    "destinationPostalCode": "string"
  },
  "cart": {
    "merchantId": "string",
    "currency": "USD",
    "amount": 4200,
    "items": [
      {
        "id": "string",
        "name": "string",
        "price": 0,
        "qty": 0
      }
    ],
    "taxCents": 0,
    "shippingCents": 0,
    "shippingMethod": "string",
    "destinationPostalCode": "string"
  },
  "credentials": {
    "layer1": "string",
    "layer2": "string",
    "layer3a": "string",
    "layer3b": "string",
    "mandateInvoiceHash": "string"
  },
  "ap4mCredentials": {
    "layer1": "string",
    "layer2": "string",
    "layer3a": "string",
    "layer3b": "string",
    "mandateInvoiceHash": "string"
  },
  "body": {
    "paymentContainer": {
      "invoiceHash": "string",
      "encryptedPayload": "string",
      "credentialMode": "ENCRYPTED_TAVV"
    }
  },
  "l2Mandate": {
    "mandateId": "string",
    "userFidoPubkeyId": "string",
    "maxAmountCents": 0,
    "currency": "string",
    "allowedMerchantIds": [
      "string"
    ],
    "allowedSkus": [
      "string"
    ],
    "validUntil": "2024-07-29T15:51:28.071Z"
  },
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/transact

```
```

{  

  "protocol": "string",  

  "sessionId": "string",  

  "agentId": "string",  

  "cartParams": {  

    "merchantId": "string",  

    "currency": "USD",  

    "amount": 4200,  

    "items": [  

      {  

        "id": "string",  

        "name": "string",  

        "price": 0,  

        "qty": 0  

      }  

    ],  

    "taxCents": 0,  

    "shippingCents": 0,  

    "shippingMethod": "string",  

    "destinationPostalCode": "string"  

  },  

  "cart": {  

    "merchantId": "string",  

    "currency": "USD",  

    "amount": 4200,  

    "items": [  

      {  

        "id": "string",  

        "name": "string",  

        "price": 0,  

        "qty": 0  

      }  

    ],  

    "taxCents": 0,  

    "shippingCents": 0,  

    "shippingMethod": "string",  

    "destinationPostalCode": "string"  

  },  

  "credentials": {  

    "layer1": "string",  

    "layer2": "string",  

    "layer3a": "string",  

    "layer3b": "string",  

    "mandateInvoiceHash": "string"  

  },  

  "ap4mCredentials": {  

    "layer1": "string",  

    "layer2": "string",  

    "layer3a": "string",  

    "layer3b": "string",  

    "mandateInvoiceHash": "string"  

  },  

  "body": {  

    "paymentContainer": {  

      "invoiceHash": "string",  

      "encryptedPayload": "string",  

      "credentialMode": "ENCRYPTED_TAVV"  

    }  

  },  

  "l2Mandate": {  

    "mandateId": "string",  

    "userFidoPubkeyId": "string",  

    "maxAmountCents": 0,  

    "currency": "string",  

    "allowedMerchantIds": [  

      "string"  

    ],  

    "allowedSkus": [  

      "string"  

    ],  

    "validUntil": "2024-07-29T15:51:28.071Z"  

  },  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "status": "SETTLEMENT_HANDOVER",  

  "sessionId": "string",  

  "transactionId": "string",  

  "vaultReference": "string",  

  "tokenExUttReference": "string",  

  "authCode": "string",  

  "receipt": {  

    "receiptId": "string",  

    "authCode": "string",  

    "invoiceHash": "string",  

    "settlementRail": "string",  

    "tokenExUttReference": "string",  

    "tokenExUtt": "string",  

    "settledAt": "2024-07-29T15:51:28.071Z",  

    "latencyMs": 0,  

    "pciScope": "SAQ_A_ISOLATED",  

    "networkReference": "string",  

    "merkleLeaf": "string",  

    "credentialMode": "ENCRYPTED_TAVV",  

    "consumerRecognition": {}  

  },  

  "routingLatencyMs": 0,  

  "dpan": "string",  

  "cryptogram": "string",  

  "credentialMode": "ENCRYPTED_TAVV",  

  "consumerRecognition": {},  

  "token": "string",  

  "maskedCard": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```
**name:** X-API-Key[](https://documentation.ixopay.com/modules/api/payment-agent/ixopay-payment-agent-api#authentication)**type:** apiKey**in: **header**description: **Gateway credential issued for the provisioned origin when key authentication is configured.
```
```
curl -L 'https://ixopay-payment-agent-host/v1/transact' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "protocol": "string",  
  "sessionId": "string",  
  "agentId": "string",  
  "cartParams": {  
    "merchantId": "string",  
    "currency": "USD",  
    "amount": 4200,  
    "items": [  
      {  
        "id": "string",  
        "name": "string",  
        "price": 0,  
        "qty": 0  
      }  
    ],  
    "taxCents": 0,  
    "shippingCents": 0,  
    "shippingMethod": "string",  
    "destinationPostalCode": "string"  
  },  
  "cart": {  
    "merchantId": "string",  
    "currency": "USD",  
    "amount": 4200,  
    "items": [  
      {  
        "id": "string",  
        "name": "string",  
        "price": 0,  
        "qty": 0  
      }  
    ],  
    "taxCents": 0,  
    "shippingCents": 0,  
    "shippingMethod": "string",  
    "destinationPostalCode": "string"  
  },  
  "credentials": {  
    "layer1": "string",  
    "layer2": "string",  
    "layer3a": "string",  
    "layer3b": "string",  
    "mandateInvoiceHash": "string"  
  },  
  "ap4mCredentials": {  
    "layer1": "string",  
    "layer2": "string",  
    "layer3a": "string",  
    "layer3b": "string",  
    "mandateInvoiceHash": "string"  
  },  
  "body": {  
    "paymentContainer": {  
      "invoiceHash": "string",  
      "encryptedPayload": "string",  
      "credentialMode": "ENCRYPTED_TAVV"  
    }  
  },  
  "l2Mandate": {  
    "mandateId": "string",  
    "userFidoPubkeyId": "string",  
    "maxAmountCents": 0,  
    "currency": "string",  
    "allowedMerchantIds": [  
      "string"  
    ],  
    "allowedSkus": [  
      "string"  
    ],  
    "validUntil": "2024-07-29T15:51:28.071Z"  
  },  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "protocol": "string",
  "sessionId": "string",
  "agentId": "string",
  "cartParams": {
    "merchantId": "string",
    "currency": "USD",
    "amount": 4200,
    "items": [
      {
        "id": "string",
        "name": "string",
        "price": 0,
        "qty": 0
      }
    ],
    "taxCents": 0,
    "shippingCents": 0,
    "shippingMethod": "string",
    "destinationPostalCode": "string"
  },
  "cart": {
    "merchantId": "string",
    "currency": "USD",
    "amount": 4200,
    "items": [
      {
        "id": "string",
        "name": "string",
        "price": 0,
        "qty": 0
      }
    ],
    "taxCents": 0,
    "shippingCents": 0,
    "shippingMethod": "string",
    "destinationPostalCode": "string"
  },
  "credentials": {
    "layer1": "string",
    "layer2": "string",
    "layer3a": "string",
    "layer3b": "string",
    "mandateInvoiceHash": "string"
  },
  "ap4mCredentials": {
    "layer1": "string",
    "layer2": "string",
    "layer3a": "string",
    "layer3b": "string",
    "mandateInvoiceHash": "string"
  },
  "body": {
    "paymentContainer": {
      "invoiceHash": "string",
      "encryptedPayload": "string",
      "credentialMode": "ENCRYPTED_TAVV"
    }
  },
  "l2Mandate": {
    "mandateId": "string",
    "userFidoPubkeyId": "string",
    "maxAmountCents": 0,
    "currency": "string",
    "allowedMerchantIds": [
      "string"
    ],
    "allowedSkus": [
      "string"
    ],
    "validUntil": "2024-07-29T15:51:28.071Z"
  },
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/transact

```
```

{  

  "protocol": "string",  

  "sessionId": "string",  

  "agentId": "string",  

  "cartParams": {  

    "merchantId": "string",  

    "currency": "USD",  

    "amount": 4200,  

    "items": [  

      {  

        "id": "string",  

        "name": "string",  

        "price": 0,  

        "qty": 0  

      }  

    ],  

    "taxCents": 0,  

    "shippingCents": 0,  

    "shippingMethod": "string",  

    "destinationPostalCode": "string"  

  },  

  "cart": {  

    "merchantId": "string",  

    "currency": "USD",  

    "amount": 4200,  

    "items": [  

      {  

        "id": "string",  

        "name": "string",  

        "price": 0,  

        "qty": 0  

      }  

    ],  

    "taxCents": 0,  

    "shippingCents": 0,  

    "shippingMethod": "string",  

    "destinationPostalCode": "string"  

  },  

  "credentials": {  

    "layer1": "string",  

    "layer2": "string",  

    "layer3a": "string",  

    "layer3b": "string",  

    "mandateInvoiceHash": "string"  

  },  

  "ap4mCredentials": {  

    "layer1": "string",  

    "layer2": "string",  

    "layer3a": "string",  

    "layer3b": "string",  

    "mandateInvoiceHash": "string"  

  },  

  "body": {  

    "paymentContainer": {  

      "invoiceHash": "string",  

      "encryptedPayload": "string",  

      "credentialMode": "ENCRYPTED_TAVV"  

    }  

  },  

  "l2Mandate": {  

    "mandateId": "string",  

    "userFidoPubkeyId": "string",  

    "maxAmountCents": 0,  

    "currency": "string",  

    "allowedMerchantIds": [  

      "string"  

    ],  

    "allowedSkus": [  

      "string"  

    ],  

    "validUntil": "2024-07-29T15:51:28.071Z"  

  },  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "status": "SETTLEMENT_HANDOVER",  

  "sessionId": "string",  

  "transactionId": "string",  

  "vaultReference": "string",  

  "tokenExUttReference": "string",  

  "authCode": "string",  

  "receipt": {  

    "receiptId": "string",  

    "authCode": "string",  

    "invoiceHash": "string",  

    "settlementRail": "string",  

    "tokenExUttReference": "string",  

    "tokenExUtt": "string",  

    "settledAt": "2024-07-29T15:51:28.071Z",  

    "latencyMs": 0,  

    "pciScope": "SAQ_A_ISOLATED",  

    "networkReference": "string",  

    "merkleLeaf": "string",  

    "credentialMode": "ENCRYPTED_TAVV",  

    "consumerRecognition": {}  

  },  

  "routingLatencyMs": 0,  

  "dpan": "string",  

  "cryptogram": "string",  

  "credentialMode": "ENCRYPTED_TAVV",  

  "consumerRecognition": {},  

  "token": "string",  

  "maskedCard": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```
**name:** X-API-Key[](https://documentation.ixopay.com/modules/api/payment-agent/ixopay-payment-agent-api#authentication)**type:** apiKey**in: **header**description: **Gateway credential issued for the provisioned origin when key authentication is configured.
```
```
curl -L 'https://ixopay-payment-agent-host/v1/transact' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "protocol": "string",  
  "sessionId": "string",  
  "agentId": "string",  
  "cartParams": {  
    "merchantId": "string",  
    "currency": "USD",  
    "amount": 4200,  
    "items": [  
      {  
        "id": "string",  
        "name": "string",  
        "price": 0,  
        "qty": 0  
      }  
    ],  
    "taxCents": 0,  
    "shippingCents": 0,  
    "shippingMethod": "string",  
    "destinationPostalCode": "string"  
  },  
  "cart": {  
    "merchantId": "string",  
    "currency": "USD",  
    "amount": 4200,  
    "items": [  
      {  
        "id": "string",  
        "name": "string",  
        "price": 0,  
        "qty": 0  
      }  
    ],  
    "taxCents": 0,  
    "shippingCents": 0,  
    "shippingMethod": "string",  
    "destinationPostalCode": "string"  
  },  
  "credentials": {  
    "layer1": "string",  
    "layer2": "string",  
    "layer3a": "string",  
    "layer3b": "string",  
    "mandateInvoiceHash": "string"  
  },  
  "ap4mCredentials": {  
    "layer1": "string",  
    "layer2": "string",  
    "layer3a": "string",  
    "layer3b": "string",  
    "mandateInvoiceHash": "string"  
  },  
  "body": {  
    "paymentContainer": {  
      "invoiceHash": "string",  
      "encryptedPayload": "string",  
      "credentialMode": "ENCRYPTED_TAVV"  
    }  
  },  
  "l2Mandate": {  
    "mandateId": "string",  
    "userFidoPubkeyId": "string",  
    "maxAmountCents": 0,  
    "currency": "string",  
    "allowedMerchantIds": [  
      "string"  
    ],  
    "allowedSkus": [  
      "string"  
    ],  
    "validUntil": "2024-07-29T15:51:28.071Z"  
  },  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "protocol": "string",
  "sessionId": "string",
  "agentId": "string",
  "cartParams": {
    "merchantId": "string",
    "currency": "USD",
    "amount": 4200,
    "items": [
      {
        "id": "string",
        "name": "string",
        "price": 0,
        "qty": 0
      }
    ],
    "taxCents": 0,
    "shippingCents": 0,
    "shippingMethod": "string",
    "destinationPostalCode": "string"
  },
  "cart": {
    "merchantId": "string",
    "currency": "USD",
    "amount": 4200,
    "items": [
      {
        "id": "string",
        "name": "string",
        "price": 0,
        "qty": 0
      }
    ],
    "taxCents": 0,
    "shippingCents": 0,
    "shippingMethod": "string",
    "destinationPostalCode": "string"
  },
  "credentials": {
    "layer1": "string",
    "layer2": "string",
    "layer3a": "string",
    "layer3b": "string",
    "mandateInvoiceHash": "string"
  },
  "ap4mCredentials": {
    "layer1": "string",
    "layer2": "string",
    "layer3a": "string",
    "layer3b": "string",
    "mandateInvoiceHash": "string"
  },
  "body": {
    "paymentContainer": {
      "invoiceHash": "string",
      "encryptedPayload": "string",
      "credentialMode": "ENCRYPTED_TAVV"
    }
  },
  "l2Mandate": {
    "mandateId": "string",
    "userFidoPubkeyId": "string",
    "maxAmountCents": 0,
    "currency": "string",
    "allowedMerchantIds": [
      "string"
    ],
    "allowedSkus": [
      "string"
    ],
    "validUntil": "2024-07-29T15:51:28.071Z"
  },
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/transact

```
```

{  

  "protocol": "string",  

  "sessionId": "string",  

  "agentId": "string",  

  "cartParams": {  

    "merchantId": "string",  

    "currency": "USD",  

    "amount": 4200,  

    "items": [  

      {  

        "id": "string",  

        "name": "string",  

        "price": 0,  

        "qty": 0  

      }  

    ],  

    "taxCents": 0,  

    "shippingCents": 0,  

    "shippingMethod": "string",  

    "destinationPostalCode": "string"  

  },  

  "cart": {  

    "merchantId": "string",  

    "currency": "USD",  

    "amount": 4200,  

    "items": [  

      {  

        "id": "string",  

        "name": "string",  

        "price": 0,  

        "qty": 0  

      }  

    ],  

    "taxCents": 0,  

    "shippingCents": 0,  

    "shippingMethod": "string",  

    "destinationPostalCode": "string"  

  },  

  "credentials": {  

    "layer1": "string",  

    "layer2": "string",  

    "layer3a": "string",  

    "layer3b": "string",  

    "mandateInvoiceHash": "string"  

  },  

  "ap4mCredentials": {  

    "layer1": "string",  

    "layer2": "string",  

    "layer3a": "string",  

    "layer3b": "string",  

    "mandateInvoiceHash": "string"  

  },  

  "body": {  

    "paymentContainer": {  

      "invoiceHash": "string",  

      "encryptedPayload": "string",  

      "credentialMode": "ENCRYPTED_TAVV"  

    }  

  },  

  "l2Mandate": {  

    "mandateId": "string",  

    "userFidoPubkeyId": "string",  

    "maxAmountCents": 0,  

    "currency": "string",  

    "allowedMerchantIds": [  

      "string"  

    ],  

    "allowedSkus": [  

      "string"  

    ],  

    "validUntil": "2024-07-29T15:51:28.071Z"  

  },  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "status": "SETTLEMENT_HANDOVER",  

  "sessionId": "string",  

  "transactionId": "string",  

  "vaultReference": "string",  

  "tokenExUttReference": "string",  

  "authCode": "string",  

  "receipt": {  

    "receiptId": "string",  

    "authCode": "string",  

    "invoiceHash": "string",  

    "settlementRail": "string",  

    "tokenExUttReference": "string",  

    "tokenExUtt": "string",  

    "settledAt": "2024-07-29T15:51:28.071Z",  

    "latencyMs": 0,  

    "pciScope": "SAQ_A_ISOLATED",  

    "networkReference": "string",  

    "merkleLeaf": "string",  

    "credentialMode": "ENCRYPTED_TAVV",  

    "consumerRecognition": {}  

  },  

  "routingLatencyMs": 0,  

  "dpan": "string",  

  "cryptogram": "string",  

  "credentialMode": "ENCRYPTED_TAVV",  

  "consumerRecognition": {},  

  "token": "string",  

  "maskedCard": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```
**name:** X-API-Key[](https://documentation.ixopay.com/modules/api/payment-agent/ixopay-payment-agent-api#authentication)**type:** apiKey**in: **header**description: **Gateway credential issued for the provisioned origin when key authentication is configured.
```
```
curl -L 'https://ixopay-payment-agent-host/v1/transact' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "protocol": "string",  
  "sessionId": "string",  
  "agentId": "string",  
  "cartParams": {  
    "merchantId": "string",  
    "currency": "USD",  
    "amount": 4200,  
    "items": [  
      {  
        "id": "string",  
        "name": "string",  
        "price": 0,  
        "qty": 0  
      }  
    ],  
    "taxCents": 0,  
    "shippingCents": 0,  
    "shippingMethod": "string",  
    "destinationPostalCode": "string"  
  },  
  "cart": {  
    "merchantId": "string",  
    "currency": "USD",  
    "amount": 4200,  
    "items": [  
      {  
        "id": "string",  
        "name": "string",  
        "price": 0,  
        "qty": 0  
      }  
    ],  
    "taxCents": 0,  
    "shippingCents": 0,  
    "shippingMethod": "string",  
    "destinationPostalCode": "string"  
  },  
  "credentials": {  
    "layer1": "string",  
    "layer2": "string",  
    "layer3a": "string",  
    "layer3b": "string",  
    "mandateInvoiceHash": "string"  
  },  
  "ap4mCredentials": {  
    "layer1": "string",  
    "layer2": "string",  
    "layer3a": "string",  
    "layer3b": "string",  
    "mandateInvoiceHash": "string"  
  },  
  "body": {  
    "paymentContainer": {  
      "invoiceHash": "string",  
      "encryptedPayload": "string",  
      "credentialMode": "ENCRYPTED_TAVV"  
    }  
  },  
  "l2Mandate": {  
    "mandateId": "string",  
    "userFidoPubkeyId": "string",  
    "maxAmountCents": 0,  
    "currency": "string",  
    "allowedMerchantIds": [  
      "string"  
    ],  
    "allowedSkus": [  
      "string"  
    ],  
    "validUntil": "2024-07-29T15:51:28.071Z"  
  },  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "protocol": "string",
  "sessionId": "string",
  "agentId": "string",
  "cartParams": {
    "merchantId": "string",
    "currency": "USD",
    "amount": 4200,
    "items": [
      {
        "id": "string",
        "name": "string",
        "price": 0,
        "qty": 0
      }
    ],
    "taxCents": 0,
    "shippingCents": 0,
    "shippingMethod": "string",
    "destinationPostalCode": "string"
  },
  "cart": {
    "merchantId": "string",
    "currency": "USD",
    "amount": 4200,
    "items": [
      {
        "id": "string",
        "name": "string",
        "price": 0,
        "qty": 0
      }
    ],
    "taxCents": 0,
    "shippingCents": 0,
    "shippingMethod": "string",
    "destinationPostalCode": "string"
  },
  "credentials": {
    "layer1": "string",
    "layer2": "string",
    "layer3a": "string",
    "layer3b": "string",
    "mandateInvoiceHash": "string"
  },
  "ap4mCredentials": {
    "layer1": "string",
    "layer2": "string",
    "layer3a": "string",
    "layer3b": "string",
    "mandateInvoiceHash": "string"
  },
  "body": {
    "paymentContainer": {
      "invoiceHash": "string",
      "encryptedPayload": "string",
      "credentialMode": "ENCRYPTED_TAVV"
    }
  },
  "l2Mandate": {
    "mandateId": "string",
    "userFidoPubkeyId": "string",
    "maxAmountCents": 0,
    "currency": "string",
    "allowedMerchantIds": [
      "string"
    ],
    "allowedSkus": [
      "string"
    ],
    "validUntil": "2024-07-29T15:51:28.071Z"
  },
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/transact

```
```

{  

  "protocol": "string",  

  "sessionId": "string",  

  "agentId": "string",  

  "cartParams": {  

    "merchantId": "string",  

    "currency": "USD",  

    "amount": 4200,  

    "items": [  

      {  

        "id": "string",  

        "name": "string",  

        "price": 0,  

        "qty": 0  

      }  

    ],  

    "taxCents": 0,  

    "shippingCents": 0,  

    "shippingMethod": "string",  

    "destinationPostalCode": "string"  

  },  

  "cart": {  

    "merchantId": "string",  

    "currency": "USD",  

    "amount": 4200,  

    "items": [  

      {  

        "id": "string",  

        "name": "string",  

        "price": 0,  

        "qty": 0  

      }  

    ],  

    "taxCents": 0,  

    "shippingCents": 0,  

    "shippingMethod": "string",  

    "destinationPostalCode": "string"  

  },  

  "credentials": {  

    "layer1": "string",  

    "layer2": "string",  

    "layer3a": "string",  

    "layer3b": "string",  

    "mandateInvoiceHash": "string"  

  },  

  "ap4mCredentials": {  

    "layer1": "string",  

    "layer2": "string",  

    "layer3a": "string",  

    "layer3b": "string",  

    "mandateInvoiceHash": "string"  

  },  

  "body": {  

    "paymentContainer": {  

      "invoiceHash": "string",  

      "encryptedPayload": "string",  

      "credentialMode": "ENCRYPTED_TAVV"  

    }  

  },  

  "l2Mandate": {  

    "mandateId": "string",  

    "userFidoPubkeyId": "string",  

    "maxAmountCents": 0,  

    "currency": "string",  

    "allowedMerchantIds": [  

      "string"  

    ],  

    "allowedSkus": [  

      "string"  

    ],  

    "validUntil": "2024-07-29T15:51:28.071Z"  

  },  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "status": "SETTLEMENT_HANDOVER",  

  "sessionId": "string",  

  "transactionId": "string",  

  "vaultReference": "string",  

  "tokenExUttReference": "string",  

  "authCode": "string",  

  "receipt": {  

    "receiptId": "string",  

    "authCode": "string",  

    "invoiceHash": "string",  

    "settlementRail": "string",  

    "tokenExUttReference": "string",  

    "tokenExUtt": "string",  

    "settledAt": "2024-07-29T15:51:28.071Z",  

    "latencyMs": 0,  

    "pciScope": "SAQ_A_ISOLATED",  

    "networkReference": "string",  

    "merkleLeaf": "string",  

    "credentialMode": "ENCRYPTED_TAVV",  

    "consumerRecognition": {}  

  },  

  "routingLatencyMs": 0,  

  "dpan": "string",  

  "cryptogram": "string",  

  "credentialMode": "ENCRYPTED_TAVV",  

  "consumerRecognition": {},  

  "token": "string",  

  "maskedCard": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "error": "INVOICE_HASH_MISMATCH",  

  "errorCategory": "POLICY_DENIAL",  

  "message": "string",  

  "stepUpChallenge": {  

    "status": "STEP_UP_REQUIRED",  

    "sessionId": "string",  

    "challenge": "string",  

    "rpId": "string",  

    "allowCredentials": [  

      {  

        "id": "string",  

        "type": "public-key"  

      }  

    ],  

    "expiresInSeconds": 300  

  },  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```
**name:** X-API-Key[](https://documentation.ixopay.com/modules/api/payment-agent/ixopay-payment-agent-api#authentication)**type:** apiKey**in: **header**description: **Gateway credential issued for the provisioned origin when key authentication is configured.
```
```
curl -L 'https://ixopay-payment-agent-host/v1/transact' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "protocol": "string",  
  "sessionId": "string",  
  "agentId": "string",  
  "cartParams": {  
    "merchantId": "string",  
    "currency": "USD",  
    "amount": 4200,  
    "items": [  
      {  
        "id": "string",  
        "name": "string",  
        "price": 0,  
        "qty": 0  
      }  
    ],  
    "taxCents": 0,  
    "shippingCents": 0,  
    "shippingMethod": "string",  
    "destinationPostalCode": "string"  
  },  
  "cart": {  
    "merchantId": "string",  
    "currency": "USD",  
    "amount": 4200,  
    "items": [  
      {  
        "id": "string",  
        "name": "string",  
        "price": 0,  
        "qty": 0  
      }  
    ],  
    "taxCents": 0,  
    "shippingCents": 0,  
    "shippingMethod": "string",  
    "destinationPostalCode": "string"  
  },  
  "credentials": {  
    "layer1": "string",  
    "layer2": "string",  
    "layer3a": "string",  
    "layer3b": "string",  
    "mandateInvoiceHash": "string"  
  },  
  "ap4mCredentials": {  
    "layer1": "string",  
    "layer2": "string",  
    "layer3a": "string",  
    "layer3b": "string",  
    "mandateInvoiceHash": "string"  
  },  
  "body": {  
    "paymentContainer": {  
      "invoiceHash": "string",  
      "encryptedPayload": "string",  
      "credentialMode": "ENCRYPTED_TAVV"  
    }  
  },  
  "l2Mandate": {  
    "mandateId": "string",  
    "userFidoPubkeyId": "string",  
    "maxAmountCents": 0,  
    "currency": "string",  
    "allowedMerchantIds": [  
      "string"  
    ],  
    "allowedSkus": [  
      "string"  
    ],  
    "validUntil": "2024-07-29T15:51:28.071Z"  
  },  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "protocol": "string",
  "sessionId": "string",
  "agentId": "string",
  "cartParams": {
    "merchantId": "string",
    "currency": "USD",
    "amount": 4200,
    "items": [
      {
        "id": "string",
        "name": "string",
        "price": 0,
        "qty": 0
      }
    ],
    "taxCents": 0,
    "shippingCents": 0,
    "shippingMethod": "string",
    "destinationPostalCode": "string"
  },
  "cart": {
    "merchantId": "string",
    "currency": "USD",
    "amount": 4200,
    "items": [
      {
        "id": "string",
        "name": "string",
        "price": 0,
        "qty": 0
      }
    ],
    "taxCents": 0,
    "shippingCents": 0,
    "shippingMethod": "string",
    "destinationPostalCode": "string"
  },
  "credentials": {
    "layer1": "string",
    "layer2": "string",
    "layer3a": "string",
    "layer3b": "string",
    "mandateInvoiceHash": "string"
  },
  "ap4mCredentials": {
    "layer1": "string",
    "layer2": "string",
    "layer3a": "string",
    "layer3b": "string",
    "mandateInvoiceHash": "string"
  },
  "body": {
    "paymentContainer": {
      "invoiceHash": "string",
      "encryptedPayload": "string",
      "credentialMode": "ENCRYPTED_TAVV"
    }
  },
  "l2Mandate": {
    "mandateId": "string",
    "userFidoPubkeyId": "string",
    "maxAmountCents": 0,
    "currency": "string",
    "allowedMerchantIds": [
      "string"
    ],
    "allowedSkus": [
      "string"
    ],
    "validUntil": "2024-07-29T15:51:28.071Z"
  },
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```