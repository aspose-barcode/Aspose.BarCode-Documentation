---
title: "Choose a Barcode Symbology"
type: docs
description: "Choose a barcode type that fits your data, the available space and the receiving scanner."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/supported-barcode-types/
---

# Choose a Barcode Symbology

Choose a barcode type that fits your data, the available space and the receiving scanner.

## Start with the data

| Requirement | Example | Input to check |
| --- | --- | --- |
| Retail product identifier | EAN-13 | Supply a valid GTIN and verify the check digit. |
| Short inventory label | Code 39 | Use its uppercase alphabet, digits and permitted punctuation. |
| Product details with a lot number | GS1-128 | Include the required Application Identifiers and field lengths. |
| Multilingual text | QR Code | Choose the character encoding expected by the reader. |
| Binary payload | QR Code in binary mode | Compare bytes after recognition. |

| EAN-13 | GS1-128 | QR Code |
| --- | --- | --- |
| ![EAN-13](ean13.png) | ![GS1-128](gs1code128.png) | ![QR Code](qrcode.png) |

Code 39 has a restricted character set. The size of that alphabet does not define a maximum message length. The available print width and required module size constrain a practical label.

## Set or replace the payload

Pass an `EncodeTypes` value to `BarcodeGenerator`. Use `setCodeText()` to change the payload and `setBarcodeType()` to switch to another symbology. If the application supplies arbitrary bytes, choose a compatible encoding such as QR binary mode and verify the decoded bytes with `getCodeBytes()`.

For the complete example, see [Barcode Symbology and Text](/barcode/nodejsjava/developer-guide/barcode-generation/symbology-and-text/) or open <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/symbology-codetext/symbology-and-text.example.js" target="_blank" rel="noopener noreferrer">symbology-and-text.example.js</a> on GitHub.

Use the matching `DecodeType` when reading a known label. Check the [list of supported barcode types](/barcode/nodejsjava/barcode-types/) when a workflow needs both generation and recognition.

## Compare symbol shapes

Check whether the reader supports each candidate and how much room the label allows. These illustrations use different payloads.

| Interleaved 2 of 5 | Code 11 |
| --- | --- |
| ![Interleaved 2 of 5](interleaved2of5.png) | ![Code 11](code11.png) |

| PDF417 | Compact PDF417 |
| --- | --- |
| ![PDF417](pdf417.png) | ![Compact PDF417](compactpdf417.png) |

| Data Matrix | Micro QR | Full Aztec |
| --- | --- | --- |
| ![Data Matrix](datamatrix.png) | ![Micro QR](microqr.png) | ![Full Aztec](aztecfull.png) |

For mail, follow the operator’s specification for the barcode type and field layout.

| POSTNET | Royal Mail 4-State Customer Code |
| --- | --- |
| ![POSTNET](postnet.png) | ![Royal Mail 4-State Customer Code](rm4scc.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/overview/generate-gs1-128.example.js" target="_blank" rel="noopener noreferrer">generate-gs1-128.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/overview/generate-qr-code.example.js" target="_blank" rel="noopener noreferrer">generate-qr-code.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/choose-symbology/work-with-symbology-types.example.js" target="_blank" rel="noopener noreferrer">work-with-symbology-types.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodegenerator/" target="_blank" rel="noopener noreferrer">BarcodeGenerator</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcoderesult/" target="_blank" rel="noopener noreferrer">BarCodeResult</a>
