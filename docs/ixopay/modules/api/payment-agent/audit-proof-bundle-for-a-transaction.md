---
title: Audit proof bundle for a transaction
summary: ' Payment Agent  Payment Agent API  Audit proof bundle for a transaction'
tags:
- https-ixopay-payment-agent-host-audit-proof
- request-https-documentation-ixopay-com-modules-api-payment-agent-audit-proof-bundle-transaction-request-direct-link-request
- query-parameters
- header-parameters
- responses-https-documentation-ixopay-com-modules-api-payment-agent-audit-proof-bundle-transaction-responses-direct-link-responses
- api
- json
- hmac
- tokenex
- ixopay
source_url: https://documentation.ixopay.com/modules/api/payment-agent/audit-proof-bundle-for-a-transaction
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Payment Agent
  * Payment Agent API
  * [Audit](https://documentation.ixopay.com/modules/api/payment-agent/audit)
  * Audit proof bundle for a transaction

# Audit proof bundle for a transaction
```
GET 
## https://ixopay-payment-agent-host/v1/audit/proof

```Audit proof bundle for a transaction
## Request[​](https://documentation.ixopay.com/modules/api/payment-agent/audit-proof-bundle-for-a-transaction#request "Direct link to request")
### Query Parameters
**transactionId** string
Alias transaction_id

### Header Parameters
**tx-refid** string
Optional client request reference. If omitted, the gateway generates a 21-digit reference.
**Example:**`202611252205001234567`
**tx-tokenex-id** string
Provisioned tenant ID for this environment. Required when tenant headers are enforced.

## Responses[​](https://documentation.ixopay.com/modules/api/payment-agent/audit-proof-bundle-for-a-transaction#responses "Direct link to Responses")
  * 200
  * 400
  * 401
  * 404
  * 503

Gateway-generated transaction record. Retain original authorizations and processor records separately.
**Response Headers**
**tx-refid**
Request reference echoed in the response (`ReferenceNumber` in `/v1/*` JSON bodies).

  * application/json

  * Schema
  * Example (auto)

**Schema**
**status** string
**transactionId** string
**timestamp** string
**merchantId** string
**cartTotalCents** integer
**currency** string
**ppcbInvoiceHash** string
**nonRepudiationSignatures** object
HMAC values computed by the gateway over recorded transaction data.
**property name*** string
**vaultReference** string
**dpanLastFour** string
**proofDigest** string
**ReferenceNumber** string
```

{  

  "status": "string",  

  "transactionId": "string",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "merchantId": "string",  

  "cartTotalCents": 0,  

  "currency": "string",  

  "ppcbInvoiceHash": "string",  

  "nonRepudiationSignatures": {},  

  "vaultReference": "string",  

  "dpanLastFour": "string",  

  "proofDigest": "string",  

  "ReferenceNumber": "string"  

}  

```MISSING_TRANSACTION_ID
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

```UNAUTHORIZED_API_KEY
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

```TRANSACTION_NOT_FOUND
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
curl -L 'https://ixopay-payment-agent-host/v1/audit/proof' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>'  

```RequestCollapse all
Base URL
Edit
Auth
Security SchemegatewayKey gatewayBearer
gatewayKey
Parameters
Show optional parameters
transactionId — query
tx-refid — header
tx-tokenex-id — header
```
GET 
## https://ixopay-payment-agent-host/v1/audit/proof

```
```

{  

  "status": "string",  

  "transactionId": "string",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "merchantId": "string",  

  "cartTotalCents": 0,  

  "currency": "string",  

  "ppcbInvoiceHash": "string",  

  "nonRepudiationSignatures": {},  

  "vaultReference": "string",  

  "dpanLastFour": "string",  

  "proofDigest": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/audit/proof' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>'  

```
```
GET 
## https://ixopay-payment-agent-host/v1/audit/proof

```
```

{  

  "status": "string",  

  "transactionId": "string",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "merchantId": "string",  

  "cartTotalCents": 0,  

  "currency": "string",  

  "ppcbInvoiceHash": "string",  

  "nonRepudiationSignatures": {},  

  "vaultReference": "string",  

  "dpanLastFour": "string",  

  "proofDigest": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/audit/proof' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>'  

```RequestCollapse all
Base URL
Edit
Auth
Security SchemegatewayKey gatewayBearer
gatewayKey
Parameters
Show optional parameters
transactionId — query
tx-refid — header
tx-tokenex-id — header
  * Payment Agent
  * Payment Agent API
  * [Audit](https://documentation.ixopay.com/modules/api/payment-agent/audit)
  * Audit proof bundle for a transaction
```
GET 
## https://ixopay-payment-agent-host/v1/audit/proof

```
```

{  

  "status": "string",  

  "transactionId": "string",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "merchantId": "string",  

  "cartTotalCents": 0,  

  "currency": "string",  

  "ppcbInvoiceHash": "string",  

  "nonRepudiationSignatures": {},  

  "vaultReference": "string",  

  "dpanLastFour": "string",  

  "proofDigest": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/audit/proof' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>'  

```
```
GET 
## https://ixopay-payment-agent-host/v1/audit/proof

```
```

{  

  "status": "string",  

  "transactionId": "string",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "merchantId": "string",  

  "cartTotalCents": 0,  

  "currency": "string",  

  "ppcbInvoiceHash": "string",  

  "nonRepudiationSignatures": {},  

  "vaultReference": "string",  

  "dpanLastFour": "string",  

  "proofDigest": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/audit/proof' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>'  

```
```
GET 
## https://ixopay-payment-agent-host/v1/audit/proof

```
```

{  

  "status": "string",  

  "transactionId": "string",  

  "timestamp": "2024-07-29T15:51:28.071Z",  

  "merchantId": "string",  

  "cartTotalCents": 0,  

  "currency": "string",  

  "ppcbInvoiceHash": "string",  

  "nonRepudiationSignatures": {},  

  "vaultReference": "string",  

  "dpanLastFour": "string",  

  "proofDigest": "string",  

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
curl -L 'https://ixopay-payment-agent-host/v1/audit/proof' \  
-H 'Accept: application/json' \  
-H 'tx-refid: 202611252205001234567' \  
-H 'X-API-Key: <X-API-Key>'  

```RequestCollapse all
Base URL
Edit
Auth
Security SchemegatewayKey gatewayBearer
gatewayKey
Parameters
Show optional parameters
transactionId — query
tx-refid — header
tx-tokenex-id — header