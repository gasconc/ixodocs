---
title: Alignet
summary: This page provides an overview of the payments methods provided by the Alignet
  adapter in the IXOPAY platform. It also includes a full list of all configuration
  options available to you when integrating Alignet within your payments landscape,
  as well as an overview of the parameters required when su
tags:
- payment-methods-https-documentation-ixopay-com-adapters-alignet-pci-payment-methods-direct-link-payment-methods
- debit-parameters-https-documentation-ixopay-com-adapters-alignet-pci-debit-parameters-direct-link-debit-parameters
- register-parameters-https-documentation-ixopay-com-adapters-alignet-pci-register-parameters-direct-link-register-parameters
- api
- pci
- ixopay
- refund
- iframe
- credit-card
- transaction
source_url: https://documentation.ixopay.com/adapters/alignet-pci
portal: ixopay-dev
updated: '2026-12-15'
related: []
---

* Alignet

# Alignet
This page provides an overview of the payments methods provided by the Alignet adapter in the IXOPAY platform. It also includes a full list of all configuration options available to you when integrating Alignet within your payments landscape, as well as an overview of the parameters required when submitting a transaction via IXOPAY's API.
## Payment Methods[​](https://documentation.ixopay.com/adapters/alignet-pci#payment-methods "Direct link to Payment Methods")  
| Payment Method  | TransactionFlows  | Transaction Types  |  
| --- | --- | --- |  
| CreditCard  | iFrame Form & payment.js Integration  | Debit, Refund, Register, Deregister  |  
## Debit Parameters[​](https://documentation.ixopay.com/adapters/alignet-pci#debit-parameters "Direct link to Debit Parameters")  
| Name  | Type  | Required  | Description  |  
| --- | --- | --- | --- |  
| description  | string  | false  | Description of the transaction.  |  
| extraData.cardHolderEmail  | string  | **true**  | Cardholder's email.  |  
| extraData.cardHolderIdentityDocumentCountry  | string  | **true**  | Cardholder's ID country.  |  
| extraData.cardHolderIdentityDocumentType  | string  | **true**  | Cardholder's ID type.  |  
| extraData.cardHolderIdentityDocumentIdentifier  | string  | **true**  | Cardholder's ID number.  |  
| customer.firstName  | string  | **true**  | Billing's first name  |  
| customer.lastName  | string  | **true**  | Billing's last name  |  
| customer.email  | string  | **true**  | Billing’s email.  |  
| customer.billingAddress1  | string  | **true**  | Billing’s address line 1.  |  
| customer.billingAddress2  | string  | **true**  | Billing’s address line 2.  |  
| customer.city  | string  | **true**  | Billing’s city.  |  
| customer.postCode  | string  | **true**  | Billing’s post code.  |  
| customer.state  | string  | **true**  | Billing’s city.  |  
| customer.country  | string  | **true**  | Billing’s ISO country code.  |  
| customer.shippingFirstName  | string  | false  | Shipping’s first name.  |  
| customer.shippingLastName  | string  | false  | Shipping’s last name.  |  
| customer.shippingEmail  | string  | false  | Shipping’s email.  |  
| customer.shippingAddress1  | string  | false  | Shipping’s address line 1.  |  
| customer.shippingAddress2  | string  | false  | Shipping’s address line 2.  |  
| customer.shippingCity  | string  | false  | Shipping’s city.  |  
| customer.shippingPostCode  | string  | false  | Shipping’s pst code.  |  
| customer.shippingState  | string  | false  | Shipping’s sate.  |  
| customer.shippingCountry  | string  | false  | Shipping’s ISO country code.  |  
| customer.extraData.phoneCode  | string  | false  | Billing’s phone country.  |  
| customer.extraData.phoneSubscriber  | string  | false  | Billing’s phone Number.  |  
| customer.extraData.shippingPhoneCode  | string  | false  | Shipping’s phone Country Code.  |  
| customer.extraData.shippingPhoneSubscriber  | string  | false  | Shipping’s phone Number.  |  
## Register Parameters[​](https://documentation.ixopay.com/adapters/alignet-pci#register-parameters "Direct link to Register Parameters")  
| Name  | Type  | Required  | Description  |  
| --- | --- | --- | --- |  
| extraData.cardHolderEmail  | string  | **true**  | Cardholder's email.  |  
| extraData.cardHolderIdentityDocumentCountry  | string  | **true**  | Country of the cardholder's identity document in ISO format.  |  
| extraData.cardHolderIdentityDocumentType  | string  | **true**  | Cardholder's ID type (DNI, CE, PASSPORT).  |  
| extraData.cardHolderIdentityDocumentIdentifier  | string  | **true**  | Cardholder's ID number.  |  
| customer.identification  | string  | **true**  | Internal user identifier to the merchant.  |