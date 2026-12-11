---
title: "Quick Recognition Examples"
description: "Read symbols from files and image buffers, choose decode types, and adjust recognition settings."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: /nodejsjava/developer-guide/quick-start/quick-recognition-examples/
---

# Quick Recognition Examples

Read symbols from files and image buffers, choose decode types, and adjust recognition settings.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/quickstart/quick-recognition.example.js" target="_blank" rel="noopener noreferrer">quick-recognition.example.js</a>

## Read Code 39 from a file

Pass the image path, a region or `null` for the full image, and the expected symbology. The reader returns an array of results containing the type and decoded text.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarCodeReader, DecodeType } = asposebarcode.recognition;

const file = 'data/recognition/quickstart/code39.png';
const reader = new BarCodeReader(file, null, DecodeType.CODE_39);
for (const result of reader.readBarCodes()) {
    console.log(result.getCodeTypeName(), result.getCodeText());
}
```

## Read bytes or Base64 from memory

Pass the encoded image bytes as a Buffer. You can pass the same value as a Base64 string when the application already holds the encoded representation.

```javascript
const { readFileSync } = require('node:fs');
const bytes = readFileSync('data/recognition/quickstart/code39.png');
for (const input of [bytes, bytes.toString('base64')]) {
    const reader = new BarCodeReader(input, null, DecodeType.CODE_39);
    console.log(reader.readBarCodes()[0].getCodeText());
}
```

## Select a region and expected types

A single scan can search for several known types. On the mixed fixture, the region shown below covers the QR code at the right side of the image.

```javascript
const file = 'data/recognition/quickstart/mixed.png';
const region = { x: 960, y: 0, width: 240, height: 300 };
const types = [DecodeType.CODE_39, DecodeType.QR];
const reader = new BarCodeReader(file, region, types);
console.log(reader.readBarCodes().map(result => result.getCodeTypeName()));
```

## Read a light-on-dark barcode

Select a quality preset and enable inverse image recognition for the inverted QR fixture. Use the predefined decode groups or postal and GS1 types in the complete recognition example.

```javascript
const { InverseImageMode, QualitySettings } = asposebarcode.recognition;
const settings = QualitySettings.getNormalQuality();
settings.setInverseImage(InverseImageMode.ENABLED);
const reader = new BarCodeReader('data/recognition/quickstart/inverted-qr.png', null, DecodeType.QR);
reader.setQualitySettings(settings);
console.log(reader.readBarCodes().map(result => result.getCodeText()));
```

Run `npm run quickstart:recognition` from the examples repository to check the complete suite. Fixtures are in `data/recognition/quickstart/`. With an optional product license, the tests can check the full output for all supported sample types.
