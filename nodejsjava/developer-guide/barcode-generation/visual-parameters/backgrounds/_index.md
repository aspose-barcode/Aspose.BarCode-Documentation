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

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/backgrounds.example.js" target="_blank" rel="noopener noreferrer">backgrounds.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/visual-parameters/backgrounds.example.js
```

## Set a solid background and padding

Set `BackColor` on the generation parameters. Padding is available on the barcode parameters, with a separate `Unit` value for each side. Maintain contrast between the bars and background.

```javascript
const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'BACKGROUND');
const parameters = generator.getParameters();
parameters.setBackColor('#FFF5D6');
const padding = parameters.getBarcode().getPadding();
padding.getLeft().setPixels(20);
padding.getRight().setPixels(20);
readOne(save(generator, 'backgrounds', 'warm-background.png'), DecodeType.CODE_39, 'BACKGROUND');
```
