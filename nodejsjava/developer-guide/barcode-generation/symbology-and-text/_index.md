---
title: "Barcode Symbology and Text"
description: "Select an encoding type and choose between string, Unicode ECI, and binary input."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 80
url: /nodejsjava/developer-guide/barcode-generation/symbology-and-text/
---

# Barcode Symbology and Text

Select an encoding type and choose between string, Unicode ECI, and binary input.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/symbology-codetext/symbology-and-text.example.js" target="_blank" rel="noopener noreferrer">symbology-and-text.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/generation/symbology-codetext/symbology-and-text.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { licensed, png, readOne } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes, QREncodeMode } = asposebarcode.generation;
const { BarCodeReader, DecodeType } = asposebarcode.recognition;
```

## Set the symbology and payload

Choose the symbology that fits your payload and scanner. Use `setCodeText()` when the payload is available after constructing the generator.

```javascript
test("Set the symbology and payload", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'INITIAL');
    generator.setCodeText('ITEM-39');
    readOne(png(generator), DecodeType.CODE_39, 'ITEM-39');
});
```

## Encode binary data

Pass a `Buffer` for binary data. For QR, select binary mode and compare the raw decoded bytes. Use the UTF-8 ECI example under Generate QR Code for a Unicode string.

```javascript
test("Encode binary data", () => {
    const bytes = Buffer.from([0x00, 0x41, 0xe9, 0xff]);
    const generator = new BarcodeGenerator(EncodeTypes.QR, '');
    generator.getParameters().getBarcode().getQR().setEncodeMode(QREncodeMode.BINARY);
    generator.setCodeText(bytes);
    const reader = new BarCodeReader(png(generator), null, DecodeType.QR);
    const results = reader.readBarCodes();
    assert.equal(results.length, 1);
    assert.equal(results[0].getCodeType(), DecodeType.QR);
    const result = results[0];
    if (licensed) {
        assert.deepEqual(Buffer.from(result.getCodeBytes()), bytes);
    }
});
```
