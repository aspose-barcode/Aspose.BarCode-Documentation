---
title: "Unit Class"
description: "Use Unit values to work with pixels, millimeters, inches, points, or document units."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 80
url: /nodejsjava/developer-guide/barcode-generation/visual-parameters/unit-class/
---

# Unit Class

Use Unit values to work with pixels, millimeters, inches, points, or document units.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/unit-class.example.js" target="_blank" rel="noopener noreferrer">unit-class.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/visual-parameters/unit-class.example.js
```

## Set dimensions in pixels and millimeters

Choose pixels for a digital image and physical units for print-oriented sizing. Set DPI first when the layout mixes physical values and pixel values.

```javascript
const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'UNIT-39');
const parameters = generator.getParameters();
parameters.setResolution(300);
const barcode = parameters.getBarcode();
barcode.getXDimension().setPixels(4);
barcode.getBarHeight().setMillimeters(12);
barcode.getPadding().getLeft().setInches(0.15);
assert.equal(barcode.getXDimension().getPixels(), 4);
readOne(png(generator), DecodeType.CODE_39, 'UNIT-39');
```
