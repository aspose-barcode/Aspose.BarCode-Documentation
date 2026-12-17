---
title: "Printing"
description: "Set print-oriented resolution, module and bar sizes, and rendering options."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
url: /nodejsjava/developer-guide/barcode-generation/printing/
---

# Printing

Set print-oriented resolution, module and bar sizes, and rendering options.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/appearance/printing.example.js" target="_blank" rel="noopener noreferrer">printing.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/appearance/printing.example.js
```

## Set physical dimensions for printing

Choose DPI before setting dimensions in physical units. A desktop application can send the resulting image to its print pipeline. Keep the intended scale and quiet zones when placing it on the label.

```javascript
const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'PRINT-39');
const parameters = generator.getParameters();
parameters.setResolution(300);
parameters.setUseAntiAlias(false);
const barcode = parameters.getBarcode();
barcode.getXDimension().setMillimeters(0.34);
barcode.getBarHeight().setMillimeters(15);
barcode.setWideNarrowRatio(2.5);
readOne(save(generator, 'printing', 'code39-300dpi.png'), DecodeType.CODE_39, 'PRINT-39');
```
