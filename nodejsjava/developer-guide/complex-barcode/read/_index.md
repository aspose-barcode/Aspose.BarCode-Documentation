---
title: "Read Complex Barcodes"
description: "Read a carrier barcode, pass its text to the correct decoder, and inspect business fields."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 30
url: /nodejsjava/developer-guide/complex-barcode/read/
---

# Read Complex Barcodes

Read a carrier barcode, pass its text to the correct decoder, and inspect business fields.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/read/read-complex-barcodes.example.js" target="_blank" rel="noopener noreferrer">read-complex-barcodes.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/complex/read/read-complex-barcodes.example.js
```

The sample data comes from <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/sample-models.js" target="_blank" rel="noopener noreferrer">sample-models.js</a>.

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { licensed, png, readOne } = require('./examples/common/helpers');
const { createSwissQR } = require('./examples/complex/sample-models');

const { DecodeType } = asposebarcode.recognition;
const { ComplexBarcodeGenerator, ComplexCodetextReader } = asposebarcode.complexBarcode;
```

## Recognize and interpret Swiss QR payment data

Request QR recognition for Swiss QR. Use `tryDecodeSwissQR()` on the recognized text and check the returned model before reading the bill.

```javascript
test("Recognize and interpret Swiss QR payment data", () => {
    const codetext = createSwissQR();

    const result = readOne(png(new ComplexBarcodeGenerator(codetext)), DecodeType.QR);
    const payload = licensed ? result.getCodeText() : codetext.getConstructedCodetext();
    const decoded = ComplexCodetextReader.tryDecodeSwissQR(payload);
    assert.ok(decoded);
    assert.equal(decoded.getBill().getAmount(), 100.25);
    assert.equal(decoded.getBill().getReference(), '210000000003139471430009017');
});
```

With a license, the parser receives the text read from the image. In evaluation mode the reader may mask the text, so the parser receives the original constructed payload.
