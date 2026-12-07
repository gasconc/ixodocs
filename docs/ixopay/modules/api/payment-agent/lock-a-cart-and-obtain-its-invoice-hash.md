---
title: Lock a cart and obtain its Invoice Hash
summary: ' Payment Agent  Payment Agent API  Lock a cart and obtain its Invoice Hash'
tags:
- https-ixopay-payment-agent-host-negotiate
- request-https-documentation-ixopay-com-modules-api-payment-agent-lock-cart-obtain-invoice-hash-request-direct-link-request
- header-parameters
- bodyrequired
- api
- json
- tokenex
- ixopay
- authorization
- gateway
source_url: https://documentation.ixopay.com/modules/api/payment-agent/lock-a-cart-and-obtain-its-invoice-hash
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Payment Agent
  * Payment Agent API
  * [Payments](https://documentation.ixopay.com/modules/api/payment-agent/payments)
  * Lock a cart and obtain its Invoice Hash

# Lock a cart and obtain its Invoice Hash
```
POST 
## https://ixopay-payment-agent-host/v1/negotiate

```Optional Visa TAP `agent-browser-auth` RFC 9421 headers (`Signature-Input`, `Signature`) are verified when supplied.
## Request[​](https://documentation.ixopay.com/modules/api/payment-agent/lock-a-cart-and-obtain-its-invoice-hash#request "Direct link to request")
### Header Parameters
**tx-refid** string
Optional client request reference. If omitted, the gateway generates a 21-digit reference.
**Example:**`202611252205001234567`
**tx-tokenex-id** string
Provisioned tenant ID for this environment. Required when tenant headers are enforced.
**Signature-Input** string
Optional Visa TAP browsing-auth signature parameters (`tag="agent-browser-auth"`).
**Signature** string
Optional Visa TAP browsing-auth signature.

  * application/json

  * Body
  * Example (auto)

### Body**required**
**agentId** stringrequired
**requireBrowsingAuth** boolean
Require a verified browsing signature for this cart lock.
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
```

{  

  "agentId": "string",  

  "requireBrowsingAuth": true,  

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

  }  

}  

```## Responses[​](https://documentation.ixopay.com/modules/api/payment-agent/lock-a-cart-and-obtain-its-invoice-hash#responses "Direct link to Responses")
  * 200
  * 400
  * 401
  * 503

Cart locked for 300 seconds
**Response Headers**
**tx-refid**
Request reference echoed in the response (`ReferenceNumber` in `/v1/*` JSON bodies).

  * Schema
  * Example (auto)

**Schema**
**sessionId** string
**Example:**`sess_0f2f9565-ba19-479f-af8a-43cb9f53e44c`
**invoiceHash** string
**Example:**`e53d7b6af2c008d2fbec41e8ef8ddfac1fcaf3daa41a1c687369d5de7991a627`
**status** string
**Example:**`PARAMETER_NEGOTIATION`
**expiresIn** integer
**Example:**`300`
**browsingAuthVerified** boolean
Present when Visa TAP agent-browser-auth headers are verified
**browsingKeyId** string
Resolved keyid when browsingAuthVerified is true
**ReferenceNumber** string
**Example:**`202611252205001234567`
```

{  

  "sessionId": "sess_0f2f9565-ba19-479f-af8a-43cb9f53e44c",  

  "invoiceHash": "e53d7b6af2c008d2fbec41e8ef8ddfac1fcaf3daa41a1c687369d5de7991a627",  

  "status": "PARAMETER_NEGOTIATION",  

  "expiresIn": 300,  

  "browsingAuthVerified": true,  

  "browsingKeyId": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```Missing agentId/cart (INVALID_REQUEST_STRUCTURE) or invalid cart (INVALID_CART_STRUCTURE, including line items that do not add up to the amount)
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

```UNAUTHORIZED_API_KEY or Visa TAP browsing-auth verification failure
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
curl -L 'https://ixopay-payment-agent-host/v1/negotiate' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "agentId": "string",  
  "requireBrowsingAuth": true,  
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
  }  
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
  "agentId": "string",
  "requireBrowsingAuth": true,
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
  }
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/negotiate

```
```

{  

  "agentId": "string",  

  "requireBrowsingAuth": true,  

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

  }  

}  

```
```

{  

  "sessionId": "sess_0f2f9565-ba19-479f-af8a-43cb9f53e44c",  

  "invoiceHash": "e53d7b6af2c008d2fbec41e8ef8ddfac1fcaf3daa41a1c687369d5de7991a627",  

  "status": "PARAMETER_NEGOTIATION",  

  "expiresIn": 300,  

  "browsingAuthVerified": true,  

  "browsingKeyId": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/negotiate' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "agentId": "string",  
  "requireBrowsingAuth": true,  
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
  }  
}'  

```
```
{
  "agentId": "string",
  "requireBrowsingAuth": true,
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
  }
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/negotiate

```
```

{  

  "agentId": "string",  

  "requireBrowsingAuth": true,  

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

  }  

}  

```
```

{  

  "sessionId": "sess_0f2f9565-ba19-479f-af8a-43cb9f53e44c",  

  "invoiceHash": "e53d7b6af2c008d2fbec41e8ef8ddfac1fcaf3daa41a1c687369d5de7991a627",  

  "status": "PARAMETER_NEGOTIATION",  

  "expiresIn": 300,  

  "browsingAuthVerified": true,  

  "browsingKeyId": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/negotiate' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "agentId": "string",  
  "requireBrowsingAuth": true,  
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
  }  
}'  

```
```
{
  "agentId": "string",
  "requireBrowsingAuth": true,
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
  }
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/negotiate

```
```

{  

  "agentId": "string",  

  "requireBrowsingAuth": true,  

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

  }  

}  

```
```

{  

  "sessionId": "sess_0f2f9565-ba19-479f-af8a-43cb9f53e44c",  

  "invoiceHash": "e53d7b6af2c008d2fbec41e8ef8ddfac1fcaf3daa41a1c687369d5de7991a627",  

  "status": "PARAMETER_NEGOTIATION",  

  "expiresIn": 300,  

  "browsingAuthVerified": true,  

  "browsingKeyId": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/negotiate' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "agentId": "string",  
  "requireBrowsingAuth": true,  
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
  }  
}'  

```
```
{
  "agentId": "string",
  "requireBrowsingAuth": true,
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
  }
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/negotiate

```
```

{  

  "agentId": "string",  

  "requireBrowsingAuth": true,  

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

  }  

}  

```
```

{  

  "sessionId": "sess_0f2f9565-ba19-479f-af8a-43cb9f53e44c",  

  "invoiceHash": "e53d7b6af2c008d2fbec41e8ef8ddfac1fcaf3daa41a1c687369d5de7991a627",  

  "status": "PARAMETER_NEGOTIATION",  

  "expiresIn": 300,  

  "browsingAuthVerified": true,  

  "browsingKeyId": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/negotiate' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "agentId": "string",  
  "requireBrowsingAuth": true,  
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
  }  
}'  

```
```
{
  "agentId": "string",
  "requireBrowsingAuth": true,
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
  }
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/negotiate

```
```

{  

  "agentId": "string",  

  "requireBrowsingAuth": true,  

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

  }  

}  

```
```

{  

  "sessionId": "sess_0f2f9565-ba19-479f-af8a-43cb9f53e44c",  

  "invoiceHash": "e53d7b6af2c008d2fbec41e8ef8ddfac1fcaf3daa41a1c687369d5de7991a627",  

  "status": "PARAMETER_NEGOTIATION",  

  "expiresIn": 300,  

  "browsingAuthVerified": true,  

  "browsingKeyId": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/negotiate' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "agentId": "string",  
  "requireBrowsingAuth": true,  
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
  }  
}'  

```
```
{
  "agentId": "string",
  "requireBrowsingAuth": true,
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
  }
}

```