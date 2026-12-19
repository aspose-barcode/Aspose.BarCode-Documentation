---
title: "Set Dimensions for Linear Barcodes"
type: docs
description: "Control the height and width of linear bars and compare wide-to-narrow ratios for Code 39."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: "/nodejsjava/developer-guide/symbology-generation-specifics/specific-parameters-for-1d-barcodes/"
---

# Set Dimensions for Linear Barcodes

Control the height and width of linear bars and compare wide-to-narrow ratios for Code 39.

## Set the module and bar height

Use `getXDimension()` for the narrow module and `getBarHeight()` for the height of the bars. The final image can also include padding, text and captions. The figures below illustrate the effect of changing only the bar height.

| Code 128 at 40 pixels | Code 128 at 80 pixels |
| --- | --- |
| ![Code 128 at 40 pixels](barheight40code128.png) | ![Code 128 at 80 pixels](barheight80code128.png) |

## Compare wide and narrow elements

For Code 39, `setWideNarrowRatio()` scales the wide elements relative to the narrow ones. The two PNGs in this test use the same payload, three-pixel narrow elements and a bar height of 90 pixels. The image with a ratio of 3 should be wider than the one with a ratio of 2.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/symbology-generation-specifics/linear-dimensions.example.js" target="_blank" rel="noopener noreferrer">linear-dimensions.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/symbology-generation-specifics/linear-dimensions.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { pngSize, readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;

test("Compare two wide-to-narrow ratios for Code 39", () => {
    const widths = [2, 3].map(ratio => {
        const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'RATIO39');
        const barcode = generator.getParameters().getBarcode();
        barcode.getXDimension().setPixels(3);
        barcode.getBarHeight().setPixels(90);
        barcode.setWideNarrowRatio(ratio);
        const file = save(generator, 'linear', 'code39-ratio-' + ratio + '.png');
        readOne(file, DecodeType.CODE_39, 'RATIO39');
        return pngSize(file).width;
    });
    assert.ok(widths[1] > widths[0]);
});
```

The following Code 39 labels illustrate the effect of widening the wide elements. The larger ratio is an exaggerated comparison. Check your scanner and printing specification before choosing a ratio.

| Ratio 2 | Ratio 5 |
| --- | --- |
| ![Ratio 2](widenarrow2code39.png) | ![Ratio 5](widenarrow5code39.png) |

## Check the finished label

Use `setFilledBars()` to change how bars are drawn where the type supports this option. Keep bars solid for ordinary scanner input. Test the final printed size and leave the required quiet zones clear.

| Filled Code 128 bars | Outlined Code 128 bars |
| --- | --- |
| ![Filled Code 128 bars](barsfilledcode128.png) | ![Outlined Code 128 bars](barsemptycode128.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/size/barcode-size.example.js" target="_blank" rel="noopener noreferrer">barcode-size.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/size/xdimension.example.js" target="_blank" rel="noopener noreferrer">xdimension.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/appearance/printing.example.js" target="_blank" rel="noopener noreferrer">printing.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodeparameters/" target="_blank" rel="noopener noreferrer">BarcodeParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/unit/" target="_blank" rel="noopener noreferrer">Unit</a>
