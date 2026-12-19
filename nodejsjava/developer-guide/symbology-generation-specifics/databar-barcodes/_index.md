---
title: "Generate GS1 DataBar Barcodes"
type: docs
description: "Encode a GTIN with GS1 DataBar Omnidirectional or add lot and expiration data with GS1 DataBar Expanded Stacked."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 100
url: /nodejsjava/generate-databar/
---

# Generate GS1 DataBar Barcodes

Encode a GTIN with GS1 DataBar Omnidirectional or add lot and expiration data with GS1 DataBar Expanded Stacked.

## Choose the variant

The first test uses Application Identifier `(01)` and a 14-digit GTIN. The second adds a lot number with `(10)` and an expiration date with `(17)` in YYMMDD format. It limits input to GS1 encoding and requests four columns for the stacked symbol.

| Bar height of 30 pixels | Bar height of 60 pixels |
| --- | --- |
| ![Bar height of 30 pixels](databarbarheight30pixels.png) | ![Bar height of 60 pixels](databarbarheight60pixels.png) |

## Generate and read the label

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/symbology-generation-specifics/databar.example.js" target="_blank" rel="noopener noreferrer">databar.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/symbology-generation-specifics/databar.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType, QualitySettings } = asposebarcode.recognition;

test("Encode a GTIN with GS1 DataBar Omnidirectional", () => {
    const text = '(01)09506000134352';
    const generator = new BarcodeGenerator(EncodeTypes.DATABAR_OMNI_DIRECTIONAL, text);
    const barcode = generator.getParameters().getBarcode();
    barcode.getXDimension().setPixels(3);
    barcode.getBarHeight().setPixels(90);
    const file = save(generator, 'databar', 'gtin.png');
    readOne(file, DecodeType.DATABAR_OMNI_DIRECTIONAL);
});

test("Read the composite flag on GS1 DataBar Expanded Stacked", () => {
    const text = '(01)09506000134352(10)LOT123(17)281231';
    const generator = new BarcodeGenerator(EncodeTypes.DATABAR_EXPANDED_STACKED, text);
    const barcode = generator.getParameters().getBarcode();
    barcode.getXDimension().setPixels(3);
    const dataBar = barcode.getDataBar();
    dataBar.setAllowOnlyGS1Encoding(true);
    dataBar.setColumns(4);
    const file = save(generator, 'databar', 'lot-and-expiry.png');
    const result = readOne(file, DecodeType.DATABAR_EXPANDED_STACKED, text, {
        configure: reader => reader.setQualitySettings(QualitySettings.getHighQuality())
    });
    assert.equal(result.getExtended().getDataBar().is2DCompositeComponent(), false);
});
```

## Understand the composite flag

The stacked example contains only linear data. The test verifies that `is2DCompositeComponent()` returns `false`. A stacked layout alone does not signal a linked two-dimensional component. Call `set2DCompositeComponent()` only when the label design uses the corresponding component.

| Composite flag disabled | Composite flag enabled |
| --- | --- |
| ![Composite flag disabled](databar2dcomponentdisabled.png) | ![Composite flag enabled](databar2dcomponentenabled.png) |

Check the original Application Identifiers and field lengths when exchanging the decoded data with another application.

## Control a stacked layout

For supported stacked variants, use `getDataBar().setRows()` or `setColumns()` to constrain the layout. Adjust `setAspectRatio()` to change row proportions. Use a representative message with the longest expected lot number to check the result.

Increasing the row height makes a stacked symbol taller. Choose a layout that preserves the required row proportions on the final label.

| Aspect ratio 15 | Aspect ratio 30 |
| --- | --- |
| ![Aspect ratio 15](databaraspectratio15.png) | ![Aspect ratio 30](databaraspectratio30.png) |

Check both the width of each row and the overall height when you limit the number of columns or rows.

| Four columns | Three rows |
| --- | --- |
| ![Four columns](databarcols4.png) | ![Three rows](databarrows3.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/overview/generate-gs1-128.example.js" target="_blank" rel="noopener noreferrer">generate-gs1-128.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/strip-fnc.example.js" target="_blank" rel="noopener noreferrer">strip-fnc.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/databarparameters/" target="_blank" rel="noopener noreferrer">DataBarParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/databarextendedparameters/" target="_blank" rel="noopener noreferrer">DataBarExtendedParameters</a>
