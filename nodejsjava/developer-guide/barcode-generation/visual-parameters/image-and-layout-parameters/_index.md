---
title: "Image and Layout Parameters"
description: "Distinguish overall image settings from symbol settings when fitting a barcode into a fixed area."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 90
url: /nodejsjava/developer-guide/barcode-generation/visual-parameters/image-and-layout-parameters/
---

# Image and Layout Parameters

Distinguish overall image settings from symbol settings when fitting a barcode into a fixed area.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/image-and-layout-parameters.example.js" target="_blank" rel="noopener noreferrer">image-and-layout-parameters.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/visual-parameters/image-and-layout-parameters.example.js
```

## Set image bounds and padding

Use the generation parameters for DPI, rotation, auto-sizing, and output dimensions. Use the barcode parameters for the module size and the spacing immediately surrounding the symbol.

```javascript
const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'LAYOUT-39');
const parameters = generator.getParameters();
parameters.setResolution(300);
parameters.setAutoSizeMode(AutoSizeMode.NEAREST);
parameters.getImageWidth().setPixels(600);
parameters.getImageHeight().setPixels(180);
const padding = parameters.getBarcode().getPadding();
padding.getLeft().setPixels(20);
padding.getRight().setPixels(20);
const file = save(generator, 'layout', 'fixed-size.png');
assert.deepEqual(pngSize(file), { width: 600, height: 180 });
readOne(file, DecodeType.CODE_39, 'LAYOUT-39');
```
