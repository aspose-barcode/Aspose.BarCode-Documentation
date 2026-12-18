---
title: "Customize Barcode Appearance"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 30
description: "Control the space occupied by a barcode, its quiet zones, rotation and border."
url: /nodejsjava/customize-barcodes/
---

# Customize Barcode Appearance

Control the space occupied by a barcode, its quiet zones, rotation and border.

The image width and height describe the whole label. The X-dimension, bar height and surrounding space determine how much of the label the symbol occupies. Set the print resolution before assigning physical units.

![Parts of a barcode label and the space around the symbol](barcode_view_scheme.png)

## Choose a sizing mode

| Mode | When to use it |
| --- | --- |
| `AutoSizeMode.NONE` | Let the symbol and its layout determine the image dimensions. |
| `AutoSizeMode.NEAREST` | Fit a symbol to specified bounds while keeping modules aligned with the pixel grid. |
| `AutoSizeMode.INTERPOLATION` | Scale the rendered image to the requested dimensions. Check the resulting edges with the target reader. |

| Automatic dimensions | Nearest fit | Interpolated fit |
| --- | --- | --- |
| ![Automatic dimensions](autosizemodenone.png) | ![Nearest fit](autosizemodenearest.png) | ![Interpolated fit](autosizemodeinterpolation.png) |

The first test controls the module width and bar height of Code 39. The second uses a fixed 600 × 150 pixel canvas. If a longer value no longer fits, increase the available width or reconsider the module size. Keep sufficient blank space to the left and right.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/size/barcode-size.example.js" target="_blank" rel="noopener noreferrer">barcode-size.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/generation/size/barcode-size.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { generate, pngSize, readOne, save } = require('./examples/common/helpers');

const { AutoSizeMode, BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;

test("Control module size and bar height", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'SIZE-39');
    const parameters = generator.getParameters();
    parameters.setResolution(300);
    const barcode = parameters.getBarcode();
    barcode.getXDimension().setMillimeters(0.34);
    barcode.getBarHeight().setMillimeters(16);
    barcode.getPadding().getLeft().setMillimeters(4);
    barcode.getPadding().getRight().setMillimeters(4);
    readOne(save(generator, 'size', 'physical-size.png'), DecodeType.CODE_39, 'SIZE-39');
});

test("Fit the symbol into a fixed image", () => {
    const image = generate(EncodeTypes.CODE_39, 'SIZE-39', parameters => {
        parameters.setAutoSizeMode(AutoSizeMode.NEAREST);
        parameters.getImageWidth().setPixels(600);
        parameters.getImageHeight().setPixels(150);
    });
    assert.deepEqual(pngSize(image), { width: 600, height: 150 });
    readOne(image, DecodeType.CODE_39, 'SIZE-39');
});
```

## Adjust the surrounding layout

Use `getBarcode().getPadding()` to set the margins. Padding is part of the rendered image. Reserve the quiet zones required by the symbology even if the label already has a decorative border.

| Padding in pixels | Padding in millimeters |
| --- | --- |
| ![Padding in pixels](padding10pixels.png) | ![Padding in millimeters](padding10millimeters.png) |

Set the rotation angle through `setRotationAngle()` on the image parameters. A diagonal symbol can require space in both axes. Recheck the final size after rotation.

| 45 degrees | 90 degrees |
| --- | --- |
| ![45 degrees](rotationangle+45.png) | ![90 degrees](rotationangle+90.png) |

The image border and the bearer bars of an ITF-14 symbol serve different purposes. Change them independently. For measured ink spread on the target printer, use `getBarWidthReduction().setPixels()` to specify the reduction.

| Solid border | Dashed border | Dotted border |
| --- | --- | --- |
| ![Solid border](bordersolid.png) | ![Dashed border](borderdash.png) | ![Dotted border](borderdot.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/image-and-layout-parameters.example.js" target="_blank" rel="noopener noreferrer">image-and-layout-parameters.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/rotation.example.js" target="_blank" rel="noopener noreferrer">rotation.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/borders.example.js" target="_blank" rel="noopener noreferrer">borders.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/size/xdimension.example.js" target="_blank" rel="noopener noreferrer">xdimension.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/basegenerationparameters/" target="_blank" rel="noopener noreferrer">BaseGenerationParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodeparameters/" target="_blank" rel="noopener noreferrer">BarcodeParameters</a>
