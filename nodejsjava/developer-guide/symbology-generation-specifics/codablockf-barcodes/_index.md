---
title: "Generate Codablock F Barcodes"
type: docs
description: "Arrange a Codablock F message in rows and adjust the row height relative to the module width."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 130
url: /nodejsjava/generate-codablockf/
---

# Generate Codablock F Barcodes

Arrange a Codablock F message in rows and adjust the row height relative to the module width.

## Fit the symbol to a label

Use `EncodeTypes.CODABLOCK_F` and obtain the format settings through `getCodablock()`. Start with a row count when height is constrained. Use `setColumns()` to control the horizontal layout. A fixed combination must have enough capacity for the payload.

| Four rows | Six rows and four columns |
| --- | --- |
| ![Four rows](codablockfrow4.png) | ![Six rows and four columns](codablockfrow6col4.png) |

## Set the row proportions

The example sets four rows and an aspect ratio of 15. It saves the symbol and applies the High Quality preset when checking the result. Change one layout parameter at a time and compare the output dimensions.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/symbology-specifics/codablock-f.example.js" target="_blank" rel="noopener noreferrer">codablock-f.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/generation/symbology-specifics/codablock-f.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType, QualitySettings } = asposebarcode.recognition;

test("Set the row count and row proportions of Codablock F", () => {
    const text = 'BATCH-15492-2026-SHELF-A';
    const generator = new BarcodeGenerator(EncodeTypes.CODABLOCK_F, text);
    const barcode = generator.getParameters().getBarcode();
    barcode.getXDimension().setPixels(3);
    const codablock = barcode.getCodablock();
    codablock.setRows(4);
    codablock.setAspectRatio(15);
    const file = save(generator, 'codablock', 'four-rows.png');
    readOne(file, DecodeType.CODABLOCK_F, text, {
        configure: reader => reader.setQualitySettings(QualitySettings.getHighQuality())
    });
});
```

At a constant module width, increasing the aspect ratio makes the rows taller. Test the intended printer and reader with a representative batch identifier.

| Aspect ratio 15 | Aspect ratio 30 |
| --- | --- |
| ![Aspect ratio 15](codablockfaspectratio15.png) | ![Aspect ratio 30](codablockfaspectratio30.png) |

Compare the four-row example with a layout constrained to four columns. A column constraint can change the number of rows required to fit the payload.

![Codablock F with four columns](codablockfcol4.png)

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/codablockparameters/" target="_blank" rel="noopener noreferrer">CodablockParameters</a>
