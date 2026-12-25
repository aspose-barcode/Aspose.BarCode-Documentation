---
title: "Quick Recognition Examples"
description: "Read symbols from files and image buffers, choose decode types, and adjust recognition settings."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 30
url: /nodejsjava/developer-guide/quick-start/quick-recognition-examples/
---

# Quick Recognition Examples

Read symbols from files and image buffers, choose decode types, and adjust recognition settings.

**Related test suite on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/quickstart/quick-recognition.example.js" target="_blank" rel="noopener noreferrer">quick-recognition.example.js</a>

Run `npm ci` once in the examples repository. Each JavaScript block runs independently without the shared test helpers. The linked suite exercises these operations with test assertions. Save one block as `sample.cjs` in the repository root and run `node sample.cjs`.

## Read Code 39 from a file

Pass the image path, a region or `null` for the full image, and the expected symbology. The reader returns an array of results containing the type and decoded text.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarCodeReader, DecodeType } = asposebarcode.recognition;

const file = 'data/quickstart/code39.png';
const reader = new BarCodeReader(file, null, DecodeType.CODE_39);
for (const result of reader.readBarCodes()) {
    console.log(result.getCodeTypeName(), result.getCodeText());
}
```

## Read image bytes or Base64 from memory

Pass the encoded image bytes as a Buffer. You can pass the same value as a Base64 string when the application already holds the encoded representation.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarCodeReader, DecodeType } = asposebarcode.recognition;

const { readFileSync } = require('node:fs');
const bytes = readFileSync('data/quickstart/code39.png');
for (const input of [bytes, bytes.toString('base64')]) {
    const reader = new BarCodeReader(input, null, DecodeType.CODE_39);
    for (const result of reader.readBarCodes()) {
        console.log(result.getCodeText());
    }
}
```

## Select a region and expected types

A single scan can search for several known types. On the mixed fixture, the region shown below covers the QR Code at the right side of the image.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarCodeReader, DecodeType } = asposebarcode.recognition;

const file = 'data/quickstart/mixed.png';
const region = { x: 960, y: 0, width: 240, height: 300 };
const types = [DecodeType.CODE_39, DecodeType.QR];
const reader = new BarCodeReader(file, region, types);
console.log(reader.readBarCodes().map(result => result.getCodeTypeName()));
```

## Read a light-on-dark barcode

Select a quality preset and enable inverse image recognition for the inverted QR fixture. The complete example also covers postal and GS1 types.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarCodeReader, DecodeType } = asposebarcode.recognition;

const { InverseImageMode, QualitySettings } = asposebarcode.recognition;
const settings = QualitySettings.getNormalQuality();
settings.setInverseImage(InverseImageMode.ENABLED);
const reader = new BarCodeReader('data/quickstart/inverted-qr.png', null, DecodeType.QR);
reader.setQualitySettings(settings);
console.log(reader.readBarCodes().map(result => result.getCodeText()));
```

Run `npm run quickstart:recognition` from the examples repository to check the complete suite. Fixtures are in `data/quickstart/`. With an optional product license, the tests can check the full output for all supported sample types.

## Distinguish an empty result from an invalid image

The suite passes two different inputs to `BarCodeReader`. The valid image `data/quickstart/blank.png` contains no barcode, so `readBarCodes()` returns an empty array. The second input is a buffer containing the string `not an image`. The test expects an exception and the library may print `Invalid arguments`. Check that the test named `Reject invalid image data` passes.
