---
title: "Customize Text and Font"
description: "Control the position, font size, alignment, color, and spacing of the human-readable code text."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
url: /nodejsjava/developer-guide/barcode-generation/visual-parameters/customize-text-font/
---

# Customize Text and Font

Control the position, font size, alignment, color, and spacing of the human-readable code text.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/visual-parameters/customize-text-font.example.js" target="_blank" rel="noopener noreferrer">customize-text-font.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/barcode-generation/visual-parameters/customize-text-font.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { generate, readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, CodeLocation, EncodeTypes, FontMode, TextAlignment } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
```

## Style the human-readable code text

Use `getCodeTextParameters()` to configure the printed representation of the payload. Select `FontMode.MANUAL` to set an explicit font size.

```javascript
test("Style the human-readable code text", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'TEXT-39');
    const codeText = generator.getParameters().getBarcode().getCodeTextParameters();
    codeText.setLocation(CodeLocation.ABOVE);
    codeText.setFontMode(FontMode.MANUAL);
    codeText.getFont().getSize().setPoint(12);
    codeText.setAlignment(TextAlignment.CENTER);
    codeText.setColor('#334A65');
    codeText.getSpace().setPixels(6);
    readOne(save(generator, 'text-font', 'text-above.png'), DecodeType.CODE_39, 'TEXT-39');
});
```

## Hide the printed payload

Use `CodeLocation.NONE` to hide human-readable text while keeping the encoded data in the symbol.

```javascript
test("Hide the printed payload", () => {
    const image = generate(EncodeTypes.CODE_39, 'TEXT-39', parameters => {
        parameters.getBarcode().getCodeTextParameters().setLocation(CodeLocation.NONE);
    });
    readOne(image, DecodeType.CODE_39, 'TEXT-39');
});
```
