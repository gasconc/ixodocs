---
title: Complete a hosted-iFrame (UT) checkout
summary: ' Payment Agent  Payment Agent API  Complete a hosted-iFrame UT checkout'
tags:
- https-ixopay-payment-agent-host-checkout-complete
- request-https-documentation-ixopay-com-modules-api-payment-agent-complete-hosted-frame-checkout-request-direct-link-request
- header-parameters
- bodyrequired
- api
- json
- webhook
- pci
- tokenex
- ixopay
source_url: https://documentation.ixopay.com/modules/api/payment-agent/complete-a-hosted-i-frame-ut-checkout
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Payment Agent
  * Payment Agent API
  * [Payments](https://documentation.ixopay.com/modules/api/payment-agent/payments)
  * Complete a hosted-iFrame (UT) checkout

# Complete a hosted-iFrame (UT) checkout
```
POST 
## https://ixopay-payment-agent-host/v1/checkout/complete

```The token is not re-validated with TokenEx by this endpoint. Validate the iFrame `tokenHMAC` on your server before calling it.
## Request[​](https://documentation.ixopay.com/modules/api/payment-agent/complete-a-hosted-i-frame-ut-checkout#request "Direct link to request")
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
**uttToken** stringrequired
TokenEx token returned by the iFrame
**sessionId** stringrequired
Pre-negotiated sessionId from /v1/negotiate
**invoiceHash** string
Send the invoice hash stored with the original cart lock.
**merchantId** string
Optional. Checked against the negotiated cart when present
**amount** integer
Optional. Checked against the negotiated cart when present
**currency** string
Optional. Checked against the negotiated cart when present
**protocol** string
AP4M or TOKENEX_DIRECT. Send TOKENEX_DIRECT for hosted-iFrame payments.
**webhookUrl** string
Optional receiver for the signed payment.settled webhook
**webhookSecret** string
Optional secret that signs the webhook delivery for this request
```

{  

  "uttToken": "string",  

  "sessionId": "string",  

  "invoiceHash": "string",  

  "merchantId": "string",  

  "amount": 0,  

  "currency": "string",  

  "protocol": "string",  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```## Responses[​](https://documentation.ixopay.com/modules/api/payment-agent/complete-a-hosted-i-frame-ut-checkout#responses "Direct link to Responses")
  * 200
  * 400
  * 401
  * 409
  * 503

Gateway handover recorded. Confirm the processor outcome before fulfillment.
**Response Headers**
**tx-refid**
Request reference echoed in the response (`ReferenceNumber` in `/v1/*` JSON bodies).

  * Schema
  * Example (auto)

**Schema**
**status** string
**Example:**`SETTLEMENT_COMPLETE`
**statusCode** integer
**sessionId** string
**transactionId** string
**settlementRail** string
**tokenExUttReference** string
**authCode** string
**pciScope** string
Gateway label. Confirm your applicable PCI scope separately.
**Example:**`SAQ_A_LEVEL_1_ISOLATED`
**invoiceHashMatch** boolean
**zeroPanScrubbed** boolean
Fixed value
**ReferenceNumber** string
```

{  

  "status": "SETTLEMENT_COMPLETE",  

  "statusCode": 0,  

  "sessionId": "string",  

  "transactionId": "string",  

  "settlementRail": "string",  

  "tokenExUttReference": "string",  

  "authCode": "string",  

  "pciScope": "SAQ_A_LEVEL_1_ISOLATED",  

  "invoiceHashMatch": true,  

  "zeroPanScrubbed": true,  

  "ReferenceNumber": "string"  

}  

```MISSING_UTT_TOKEN or MISSING_SESSION_ID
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

```UNAUTHORIZED_API_KEY, SESSION_EXPIRED_OR_NOT_FOUND or INVOICE_HASH_MISMATCH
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

```INVALID_STATE_TRANSITION (session or UT token already settled)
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
curl -L 'https://ixopay-payment-agent-host/v1/checkout/complete' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "uttToken": "string",  
  "sessionId": "string",  
  "invoiceHash": "string",  
  "merchantId": "string",  
  "amount": 0,  
  "currency": "string",  
  "protocol": "string",  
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
  "uttToken": "string",
  "sessionId": "string",
  "invoiceHash": "string",
  "merchantId": "string",
  "amount": 0,
  "currency": "string",
  "protocol": "string",
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/checkout/complete

```
```

{  

  "uttToken": "string",  

  "sessionId": "string",  

  "invoiceHash": "string",  

  "merchantId": "string",  

  "amount": 0,  

  "currency": "string",  

  "protocol": "string",  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "status": "SETTLEMENT_COMPLETE",  

  "statusCode": 0,  

  "sessionId": "string",  

  "transactionId": "string",  

  "settlementRail": "string",  

  "tokenExUttReference": "string",  

  "authCode": "string",  

  "pciScope": "SAQ_A_LEVEL_1_ISOLATED",  

  "invoiceHashMatch": true,  

  "zeroPanScrubbed": true,  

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
curl -L 'https://ixopay-payment-agent-host/v1/checkout/complete' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "uttToken": "string",  
  "sessionId": "string",  
  "invoiceHash": "string",  
  "merchantId": "string",  
  "amount": 0,  
  "currency": "string",  
  "protocol": "string",  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "uttToken": "string",
  "sessionId": "string",
  "invoiceHash": "string",
  "merchantId": "string",
  "amount": 0,
  "currency": "string",
  "protocol": "string",
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/checkout/complete

```
```

{  

  "uttToken": "string",  

  "sessionId": "string",  

  "invoiceHash": "string",  

  "merchantId": "string",  

  "amount": 0,  

  "currency": "string",  

  "protocol": "string",  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "status": "SETTLEMENT_COMPLETE",  

  "statusCode": 0,  

  "sessionId": "string",  

  "transactionId": "string",  

  "settlementRail": "string",  

  "tokenExUttReference": "string",  

  "authCode": "string",  

  "pciScope": "SAQ_A_LEVEL_1_ISOLATED",  

  "invoiceHashMatch": true,  

  "zeroPanScrubbed": true,  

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
curl -L 'https://ixopay-payment-agent-host/v1/checkout/complete' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "uttToken": "string",  
  "sessionId": "string",  
  "invoiceHash": "string",  
  "merchantId": "string",  
  "amount": 0,  
  "currency": "string",  
  "protocol": "string",  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "uttToken": "string",
  "sessionId": "string",
  "invoiceHash": "string",
  "merchantId": "string",
  "amount": 0,
  "currency": "string",
  "protocol": "string",
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/checkout/complete

```
```

{  

  "uttToken": "string",  

  "sessionId": "string",  

  "invoiceHash": "string",  

  "merchantId": "string",  

  "amount": 0,  

  "currency": "string",  

  "protocol": "string",  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "status": "SETTLEMENT_COMPLETE",  

  "statusCode": 0,  

  "sessionId": "string",  

  "transactionId": "string",  

  "settlementRail": "string",  

  "tokenExUttReference": "string",  

  "authCode": "string",  

  "pciScope": "SAQ_A_LEVEL_1_ISOLATED",  

  "invoiceHashMatch": true,  

  "zeroPanScrubbed": true,  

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
curl -L 'https://ixopay-payment-agent-host/v1/checkout/complete' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "uttToken": "string",  
  "sessionId": "string",  
  "invoiceHash": "string",  
  "merchantId": "string",  
  "amount": 0,  
  "currency": "string",  
  "protocol": "string",  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "uttToken": "string",
  "sessionId": "string",
  "invoiceHash": "string",
  "merchantId": "string",
  "amount": 0,
  "currency": "string",
  "protocol": "string",
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/checkout/complete

```
```

{  

  "uttToken": "string",  

  "sessionId": "string",  

  "invoiceHash": "string",  

  "merchantId": "string",  

  "amount": 0,  

  "currency": "string",  

  "protocol": "string",  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "status": "SETTLEMENT_COMPLETE",  

  "statusCode": 0,  

  "sessionId": "string",  

  "transactionId": "string",  

  "settlementRail": "string",  

  "tokenExUttReference": "string",  

  "authCode": "string",  

  "pciScope": "SAQ_A_LEVEL_1_ISOLATED",  

  "invoiceHashMatch": true,  

  "zeroPanScrubbed": true,  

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
curl -L 'https://ixopay-payment-agent-host/v1/checkout/complete' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "uttToken": "string",  
  "sessionId": "string",  
  "invoiceHash": "string",  
  "merchantId": "string",  
  "amount": 0,  
  "currency": "string",  
  "protocol": "string",  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "uttToken": "string",
  "sessionId": "string",
  "invoiceHash": "string",
  "merchantId": "string",
  "amount": 0,
  "currency": "string",
  "protocol": "string",
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```
```
POST 
## https://ixopay-payment-agent-host/v1/checkout/complete

```
```

{  

  "uttToken": "string",  

  "sessionId": "string",  

  "invoiceHash": "string",  

  "merchantId": "string",  

  "amount": 0,  

  "currency": "string",  

  "protocol": "string",  

  "webhookUrl": "string",  

  "webhookSecret": "string"  

}  

```
```

{  

  "status": "SETTLEMENT_COMPLETE",  

  "statusCode": 0,  

  "sessionId": "string",  

  "transactionId": "string",  

  "settlementRail": "string",  

  "tokenExUttReference": "string",  

  "authCode": "string",  

  "pciScope": "SAQ_A_LEVEL_1_ISOLATED",  

  "invoiceHashMatch": true,  

  "zeroPanScrubbed": true,  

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
curl -L 'https://ixopay-payment-agent-host/v1/checkout/complete' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>' \  
-d '{  
  "uttToken": "string",  
  "sessionId": "string",  
  "invoiceHash": "string",  
  "merchantId": "string",  
  "amount": 0,  
  "currency": "string",  
  "protocol": "string",  
  "webhookUrl": "string",  
  "webhookSecret": "string"  
}'  

```
```
{
  "uttToken": "string",
  "sessionId": "string",
  "invoiceHash": "string",
  "merchantId": "string",
  "amount": 0,
  "currency": "string",
  "protocol": "string",
  "webhookUrl": "string",
  "webhookSecret": "string"
}

```