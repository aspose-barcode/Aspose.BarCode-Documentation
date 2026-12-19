---
title: "Generate QR Codes"
description: "Set QR module size and error correction, encode Unicode, and generate compact Micro QR symbols."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
url: /nodejsjava/developer-guide/barcode-generation/generate-qr-code/
---

# Generate QR Codes

Set QR module size and error correction, encode Unicode, and generate compact Micro QR symbols.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/overview/generate-qr-code.example.js" target="_blank" rel="noopener noreferrer">generate-qr-code.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/barcode-generation/overview/generate-qr-code.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { generate, readOne, save } = require('./examples/common/helpers');

const {
    BarcodeGenerator,
    ECIEncodings,
    EncodeTypes,
    MicroQRVersion,
    QREncodeMode,
    QRErrorLevel
} = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
```

## Generate QR with error correction

The X-dimension sets the QR module size. Higher error correction uses more capacity for recovery, so check the resulting symbol size with the actual payload.

```javascript
test("Generate QR with error correction", () => {
    const generator = new BarcodeGenerator(EncodeTypes.QR, 'https://example.com/quick-start');
    const barcode = generator.getParameters().getBarcode();
    barcode.getXDimension().setPixels(5);
    barcode.getQR().setErrorLevel(QRErrorLevel.LEVEL_Q);
    readOne(save(generator, 'qr', 'url.png'), DecodeType.QR, 'https://example.com/quick-start');
});
```

## Encode Unicode using UTF-8 ECI

ECI identifies the character encoding for a reader that supports it. The example selects UTF-8 explicitly.

```javascript
test("Encode Unicode using UTF-8 ECI", () => {
    const text = 'QR Café 東京';
    const image = generate(EncodeTypes.QR, text, parameters => {
        const qr = parameters.getBarcode().getQR();
        qr.setEncodeMode(QREncodeMode.ECI);
        qr.setECIEncoding(ECIEncodings.UTF8);
    });
    readOne(image, DecodeType.QR, text);
});
```

## Generate a Micro QR symbol

Select `EncodeTypes.MICRO_QR` for a Micro QR symbol and pick a version that can store the payload and error correction level.

```javascript
test("Generate a Micro QR symbol", () => {
    const image = generate(EncodeTypes.MICRO_QR, '12345', parameters => {
        const barcode = parameters.getBarcode();
        barcode.getXDimension().setPixels(6);
        barcode.getQR().setMicroQRVersion(MicroQRVersion.M3);
        barcode.getQR().setErrorLevel(QRErrorLevel.LEVEL_L);
    });
    readOne(image, DecodeType.MICRO_QR, '12345');
});
```
