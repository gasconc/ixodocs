---
title: Adyen
summary: This page provides an overview of the payments methods provided by the Adyen
  adapter in the IXOPAY platform. It also includes a full list of all configuration
  options available to you when integrating Adyen within your payments landscape,
  as well as an overview of the parameters required when submit
tags:
- payment-methods-https-documentation-ixopay-com-adapters-adyen-payment-methods-direct-link-payment-methods
- additional-parameters-https-documentation-ixopay-com-adapters-adyen-additional-parameters-direct-link-additional-parameters
- creditcard-https-documentation-ixopay-com-adapters-adyen-creditcard-direct-link-creditcard
- blik-https-documentation-ixopay-com-adapters-adyen-blik-direct-link-blik
- riverty-https-documentation-ixopay-com-adapters-adyen-riverty-direct-link-riverty
- way-https-documentation-ixopay-com-adapters-adyen-way-direct-link-way
- multibanco-https-documentation-ixopay-com-adapters-adyen-multibanco-direct-link-multibanco
- paypay-https-documentation-ixopay-com-adapters-adyen-paypay-direct-link-paypay
- pay-easy-online-banking-https-documentation-ixopay-com-adapters-adyen-pay-easy-online-banking-direct-link-pay-easy-online-banking
- marketplace-splits-https-documentation-ixopay-com-adapters-adyen-marketplace-splits-direct-link-marketplace-splits
source_url: https://documentation.ixopay.com/adapters/adyen
portal: ixopay-dev
updated: '2026-12-15'
related: []
---

* Adyen

# Adyen
This page provides an overview of the payments methods provided by the Adyen adapter in the IXOPAY platform. It also includes a full list of all configuration options available to you when integrating Adyen within your payments landscape, as well as an overview of the parameters required when submitting a transaction via IXOPAY's API.
## Payment Methods[​](https://documentation.ixopay.com/adapters/adyen#payment-methods "Direct link to Payment Methods")  
| Payment Method  | Transaction Flows  | Transaction Types  |  
| --- | --- | --- |  
| Creditcard  | iFrame Form & payment.js Integration  | All  |  
| AliPay  | Full-Page Redirect  | Debit, Refund  |  
| Giropay  | Full-Page Redirect  | Debit, Refund  |  
| EPS  | Full-Page Redirect  | Debit, Refund  |  
| DirectDebit  | Full-Page Redirect  | Debit, Refund  |  
| iDeal  | Full-Page Redirect  | Debit, Refund  |  
| Dotpay  | Full-Page Redirect  | Debit, Refund  |  
| DragonPay  | Full-Page Redirect  | Debit, Refund  |  
| Boleto  | Full-Page Redirect  | Debit, Refund  |  
| Bancontact  | Full-Page Redirect  | Debit, Refund  |  
| Qiwi  | Full-Page Redirect  | Debit, Refund  |  
| Sofort  | Full-Page Redirect  | Debit, Refund  |  
| UnionPay  | Full-Page Redirect  | Debit, Refund  |  
| WeChatPay  | Full-Page Redirect  | Debit, Refund  |  
| Blik  | Hosted Payment Page  | Debit, Refund  |  
| Vipps  | Full-Page Redirect  | All  |  
| Online Banking Finland  | Full-Page Redirect  | Debit, Refund, Partial refund  |  
| Swish  | Full-Page Redirect  | Debit, Refund, Partial refund  |  
| PaySafeCard  | Full-Page Redirect  | Debit, Refund  |  
| Riverty  | Server-To-Server  | Debit, Preauthorize, Capture, Refund  |  
| Bizum  | Full-Page Redirect  | Debit, Refund  |  
| MB Way  | Hosted Payment Page  | Debit, Refund  |  
| Multibanco  | Full-Page Redirect  | Debit  |  
| PayPay  | Full-Page Redirect  | Debit, Preauthorize, Capture, Refund  |  
| MobilePay  | Full-Page Redirect  | Debit, Preauthorize, Capture, Partial Capture, Refund  |  
## Additional parameters[​](https://documentation.ixopay.com/adapters/adyen#additional-parameters "Direct link to Additional parameters")
### Creditcard[​](https://documentation.ixopay.com/adapters/adyen#creditcard "Direct link to Creditcard")
#### Request mapping[​](https://documentation.ixopay.com/adapters/adyen#request-mapping "Direct link to Request mapping")
**For possible values please see[Adyen API documentation](https://docs.adyen.com/api-explorer/Checkout/68/post/payments)**  
| Parameter  | Required  | Description  |  
| --- | --- | --- |  
| extraData.authorisationType  | false  |  `PreAuth` or `FinalAuth`  |  
| extraData.requestedTestAcquirerResponseCode  | false  | To test different responses on Adyen. This data can only be provided within Adyen's test environment.  |  
| extraData.merchantOrderReference  | false  | Mapped to the field `merchantOrderReference` on the Adyen API.  |  
| extraData.installmentsValue  | false  | Defines the number of installments. Usually, the maximum allowed number of installments is capped. For example, it may not be possible to split a payment in more than 24 installments. The acquirer sets this upper limit, so its value may vary. This value can be zero for Installments processed in Mexico.  |  
| extraData.installmentsPlan  | false  | The installment plan. Possible value - `regular`, `revolving`, or `bonus`. By default, this is set to `regular`.  |  
| extraData.splits  | false  | Splits array must be passed as an encoded JSON string. Mapped to the field `splits` on the Adyen API. (AdyenCheckoutPci only) When present, the transaction `splits` are not sent to Adyen, see [Marketplace splits](https://documentation.ixopay.com/adapters/adyen#marketplace-splits).  |  
| extraData.store  | false  | Mapped to the field `store` on the Adyen API.  |  
| extraData.platformChargebackLogicBehavior  | false  | Mapped to the field `platformChargebackLogic.behavior` on the Adyen API.  |  
| extraData.platformChargebackLogicCostAllocationAccount  | false  | Mapped to the field `platformChargebackLogic.costAllocationAccount` on the Adyen API.  |  
| extraData.platformChargebackLogicTargetAccount  | false  | Mapped to the field `platformChargebackLogic.targetAccount` on the Adyen API.  |  
#### Response mapping[​](https://documentation.ixopay.com/adapters/adyen#response-mapping "Direct link to Response mapping")  
| Gateway parameter  | Adyen parameter  | Type  | Description  |  
| --- | --- | --- | --- |  
| `extraData.additionalPspResponse`  | `additionalData`  | `string`  | All the additional response data provided by Adyen, json encoded.   
This can be configured in Adyen's Customer Area  |  
| `returnData.merchantAdviceCode`  | `additionalData.merchantAdviceCode`  | `string`  | The raw merchantAdviceCode provided by Adyen if available. (AdyenPci & AdyenCheckoutPci only)  |  
| `returnData.avsResult`  | `additionalData.avsResultRaw`  | `string`  | For possible values see [Adyen AVS Mapping Table](https://docs.adyen.com/risk-management/avs-checks#avs-mapping-table). (AdyenCheckoutPci only)  |  
| `extraData.avs_result`  | `additionalData.avsResult`  | `string`  | For possible values see [Adyen AVS Mapping Table](https://docs.adyen.com/risk-management/avs-checks#avs-mapping-table). Only available when `Enable AVS Support` in Connector Config (Vault Setup) is active. (AdyenCheckoutPci only)  |  
| `extraData.cvv_result`  | `additionalData.cvcResult`  | `string`  | For possible values see [Adyen CVC/CVV Result Codes](https://docs.adyen.com/development-resources/testing/result-codes/cvc-cvv-cid-result-codes#result-code-values). Only available when `Include CVV Result in Responses` in Connector Config (Vault Setup) is active. (AdyenCheckoutPci only)  |  
| `extraData.account_name_inquiry`  | `paymentValidations.name`  | `string`  | Normalized Account Name Inquiry result: `match`, `partial_match`, `no_match`, `not_performed` or `not_supported`. Only returned for Register (card verification) transactions when `Account Name Inquiry` in Connector Config (Vault Setup) is active. Visa and Mastercard only. (AdyenCheckoutPci only)  |  
| `extraData.account_name_inquiry_details`  | `paymentValidations.name`  | `string`  | Adyen's name validation details (`status`, `result`, `rawResponse`), json encoded. Only returned together with `extraData.account_name_inquiry` when Adyen performed the inquiry. (AdyenCheckoutPci only)  |  
### Blik[​](https://documentation.ixopay.com/adapters/adyen#blik "Direct link to Blik")  
| Parameter  | Required  | Description  |  
| --- | --- | --- |  
| extraData.blikCode  | false  | The code the customer got from Blik  |  
note
If `blikCode` is not provided, the customer gets redirected to a hosted payment page where the `blikCode` can be entered.
### Riverty[​](https://documentation.ixopay.com/adapters/adyen#riverty "Direct link to Riverty")  
| Parameter  | Required  | Description  |  
| --- | --- | --- |  
| customer.birthDate  | true  | The customer’s birth date in ISO 8601 format. eg. 1970-07-10  |  
| customer.gender  | true  | The customer’s gender. ("MALE" || "FEMALE")  |  
| customer.shippingFirstName  | true  | The customer’s first name and any middle names  |  
| customer.shippingLastName  | true  | The customer’s last name  |  
| customer.shippingAddress1  | true  | Street name of the shipping address  |  
| customer.shippingAddress2  | true  | Street number of the shipping address  |  
| customer.shippingCity  | true  | City name of the shipping address  |  
| customer.shippingPostcode  | true  | ZIP or postal code of the shipping address  |  
| customer.shippingCountry  | true  | Two characters Code of the shipping country ("NL"/"BE")  |  
| customer.billingFirstName  | false  | If not sent, customer.shippingFirstName will be used  |  
| customer.billingLastName  | false  | If not sent, customer.shippingLastName will be used  |  
| customer.billingAddress1  | conditional*  | If not sent, customer.shippingAddress1 will be used  |  
| customer.billingAddress2  | conditional  | If not sent, customer.shippingAddress2 will be used  |  
| customer.billingCity  | conditional  | If not sent, customer.shippingCity will be used  |  
| customer.billingPostcode  | conditional  | If not sent, customer.shippingPostcode will be used  |  
| customer.billingCountry  | conditional  | If not sent, customer.shippingCountry will be used  |  
| customer.shippingPhone  | true  | eq. "+31612345678"  |  
| customer.ipAddress  | true  | The shopper's IP address. Riverty uses this for risk checks.  |  
| customer.email  | true  | The customer’s email address  |  
| items  | true  | Array of line-items  |  
| item.identification  | true  | An item unique item id  |  
| item.description  | true  | Description of the item  |  
| item.quantity  | true  | Item quantity eq. "2"  |  
| item.price  | true  | Item price (exclusive tax)  |  
| item.l2l3Data.taxDetails.type  | true  | Item tax type information  |  
| item.l2l3Data.taxDetails.amount  | true  | Item tax amount  |  
| item.l2l3Data.taxDetails.rate  | true  | Item tax rate in percentages  |  
* **Note** : If `customer.billingAddress1` is sent, following parameters should also be sent:
  * `customer.billingAddress2`
  * `customer.billingCity`
  * `customer.billingPostcode`
  * `customer.billingCountry`

If any of these parameters are missing, the shipping data will be used as billing data.
### MB Way[​](https://documentation.ixopay.com/adapters/adyen#mb-way "Direct link to MB Way")  
| Parameter  | Required  | Description  |  
| --- | --- | --- |  
| customer.billingPhone  | true  | Has to be a valid Portuguese phone number. eq. "+351234567890"  |  
| customer.billingCountry  | true  | ISO 3166-1 alpha-2 country code. Has to be "PT".  |  
note
The term "item" refers to an object within the items array. There must be at least one "item," but there is no maximum limit on the number of items allowed.
### Multibanco[​](https://documentation.ixopay.com/adapters/adyen#multibanco "Direct link to Multibanco")  
| Parameter  | Required  | Description  |  
| --- | --- | --- |  
| customer.billingCountry  | true  | customer.shippingCountry should be PL  |  
| currency  | true  | EUR  |  
### PayPay[​](https://documentation.ixopay.com/adapters/adyen#paypay "Direct link to PayPay")  
| Parameter  | Required  | Description  |  
| --- | --- | --- |  
| currency  | true  | JPY  |  
### Pay-Easy Online Banking[​](https://documentation.ixopay.com/adapters/adyen#pay-easy-online-banking "Direct link to Pay-Easy Online Banking")
#### Request mapping[​](https://documentation.ixopay.com/adapters/adyen#request-mapping-1 "Direct link to Request mapping")
For more details see [Adyen Documentation](https://docs.adyen.com/payment-methods/econtext-konbini/api-only/?tab=1#make-payment)  
| Parameter  | Required  | Description  |  
| --- | --- | --- |  
| currency  | true  | JPY  |  
| successUrl  | true  | Adyen requires this field, but the customer will not be redirected back to the merchant upon success.  |  
| customer.firstName  | true  | The customer’s first name, including any middle names  |  
| customer.lastName  | true  | The customer’s last name.  |  
| customer.email  | true  | The customer’s email address.  |  
| customer.billingPhone  | true  | Must be a valid Japanese phone number (10–11 digits).  |  
| extraData.shopperLocale  | true  | Language and country code to be used in the payment. Should usually be `ja-JP`.  |  
## Marketplace splits[​](https://documentation.ixopay.com/adapters/adyen#marketplace-splits "Direct link to Marketplace splits")
Sending the transaction [splits](https://documentation.ixopay.com/api/transaction/debit) to Adyen with the connector option `sendTransactionSplits`, including the Adyen account of each split in `splits[].extraData`, is described in the Marketplace splits section of the Adyen adapter page in the User Manual.
The gateway generates the `reference` of each Adyen split (the commission has a reference of its own) and uses it to match the splits in the [split settlement](https://documentation.ixopay.com/adapters/adyen#split-settlement).
Captures and refunds are sent with splits as well. A capture or refund that contains splits must use the `identification` of the original transaction's splits, otherwise it is rejected (see [Split](https://documentation.ixopay.com/api/transaction/debit)). With `sendTransactionSplits` enabled, a capture or refund of the full amount without splits takes over the splits of the original transaction, including their references. It is sent without splits instead when the merchants of the original splits would no longer be accepted for a split (e.g. a seller has been disabled or linked to another operator since). A partial capture or refund without splits, and a capture of an incremental authorization without splits, are sent without splits.
On AdyenCheckoutPci, a request that contains `extraData.splits` is sent with those splits instead. Their references are the ones given in the request, so they cannot be matched in the split settlement: with `processSplitPaymentData` enabled, such transactions are settled as a whole with a "Splits" conflict.
## Settlement options[​](https://documentation.ixopay.com/adapters/adyen#settlement-options "Direct link to Settlement options")
The following options of the Adyen settlement (post-processing) configuration are off by default.  
| Option  | Description  |  
| --- | --- |  
| `processSplitPaymentData`  | Settles each transaction split individually from the "Split Payment Data" column of the settlement detail report. Add `SplitPaymentData` to `additionalColumns`. A reported split is matched to the transaction split by type (`BalanceAccount` → item, `Commission` → commission) and by the reference the gateway sent to Adyen with `sendTransactionSplits`. See [Split settlement](https://documentation.ixopay.com/adapters/adyen#split-settlement).  |  
| `processBalancePlatformTransfers`  | Creates a `balance-platform-transfer` line item for each `BalancePlatformTransfer` row of the settlement detail report, titled with the row's `modificationReference`.  |  
### Split settlement[​](https://documentation.ixopay.com/adapters/adyen#split-settlement "Direct link to Split settlement")
Split settlement is all-or-nothing per transaction. The transaction is settled as a whole, without per-split settlements, when a reported split cannot be matched to exactly one transaction split, e.g. because it has no reference or a reference the gateway did not generate. This also applies to splits of transactions created before the gateway generated split references. In this case the transaction is marked as conflicted and the Provider Settlement page shows the reason as a "Splits" conflict. A matched split whose reported amount differs from the transaction split is shown as a conflict as well.
A transaction split that Adyen does not report gets no settlement of its own. This does not cause a "Splits" conflict: the reported splits are still settled individually.
When the reported splits are in a different currency than the settlement (e.g. after a currency conversion), they are ignored and the transaction is settled as a whole without a conflict. The same applies when the "Split Payment Data" of a row cannot be read, e.g. when it is not valid JSON or an item has an unknown type or lacks its amount or currency.