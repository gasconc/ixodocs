---
title: Split-mandate submission (preview)
summary: ' Payment Agent  Payment Agent API  Split-mandate submission preview'
tags:
- https-ixopay-payment-agent-host-transact-split
- request-https-documentation-ixopay-com-modules-api-payment-agent-split-mandate-submission-preview-request-direct-link-request
- header-parameters
- bodyrequired
- api
- json
- tokenex
- ixopay
- authorization
- gateway
source_url: https://documentation.ixopay.com/modules/api/payment-agent/split-mandate-submission-preview
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Payment Agent
  * Payment Agent API
  * [Payments](https://documentation.ixopay.com/modules/api/payment-agent/payments)
  * Split-mandate submission (preview)

# Split-mandate submission (preview)
```
POST 
## https://ixopay-payment-agent-host/v1/transact/split

```Split-mandate submission (preview)
## Request[​](https://documentation.ixopay.com/modules/api/payment-agent/split-mandate-submission-preview#request "Direct link to request")
### Header Parameters
**tx-refid** string
Optional client request reference. If omitted, the gateway generates a 21-digit reference.
**Example:**`202611252205001234567`
**tx-tokenex-id** string
Provisioned tenant ID for this environment. Required when tenant headers are enforced.

  * application/json

  * Body
  * Example (auto)

### Body**required**
**l3aToken** stringrequired
**l3bToken** stringrequired
**cartParams** objectrequired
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
**mandateInvoiceHash** string
```

{  

  "l3aToken": "string",  

  "l3bToken": "string",  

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

  "mandateInvoiceHash": "string"  

}  

```## Responses[​](https://documentation.ixopay.com/modules/api/payment-agent/split-mandate-submission-preview#responses "Direct link to Responses")
  * 200
  * 400
  * 401
  * 503

Accepted
**Response Headers**
**tx-refid**
Request reference echoed in the response (`ReferenceNumber` in `/v1/*` JSON bodies).

  * Schema
  * Example (auto)

**Schema**
**status** string
**Example:**`SUCCESS`
**protocol** string
**Example:**`AP4M_SPLIT`
**l3aStatus** string
**Example:**`VERIFIED`
**l3bStatus** string
**Example:**`VERIFIED`
**mandateHashMatch** boolean
**invoiceHash** string
**transactionId** string
**ReferenceNumber** string
```

{  

  "status": "SUCCESS",  

  "protocol": "AP4M_SPLIT",  

  "l3aStatus": "VERIFIED",  

  "l3bStatus": "VERIFIED",  

  "mandateHashMatch": true,  

  "invoiceHash": "string",  

  "transactionId": "string",  

  "ReferenceNumber": "string"  

}  

```INVALID_SPLIT_MANDATE_PAYLOAD or INVALID_CART_STRUCTURE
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

```UNAUTHORIZED_API_KEY, INVALID_SIGNATURE or INVOICE_HASH_MISMATCH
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
curl -L 'https://ixopay-payment-agent-host/v1/transact/split' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "l3aToken": "string",  
  "l3bToken": "string",  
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
  "mandateInvoiceHash": "string"  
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
Body required
```
{
  "l3aToken": "string",
  "l3bToken": "string",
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
  "mandateInvoiceHash": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/transact/split

```
```

{  

  "l3aToken": "string",  

  "l3bToken": "string",  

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

  "mandateInvoiceHash": "string"  

}  

```
```

{  

  "status": "SUCCESS",  

  "protocol": "AP4M_SPLIT",  

  "l3aStatus": "VERIFIED",  

  "l3bStatus": "VERIFIED",  

  "mandateHashMatch": true,  

  "invoiceHash": "string",  

  "transactionId": "string",  

  "ReferenceNumber": "string"  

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
curl -L 'https://ixopay-payment-agent-host/v1/transact/split' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "l3aToken": "string",  
  "l3bToken": "string",  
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
  "mandateInvoiceHash": "string"  
}'  

```
```
{
  "l3aToken": "string",
  "l3bToken": "string",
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
  "mandateInvoiceHash": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/transact/split

```
```

{  

  "l3aToken": "string",  

  "l3bToken": "string",  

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

  "mandateInvoiceHash": "string"  

}  

```
```

{  

  "status": "SUCCESS",  

  "protocol": "AP4M_SPLIT",  

  "l3aStatus": "VERIFIED",  

  "l3bStatus": "VERIFIED",  

  "mandateHashMatch": true,  

  "invoiceHash": "string",  

  "transactionId": "string",  

  "ReferenceNumber": "string"  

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
curl -L 'https://ixopay-payment-agent-host/v1/transact/split' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "l3aToken": "string",  
  "l3bToken": "string",  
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
  "mandateInvoiceHash": "string"  
}'  

```
```
{
  "l3aToken": "string",
  "l3bToken": "string",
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
  "mandateInvoiceHash": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/transact/split

```
```

{  

  "l3aToken": "string",  

  "l3bToken": "string",  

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

  "mandateInvoiceHash": "string"  

}  

```
```

{  

  "status": "SUCCESS",  

  "protocol": "AP4M_SPLIT",  

  "l3aStatus": "VERIFIED",  

  "l3bStatus": "VERIFIED",  

  "mandateHashMatch": true,  

  "invoiceHash": "string",  

  "transactionId": "string",  

  "ReferenceNumber": "string"  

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
curl -L 'https://ixopay-payment-agent-host/v1/transact/split' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "l3aToken": "string",  
  "l3bToken": "string",  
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
  "mandateInvoiceHash": "string"  
}'  

```
```
{
  "l3aToken": "string",
  "l3bToken": "string",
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
  "mandateInvoiceHash": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/transact/split

```
```

{  

  "l3aToken": "string",  

  "l3bToken": "string",  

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

  "mandateInvoiceHash": "string"  

}  

```
```

{  

  "status": "SUCCESS",  

  "protocol": "AP4M_SPLIT",  

  "l3aStatus": "VERIFIED",  

  "l3bStatus": "VERIFIED",  

  "mandateHashMatch": true,  

  "invoiceHash": "string",  

  "transactionId": "string",  

  "ReferenceNumber": "string"  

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
curl -L 'https://ixopay-payment-agent-host/v1/transact/split' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "l3aToken": "string",  
  "l3bToken": "string",  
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
  "mandateInvoiceHash": "string"  
}'  

```
```
{
  "l3aToken": "string",
  "l3bToken": "string",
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
  "mandateInvoiceHash": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/transact/split

```
```

{  

  "l3aToken": "string",  

  "l3bToken": "string",  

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

  "mandateInvoiceHash": "string"  

}  

```
```

{  

  "status": "SUCCESS",  

  "protocol": "AP4M_SPLIT",  

  "l3aStatus": "VERIFIED",  

  "l3bStatus": "VERIFIED",  

  "mandateHashMatch": true,  

  "invoiceHash": "string",  

  "transactionId": "string",  

  "ReferenceNumber": "string"  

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
curl -L 'https://ixopay-payment-agent-host/v1/transact/split' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "l3aToken": "string",  
  "l3bToken": "string",  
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
  "mandateInvoiceHash": "string"  
}'  

```
```
{
  "l3aToken": "string",
  "l3bToken": "string",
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
  "mandateInvoiceHash": "string"
}

```