---
title: "Printing"
description: "Set print-oriented resolution, module and bar sizes, and rendering options."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 120
url: /nodejsjava/developer-guide/barcode-generation/printing/
---

# Printing

Set print-oriented resolution, module and bar sizes, and rendering options.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/appearance/printing.example.js" target="_blank" rel="noopener noreferrer">printing.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/barcode-generation/appearance/printing.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
```

## Set physical dimensions for printing

Choose DPI before setting dimensions in physical units. A desktop application can send the resulting image to its print pipeline. Keep the intended scale and quiet zones when placing it on the label.

```javascript
test("Set physical dimensions for printing", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'PRINT-39');
    const parameters = generator.getParameters();
    parameters.setResolution(300);
    parameters.setUseAntiAlias(false);
    const barcode = parameters.getBarcode();
    barcode.getXDimension().setMillimeters(0.34);
    barcode.getBarHeight().setMillimeters(15);
    barcode.setWideNarrowRatio(2.5);
    readOne(save(generator, 'printing', 'code39-300dpi.png'), DecodeType.CODE_39, 'PRINT-39');
});
```
