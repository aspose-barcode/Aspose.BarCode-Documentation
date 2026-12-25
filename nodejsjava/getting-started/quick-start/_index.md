---
title: Quick Start
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
feedback: BARCODECOM
url: /nodejsjava/quick-start
---

Use Aspose.BarCode for Node.js via Java to read images and generate barcodes. Follow [Installation](/barcode/nodejsjava/installation/) to add the package to your own application.

Run `npm ci` once in the examples repository. Each JavaScript block runs independently without the shared test helpers. The linked suites add test assertions. Save one block as `sample.cjs` in the repository root and run `node sample.cjs`.

## Read a barcode from a file

The sample image contains a Code 128 symbol. In evaluation mode, part of the returned text may be masked.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarCodeReader, DecodeType } = asposebarcode.recognition;
const reader = new BarCodeReader('data/quickstart/code128.png', null, DecodeType.CODE_128);
for (const result of reader.readBarCodes()) {
    console.log(result.getCodeTypeName(), result.getCodeText());
}
```

## Generate and read a Unicode QR Code in memory

Specify UTF-8 ECI in the QR settings. Decode the generated Base64 image to a Node.js `Buffer` for recognition.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarcodeGenerator, BarCodeImageFormat, ECIEncodings, EncodeTypes, QREncodeMode } = asposebarcode.generation;
const { BarCodeReader, DecodeType } = asposebarcode.recognition;

const generator = new BarcodeGenerator(EncodeTypes.QR, 'QR Café 東京');
const qr = generator.getParameters().getBarcode().getQR();
qr.setEncodeMode(QREncodeMode.ECI);
qr.setECIEncoding(ECIEncodings.UTF8);
const bytes = Buffer.from(generator.generateBarCodeImage(BarCodeImageFormat.PNG), 'base64');
const reader = new BarCodeReader(bytes, null, DecodeType.QR);
for (const result of reader.readBarCodes()) {
    console.log(result.getCodeText());
}
```

## Save a barcode image and read it back

Save a PNG in the current working directory and read it back from disk.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarcodeGenerator, BarCodeImageFormat, EncodeTypes } = asposebarcode.generation;
const { BarCodeReader, DecodeType } = asposebarcode.recognition;

const generator = new BarcodeGenerator(EncodeTypes.QR, '01234567');
generator.save('qr.png', BarCodeImageFormat.PNG);
const reader = new BarCodeReader('qr.png', null, DecodeType.QR);
for (const result of reader.readBarCodes()) {
    console.log(result.getCodeTypeName(), result.getCodeText());
}
```

[Apply a license](/barcode/nodejsjava/developer-guide/quick-start/install-license/) before creating a reader or generator when you need unmasked decoded text. The [Run the Quick Start Examples](/barcode/nodejsjava/developer-guide/quick-start/) links to the complete generation and recognition suites.

**Related tests and helpers on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/quickstart/quick-recognition.example.js" target="_blank" rel="noopener noreferrer">quick-recognition.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/quickstart/quick-generation.example.js" target="_blank" rel="noopener noreferrer">quick-generation.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/overview/generate-qr-code.example.js" target="_blank" rel="noopener noreferrer">generate-qr-code.example.js</a>
