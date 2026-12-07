---
title: Discovery manifest
summary: ' Payment Agent  Payment Agent API  Discovery manifest'
tags:
- https-ixopay-payment-agent-host-well-known-payments-json
- request-https-documentation-ixopay-com-modules-api-payment-agent-discovery-manifest-request-direct-link-request
- query-parameters
- header-parameters
- responses-https-documentation-ixopay-com-modules-api-payment-agent-discovery-manifest-responses-direct-link-responses
- api
- json
- ixopay
- gateway
source_url: https://documentation.ixopay.com/modules/api/payment-agent/discovery-manifest
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Payment Agent
  * Payment Agent API
  * [Discovery](https://documentation.ixopay.com/modules/api/payment-agent/discovery)
  * Discovery manifest

# Discovery manifest
```
GET 
## https://ixopay-payment-agent-host/.well-known/ai-payments.json

```Use both Visa TAP signature headers for authenticated discovery. An environment can require a browsing signature.
## Request[​](https://documentation.ixopay.com/modules/api/payment-agent/discovery-manifest#request "Direct link to request")
### Query Parameters
**requireBrowsingAuth** boolean

### Header Parameters
**Signature-Input** string
Visa TAP browsing signature parameters with the agent-browser-auth tag.
**Signature** string

## Responses[​](https://documentation.ixopay.com/modules/api/payment-agent/discovery-manifest#responses "Direct link to Responses")
  * 200
  * 401

Capability manifest
  * application/json

  * Schema
  * Example (auto)

**Schema**
**version** string
**gateway** string
**supportedProtocols** string[]
**endpoints** object
**jwks** string
**negotiate** string
**transact** string
**discovery** string
**security** object
**ppcbRequired** boolean
**jcsHashing** string
**supportedAlgorithms** string[]
**browsingAuthVerified** boolean
**browsingKeyId** string
**visaTapCapabilities** object
**supportedAuthTags** string[]
**supportedCredentialModes** string[]
**supportedJweAlgorithms** string[]
**consumerRecognitionSupported** boolean
**adapters** object[]
  * Array [
**protocol** string
**enabled** boolean
**version** string
**algorithms** string[]
  * ]
```

{  

  "version": "string",  

  "gateway": "string",  

  "supportedProtocols": [  

    "string"  

  ],  

  "endpoints": {  

    "jwks": "string",  

    "negotiate": "string",  

    "transact": "string",  

    "discovery": "string"  

  },  

  "security": {  

    "ppcbRequired": true,  

    "jcsHashing": "string",  

    "supportedAlgorithms": [  

      "string"  

    ]  

  },  

  "browsingAuthVerified": true,  

  "browsingKeyId": "string",  

  "visaTapCapabilities": {  

    "supportedAuthTags": [  

      "string"  

    ],  

    "supportedCredentialModes": [  

      "string"  

    ],  

    "supportedJweAlgorithms": [  

      "string"  

    ],  

    "consumerRecognitionSupported": true  

  },  

  "adapters": [  

    {  

      "protocol": "string",  

      "enabled": true,  

      "version": "string",  

      "algorithms": [  

        "string"  

      ]  

    }  

  ]  

}  

```Browsing signature required or verification failed.
  * curl
  * python
  * go
  * nodejs
  * php
  * java

  * CURL
```
curl -L 'https://ixopay-payment-agent-host/.well-known/ai-payments.json' \  
-H 'Accept: application/json'  

```RequestCollapse all
Base URL
Edit
Parameters
Show optional parameters
requireBrowsingAuth — query--- true false
Signature-Input — header
Signature — header
```
GET 
## https://ixopay-payment-agent-host/.well-known/ai-payments.json

```
```

{  

  "version": "string",  

  "gateway": "string",  

  "supportedProtocols": [  

    "string"  

  ],  

  "endpoints": {  

    "jwks": "string",  

    "negotiate": "string",  

    "transact": "string",  

    "discovery": "string"  

  },  

  "security": {  

    "ppcbRequired": true,  

    "jcsHashing": "string",  

    "supportedAlgorithms": [  

      "string"  

    ]  

  },  

  "browsingAuthVerified": true,  

  "browsingKeyId": "string",  

  "visaTapCapabilities": {  

    "supportedAuthTags": [  

      "string"  

    ],  

    "supportedCredentialModes": [  

      "string"  

    ],  

    "supportedJweAlgorithms": [  

      "string"  

    ],  

    "consumerRecognitionSupported": true  

  },  

  "adapters": [  

    {  

      "protocol": "string",  

      "enabled": true,  

      "version": "string",  

      "algorithms": [  

        "string"  

      ]  

    }  

  ]  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/.well-known/ai-payments.json' \  
-H 'Accept: application/json'  

```
```
GET 
## https://ixopay-payment-agent-host/.well-known/ai-payments.json

```
```

{  

  "version": "string",  

  "gateway": "string",  

  "supportedProtocols": [  

    "string"  

  ],  

  "endpoints": {  

    "jwks": "string",  

    "negotiate": "string",  

    "transact": "string",  

    "discovery": "string"  

  },  

  "security": {  

    "ppcbRequired": true,  

    "jcsHashing": "string",  

    "supportedAlgorithms": [  

      "string"  

    ]  

  },  

  "browsingAuthVerified": true,  

  "browsingKeyId": "string",  

  "visaTapCapabilities": {  

    "supportedAuthTags": [  

      "string"  

    ],  

    "supportedCredentialModes": [  

      "string"  

    ],  

    "supportedJweAlgorithms": [  

      "string"  

    ],  

    "consumerRecognitionSupported": true  

  },  

  "adapters": [  

    {  

      "protocol": "string",  

      "enabled": true,  

      "version": "string",  

      "algorithms": [  

        "string"  

      ]  

    }  

  ]  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/.well-known/ai-payments.json' \  
-H 'Accept: application/json'  

```RequestCollapse all
Base URL
Edit
Parameters
Show optional parameters
requireBrowsingAuth — query--- true false
Signature-Input — header
Signature — header
  * Payment Agent
  * Payment Agent API
  * [Discovery](https://documentation.ixopay.com/modules/api/payment-agent/discovery)
  * Discovery manifest
```
GET 
## https://ixopay-payment-agent-host/.well-known/ai-payments.json

```
```

{  

  "version": "string",  

  "gateway": "string",  

  "supportedProtocols": [  

    "string"  

  ],  

  "endpoints": {  

    "jwks": "string",  

    "negotiate": "string",  

    "transact": "string",  

    "discovery": "string"  

  },  

  "security": {  

    "ppcbRequired": true,  

    "jcsHashing": "string",  

    "supportedAlgorithms": [  

      "string"  

    ]  

  },  

  "browsingAuthVerified": true,  

  "browsingKeyId": "string",  

  "visaTapCapabilities": {  

    "supportedAuthTags": [  

      "string"  

    ],  

    "supportedCredentialModes": [  

      "string"  

    ],  

    "supportedJweAlgorithms": [  

      "string"  

    ],  

    "consumerRecognitionSupported": true  

  },  

  "adapters": [  

    {  

      "protocol": "string",  

      "enabled": true,  

      "version": "string",  

      "algorithms": [  

        "string"  

      ]  

    }  

  ]  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/.well-known/ai-payments.json' \  
-H 'Accept: application/json'  

```
```
GET 
## https://ixopay-payment-agent-host/.well-known/ai-payments.json

```
```

{  

  "version": "string",  

  "gateway": "string",  

  "supportedProtocols": [  

    "string"  

  ],  

  "endpoints": {  

    "jwks": "string",  

    "negotiate": "string",  

    "transact": "string",  

    "discovery": "string"  

  },  

  "security": {  

    "ppcbRequired": true,  

    "jcsHashing": "string",  

    "supportedAlgorithms": [  

      "string"  

    ]  

  },  

  "browsingAuthVerified": true,  

  "browsingKeyId": "string",  

  "visaTapCapabilities": {  

    "supportedAuthTags": [  

      "string"  

    ],  

    "supportedCredentialModes": [  

      "string"  

    ],  

    "supportedJweAlgorithms": [  

      "string"  

    ],  

    "consumerRecognitionSupported": true  

  },  

  "adapters": [  

    {  

      "protocol": "string",  

      "enabled": true,  

      "version": "string",  

      "algorithms": [  

        "string"  

      ]  

    }  

  ]  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/.well-known/ai-payments.json' \  
-H 'Accept: application/json'  

```
```
GET 
## https://ixopay-payment-agent-host/.well-known/ai-payments.json

```
```

{  

  "version": "string",  

  "gateway": "string",  

  "supportedProtocols": [  

    "string"  

  ],  

  "endpoints": {  

    "jwks": "string",  

    "negotiate": "string",  

    "transact": "string",  

    "discovery": "string"  

  },  

  "security": {  

    "ppcbRequired": true,  

    "jcsHashing": "string",  

    "supportedAlgorithms": [  

      "string"  

    ]  

  },  

  "browsingAuthVerified": true,  

  "browsingKeyId": "string",  

  "visaTapCapabilities": {  

    "supportedAuthTags": [  

      "string"  

    ],  

    "supportedCredentialModes": [  

      "string"  

    ],  

    "supportedJweAlgorithms": [  

      "string"  

    ],  

    "consumerRecognitionSupported": true  

  },  

  "adapters": [  

    {  

      "protocol": "string",  

      "enabled": true,  

      "version": "string",  

      "algorithms": [  

        "string"  

      ]  

    }  

  ]  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/.well-known/ai-payments.json' \  
-H 'Accept: application/json'  

```RequestCollapse all
Base URL
Edit
Parameters
Show optional parameters
requireBrowsingAuth — query--- true false
Signature-Input — header
Signature — header