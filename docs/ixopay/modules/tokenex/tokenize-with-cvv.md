---
title: Tokenize With CVV
summary: ' Mobile Solutions  Tokenize With CVV'
tags:
- endpoints-https-documentation-ixopay-com-modules-docs-tokenex-tokenize-cvv-endpoints-direct-link-endpoints
- api-parameters-https-documentation-ixopay-com-modules-docs-tokenex-tokenize-cvv-api-parameters-direct-link-api-parameters
- request-https-documentation-ixopay-com-modules-docs-tokenex-tokenize-cvv-request-direct-link-request
- api
- pci
- tokenex
- ixopay
- merchant
source_url: https://documentation.ixopay.com/modules/docs/tokenex/tokenize-with-cvv
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Mobile Solutions
  * Tokenize With CVV

# Tokenize With CVV
This endpoint allows you to simultaneously tokenize a data element and associate a CVV with its generated token.
### Endpoints[​](https://documentation.ixopay.com/modules/docs/tokenex/tokenize-with-cvv#endpoints "Direct link to Endpoints")  
| Environment  | URL  |  
| --- | --- |  
| Test  |   |  
### API Parameters[​](https://documentation.ixopay.com/modules/docs/tokenex/tokenize-with-cvv#api-parameters "Direct link to API Parameters")  
| Parameter  | Data Type  | Description  |  
| --- | --- | --- |  
| TokenExID  | string  | The merchant's TokenEx ID.  |  
| Timestamp  | string  | The timestamp (UTC) when the hash is generated, in `yyyyMMddHHmmss` format.  |  
| AuthenticationKey  | string  | The Authentication Key generated on the merchant's server.  |  
| Data  | string  | The data to be tokenized.  |  
| TokenScheme  | enum  | The Token Scheme to be used to tokenize the provided data. See [Universal Token Schemes](https://documentation.ixopay.com/modules/docs/tokenex/universal-token-schemes).  |  
| CVV  | string  | The CVV to be associated with the generated Token.  |  
| UseExtendedBIN  | bool  | Optional parameter: Allows for 8 digit BIN to be returned in the tokenize response (Only available for PCI token scheme). Defaults to false.  |  
### Request[​](https://documentation.ixopay.com/modules/docs/tokenex/tokenize-with-cvv#request "Direct link to Request")
```

{  

  "tokenexid": "YourTokenExID",  

  "timestamp": "20180109161437",  

  "authenticationKey": "3mHJFag1ICQiwRdSw1QY86WUvt3IDklswf6AA/q+wdU=",  

  "data": "5454545454545454",  

  "tokenScheme": "sixTOKENfour",  

  "cvv": "123",  

  "useExtendedBin": false  

}  

```### Response[​](https://documentation.ixopay.com/modules/docs/tokenex/tokenize-with-cvv#response "Direct link to Response")
  * Response
  * UseExtendedBIN:true
```

{  

  "Error": null,  

  "Success": true,  

  "ReferenceNumber": "18010916143712345678",  

  "Token": "545454587415454",  

  "TokenHMAC": "QiuCu0FZuu0SUn2gMtRYQSHjkd30LgSf4QMM3yH1Dp0="  

}  

```
```

{  

  "Error": null,  

  "Success": true,  

  "ReferenceNumber": "18010916143712345678",  

  "Token": "545454587415454",  

  "TokenHMAC": "QiuCu0FZuu0SUn2gMtRYQSHjkd30LgSf4QMM3yH1Dp0=",  

  "FirstEight": "54545454"  

}  

```
```

{  

  "tokenexid": "YourTokenExID",  

  "timestamp": "20180109161437",  

  "authenticationKey": "3mHJFag1ICQiwRdSw1QY86WUvt3IDklswf6AA/q+wdU=",  

  "data": "5454545454545454",  

  "tokenScheme": "sixTOKENfour",  

  "cvv": "123",  

  "useExtendedBin": false  

}  

```
```

{  

  "Error": null,  

  "Success": true,  

  "ReferenceNumber": "18010916143712345678",  

  "Token": "545454587415454",  

  "TokenHMAC": "QiuCu0FZuu0SUn2gMtRYQSHjkd30LgSf4QMM3yH1Dp0="  

}  

```
```

{  

  "Error": null,  

  "Success": true,  

  "ReferenceNumber": "18010916143712345678",  

  "Token": "545454587415454",  

  "TokenHMAC": "QiuCu0FZuu0SUn2gMtRYQSHjkd30LgSf4QMM3yH1Dp0=",  

  "FirstEight": "54545454"  

}  

```
```

{  

  "tokenexid": "YourTokenExID",  

  "timestamp": "20180109161437",  

  "authenticationKey": "3mHJFag1ICQiwRdSw1QY86WUvt3IDklswf6AA/q+wdU=",  

  "data": "5454545454545454",  

  "tokenScheme": "sixTOKENfour",  

  "cvv": "123",  

  "useExtendedBin": false  

}  

```
```

{  

  "Error": null,  

  "Success": true,  

  "ReferenceNumber": "18010916143712345678",  

  "Token": "545454587415454",  

  "TokenHMAC": "QiuCu0FZuu0SUn2gMtRYQSHjkd30LgSf4QMM3yH1Dp0="  

}  

```
```

{  

  "Error": null,  

  "Success": true,  

  "ReferenceNumber": "18010916143712345678",  

  "Token": "545454587415454",  

  "TokenHMAC": "QiuCu0FZuu0SUn2gMtRYQSHjkd30LgSf4QMM3yH1Dp0=",  

  "FirstEight": "54545454"  

}  

```
```

{  

  "tokenexid": "YourTokenExID",  

  "timestamp": "20180109161437",  

  "authenticationKey": "3mHJFag1ICQiwRdSw1QY86WUvt3IDklswf6AA/q+wdU=",  

  "data": "5454545454545454",  

  "tokenScheme": "sixTOKENfour",  

  "cvv": "123",  

  "useExtendedBin": false  

}  

```
```

{  

  "Error": null,  

  "Success": true,  

  "ReferenceNumber": "18010916143712345678",  

  "Token": "545454587415454",  

  "TokenHMAC": "QiuCu0FZuu0SUn2gMtRYQSHjkd30LgSf4QMM3yH1Dp0="  

}  

```
```

{  

  "Error": null,  

  "Success": true,  

  "ReferenceNumber": "18010916143712345678",  

  "Token": "545454587415454",  

  "TokenHMAC": "QiuCu0FZuu0SUn2gMtRYQSHjkd30LgSf4QMM3yH1Dp0=",  

  "FirstEight": "54545454"  

}  

```  * [Endpoints](https://documentation.ixopay.com/modules/docs/tokenex/tokenize-with-cvv#endpoints)
  * [API Parameters](https://documentation.ixopay.com/modules/docs/tokenex/tokenize-with-cvv#api-parameters)
  * [Request](https://documentation.ixopay.com/modules/docs/tokenex/tokenize-with-cvv#request)
  * [Response](https://documentation.ixopay.com/modules/docs/tokenex/tokenize-with-cvv#response)
```

{  

  "tokenexid": "YourTokenExID",  

  "timestamp": "20180109161437",  

  "authenticationKey": "3mHJFag1ICQiwRdSw1QY86WUvt3IDklswf6AA/q+wdU=",  

  "data": "5454545454545454",  

  "tokenScheme": "sixTOKENfour",  

  "cvv": "123",  

  "useExtendedBin": false  

}  

```
```

{  

  "Error": null,  

  "Success": true,  

  "ReferenceNumber": "18010916143712345678",  

  "Token": "545454587415454",  

  "TokenHMAC": "QiuCu0FZuu0SUn2gMtRYQSHjkd30LgSf4QMM3yH1Dp0="  

}  

```
```

{  

  "Error": null,  

  "Success": true,  

  "ReferenceNumber": "18010916143712345678",  

  "Token": "545454587415454",  

  "TokenHMAC": "QiuCu0FZuu0SUn2gMtRYQSHjkd30LgSf4QMM3yH1Dp0=",  

  "FirstEight": "54545454"  

}  

```
```

{  

  "tokenexid": "YourTokenExID",  

  "timestamp": "20180109161437",  

  "authenticationKey": "3mHJFag1ICQiwRdSw1QY86WUvt3IDklswf6AA/q+wdU=",  

  "data": "5454545454545454",  

  "tokenScheme": "sixTOKENfour",  

  "cvv": "123",  

  "useExtendedBin": false  

}  

```
```

{  

  "Error": null,  

  "Success": true,  

  "ReferenceNumber": "18010916143712345678",  

  "Token": "545454587415454",  

  "TokenHMAC": "QiuCu0FZuu0SUn2gMtRYQSHjkd30LgSf4QMM3yH1Dp0="  

}  

```
```

{  

  "Error": null,  

  "Success": true,  

  "ReferenceNumber": "18010916143712345678",  

  "Token": "545454587415454",  

  "TokenHMAC": "QiuCu0FZuu0SUn2gMtRYQSHjkd30LgSf4QMM3yH1Dp0=",  

  "FirstEight": "54545454"  

}  

```