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

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/troubleshooting/complex-barcode-troubleshooting.example.js" target="_blank" rel="noopener noreferrer">complex-barcode-troubleshooting.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/complex/troubleshooting/complex-barcode-troubleshooting.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { generate, readOne } = require('./examples/common/helpers');

const { EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
const { ComplexCodetextReader, SwissQRCodetext } = asposebarcode.complexBarcode;
```

## Diagnose recognized text and validation separately

First check the recognized type and payload. For Swiss QR, use the Swiss QR parser on complete QR text. A plain QR may be readable yet lack the expected payment fields.

```javascript
test("Diagnose recognized text and validation separately", () => {
    const ordinary = generate(EncodeTypes.QR, 'https://example.com/');
    const result = readOne(ordinary, DecodeType.QR, 'https://example.com/');
    assert.equal(ComplexCodetextReader.tryDecodeSwissQR(result.getCodeText()), null);

    const missingFields = new SwissQRCodetext();
    assert.throws(() => missingFields.getConstructedCodetext());
});
```

The first check passes an ordinary QR Code to the Swiss QR decoder. The symbol is readable, but its text contains no Swiss QR payment details, so the decoder returns `null`.

The second check calls `getConstructedCodetext()` on an empty Swiss QR model. The library can print `Account must be a valid IBAN.` during this test. The assertion expects an exception because the payment account is missing. For a real payment, check the account, creditor and reference before adjusting the image settings.

In evaluation mode, recognized text can be masked. Use the original unmasked payload to check the parser separately from image recognition.
