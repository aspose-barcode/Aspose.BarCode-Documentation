---
title: "Detect Encoding"
description: "Enable automatic text encoding detection or take responsibility for decoding the raw bytes."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
url: /nodejsjava/developer-guide/barcode-recognition/special-parameters/detect-encoding/
---

# Detect Encoding

Enable automatic text encoding detection or take responsibility for decoding the raw bytes.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/detect-encoding.example.js" target="_blank" rel="noopener noreferrer">detect-encoding.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/special-parameters/detect-encoding.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { generate, licensed, readOne } = require('./examples/common/helpers');

const { ECIEncodings, EncodeTypes, QREncodeMode } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
```

## Compare text detection and raw bytes

Use `setDetectEncoding(true)` to enable automatic character encoding detection. Pass `false` when your application applies its own encoding rules to `getCodeBytes()`.

```javascript
test("Compare text detection and raw bytes", () => {
    const text = 'Café 東京';
    const image = generate(EncodeTypes.QR, text, parameters => {
        const qr = parameters.getBarcode().getQR();
        qr.setEncodeMode(QREncodeMode.ECI);
        qr.setECIEncoding(ECIEncodings.UTF8);
    });
    readOne(image, DecodeType.QR, text, {
        configure: reader => reader.getBarcodeSettings().setDetectEncoding(true)
    });

    const raw = readOne(image, DecodeType.QR, undefined, {
        configure: reader => reader.getBarcodeSettings().setDetectEncoding(false)
    });
    const bytes = Buffer.from(raw.getCodeBytes());
    assert.ok(bytes.length > 0);
    if (licensed) {
        assert.equal(bytes.toString('utf8'), text);
    }
});
```
