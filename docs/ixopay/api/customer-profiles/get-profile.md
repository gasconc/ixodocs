---
title: Get profile
summary: ' Customer profiles API  Customer profiles  Get profile'
tags:
- apikey-getprofile
- request-https-documentation-ixopay-com-api-customer-profiles-profile-request-direct-link-request
- responses-https-documentation-ixopay-com-api-customer-profiles-profile-responses-direct-link-responses
- https-gateway-ixopay-com-api-customerprofiles-apikey-getprofile
- path-parameters
- bodyrequired
- api
- json
- ixopay
- authorization
source_url: https://documentation.ixopay.com/api/customer-profiles/get-profile
portal: ixopay-dev
updated: '2026-12-15'
related: []
---

* [Enterprise](https://documentation.ixopay.com/api/enterprise)
  * Customer profiles API
  * Customer profiles
  * Get profile

# Get profile
```
POST 
## /:apiKey/getProfile

```Retrieve a customer profile.
If successful and the profile with the given identification was found the profile data will be returned.
In case of the profile does not exist, you will receive a response stating this.
## Request[​](https://documentation.ixopay.com/api/customer-profiles/get-profile#request "Direct link to request")
## Responses[​](https://documentation.ixopay.com/api/customer-profiles/get-profile#responses "Direct link to Responses")
  * 200
  * default

Retrieve a customer profile
Error response
```
POST 
## /:apiKey/getProfile

```
```
POST 
## https://gateway.ixopay.com/api/v3/customerProfiles/:apiKey/getProfile

```Retrieve a customer profile.
If successful and the profile with the given identification was found the profile data will be returned.
In case of the profile does not exist, you will receive a response stating this.
### Path Parameters
**apiKey** stringrequired
API Key of Connector

  * application/json

  * Body
  * Example profileGuid
  * Example customerIdentification

### Body**required**
ID of customer profile to retrieve
oneOf
    * GetProfileRequestGuid
    * GetProfileRequestCustomerIdentification
**profileGuid** stringrequired
Customer id assigned by the payment platform.
**Possible values:** `>= 32 characters` and `<= 32 characters`
**Example:**`CP-91ec-509a-3899-4f4f-a4ad-67fb`
```

{  

  "profileGuid": "CP-0000-0000-0000-0000-0000-0000"  

}  

```
```

{  

  "customerIdentification": "YOUR_CUSTOMER_ID"  

}  

```

```

{  

  "success": true,  

  "profileExists": true,  

  "profileGuid": "CP-91ec-509a-3899-4f4f-a4ad-67fb",  

  "customerIdentification": "my-id-620fa70b-cc34-4bbb-8d66-3670d3ea24f2",  

  "preferredMethod": "Creditcard",  

  "customer": {  

    "_TYPE": "string",  

    "billingAddress1": "string",  

    "billingAddress2": "string",  

    "billingCity": "string",  

    "billingCountry": "string",  

    "billingPhone": "+XX 1234567890",  

    "billingPostcode": "string",  

    "billingState": "string",  

    "birthDate": "string",  

    "company": "string",  

    "email": "string",  

    "extraData": {},  

    "firstName": "Alex",  

    "gender": "string",  

    "ipAddress": "198.51.100.123",  

    "lastName": "Smith",  

    "nationalId": "string"  

  },  

  "paymentInstruments": [  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "string",  

      "method": "card",  

      "paymentData": {  

        "_TYPE": "paymentData.card"  

      },  

      "paymentToken": "string",  

      "isPreferred": true,  

      "associatedTokenType": "googlepay",  

      "networkTokenStatus": "inactive"  

    }  

  ]  

}  

```
```

{  

  "success": true,  

  "profileExists": true,  

  "profileGuid": "CP-0000-0000-0000-0000-0000-0000",  

  "customerIdentification": "YOUR_CUSTOMER_ID",  

  "preferredMethod": "Creditcard",  

  "customer": {  

    "_TYPE": "customerData",  

    "billingAddress1": "123 Main St.",  

    "billingAddress2": "Apt. 4B",  

    "billingCity": "Anytown",  

    "billingCountry": "US",  

    "billingPhone": "+XX 1234567890",  

    "billingPostcode": "12345",  

    "billingState": "AN",  

    "birthDate": "1970-01-01",  

    "company": "Alex's Artisan Goods",  

    "email": "alex.smith@example.org",  

    "extraData": [],  

    "firstName": "Alex",  

    "gender": "M",  

    "ipAddress": "198.51.100.123",  

    "lastName": "Smith",  

    "nationalId": "COUNTRY-1234567-PLACEHOLDER"  

  },  

  "paymentInstruments": [  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "2018-10-25 12:52:27",  

      "method": "card",  

      "paymentData": {  

        "_TYPE": "paymentData.card",  

        "brand": "visa",  

        "cardHolder": "Alex Smith",  

        "expiryMonth": 6,  

        "expiryYear": 2027,  

        "firstSixDigits": "411111",  

        "lastFourDigits": "1111"  

      },  

      "paymentToken": "pt::12345678901234567890",  

      "associatedTokenType": "applepay",  

      "isPreferred": true  

    },  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "2018-10-25 13:02:22",  

      "method": "iban",  

      "paymentData": {  

        "_TYPE": "paymentData.iban",  

        "bic": null,  

        "iban": "AT111111111111111111",  

        "mandateDate": "2018-10-25 00:00:00",  

        "mandateId": "123123"  

      },  

      "paymentToken": "pt::12345678901234567891",  

      "isPreferred": false  

    },  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "2018-10-28 12:00:25",  

      "method": "wallet",  

      "paymentData": {  

        "_TYPE": "paymentData.wallet",  

        "walletReferenceId": "B-123456789012345",  

        "walletOwner": "someone@example.org",  

        "walletType": "paypal",  

        "walletOwnerFirstName": "Alex",  

        "walletOwnerLastName": "Smith",  

        "walletOwnerCountryCode": "US",  

        "walletRegistrationId": "reg157ra710N1D"  

      },  

      "paymentToken": "pt::12345678901234567892",  

      "isPreferred": false  

    }  

  ]  

}  

```
```

{  

  "success": false,  

  "profileExists": false,  

  "profileGuid": null,  

  "customerIdentification": null,  

  "preferredMethod": null,  

  "customer": null,  

  "paymentInstruments": []  

}  

```Error response
  * application/json

  * Schema
  * Example (auto)

**Schema**
**success** boolean
`false` if error.
**errorMessage** string
Error message.
While the `errorMessage` field provides useful context for understanding the nature of the error, it's important to note that the content of this message can vary based on specific circumstances. For consistent and reliable error handling in your application, always base your logic on the `errorCode` field, not the `errorMessage`.
**errorCode** integer
Error code.
**property name*** any
```

{  

  "success": true,  

  "errorMessage": "string",  

  "errorCode": 0  

}  

```#### Authorization: http
```
**name:** basicAuth[](https://documentation.ixopay.com/api/customer-profiles/customer-profiles-api#authentication)**type:** http**scheme: **basic**description: **To authenticate API requests, the API username and password must be sent as BASIC Authentication in the `Authorization` header,
as defined in [RFC 7617](https://www.rfc-editor.org/rfc/rfc7617).
To achieve this, the username and password are first concatenated with a `:` (colon) separator,
and the resulting string is then Base64 encoded. Here is an example of how this process works:

1. Suppose the API username is `anyApiUser` and the password is `myPassword`.
2. Concatenate the username and password with a `:` separator: `anyApiUser:myPassword`.
3. Base64 encode the concatenated string: `YW55QXBpVXNlcjpteVBhc3N3b3Jk`.
4. Finally, include the `Authorization` header in the API request with the Base64 encoded string, like so: `Authorization: Basic YW55QXBpVXNlcjpteVBhc3N3b3Jk`.

:::tip
Many programming frameworks will automatically handle the BASIC Authentication process for you once you provide the username and password to the appropriate request object.
:::

```  * curl
  * python
  * go
  * nodejs
  * php
  * java

  * CURL
```
curl -L -X POST 'https://documentation.ixopay.com/:apiKey/getProfile' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'Authorization: Basic PHVzZXJuYW1lPjo8cGFzc3dvcmQ+'  

```RequestCollapse all
Base URL
Edit
Auth
Username
Password
Parameters
apiKey — pathrequired
Body required
  * Example (from schema)
  * Example profileGuid
  * Example customerIdentification
```
{
  "profileGuid": "CP-91ec-509a-3899-4f4f-a4ad-67fb"
}

```
```
POST 
## https://gateway.ixopay.com/api/v3/customerProfiles/:apiKey/getProfile

```
```

{  

  "profileGuid": "CP-0000-0000-0000-0000-0000-0000"  

}  

```
```

{  

  "customerIdentification": "YOUR_CUSTOMER_ID"  

}  

```
```

{  

  "success": true,  

  "profileExists": true,  

  "profileGuid": "CP-91ec-509a-3899-4f4f-a4ad-67fb",  

  "customerIdentification": "my-id-620fa70b-cc34-4bbb-8d66-3670d3ea24f2",  

  "preferredMethod": "Creditcard",  

  "customer": {  

    "_TYPE": "string",  

    "billingAddress1": "string",  

    "billingAddress2": "string",  

    "billingCity": "string",  

    "billingCountry": "string",  

    "billingPhone": "+XX 1234567890",  

    "billingPostcode": "string",  

    "billingState": "string",  

    "birthDate": "string",  

    "company": "string",  

    "email": "string",  

    "extraData": {},  

    "firstName": "Alex",  

    "gender": "string",  

    "ipAddress": "198.51.100.123",  

    "lastName": "Smith",  

    "nationalId": "string"  

  },  

  "paymentInstruments": [  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "string",  

      "method": "card",  

      "paymentData": {  

        "_TYPE": "paymentData.card"  

      },  

      "paymentToken": "string",  

      "isPreferred": true,  

      "associatedTokenType": "googlepay",  

      "networkTokenStatus": "inactive"  

    }  

  ]  

}  

```
```

{  

  "success": true,  

  "profileExists": true,  

  "profileGuid": "CP-0000-0000-0000-0000-0000-0000",  

  "customerIdentification": "YOUR_CUSTOMER_ID",  

  "preferredMethod": "Creditcard",  

  "customer": {  

    "_TYPE": "customerData",  

    "billingAddress1": "123 Main St.",  

    "billingAddress2": "Apt. 4B",  

    "billingCity": "Anytown",  

    "billingCountry": "US",  

    "billingPhone": "+XX 1234567890",  

    "billingPostcode": "12345",  

    "billingState": "AN",  

    "birthDate": "1970-01-01",  

    "company": "Alex's Artisan Goods",  

    "email": "alex.smith@example.org",  

    "extraData": [],  

    "firstName": "Alex",  

    "gender": "M",  

    "ipAddress": "198.51.100.123",  

    "lastName": "Smith",  

    "nationalId": "COUNTRY-1234567-PLACEHOLDER"  

  },  

  "paymentInstruments": [  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "2018-10-25 12:52:27",  

      "method": "card",  

      "paymentData": {  

        "_TYPE": "paymentData.card",  

        "brand": "visa",  

        "cardHolder": "Alex Smith",  

        "expiryMonth": 6,  

        "expiryYear": 2027,  

        "firstSixDigits": "411111",  

        "lastFourDigits": "1111"  

      },  

      "paymentToken": "pt::12345678901234567890",  

      "associatedTokenType": "applepay",  

      "isPreferred": true  

    },  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "2018-10-25 13:02:22",  

      "method": "iban",  

      "paymentData": {  

        "_TYPE": "paymentData.iban",  

        "bic": null,  

        "iban": "AT111111111111111111",  

        "mandateDate": "2018-10-25 00:00:00",  

        "mandateId": "123123"  

      },  

      "paymentToken": "pt::12345678901234567891",  

      "isPreferred": false  

    },  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "2018-10-28 12:00:25",  

      "method": "wallet",  

      "paymentData": {  

        "_TYPE": "paymentData.wallet",  

        "walletReferenceId": "B-123456789012345",  

        "walletOwner": "someone@example.org",  

        "walletType": "paypal",  

        "walletOwnerFirstName": "Alex",  

        "walletOwnerLastName": "Smith",  

        "walletOwnerCountryCode": "US",  

        "walletRegistrationId": "reg157ra710N1D"  

      },  

      "paymentToken": "pt::12345678901234567892",  

      "isPreferred": false  

    }  

  ]  

}  

```
```

{  

  "success": false,  

  "profileExists": false,  

  "profileGuid": null,  

  "customerIdentification": null,  

  "preferredMethod": null,  

  "customer": null,  

  "paymentInstruments": []  

}  

```
```

{  

  "success": true,  

  "errorMessage": "string",  

  "errorCode": 0  

}  

```
```
**name:** basicAuth[](https://documentation.ixopay.com/api/customer-profiles/customer-profiles-api#authentication)**type:** http**scheme: **basic**description: **To authenticate API requests, the API username and password must be sent as BASIC Authentication in the `Authorization` header,
as defined in [RFC 7617](https://www.rfc-editor.org/rfc/rfc7617).
To achieve this, the username and password are first concatenated with a `:` (colon) separator,
and the resulting string is then Base64 encoded. Here is an example of how this process works:

1. Suppose the API username is `anyApiUser` and the password is `myPassword`.
2. Concatenate the username and password with a `:` separator: `anyApiUser:myPassword`.
3. Base64 encode the concatenated string: `YW55QXBpVXNlcjpteVBhc3N3b3Jk`.
4. Finally, include the `Authorization` header in the API request with the Base64 encoded string, like so: `Authorization: Basic YW55QXBpVXNlcjpteVBhc3N3b3Jk`.

:::tip
Many programming frameworks will automatically handle the BASIC Authentication process for you once you provide the username and password to the appropriate request object.
:::

```
```
curl -L 'https://gateway.ixopay.com/api/v3/customerProfiles/:apiKey/getProfile' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'Authorization: Basic PHVzZXJuYW1lPjo8cGFzc3dvcmQ+' \  
-d '{  
  "profileGuid": "CP-91ec-509a-3899-4f4f-a4ad-67fb"  
}'  

```
```
{
  "profileGuid": "CP-91ec-509a-3899-4f4f-a4ad-67fb"
}

```
```
POST 
## https://gateway.ixopay.com/api/v3/customerProfiles/:apiKey/getProfile

```
```

{  

  "profileGuid": "CP-0000-0000-0000-0000-0000-0000"  

}  

```
```

{  

  "customerIdentification": "YOUR_CUSTOMER_ID"  

}  

```
```

{  

  "success": true,  

  "profileExists": true,  

  "profileGuid": "CP-91ec-509a-3899-4f4f-a4ad-67fb",  

  "customerIdentification": "my-id-620fa70b-cc34-4bbb-8d66-3670d3ea24f2",  

  "preferredMethod": "Creditcard",  

  "customer": {  

    "_TYPE": "string",  

    "billingAddress1": "string",  

    "billingAddress2": "string",  

    "billingCity": "string",  

    "billingCountry": "string",  

    "billingPhone": "+XX 1234567890",  

    "billingPostcode": "string",  

    "billingState": "string",  

    "birthDate": "string",  

    "company": "string",  

    "email": "string",  

    "extraData": {},  

    "firstName": "Alex",  

    "gender": "string",  

    "ipAddress": "198.51.100.123",  

    "lastName": "Smith",  

    "nationalId": "string"  

  },  

  "paymentInstruments": [  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "string",  

      "method": "card",  

      "paymentData": {  

        "_TYPE": "paymentData.card"  

      },  

      "paymentToken": "string",  

      "isPreferred": true,  

      "associatedTokenType": "googlepay",  

      "networkTokenStatus": "inactive"  

    }  

  ]  

}  

```
```

{  

  "success": true,  

  "profileExists": true,  

  "profileGuid": "CP-0000-0000-0000-0000-0000-0000",  

  "customerIdentification": "YOUR_CUSTOMER_ID",  

  "preferredMethod": "Creditcard",  

  "customer": {  

    "_TYPE": "customerData",  

    "billingAddress1": "123 Main St.",  

    "billingAddress2": "Apt. 4B",  

    "billingCity": "Anytown",  

    "billingCountry": "US",  

    "billingPhone": "+XX 1234567890",  

    "billingPostcode": "12345",  

    "billingState": "AN",  

    "birthDate": "1970-01-01",  

    "company": "Alex's Artisan Goods",  

    "email": "alex.smith@example.org",  

    "extraData": [],  

    "firstName": "Alex",  

    "gender": "M",  

    "ipAddress": "198.51.100.123",  

    "lastName": "Smith",  

    "nationalId": "COUNTRY-1234567-PLACEHOLDER"  

  },  

  "paymentInstruments": [  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "2018-10-25 12:52:27",  

      "method": "card",  

      "paymentData": {  

        "_TYPE": "paymentData.card",  

        "brand": "visa",  

        "cardHolder": "Alex Smith",  

        "expiryMonth": 6,  

        "expiryYear": 2027,  

        "firstSixDigits": "411111",  

        "lastFourDigits": "1111"  

      },  

      "paymentToken": "pt::12345678901234567890",  

      "associatedTokenType": "applepay",  

      "isPreferred": true  

    },  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "2018-10-25 13:02:22",  

      "method": "iban",  

      "paymentData": {  

        "_TYPE": "paymentData.iban",  

        "bic": null,  

        "iban": "AT111111111111111111",  

        "mandateDate": "2018-10-25 00:00:00",  

        "mandateId": "123123"  

      },  

      "paymentToken": "pt::12345678901234567891",  

      "isPreferred": false  

    },  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "2018-10-28 12:00:25",  

      "method": "wallet",  

      "paymentData": {  

        "_TYPE": "paymentData.wallet",  

        "walletReferenceId": "B-123456789012345",  

        "walletOwner": "someone@example.org",  

        "walletType": "paypal",  

        "walletOwnerFirstName": "Alex",  

        "walletOwnerLastName": "Smith",  

        "walletOwnerCountryCode": "US",  

        "walletRegistrationId": "reg157ra710N1D"  

      },  

      "paymentToken": "pt::12345678901234567892",  

      "isPreferred": false  

    }  

  ]  

}  

```
```

{  

  "success": false,  

  "profileExists": false,  

  "profileGuid": null,  

  "customerIdentification": null,  

  "preferredMethod": null,  

  "customer": null,  

  "paymentInstruments": []  

}  

```
```

{  

  "success": true,  

  "errorMessage": "string",  

  "errorCode": 0  

}  

```
```
**name:** basicAuth[](https://documentation.ixopay.com/api/customer-profiles/customer-profiles-api#authentication)**type:** http**scheme: **basic**description: **To authenticate API requests, the API username and password must be sent as BASIC Authentication in the `Authorization` header,
as defined in [RFC 7617](https://www.rfc-editor.org/rfc/rfc7617).
To achieve this, the username and password are first concatenated with a `:` (colon) separator,
and the resulting string is then Base64 encoded. Here is an example of how this process works:

1. Suppose the API username is `anyApiUser` and the password is `myPassword`.
2. Concatenate the username and password with a `:` separator: `anyApiUser:myPassword`.
3. Base64 encode the concatenated string: `YW55QXBpVXNlcjpteVBhc3N3b3Jk`.
4. Finally, include the `Authorization` header in the API request with the Base64 encoded string, like so: `Authorization: Basic YW55QXBpVXNlcjpteVBhc3N3b3Jk`.

:::tip
Many programming frameworks will automatically handle the BASIC Authentication process for you once you provide the username and password to the appropriate request object.
:::

```
```
curl -L 'https://gateway.ixopay.com/api/v3/customerProfiles/:apiKey/getProfile' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'Authorization: Basic PHVzZXJuYW1lPjo8cGFzc3dvcmQ+' \  
-d '{  
  "profileGuid": "CP-91ec-509a-3899-4f4f-a4ad-67fb"  
}'  

```
```
{
  "profileGuid": "CP-91ec-509a-3899-4f4f-a4ad-67fb"
}

```
```
POST 
## https://gateway.ixopay.com/api/v3/customerProfiles/:apiKey/getProfile

```
```

{  

  "profileGuid": "CP-0000-0000-0000-0000-0000-0000"  

}  

```
```

{  

  "customerIdentification": "YOUR_CUSTOMER_ID"  

}  

```
```

{  

  "success": true,  

  "profileExists": true,  

  "profileGuid": "CP-91ec-509a-3899-4f4f-a4ad-67fb",  

  "customerIdentification": "my-id-620fa70b-cc34-4bbb-8d66-3670d3ea24f2",  

  "preferredMethod": "Creditcard",  

  "customer": {  

    "_TYPE": "string",  

    "billingAddress1": "string",  

    "billingAddress2": "string",  

    "billingCity": "string",  

    "billingCountry": "string",  

    "billingPhone": "+XX 1234567890",  

    "billingPostcode": "string",  

    "billingState": "string",  

    "birthDate": "string",  

    "company": "string",  

    "email": "string",  

    "extraData": {},  

    "firstName": "Alex",  

    "gender": "string",  

    "ipAddress": "198.51.100.123",  

    "lastName": "Smith",  

    "nationalId": "string"  

  },  

  "paymentInstruments": [  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "string",  

      "method": "card",  

      "paymentData": {  

        "_TYPE": "paymentData.card"  

      },  

      "paymentToken": "string",  

      "isPreferred": true,  

      "associatedTokenType": "googlepay",  

      "networkTokenStatus": "inactive"  

    }  

  ]  

}  

```
```

{  

  "success": true,  

  "profileExists": true,  

  "profileGuid": "CP-0000-0000-0000-0000-0000-0000",  

  "customerIdentification": "YOUR_CUSTOMER_ID",  

  "preferredMethod": "Creditcard",  

  "customer": {  

    "_TYPE": "customerData",  

    "billingAddress1": "123 Main St.",  

    "billingAddress2": "Apt. 4B",  

    "billingCity": "Anytown",  

    "billingCountry": "US",  

    "billingPhone": "+XX 1234567890",  

    "billingPostcode": "12345",  

    "billingState": "AN",  

    "birthDate": "1970-01-01",  

    "company": "Alex's Artisan Goods",  

    "email": "alex.smith@example.org",  

    "extraData": [],  

    "firstName": "Alex",  

    "gender": "M",  

    "ipAddress": "198.51.100.123",  

    "lastName": "Smith",  

    "nationalId": "COUNTRY-1234567-PLACEHOLDER"  

  },  

  "paymentInstruments": [  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "2018-10-25 12:52:27",  

      "method": "card",  

      "paymentData": {  

        "_TYPE": "paymentData.card",  

        "brand": "visa",  

        "cardHolder": "Alex Smith",  

        "expiryMonth": 6,  

        "expiryYear": 2027,  

        "firstSixDigits": "411111",  

        "lastFourDigits": "1111"  

      },  

      "paymentToken": "pt::12345678901234567890",  

      "associatedTokenType": "applepay",  

      "isPreferred": true  

    },  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "2018-10-25 13:02:22",  

      "method": "iban",  

      "paymentData": {  

        "_TYPE": "paymentData.iban",  

        "bic": null,  

        "iban": "AT111111111111111111",  

        "mandateDate": "2018-10-25 00:00:00",  

        "mandateId": "123123"  

      },  

      "paymentToken": "pt::12345678901234567891",  

      "isPreferred": false  

    },  

    {  

      "_TYPE": "paymentInstrument",  

      "createdAt": "2018-10-28 12:00:25",  

      "method": "wallet",  

      "paymentData": {  

        "_TYPE": "paymentData.wallet",  

        "walletReferenceId": "B-123456789012345",  

        "walletOwner": "someone@example.org",  

        "walletType": "paypal",  

        "walletOwnerFirstName": "Alex",  

        "walletOwnerLastName": "Smith",  

        "walletOwnerCountryCode": "US",  

        "walletRegistrationId": "reg157ra710N1D"  

      },  

      "paymentToken": "pt::12345678901234567892",  

      "isPreferred": false  

    }  

  ]  

}  

```
```

{  

  "success": false,  

  "profileExists": false,  

  "profileGuid": null,  

  "customerIdentification": null,  

  "preferredMethod": null,  

  "customer": null,  

  "paymentInstruments": []  

}  

```
```

{  

  "success": true,  

  "errorMessage": "string",  

  "errorCode": 0  

}  

```
```
**name:** basicAuth[](https://documentation.ixopay.com/api/customer-profiles/customer-profiles-api#authentication)**type:** http**scheme: **basic**description: **To authenticate API requests, the API username and password must be sent as BASIC Authentication in the `Authorization` header,
as defined in [RFC 7617](https://www.rfc-editor.org/rfc/rfc7617).
To achieve this, the username and password are first concatenated with a `:` (colon) separator,
and the resulting string is then Base64 encoded. Here is an example of how this process works:

1. Suppose the API username is `anyApiUser` and the password is `myPassword`.
2. Concatenate the username and password with a `:` separator: `anyApiUser:myPassword`.
3. Base64 encode the concatenated string: `YW55QXBpVXNlcjpteVBhc3N3b3Jk`.
4. Finally, include the `Authorization` header in the API request with the Base64 encoded string, like so: `Authorization: Basic YW55QXBpVXNlcjpteVBhc3N3b3Jk`.

:::tip
Many programming frameworks will automatically handle the BASIC Authentication process for you once you provide the username and password to the appropriate request object.
:::

```
```
curl -L 'https://gateway.ixopay.com/api/v3/customerProfiles/:apiKey/getProfile' \  
-H 'Content-Type: application/json' \  
-H 'Accept: application/json' \  
-H 'Authorization: Basic PHVzZXJuYW1lPjo8cGFzc3dvcmQ+' \  
-d '{  
  "profileGuid": "CP-91ec-509a-3899-4f4f-a4ad-67fb"  
}'  

```
```
{
  "profileGuid": "CP-91ec-509a-3899-4f4f-a4ad-67fb"
}

```