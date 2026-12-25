---
title: "Recognition and Decoding"
description: "Distinguish image recognition from interpretation of complex barcode data."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 35
url: /nodejsjava/developer-guide/complex-barcode/concepts/recognition-decoding/
---

# Recognition and Decoding

Distinguish image recognition from interpretation of complex barcode data.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/concepts/recognition-decoding.example.js" target="_blank" rel="noopener noreferrer">recognition-decoding.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/complex/concepts/recognition-decoding.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { generate, readOne } = require('./examples/common/helpers');

const { EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
const { ComplexCodetextReader } = asposebarcode.complexBarcode;
```

## Try the Swiss QR parser on an ordinary QR Code

Recognition returns the carrier symbology and payload. A standard-specific decoder can reject the payload if it does not conform to that standard, even when image recognition succeeds.

```javascript
test("Recognize an ordinary QR and try the Swiss QR parser", () => {
    const source = generate(EncodeTypes.QR, 'https://example.com/');
    const result = readOne(source, DecodeType.QR, 'https://example.com/');
    assert.equal(result.getCodeType(), DecodeType.QR);
    const decoded = ComplexCodetextReader.tryDecodeSwissQR(result.getCodeText());
    assert.equal(decoded, null);
});
```
