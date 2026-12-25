---
title: "Customize Barcode Borders"
description: "Style an image border and configure ITF-14 bearer bars independently."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 30
url: /nodejsjava/developer-guide/barcode-generation/visual-parameters/borders/
---

# Customize Barcode Borders

Style an image border and configure ITF-14 bearer bars independently.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/visual-parameters/borders.example.js" target="_blank" rel="noopener noreferrer">borders.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/barcode-generation/visual-parameters/borders.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { generate, readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, BorderDashStyle, EncodeTypes, ITF14BorderType } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
```

## Add an outer image border

Turn on the image border with `setVisible(true)`. Set its width and style, then leave padding between it and the barcode area.

```javascript
test("Add an outer image border", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'BORDER-39');
    const parameters = generator.getParameters();
    const border = parameters.getBorder();
    border.setVisible(true);
    border.setColor('#254A74');
    border.setDashStyle(BorderDashStyle.DASH);
    border.getWidth().setPixels(2);
    parameters.getBarcode().getPadding().getLeft().setPixels(20);
    parameters.getBarcode().getPadding().getRight().setPixels(20);
    readOne(save(generator, 'borders', 'outer-border.png'), DecodeType.CODE_39, 'BORDER-39');
});
```

## Configure ITF-14 bearer bars

ITF-14 bearer bars belong to the symbol layout. Select the bearer bar type through the ITF parameters.

```javascript
test("Configure ITF-14 bearer bars", () => {
    const image = generate(EncodeTypes.ITF_14, '10012345678902', parameters => {
        parameters.getBarcode().getITF().setBorderType(ITF14BorderType.FRAME);
    });
    readOne(image, DecodeType.ITF_14, '10012345678902');
});
```
