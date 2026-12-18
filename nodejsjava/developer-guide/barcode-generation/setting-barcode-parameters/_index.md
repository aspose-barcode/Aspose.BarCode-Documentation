---
title: "Set Barcode Dimensions and Resolution"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
description: "Convert physical label requirements into image settings with the Unit class."
url: /nodejsjava/set-barcode-parameters/
---

# Set Barcode Dimensions and Resolution

Convert physical label requirements into image settings with the Unit class.

Start with the output device. A printer uses a fixed number of dots per inch. A file intended for screen display is often easier to size directly in pixels.

## Decide which dimension to change

| Requirement | Object to configure |
| --- | --- |
| Overall resolution | `generator.getParameters().setResolution(dpi)` |
| Image bounds | `getImageWidth()` and `getImageHeight()` on the image parameters |
| Narrow module | `getBarcode().getXDimension()` |
| Height of linear bars | `getBarcode().getBarHeight()` |
| Extra space on one side | A side of `getBarcode().getPadding()` |

Each dimension is a `Unit`. Use `setPixels()`, `setInches()`, `setMillimeters()` or `setPoint()` according to the source measurement. At 300 dpi, 1 mm is about 11.81 pixels. Raster output rounds positions to the available pixel grid.

| One millimeter at 96 dpi | One millimeter at 300 dpi |
| --- | --- |
| ![One millimeter at 96 dpi](unitin1millimeterresolution96.png) | ![One millimeter at 300 dpi](unitin1millimeterresolution300.png) |

## Mix units deliberately

This example requests a four-pixel module, bars 12 mm high and a left margin of 0.15 inches. The assertion checks the module width before rendering. The reader then checks the image.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/unit-class.example.js" target="_blank" rel="noopener noreferrer">unit-class.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/generation/visual-parameters/unit-class.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { png, readOne } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;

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

For a fixed-size label, choose a sizing mode and supply the image bounds as shown in [Customize Barcode Appearance](/barcode/nodejsjava/customize-barcodes/). Test a printout at its actual scale.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/size/barcode-size.example.js" target="_blank" rel="noopener noreferrer">barcode-size.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/appearance/printing.example.js" target="_blank" rel="noopener noreferrer">printing.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/size/xdimension.example.js" target="_blank" rel="noopener noreferrer">xdimension.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/unit/" target="_blank" rel="noopener noreferrer">Unit</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/basegenerationparameters/" target="_blank" rel="noopener noreferrer">BaseGenerationParameters</a>
