---
title: "Image and Layout Parameters"
description: "Distinguish overall image settings from symbol settings when fitting a barcode into a fixed area."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 90
url: /nodejsjava/developer-guide/barcode-generation/visual-parameters/image-and-layout-parameters/
---

# Image and Layout Parameters

Distinguish overall image settings from symbol settings when fitting a barcode into a fixed area.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/visual-parameters/image-and-layout-parameters.example.js" target="_blank" rel="noopener noreferrer">image-and-layout-parameters.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/barcode-generation/visual-parameters/image-and-layout-parameters.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { pngSize, readOne, save } = require('./examples/common/helpers');

const { AutoSizeMode, BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
```

## Set image bounds and padding

Use the generation parameters for DPI, rotation, auto-sizing, and output dimensions. Use the barcode parameters for the module size and the spacing immediately surrounding the symbol.

```javascript
test("Set image bounds and padding", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'LAYOUT-39');
    const parameters = generator.getParameters();
    parameters.setResolution(300);
    parameters.setAutoSizeMode(AutoSizeMode.NEAREST);
    parameters.getImageWidth().setPixels(600);
    parameters.getImageHeight().setPixels(180);
    const padding = parameters.getBarcode().getPadding();
    padding.getLeft().setPixels(20);
    padding.getRight().setPixels(20);
    const file = save(generator, 'layout', 'fixed-size.png');
    assert.deepEqual(pngSize(file), { width: 600, height: 180 });
    readOne(file, DecodeType.CODE_39, 'LAYOUT-39');
});
```
