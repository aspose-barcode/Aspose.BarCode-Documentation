---
title: Quick Start
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 80
feedback: BARCODECOM
url: /nodejsjava/quick-start
---

Use Aspose.BarCode for Node.js via Java to read an image or a buffer and generate barcode images. Install the package with `npm install aspose.barcode` in your application, or run `npm ci` in the examples repository.

## Read a barcode from a file

Run this example from the root of the examples repository. The sample image contains a Code 128 symbol.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarCodeReader, DecodeType } = asposebarcode.recognition;
const reader = new BarCodeReader(
    'data/recognition/quickstart/code128.png', null, DecodeType.CODE_128
);
for (const result of reader.readBarCodes()) {
    console.log(result.getCodeTypeName(), result.getCodeText());
}
```

## Generate and read a Unicode QR code in memory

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

Use the imports from the previous example to save an image to the current working directory and read it from disk.

```javascript
const generator = new BarcodeGenerator(EncodeTypes.QR, '01234567');
generator.save('qr.png', BarCodeImageFormat.PNG);
const reader = new BarCodeReader('qr.png', null, DecodeType.QR);
for (const result of reader.readBarCodes()) {
    console.log(result.getCodeTypeName(), result.getCodeText());
}
```

[Apply a license](/barcode/nodejsjava/developer-guide/quick-start/install-license/) before creating a reader or generator when you need unmasked decoded text. The [Developer Guide Quick Start](/barcode/nodejsjava/developer-guide/quick-start/) links to the complete generation and recognition suites.

<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/quickstart/quick-recognition.example.js" target="_blank" rel="noopener noreferrer">View the QuickStart recognition examples</a>
