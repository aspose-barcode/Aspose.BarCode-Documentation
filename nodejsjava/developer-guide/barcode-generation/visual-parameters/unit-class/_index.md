---
title: "Unit Class"
description: "Use Unit values to work with pixels, millimeters, inches, points, or document units."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 80
url: /nodejsjava/developer-guide/barcode-generation/visual-parameters/unit-class/
---

# Unit Class

Use Unit values to work with pixels, millimeters, inches, points, or document units.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/visual-parameters/unit-class.example.js" target="_blank" rel="noopener noreferrer">unit-class.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/barcode-generation/visual-parameters/unit-class.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { png, readOne } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
```

## Set dimensions in pixels and millimeters

Choose pixels for a digital image and physical units for print-oriented sizing. Set DPI first when the layout mixes physical values and pixel values.

```javascript
test("Set dimensions in pixels and millimeters", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'UNIT-39');
    const parameters = generator.getParameters();
    parameters.setResolution(300);
    const barcode = parameters.getBarcode();
    barcode.getXDimension().setPixels(4);
    barcode.getBarHeight().setMillimeters(12);
    barcode.getPadding().getLeft().setInches(0.15);
    assert.equal(barcode.getXDimension().getPixels(), 4);
    readOne(png(generator), DecodeType.CODE_39, 'UNIT-39');
});
```
