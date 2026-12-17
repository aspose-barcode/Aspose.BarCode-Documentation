---
title: "Troubleshoot Complex Barcodes"
description: "Separate carrier recognition, structured payload decoding, and standard-specific validation."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 100
url: /nodejsjava/developer-guide/complex-barcode/troubleshooting/
---

# Troubleshoot Complex Barcodes

Separate carrier recognition, structured payload decoding, and standard-specific validation.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/troubleshooting/complex-barcode-troubleshooting.example.js" target="_blank" rel="noopener noreferrer">complex-barcode-troubleshooting.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/complex/troubleshooting/complex-barcode-troubleshooting.example.js
```

## Diagnose recognized text and validation separately

First check the recognized type and payload. For Swiss QR, use the Swiss QR parser on complete QR text. A plain QR may be readable yet lack the expected payment fields.

```javascript
const ordinary = generate(EncodeTypes.QR, 'https://example.com/');
const result = readOne(ordinary, DecodeType.QR, 'https://example.com/');
assert.equal(ComplexCodetextReader.tryDecodeSwissQR(result.getCodeText()), null);

const missingFields = new SwissQRCodetext();
assert.throws(() => missingFields.getConstructedCodetext());
```

When construction fails, inspect mandatory fields and country- or standard-specific value ranges before changing the image parameters. For evaluation-mode scans, use the original unmasked text to isolate a parser issue.
