---
title: "Rotate Barcode Images"
description: "Rotate output images and verify that the resulting symbols remain readable."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 70
url: /nodejsjava/developer-guide/barcode-generation/visual-parameters/rotation/
---

# Rotate Barcode Images

Rotate output images and verify that the resulting symbols remain readable.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/visual-parameters/rotation.example.js" target="_blank" rel="noopener noreferrer">rotation.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/barcode-generation/visual-parameters/rotation.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
```

## Rotate a barcode at generation time

Use `setRotationAngle()` on the generation parameters. Test positive and negative angles with the intended image bounds. When combining rotation and fixed dimensions, allow room for the rotated symbol and its quiet zones.

```javascript
test("Rotate a barcode at generation time", () => {
    for (const angle of [90, 180, -90, 30]) {
        const generator = new BarcodeGenerator(EncodeTypes.QR, 'Rotated barcode');
        generator.getParameters().setRotationAngle(angle);
        generator.getParameters().getBarcode().getXDimension().setPixels(5);
        const file = save(generator, 'rotation', 'qr-' + angle + '.png');
        readOne(file, DecodeType.QR, 'Rotated barcode');
    }
});
```
