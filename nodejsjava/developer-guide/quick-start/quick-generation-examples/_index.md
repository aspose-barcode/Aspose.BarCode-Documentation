---
title: "Quick Generation Examples"
description: "Save QR Code, Code 128 and EAN-13 images as PNG files and generate a Code 39 image in memory."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: /nodejsjava/developer-guide/quick-start/quick-generation-examples/
---

# Quick Generation Examples

Save QR Code, Code 128 and EAN-13 images as PNG files and generate a Code 39 image in memory.

**Related test suite on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/quickstart/quick-generation.example.js" target="_blank" rel="noopener noreferrer">quick-generation.example.js</a>

Run `npm ci` once in the examples repository. Each JavaScript block runs independently without the shared test helpers. The linked suite exercises these operations with test assertions. Save one block as `sample.cjs` in the repository root and run `node sample.cjs`.

## Generate and save a QR Code

Import the generation classes from the package. Pass the symbology and text to the constructor, configure the symbol, and save it as a PNG.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarcodeGenerator, BarCodeImageFormat, EncodeTypes, QRErrorLevel } = asposebarcode.generation;

const generator = new BarcodeGenerator(EncodeTypes.QR, 'https://example.com/quick-start');
const barcode = generator.getParameters().getBarcode();
barcode.getXDimension().setMillimeters(0.5);
barcode.getQR().setErrorLevel(QRErrorLevel.LEVEL_M);
generator.save('qr.png', BarCodeImageFormat.PNG);
```

## Generate a linear barcode in memory

Code 39 is useful for the first recognition test because its decoded text is available in evaluation mode. Convert the Base64 image to a `Buffer` if the application needs the encoded image bytes.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarcodeGenerator, BarCodeImageFormat, EncodeTypes } = asposebarcode.generation;

const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'QUICK-START-39');
const base64Image = generator.generateBarCodeImage(BarCodeImageFormat.PNG);
const imageBytes = Buffer.from(base64Image, 'base64');
```

## Generate Code 128 and EAN-13

The Code 128 example sets a module width of 0.3 mm and a bar height of 10 mm. For EAN-13, use a valid 13-digit identifier with its check digit.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarcodeGenerator, BarCodeImageFormat, EncodeTypes } = asposebarcode.generation;

const code128 = new BarcodeGenerator(EncodeTypes.CODE_128, 'ABC-12345');
code128.getParameters().getBarcode().getXDimension().setMillimeters(0.3);
code128.getParameters().getBarcode().getBarHeight().setMillimeters(10);
code128.save('code128.png', BarCodeImageFormat.PNG);

const ean13 = new BarcodeGenerator(EncodeTypes.EAN_13, '5901234123457');
ean13.save('ean13.png', BarCodeImageFormat.PNG);
```

## Generate additional symbologies

Change the encoding type and supply data that fits that symbology. The same PNG output call works for Data Matrix, PDF417, and GS1-128. The GS1 sample uses a GTIN and lot Application Identifier.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarcodeGenerator, BarCodeImageFormat, EncodeTypes } = asposebarcode.generation;

const samples = [
    [EncodeTypes.DATA_MATRIX, 'QUICK-START-DM', 'datamatrix.png'],
    [EncodeTypes.PDF_417, 'QUICK-START-PDF417', 'pdf417.png'],
    [EncodeTypes.GS_1_CODE_128, '(01)09506000134352(10)LOT123', 'gs1-128.png']
];
for (const [type, text, fileName] of samples) {
    new BarcodeGenerator(type, text).save(fileName, BarCodeImageFormat.PNG);
}
```

Run the repository examples with `npm run quickstart:generation`. The test suite saves images in `output/quickstart/`. The snippets above save files directly in the current working directory. For label sizing, Unicode data, and different output formats, continue to the Barcode Generation section.
