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

Pass an `EncodeTypes` value to `BarcodeGenerator`. The first test changes the text before rendering. The second passes a `Buffer` in binary mode and, with a license, compares the original bytes with `getCodeBytes()`.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/symbology-codetext/symbology-and-text.example.js" target="_blank" rel="noopener noreferrer">symbology-and-text.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/generation/symbology-codetext/symbology-and-text.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { licensed, png, readOne } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes, QREncodeMode } = asposebarcode.generation;
const { BarCodeReader, DecodeType } = asposebarcode.recognition;

test("Set the symbology and payload", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'INITIAL');
    generator.setCodeText('ITEM-39');
    readOne(png(generator), DecodeType.CODE_39, 'ITEM-39');
});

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

Use the matching `DecodeType` when reading a known label. Check the [list of supported barcode types](/barcode/nodejsjava/barcode-types/) when a workflow needs both generation and recognition.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/overview/generate-gs1-128.example.js" target="_blank" rel="noopener noreferrer">generate-gs1-128.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/overview/generate-qr-code.example.js" target="_blank" rel="noopener noreferrer">generate-qr-code.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/choose-symbology/work-with-symbology-types.example.js" target="_blank" rel="noopener noreferrer">work-with-symbology-types.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodegenerator/" target="_blank" rel="noopener noreferrer">BarcodeGenerator</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcoderesult/" target="_blank" rel="noopener noreferrer">BarCodeResult</a>
