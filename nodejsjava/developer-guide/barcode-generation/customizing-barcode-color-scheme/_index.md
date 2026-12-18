---
title: "Set Barcode Colors"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
description: "Choose contrasting colors for the bars and background and style the text separately."
url: /nodejsjava/modify-barcode-color/
---

# Set Barcode Colors

Choose contrasting colors for the bars and background and style the text separately.

## Apply a color to the right element

The generator accepts hexadecimal color strings such as `#172A4A`. Keep a light background behind the quiet zones. Try the intended printer and scanner before adopting a low-contrast palette.

| Element | Method |
| --- | --- |
| Image background | `parameters.setBackColor()` |
| Bars or modules | `parameters.getBarcode().setBarColor()` |
| Human-readable text | `parameters.getBarcode().getCodeTextParameters().setColor()` |
| Border | `parameters.getBorder().setColor()` |
| Caption | `parameters.getCaptionAbove().setTextColor()` or `getCaptionBelow().setTextColor()` |

| Background color | Bar color | Text color |
| --- | --- | --- |
| ![Background color](colorbackground.png) | ![Bar color](colorbarcode.png) | ![Text color](colorcodetext.png) |

## Verify the encoded value

The example saves a dark blue Code 39 symbol on a light background. Reading the PNG verifies that the customized label still contains `COLOR-39`.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/colors.example.js" target="_blank" rel="noopener noreferrer">colors.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/generation/visual-parameters/colors.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;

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

## Style a caption or border

Enable the relevant element before applying the color. A visible border should leave a clear gap around the symbol.

| Colored border | Upper caption | Lower caption |
| --- | --- | --- |
| ![Colored border](colorborder.png) | ![Upper caption](colorcaptionabove.png) | ![Lower caption](colorcaptionbelow.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/backgrounds.example.js" target="_blank" rel="noopener noreferrer">backgrounds.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/customize-captions.example.js" target="_blank" rel="noopener noreferrer">customize-captions.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/borders.example.js" target="_blank" rel="noopener noreferrer">borders.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/basegenerationparameters/" target="_blank" rel="noopener noreferrer">BaseGenerationParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodeparameters/" target="_blank" rel="noopener noreferrer">BarcodeParameters</a>
