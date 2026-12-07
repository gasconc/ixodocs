---
title: Versioning & Compatibility
summary: The Payment Agent reports its version at GET /health version, plus buildSha.
  The documentation in this folder matches the version named in the Release Noteshttps://documentation.ixopay.com/modules/docs/payment-agent/support/release-notes.
tags:
- version-numbers-https-documentation-ixopay-com-modules-docs-payment-agent-support-versioning-compatibility-version-numbers-direct-link-version-numbers
- build-integration-tolerate-change-https-documentation-ixopay-com-modules-docs-payment-agent-support-versioning-compatibility-build-integration-tolerate-change-direct-link-build-integration-tolerate-change
- deprecation-https-documentation-ixopay-com-modules-docs-payment-agent-support-versioning-compatibility-deprecation-direct-link-deprecation
- api
- ixopay
source_url: https://documentation.ixopay.com/modules/docs/payment-agent/support/versioning-and-compatibility
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Support
  * Versioning

# Versioning & Compatibility
## Version numbers[​](https://documentation.ixopay.com/modules/docs/payment-agent/support/versioning-and-compatibility#version-numbers "Direct link to Version numbers")
The Payment Agent reports its version at `GET /health` (`version`, plus `buildSha`). The documentation in this folder matches the version named in the [Release Notes](https://documentation.ixopay.com/modules/docs/payment-agent/support/release-notes). The discovery manifest carries its own schema version.
While the product is `0.x`, behavior can change between minor versions. Before adopting a new version, read the release notes and re-run the [Sandbox test plan](https://documentation.ixopay.com/modules/docs/payment-agent/testing-and-go-live/sandbox-and-testing) against it.
## Build your integration to tolerate change[​](https://documentation.ixopay.com/modules/docs/payment-agent/support/versioning-and-compatibility#build-your-integration-to-tolerate-change "Direct link to Build your integration to tolerate change")
  * **Ignore unknown response fields.** New fields can appear in any release.
  * **Branch on`error` and `errorCategory`, never on `message` text.**
  * **Pin your assumptions in tests** (the sandbox plan is a good start) so a behavior change fails your build, not your checkout.
  * **Don't depend on field order or on undocumented fields or endpoints.** Routes under `/v1/internal/` are not part of the public API.
  * **Compare against`/health`.** Log the `version` you integrated against and alert when it changes.
  * **The Invoice Hash algorithm is part of the contract.** If it ever changes, it will be called out as a breaking change.

## Deprecation[​](https://documentation.ixopay.com/modules/docs/payment-agent/support/versioning-and-compatibility#deprecation "Direct link to Deprecation")
[IXOPAY](https://www.ixopay.com) announces breaking changes and removals in the release notes and to your integration manager. Ask your manager for the notice period that applies to your agreement.