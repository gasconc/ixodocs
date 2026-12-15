---
title: American Express
summary: ' American Express'
tags:
- connect-amex-https-documentation-ixopay-com-modules-docs-payments-intelligence-integrations-americanexpress-connect-amex-direct-link-connect-amex
- required-access-credentials-https-documentation-ixopay-com-modules-docs-payments-intelligence-integrations-americanexpress-required-access-credentials-direct-link-required-access-credentials
- importing-historical-data-https-documentation-ixopay-com-modules-docs-payments-intelligence-integrations-americanexpress-importing-historical-data-direct-link-importing-historical-data
- available-reports-https-documentation-ixopay-com-modules-docs-payments-intelligence-integrations-americanexpress-available-reports-direct-link-available-reports
- ixopay
- chargeback
- settlement
- congrify
- reconciliation
source_url: https://documentation.ixopay.com/modules/docs/payments-intelligence/integrations/americanexpress
portal: ixopay-modules
updated: '2026-12-15'
related: []
---

* Integrations
  * American Express

# American Express
American Express (Amex) is a global payments company that runs its own card network and issues credit and charge cards. Businesses of all sizes accept Amex cards to reach cardholders with high spending power, both online and in person.
## How to connect with Amex[​](https://documentation.ixopay.com/modules/docs/payments-intelligence/integrations/americanexpress#how-to-connect-with-amex "Direct link to How to connect with Amex")
To connect with Amex you need the SFTP credentials used to receive your Amex reports. If you need guidance, please contact their support.
### Required access credentials[​](https://documentation.ixopay.com/modules/docs/payments-intelligence/integrations/americanexpress#required-access-credentials "Direct link to Required access credentials")
  1. Account Name The name of Amex's Account
  2. Username The SFTP username provided by Amex
  3. Password The SFTP password provided by Amex

## Importing Historical Data[​](https://documentation.ixopay.com/modules/docs/payments-intelligence/integrations/americanexpress#importing-historical-data "Direct link to Importing Historical Data")
During the onboarding process with IXOPAY Payments Intelligence (formerly Congrify), you can import historical data from Amex. Please reach out to the IXOPAY Payments Intelligence team to confirm which data can be historically downloaded.
## Available Reports[​](https://documentation.ixopay.com/modules/docs/payments-intelligence/integrations/americanexpress#available-reports "Direct link to Available Reports")
The following report is available for the Amex integration and will provide the necessary data for a successful integration with IXOPAY Payments Intelligence. Please ensure that you select this report when configuring your Amex connection:
  * Via SFTP Amex Global Reconciliation Report (AMEX_GLOBAL_RECONCILIATION_REPORT) (settlements): the daily file with your payment and settlement details, including chargebacks and adjustments. Amex only sends it on days when a payment is due.
  * Other Amex files (US and Canada) Amex also provides dispute files, such as inquiry notifications (INQ02) and chargeback notifications (CBNOT). Their availability depends on your Amex setup.

  * [How to connect with Amex](https://documentation.ixopay.com/modules/docs/payments-intelligence/integrations/americanexpress#how-to-connect-with-amex)
    * [Required access credentials](https://documentation.ixopay.com/modules/docs/payments-intelligence/integrations/americanexpress#required-access-credentials)
  * [Importing Historical Data](https://documentation.ixopay.com/modules/docs/payments-intelligence/integrations/americanexpress#importing-historical-data)
  * [Available Reports](https://documentation.ixopay.com/modules/docs/payments-intelligence/integrations/americanexpress#available-reports)