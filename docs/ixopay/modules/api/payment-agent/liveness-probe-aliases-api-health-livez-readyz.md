---
title: Readiness probe with database health check (aliases /api/health, /readyz)
summary: ' Payment Agent  Payment Agent API  Readiness probe with database health
  check aliases /api/health, /readyz'
tags:
- https-ixopay-payment-agent-host-health
- responses-https-documentation-ixopay-com-modules-api-payment-agent-liveness-probe-aliases-api-health-livez-readyz-responses-direct-link-responses
- api
- json
- ixopay
source_url: https://documentation.ixopay.com/modules/api/payment-agent/liveness-probe-aliases-api-health-livez-readyz
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Payment Agent
  * Payment Agent API
  * [Discovery](https://documentation.ixopay.com/modules/api/payment-agent/discovery)
  * Readiness probe with database health check (aliases /api/health, /readyz)

# Readiness probe with database health check (aliases /api/health, /readyz)
```
GET 
## https://ixopay-payment-agent-host/health

```Readiness probe with database health check (aliases /api/health, /readyz)
## Responses[​](https://documentation.ixopay.com/modules/api/payment-agent/liveness-probe-aliases-api-health-livez-readyz#responses "Direct link to Responses")
  * 200
  * 503

Healthy
**Response Headers**
**tx-refid**
Request reference echoed in the response (`ReferenceNumber` in `/v1/*` JSON bodies).

  * application/json

  * Schema
  * Example (auto)

**Schema**
**status** string
**Possible values:** [`HEALTHY`, `DEGRADED`]
**Example:**`HEALTHY`
**service** string
**Example:**`ixopay-payment-agent`
**version** string
**Example:**`0.2.0`
**buildSha** string
**slaTarget** string
**Example:**`<10ms core routing`
**database** object
**store** string
**Possible values:** [`in-memory`, `sql-server`]
**healthy** boolean
**latencyMs** number
**uptimeSeconds** integer
**timestamp** string
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "slaTarget": "<10ms core routing",  

  "database": {  

    "store": "in-memory",  

    "healthy": true,  

    "latencyMs": 0  

  },  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```Degraded (configured store unreachable)
**Response Headers**
**tx-refid**
Request reference echoed in the response (`ReferenceNumber` in `/v1/*` JSON bodies).
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "slaTarget": "<10ms core routing",  

  "database": {  

    "store": "in-memory",  

    "healthy": true,  

    "latencyMs": 0  

  },  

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
curl -L 'https://ixopay-payment-agent-host/health' \  
-H 'Accept: application/json'  

```RequestCollapse all
Base URL
Edit
```
GET 
## https://ixopay-payment-agent-host/health

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "slaTarget": "<10ms core routing",  

  "database": {  

    "store": "in-memory",  

    "healthy": true,  

    "latencyMs": 0  

  },  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "slaTarget": "<10ms core routing",  

  "database": {  

    "store": "in-memory",  

    "healthy": true,  

    "latencyMs": 0  

  },  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/health' \  
-H 'Accept: application/json'  

```
```
GET 
## https://ixopay-payment-agent-host/health

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "slaTarget": "<10ms core routing",  

  "database": {  

    "store": "in-memory",  

    "healthy": true,  

    "latencyMs": 0  

  },  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "slaTarget": "<10ms core routing",  

  "database": {  

    "store": "in-memory",  

    "healthy": true,  

    "latencyMs": 0  

  },  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/health' \  
-H 'Accept: application/json'  

```RequestCollapse all
Base URL
Edit
  * Payment Agent
  * Payment Agent API
  * [Discovery](https://documentation.ixopay.com/modules/api/payment-agent/discovery)
  * Readiness probe with database health check (aliases /api/health, /readyz)
```
GET 
## https://ixopay-payment-agent-host/health

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "slaTarget": "<10ms core routing",  

  "database": {  

    "store": "in-memory",  

    "healthy": true,  

    "latencyMs": 0  

  },  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "slaTarget": "<10ms core routing",  

  "database": {  

    "store": "in-memory",  

    "healthy": true,  

    "latencyMs": 0  

  },  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/health' \  
-H 'Accept: application/json'  

```
```
GET 
## https://ixopay-payment-agent-host/health

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "slaTarget": "<10ms core routing",  

  "database": {  

    "store": "in-memory",  

    "healthy": true,  

    "latencyMs": 0  

  },  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "slaTarget": "<10ms core routing",  

  "database": {  

    "store": "in-memory",  

    "healthy": true,  

    "latencyMs": 0  

  },  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/health' \  
-H 'Accept: application/json'  

```
```
GET 
## https://ixopay-payment-agent-host/health

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "slaTarget": "<10ms core routing",  

  "database": {  

    "store": "in-memory",  

    "healthy": true,  

    "latencyMs": 0  

  },  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```

{  

  "status": "HEALTHY",  

  "service": "ixopay-payment-agent",  

  "version": "0.2.0",  

  "buildSha": "string",  

  "slaTarget": "<10ms core routing",  

  "database": {  

    "store": "in-memory",  

    "healthy": true,  

    "latencyMs": 0  

  },  

  "uptimeSeconds": 0,  

  "timestamp": "2024-07-29T15:51:28.071Z"  

}  

```
```
curl -L 'https://ixopay-payment-agent-host/health' \  
-H 'Accept: application/json'  

```RequestCollapse all
Base URL
Edit