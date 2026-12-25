---
title: "Generate Code 16K Barcodes"
type: docs
description: "Set row proportions and reserve clear margins on each side of a stacked Code 16K barcode."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 150
url: /nodejsjava/generate-code16k/
---

# Generate Code 16K Barcodes

Set row proportions and reserve clear margins on each side of a stacked Code 16K barcode.

## Set the row height

Select `EncodeTypes.CODE_16_K` and use `getCode16K()`. Its `setAspectRatio()` method controls the row proportions. The following labels illustrate the effect at two settings.

| Aspect ratio 10 | Aspect ratio 20 |
| --- | --- |
| ![Aspect ratio 10](code16kaspectratio10.png) | ![Aspect ratio 20](code16kaspectratio20.png) |

## Reserve quiet zones

`setQuietZoneLeftCoef()` and `setQuietZoneRightCoef()` set coefficients relative to the module width. Adjust them independently if nearby print or label edges could interfere with detection. The example sets both coefficients to 12 and checks the saved PNG with the Code 16K reader.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/symbology-generation-specifics/code16k.example.js" target="_blank" rel="noopener noreferrer">code16k.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/symbology-generation-specifics/code16k.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType, QualitySettings } = asposebarcode.recognition;

test("Set Code 16K quiet zones and row height", () => {
    const text = 'SHELF-12345678';
    const generator = new BarcodeGenerator(EncodeTypes.CODE_16_K, text);
    const barcode = generator.getParameters().getBarcode();
    barcode.getXDimension().setPixels(3);
    const code16k = barcode.getCode16K();
    code16k.setAspectRatio(12);
    code16k.setQuietZoneLeftCoef(12);
    code16k.setQuietZoneRightCoef(12);
    const file = save(generator, 'code16k', 'quiet-zones.png');
    readOne(file, DecodeType.CODE_16_K, text, {
        configure: reader => reader.setQualitySettings(QualitySettings.getHighQuality())
    });
});
```

The space reserved on each side changes with the module size. Recheck the final dimensions after changing the X-dimension.

| Both coefficients set to 10 | Both coefficients set to 20 |
| --- | --- |
| ![Both coefficients set to 10](code16kquietzonel10r10.png) | ![Both coefficients set to 20](code16kquietzonel20r20.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/size/xdimension.example.js" target="_blank" rel="noopener noreferrer">xdimension.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/code16kparameters/" target="_blank" rel="noopener noreferrer">Code16KParameters</a>
