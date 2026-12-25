---
title: "Customize Barcode Backgrounds"
description: "Choose a background color and leave enough space between the symbol and the image edge."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/developer-guide/barcode-generation/visual-parameters/backgrounds/
---

# Customize Barcode Backgrounds

Choose a background color and leave enough space between the symbol and the image edge.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/visual-parameters/backgrounds.example.js" target="_blank" rel="noopener noreferrer">backgrounds.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/barcode-generation/visual-parameters/backgrounds.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
```

## Set a solid background and padding

Call `setBackColor()` on the generation parameters. Padding is available on the barcode parameters, with a separate `Unit` value for each side. Maintain contrast between the bars and background.

```javascript
test("Set a solid background and padding", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'BACKGROUND');
    const parameters = generator.getParameters();
    parameters.setBackColor('#FFF5D6');
    const padding = parameters.getBarcode().getPadding();
    padding.getLeft().setPixels(20);
    padding.getRight().setPixels(20);
    readOne(save(generator, 'backgrounds', 'warm-background.png'), DecodeType.CODE_39, 'BACKGROUND');
});
```
