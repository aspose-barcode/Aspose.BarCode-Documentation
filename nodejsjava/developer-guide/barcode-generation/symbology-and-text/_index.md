---
title: "Barcode Symbology and Text"
description: "Set the barcode text, switch from Code 39 to Code 128, and encode binary data in a QR Code."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/developer-guide/barcode-generation/symbology-and-text/
---

# Barcode Symbology and Text

Set the barcode text, switch from Code 39 to Code 128, and encode binary data in a QR Code.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/symbology-codetext/symbology-and-text.example.js" target="_blank" rel="noopener noreferrer">symbology-and-text.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/barcode-generation/symbology-codetext/symbology-and-text.example.js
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

## Select Code 39 and update the payload

Choose the symbology in the constructor. Call `setCodeText()` to replace `INITIAL` with `ITEM-39` before generating the image.

```javascript
test("Select Code 39 and update the payload", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'INITIAL');
    generator.setCodeText('ITEM-39');
    readOne(png(generator), DecodeType.CODE_39, 'ITEM-39');
});
```

## Switch from Code 39 to Code 128

Call `setBarcodeType()` on the same generator. The test checks that the new type is Code 128, the text is unchanged and the resulting image can be read as Code 128. Choose data that both types support.

```javascript
test("Change the symbology and keep the payload", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'ITEM-39');
    generator.setBarcodeType(EncodeTypes.CODE_128);
    assert.equal(generator.getBarcodeType(), EncodeTypes.CODE_128);
    assert.equal(generator.getCodeText(), 'ITEM-39');
    readOne(png(generator), DecodeType.CODE_128, 'ITEM-39');
});
```

## Encode binary data

For a QR Code, select binary mode and pass a `Buffer` to `setCodeText()`. The test checks the result count and type. With a license, it also compares the decoded bytes with the input. For Unicode strings, see [Generate QR Codes](/barcode/nodejsjava/developer-guide/barcode-generation/generate-qr-code/).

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
