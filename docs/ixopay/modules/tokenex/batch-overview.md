---
title: Batch Tokenization Overview
summary: ' Batch tokenization  Batch Tokenization Overview'
tags:
- batch-tokenization-https-documentation-ixopay-com-modules-docs-tokenex-batch-overview-batch-overview-direct-link-batch-tokenization
- batch-tokenization-https-documentation-ixopay-com-modules-docs-tokenex-batch-overview-batch-direct-link-batch-tokenization
- xml
- tokenization
- tokenex
- ixopay
source_url: https://documentation.ixopay.com/modules/docs/tokenex/batch-overview
portal: ixopay-modules
updated: '2026-12-07'
related: []
---

* Batch tokenization
  * Batch Tokenization Overview

# Batch Tokenization Overview
## What is Batch Tokenization?[​](https://documentation.ixopay.com/modules/docs/tokenex/batch-overview#batch-overview "Direct link to What is Batch Tokenization?")
The Batch solution is used to process files via the TokenEx Data Protection Platform. Batch sends and receives file jobs via the Secure File Transfer Protocol (SFTP) on port 22 to process batch files. This process can be used to tokenize or detokenize data elements within the file and can parse most file formats, including comma-separated value (CSV), delimited files, tagged files, standard XML, fixed-width files, and full-width file formats.
TokenEx does offer a standard file format that does not require the creation of a custom file mapping and the associated cost.
danger
The maximum unencrypted/uncompressed file size limit is 2GB.
![MFT File Example #1 — Standard Batch File Format](https://documentation.ixopay.com/modules/assets/images/MFT-file-example-1-0f287a6582e803aca4c93105e4f76874.jpg)
_Standard Batch File Format_
## How do I use Batch Tokenization?[​](https://documentation.ixopay.com/modules/docs/tokenex/batch-overview#using-batch "Direct link to How do I use Batch Tokenization?")
To use Batch, the client must upload the file to be processed to the appropriate SFTP directory and folder. Typically, a client will be provisioned folders specifying the type of job such as tokenization, detokenization, or deletion, and each job folder will have two sub-folders (input and output). To setup Batch, a client will need to provide the TokenEx Client Services team with a sample file for each unique file format the client wishes to process via Batch. A programmatic mapping and an identifier will be given to that file format, so that TokenEx can process uploaded files in production.
![MFT File Example #2 — Batch Directory Structure](https://documentation.ixopay.com/modules/assets/images/MFT-file-example-2-5d567ab2ae3c12edb27561a6c247dd60.jpg)
_Batch Directory Structure_