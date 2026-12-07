---
title: Record a full or partial refund in the gateway ledger
summary: ' Payment Agent  Payment Agent API  Record a full or partial refund in the
  gateway ledger'
tags:
- https-ixopay-payment-agent-host-refund
- request-https-documentation-ixopay-com-modules-api-payment-agent-execute-full-partial-refund-against-settled-transaction-request-direct-link-request
- header-parameters
- bodyrequired
- api
- json
- webhook
- tokenex
- ixopay
- refund
source_url: https://documentation.ixopay.com/modules/api/payment-agent/execute-full-or-partial-refund-against-a-settled-transaction
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Payment Agent
  * Payment Agent API
  * [Payments](https://documentation.ixopay.com/modules/api/payment-agent/payments)
  * Record a full or partial refund in the gateway ledger

# Record a full or partial refund in the gateway ledger
```
POST 
## https://ixopay-payment-agent-host/v1/refund

```Record a full or partial refund in the gateway ledger
## Request[​](https://documentation.ixopay.com/modules/api/payment-agent/execute-full-or-partial-refund-against-a-settled-transaction#request "Direct link to request")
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
**originalTransactionId** stringrequired
**merchantId** stringrequired
**amountCents** integerrequired
**currency** stringrequired
**reason** string
**webhookUrl** string
**webhookSecret** string
Optional secret that signs the refund.settled webhook delivery for this request
```

{  

  "originalTransactionId": "string",  

  "merchantId": "string",  

  "amountCents": 0,  

  "currency": "string",  

  "reason": "string",  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```## Responses[​](https://documentation.ixopay.com/modules/api/payment-agent/execute-full-or-partial-refund-against-a-settled-transaction#responses "Direct link to Responses")
  * 200
  * 400
  * 401
  * 404
  * 503

Gateway refund record created. Reconcile with the processor before confirming a credit to the customer.
**Response Headers**
**tx-refid**
Request reference echoed in the response (`ReferenceNumber` in `/v1/*` JSON bodies).

  * Schema
  * Example (auto)

**Schema**
**success** boolean
**refundId** string
**Example:**`ref_1792676266614_ebf71a`
**originalTransactionId** string
**amountRefundedCents** integer
**totalRefundedCents** integer
**remainingRefundableCents** integer
**currency** string
**status** string
**Possible values:** [`REFUND_SETTLED`, `PARTIAL_REFUND_SETTLED`, `REFUND_REJECTED`]
**timestamp** string
**authorizationCode** string
**Example:**`REF_AUTH_0BF9F8E1`
**error** string
Present when success is false
**errorCode** string
Present when success is false
**ReferenceNumber** string
**Example:**`202611252205001234567`
```

{  

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```INVALID_REFUND_PARAMETERS, MERCHANT_ID_MISMATCH, CURRENCY_MISMATCH, or REFUND_AMOUNT_EXCEEDS_ORIGINAL_TRANSACTION
  * application/json
```

{  

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```UNAUTHORIZED_API_KEY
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

```ORIGINAL_TRANSACTION_NOT_FOUND
  * application/json
```

{  

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/refund' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "originalTransactionId": "string",  
  "merchantId": "string",  
  "amountCents": 0,  
  "currency": "string",  
  "reason": "string",  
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
Body required
```
{
  "originalTransactionId": "string",
  "merchantId": "string",
  "amountCents": 0,
  "currency": "string",
  "reason": "string",
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/refund

```
```

{  

  "originalTransactionId": "string",  

  "merchantId": "string",  

  "amountCents": 0,  

  "currency": "string",  

  "reason": "string",  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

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

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/refund' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "originalTransactionId": "string",  
  "merchantId": "string",  
  "amountCents": 0,  
  "currency": "string",  
  "reason": "string",  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "originalTransactionId": "string",
  "merchantId": "string",
  "amountCents": 0,
  "currency": "string",
  "reason": "string",
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/refund

```
```

{  

  "originalTransactionId": "string",  

  "merchantId": "string",  

  "amountCents": 0,  

  "currency": "string",  

  "reason": "string",  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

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

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/refund' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "originalTransactionId": "string",  
  "merchantId": "string",  
  "amountCents": 0,  
  "currency": "string",  
  "reason": "string",  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "originalTransactionId": "string",
  "merchantId": "string",
  "amountCents": 0,
  "currency": "string",
  "reason": "string",
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/refund

```
```

{  

  "originalTransactionId": "string",  

  "merchantId": "string",  

  "amountCents": 0,  

  "currency": "string",  

  "reason": "string",  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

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

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/refund' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "originalTransactionId": "string",  
  "merchantId": "string",  
  "amountCents": 0,  
  "currency": "string",  
  "reason": "string",  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "originalTransactionId": "string",
  "merchantId": "string",
  "amountCents": 0,
  "currency": "string",
  "reason": "string",
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/refund

```
```

{  

  "originalTransactionId": "string",  

  "merchantId": "string",  

  "amountCents": 0,  

  "currency": "string",  

  "reason": "string",  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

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

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/refund' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "originalTransactionId": "string",  
  "merchantId": "string",  
  "amountCents": 0,  
  "currency": "string",  
  "reason": "string",  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "originalTransactionId": "string",
  "merchantId": "string",
  "amountCents": 0,
  "currency": "string",
  "reason": "string",
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/refund

```
```

{  

  "originalTransactionId": "string",  

  "merchantId": "string",  

  "amountCents": 0,  

  "currency": "string",  

  "reason": "string",  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

  "ReferenceNumber": "202611252205001234567"  

}  

```
```

{  

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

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

  "success": true,  

  "refundId": "ref_1792676266614_ebf71a",  

  "originalTransactionId": "string",  

  "amountRefundedCents": 0,  

  "totalRefundedCents": 0,  

  "remainingRefundableCents": 0,  

  "currency": "string",  

  "status": "REFUND_SETTLED",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "authorizationCode": "REF_AUTH_0BF9F8E1",  

  "error": "string",  

  "errorCode": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/refund' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "originalTransactionId": "string",  
  "merchantId": "string",  
  "amountCents": 0,  
  "currency": "string",  
  "reason": "string",  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "originalTransactionId": "string",
  "merchantId": "string",
  "amountCents": 0,
  "currency": "string",
  "reason": "string",
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```