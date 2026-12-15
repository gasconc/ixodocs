---
title: AdyenPos
summary: 'This page provides an overview of the payments methods provided by the AdyenPos
  adapter in the IXOPAY platform. It also includes a full list of all configuration
  options available to you when integrating AdyenPos within your payments landscape,
  as well as an overview of the parameters required when '
tags:
- supported-features-https-documentation-ixopay-com-adapters-adyenpos-supported-features-direct-link-supported-features
- payment-methods-https-documentation-ixopay-com-adapters-adyenpos-payment-methods-direct-link-payment-methods
- integration-https-documentation-ixopay-com-adapters-adyenpos-integration-direct-link-integration
- mapping-adyenpos-https-documentation-ixopay-com-adapters-adyenpos-mapping-adyenpos-direct-link-mapping-adyenpos
- parameters-https-documentation-ixopay-com-adapters-adyenpos-parameters-direct-link-parameters
- transaction-indicators-https-documentation-ixopay-com-adapters-adyenpos-transaction-indicators-direct-link-transaction-indicators
- error-codes-https-documentation-ixopay-com-adapters-adyenpos-error-codes-direct-link-error-codes
- refund-options-https-documentation-ixopay-com-adapters-adyenpos-refund-options-direct-link-refund-options
- referenced-refund-https-documentation-ixopay-com-adapters-adyenpos-referenced-refund-direct-link-referenced-refund
- unreferenced-refund-https-documentation-ixopay-com-adapters-adyenpos-unreferenced-refund-direct-link-unreferenced-refund
source_url: https://documentation.ixopay.com/adapters/adyenpos
portal: ixopay-dev
updated: '2026-12-15'
related: []
---

* AdyenPos

# AdyenPos
This page provides an overview of the payments methods provided by the AdyenPos adapter in the IXOPAY platform. It also includes a full list of all configuration options available to you when integrating AdyenPos within your payments landscape, as well as an overview of the parameters required when submitting a transaction via IXOPAY's API.
Adyen is a global payment company that supports payments via a range of local and international payment methods (credit cards, online banking, wallets).
## Supported features[​](https://documentation.ixopay.com/adapters/adyenpos#supported-features "Direct link to Supported features")
### Payment methods[​](https://documentation.ixopay.com/adapters/adyenpos#payment-methods "Direct link to Payment methods")
The table below lists the payment methods that AdyenPos supports. It also includes the available processing options and the supported transaction types for each of those payment methods.  
| Payment method  | Processing options  | Transaction types  |  
| --- | --- | --- |  
| Instore Card Deposit (`INST`)  | Point-of-Sale  
Server-to-server  | Debit  
Preauthorize  
Incremental authorization  
Capture  
Void  
Refund  
Payout  
 |  
## Integration[​](https://documentation.ixopay.com/adapters/adyenpos#integration "Direct link to Integration")
## Mapping to AdyenPos[​](https://documentation.ixopay.com/adapters/adyenpos#mapping-to-adyenpos "Direct link to Mapping to AdyenPos")
This segment provides a comprehensive guide to effectively integrate AdyenPos into your payment procedure. It offers a detailed mapping between the fields of the gateway and corresponding fields on the AdyenPos side. Furthermore, it outlines the requisite fields which must be delivered per specific payment method and transaction type.
### Parameters[​](https://documentation.ixopay.com/adapters/adyenpos#parameters "Direct link to Parameters")
#### Request mapping[​](https://documentation.ixopay.com/adapters/adyenpos#request-mapping "Direct link to Request mapping")  
| Gateway parameter  | AdyenPos parameter  | Type  | Description  |  
| --- | --- | --- | --- |  
| `additionalId1`  | `SaleToPOIRequest.MessageHeader.POIID`  |  **conditional** `string`  | Mandatory for requests who include the terminal  
The Point of Interaction (POI) ID of the terminal to be used for this transaction. Format: [device model]-[serial number], e.g., V400m-123456789.  |  
| `description`  | `SaleToPOIRequest.SaleData.SaleToIssuerData.StatementReference`  | optional `string`  | Label to print on the bank statement.  |  
| `extraData.operatorId`  | `SaleToPOIRequest.PaymentRequest.SaleData.OperatorID`  | optional `string`  | Identification of the Cashier or Operator.  |  
#### Response mapping[​](https://documentation.ixopay.com/adapters/adyenpos#response-mapping "Direct link to Response mapping")  
| Gateway parameter  | AdyenPos parameter  | Type  | Description  |  
| --- | --- | --- | --- |  
| `extraData.paymentReceipt`  | `SaleToPOIRequest.PaymentResponse.PaymentReceipt`  |  `string` (`array`*)  | Data provided by Adyen to create a receipt delivered as a JSON-encoded string  |  
| `extraData.additionalPspResponse`  | `SaleToPOIRequest.PaymentResponse.Response.AdditionalResponse`  |  `string` (`array`*)  | All the additional response data provided by Adyen delivered as a JSON-encoded string   
This can be configured in Adyen's Customer Area  |  
| `extraData.dccData`  | `SaleToPOIRequest.PaymentResponse.PaymentResult.CurrencyConversion`  |  `string` (`array`*)  | All the additional response data provided by Adyen delivered as a JSON-encoded string   
This can be configured in Adyen's Customer Area  |  
| `extraData.pspErrorDetails`  | `SaleToPOIRequest.EventNotification.EventDetails`  |  `string` (`array`*)  | Detailed error information provided by Adyen delivered as a JSON-encoded string. Only available in case of an error returned by the TerminalApi  |  
*Below API Compatibility version v3-2026-09, or if no version is configured, these values are returned without JSON encoding, with the data type shown in parentheses.
### Transaction indicators[​](https://documentation.ixopay.com/adapters/adyenpos#transaction-indicators "Direct link to Transaction indicators")  
| Gateway transaction indicator  | AdyenPos transaction indicator  |  
| --- | --- |  
| `RECURRING`  | `Subscription`  |  
| default  | `UnscheduledCardOnFile`  |  
### Error codes[​](https://documentation.ixopay.com/adapters/adyenpos#error-codes "Direct link to Error codes")
#### TerminalApi[​](https://documentation.ixopay.com/adapters/adyenpos#terminalapi "Direct link to TerminalApi")  
| Gateway error code  | AdyenPos Response.ErrorCondition  | AdyenPos PaymentResponse.Response.AdditionalResponse.message  |  
| --- | --- | --- |  
| `2012`  | `Cancel`  | -  |  
| `3003`  | `InProgress`  | -  |  
| `3003`  | `Busy`  | -  |  
| `2012`  | `Aborted`  | -  |  
| `3003`  | `DeviceOut`  | -  |  
| `2008`  | `InvalidCard`  | -  |  
| `3002`  | `NotAllowed`  | -  |  
| `1002`  | `MessageFormat`  | -  |  
| `1002`  | `NotFound`  | -  |  
| `2006`  | `Refusal`  | `NOT_ENOUGH_BALANCE`  |  
| `2009`  | `Refusal`  | `CARD_EXPIRED`  |  
| `2010`  | `Refusal`  | `ACQUIRER_FRAUD`  |  
| `2003`  | `Refusal`  | none of above  |  
| `1002`  | `UnavailableDevice`  | -  |  
| `1002`  | `UnavailableService`  | -  |  
| `3005`  | `UnreachableHost`  | -  |  
| `2007`  | `WrongPIN`  | -  |  
#### CheckoutApi[​](https://documentation.ixopay.com/adapters/adyenpos#checkoutapi "Direct link to CheckoutApi")  
| Gateway error code  | AdyenPos refusalReasonCode  |  
| --- | --- |  
| `2013`  | `5`  |  
| `2013`  | `3`  |  
| `2009`  | `6`  |  
| `1002`  | `7`  |  
| `2008`  | `8`  |  
| `2011`  | `10`  |  
| `2022`  | `11`  |  
| `2006`  | `12`  |  
| `2010`  | `14`  |  
| `2012`  | `15`  |  
| `2002`  | `16`  |  
| `2010`  | `20`  |  
| `2010`  | `22`  |  
| `1003`  | `21`  |  
| `3002`  | `23`  |  
| `1002`  | `24`  |  
| `2011`  | `25`  |  
| `1003`  | `26`  |  
| `2003`  | `27`  |  
| `2006`  | `28`  |  
| `2006`  | `29`  |  
| `2010`  | `31`  |  
| `2019`  | `32`  |  
| `2003`  | `33`  |  
| `2011`  | `34`  |  
| `2011`  | `35`  |  
| `2003`  | `36`  |  
| `2022`  | `38`  |  
| `2022`  | `42`  |  
## Refund Options[​](https://documentation.ixopay.com/adapters/adyenpos#refund-options "Direct link to Refund Options")
This adapter supports two different methods for performing a refund:
### 1. Referenced Refund[​](https://documentation.ixopay.com/adapters/adyenpos#1-referenced-refund "Direct link to 1. Referenced Refund")
For a refund that refers to a previous transaction (i.e. to return funds from an original payment), you can use the standard request described in the general **Transaction API documentation**.
### 2. Unreferenced Refund[​](https://documentation.ixopay.com/adapters/adyenpos#2-unreferenced-refund "Direct link to 2. Unreferenced Refund")
```

{  

  "extraData": {  

    "unreferencedRefund": true  

  }  

}  

```Alternatively, you can issue a refund **without referencing the original transaction**. To do this:
  * Use the `/payout` endpoint.
  * Include a specific `extraData` field to indicate the refund is unreferenced:

**Note:** This integration does not currently support "real" payouts.
```

{  

  "extraData": {  

    "unreferencedRefund": true  

  }  

}  

```
```

{  

  "extraData": {  

    "unreferencedRefund": true  

  }  

}  

```**Note:** This integration does not currently support "real" payouts.
  * AdyenPos
```

{  

  "extraData": {  

    "unreferencedRefund": true  

  }  

}  

```**Note:** This integration does not currently support "real" payouts.
  * [Supported features](https://documentation.ixopay.com/adapters/adyenpos#supported-features)
    * [Payment methods](https://documentation.ixopay.com/adapters/adyenpos#payment-methods)
  * [Integration](https://documentation.ixopay.com/adapters/adyenpos#integration)
  * [Mapping to AdyenPos](https://documentation.ixopay.com/adapters/adyenpos#mapping-to-adyenpos)
    * [Parameters](https://documentation.ixopay.com/adapters/adyenpos#parameters)
    * [Transaction indicators](https://documentation.ixopay.com/adapters/adyenpos#transaction-indicators)
    * [Error codes](https://documentation.ixopay.com/adapters/adyenpos#error-codes)
  * [Refund Options](https://documentation.ixopay.com/adapters/adyenpos#refund-options)
    * [1. Referenced Refund](https://documentation.ixopay.com/adapters/adyenpos#1-referenced-refund)
    * [2. Unreferenced Refund](https://documentation.ixopay.com/adapters/adyenpos#2-unreferenced-refund)
```

{  

  "extraData": {  

    "unreferencedRefund": true  

  }  

}  

```
```

{  

  "extraData": {  

    "unreferencedRefund": true  

  }  

}  

```**Note:** This integration does not currently support "real" payouts.