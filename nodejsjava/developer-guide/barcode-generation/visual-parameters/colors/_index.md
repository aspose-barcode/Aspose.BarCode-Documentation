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

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/colors.example.js" target="_blank" rel="noopener noreferrer">colors.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/visual-parameters/colors.example.js
```

## Color bars, background, and human-readable text

Apply colors to the parameter that owns the element. Use a dark bar color against a light background for ordinary scanning and try your intended scanner before deploying a new color scheme.

```javascript
const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'COLOR-39');
const parameters = generator.getParameters();
parameters.setBackColor('#FAF5DF');
const barcode = parameters.getBarcode();
barcode.setBarColor('#172A4A');
barcode.getCodeTextParameters().setColor('#39567C');
readOne(save(generator, 'colors', 'color-scheme.png'), DecodeType.CODE_39, 'COLOR-39');
```
