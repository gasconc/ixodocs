---
title: Validating the Token HMAC
summary: ' Mobile Solutions  Validating the Token HMAC'
tags:
- hmac
- tokenex
- ixopay
source_url: https://documentation.ixopay.com/modules/docs/tokenex/validating-the-token-hmac
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Mobile Solutions
  * [Usage](https://documentation.ixopay.com/modules/docs/tokenex/usage)
  * Validating the Token HMAC

# Validating the Token HMAC
To validate the token has not been tampered with by the client, TokenEx performs an **[Hash-based Message Authentication Code](https://en.wikipedia.org/wiki/Hash-based_message_authentication_code)** (specifically **HMAC-SHA256**) of the token value returned in the response using your Client Secret . To validate message authenticity, simply perform the **HMAC-SHA256** function on the token value using your Client Secret as the HMAC key and validate it matches the value returned from our server. The validation should be performed on your server (**not** on the mobile device).