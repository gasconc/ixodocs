---
title: Process liveness probe without database ping (alias /livez)
summary: ' Payment Agent  Payment Agent API  Process liveness probe without database
  ping alias /livez'
tags:
- https-ixopay-payment-agent-host-health-live
- responses-https-documentation-ixopay-com-modules-api-payment-agent-process-liveness-probe-without-database-ping-alias-livez-responses-direct-link-responses
- api
- json
- ixopay
source_url: https://documentation.ixopay.com/modules/api/payment-agent/process-liveness-probe-without-database-ping-alias-livez
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Payment Agent
  * Payment Agent API
  * [Discovery](https://documentation.ixopay.com/modules/api/payment-agent/discovery)
  * Process liveness probe without database ping (alias /livez)

# Process liveness probe without database ping (alias /livez)
```
GET 
## https://ixopay-payment-agent-host/health/live

```Process liveness probe without database ping (alias /livez)
## Responses[​](https://documentation.ixopay.com/modules/api/payment-agent/process-liveness-probe-without-database-ping-alias-livez#responses "Direct link to Responses")
  * 200

Process alive
**Response Headers**
**tx-refid**
Request reference echoed in the response (`ReferenceNumber` in `/v1/*` JSON bodies).

  * application/json

  * Schema
  * Example (auto)

**Schema**
**status** string
**Example:**`HEALTHY`
**service** string
**Example:**`ixopay-payment-agent`
**version** string
**Example:**`0.2.0`
**buildSha** string
**uptimeSeconds** integer
**timestamp** string
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```  * curl
  * python
  * go
  * nodejs
  * php
  * java

  * CURL
```
curl -L 'https://ixopay-payment-agent-host/health/live' \  
-H 'Accept: application/json'  

```RequestCollapse all
Base URL
Edit
```
GET 
## https://ixopay-payment-agent-host/health/live

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/health/live' \  
-H 'Accept: application/json'  

```
```
GET 
## https://ixopay-payment-agent-host/health/live

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/health/live' \  
-H 'Accept: application/json'  

```RequestCollapse all
Base URL
Edit
  * Payment Agent
  * Payment Agent API
  * [Discovery](https://documentation.ixopay.com/modules/api/payment-agent/discovery)
  * Process liveness probe without database ping (alias /livez)
```
GET 
## https://ixopay-payment-agent-host/health/live

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/health/live' \  
-H 'Accept: application/json'  

```
```
GET 
## https://ixopay-payment-agent-host/health/live

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/health/live' \  
-H 'Accept: application/json'  

```
```
GET 
## https://ixopay-payment-agent-host/health/live

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/health/live' \  
-H 'Accept: application/json'  

```RequestCollapse all
Base URL
Edit