---
title: "Customize Barcode Colors"
description: "Set distinct colors for bars or modules, the background, and text elements."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
url: /nodejsjava/developer-guide/barcode-generation/visual-parameters/colors/
---

# Customize Barcode Colors

Set distinct colors for bars or modules, the background, and text elements.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/visual-parameters/colors.example.js" target="_blank" rel="noopener noreferrer">colors.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/barcode-generation/visual-parameters/colors.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
```

## Color bars, background, and human-readable text

Apply colors to the parameter that owns the element. Use a dark bar color against a light background for ordinary scanning and try your intended scanner before deploying a new color scheme.

```javascript
test("Color bars, background, and human-readable text", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'COLOR-39');
    const parameters = generator.getParameters();
    parameters.setBackColor('#FAF5DF');
    const barcode = parameters.getBarcode();
    barcode.setBarColor('#172A4A');
    barcode.getCodeTextParameters().setColor('#39567C');
    readOne(save(generator, 'colors', 'color-scheme.png'), DecodeType.CODE_39, 'COLOR-39');
});
```
