---
title: "Configure Barcode Recognition Settings"
type: docs
description: "Choose how the reader validates checksums and interprets the data stored in a symbol."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
url: /nodejsjava/barcode-reading-settings/
---

# Configure Barcode Recognition Settings

Choose how the reader validates checksums and interprets the data stored in a symbol.

Call `reader.getBarcodeSettings()` before `readBarCodes()` to configure decoding. Image search and recovery settings belong to `QualitySettings`.

## Check an optional checksum

A Code 39 label can carry an optional check character. Choose a policy that matches the system that printed the label.

| ChecksumValidation value | Effect on the Code 39 samples |
| --- | --- |
| `DEFAULT` | Reads the ordinary sample under the default policy. |
| `OFF` | Reads it without requiring an optional checksum. |
| `ON` | Rejects the ordinary sample and accepts the sample with a valid check character. |

For the complete example, see [Checksum Validation](/barcode/nodejsjava/developer-guide/barcode-recognition/special-parameters/checksum-validation/) or open <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/checksum-validation.example.js" target="_blank" rel="noopener noreferrer">checksum-validation.example.js</a> on GitHub.

For the checked sample, the assertion expects `QUICK-START-39C`, including the check character `C`. Other symbologies can have mandatory checksums and different rules for returning check digits.

## Interpret the payload

- Use `setStripFNC(true)` to remove function characters. The default setting is `false`. See [Strip FNC](/barcode/nodejsjava/developer-guide/barcode-recognition/special-parameters/strip-fnc/) for an example with GS1-128. Verify the separators required by the receiving application before stripping them.
- Use `setDetectEncoding()` to control encoding detection. Retain `getCodeBytes()` when the original bytes matter.
- For Australia Post, use `getAustraliaPost()` to match the customer information table used by the sender.

## Handle Australia Post fill patterns

The C table can interpret trailing fill patterns as data. For example, three final `3` bar states can decode to the letter `z`. Call `setIgnoreEndingFillingPatternsForCTable(true)` on the Australia Post settings if the sender uses those states for padding. Verify labels with meaningful trailing characters before enabling this option.

## Match the settings to the data

Function characters in Code 128, character encoding in QR Code and customer information in Australia Post require different decisions. Check the expected output with the system that created the label.

| Code 128 with function characters | QR Code with multilingual text |
| --- | --- |
| ![Code 128 with function characters](code128fnc.png) | ![QR Code with multilingual text](qrdetectencoding.png) |

For Australia Post, confirm which interpretation applies to the customer information field. See [Australia Post Parameters](/barcode/nodejsjava/developer-guide/barcode-recognition/special-parameters/australian-post-parameters/) for a working example.

| C table | N table |
| --- | --- |
| ![C table](australiapostctable.png) | ![N table](australiapostntable.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/detect-encoding.example.js" target="_blank" rel="noopener noreferrer">detect-encoding.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/strip-fnc.example.js" target="_blank" rel="noopener noreferrer">strip-fnc.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/australian-post-parameters.example.js" target="_blank" rel="noopener noreferrer">australian-post-parameters.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodereader/" target="_blank" rel="noopener noreferrer">BarCodeReader</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodesettings/" target="_blank" rel="noopener noreferrer">BarcodeSettings</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/australiapostsettings/" target="_blank" rel="noopener noreferrer">AustraliaPostSettings</a>
