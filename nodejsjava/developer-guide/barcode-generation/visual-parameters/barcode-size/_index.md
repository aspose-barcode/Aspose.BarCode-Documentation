---
title: "Customize Barcode Size"
description: "Set barcode dimensions in physical units, reserve quiet zones, and choose how the symbol fits a target image."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: /nodejsjava/developer-guide/barcode-generation/visual-parameters/barcode-size/
---

# Customize Barcode Size

Set barcode dimensions in physical units, reserve quiet zones, and choose how the symbol fits a target image.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/size/barcode-size.example.js" target="_blank" rel="noopener noreferrer">barcode-size.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/size/barcode-size.example.js
```

## Control module size and bar height

For a linear barcode, X-dimension controls the narrowest module and bar height controls the height of the bars. Define padding separately from those dimensions.

```javascript
const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'SIZE-39');
const parameters = generator.getParameters();
parameters.setResolution(300);
const barcode = parameters.getBarcode();
barcode.getXDimension().setMillimeters(0.34);
barcode.getBarHeight().setMillimeters(16);
barcode.getPadding().getLeft().setMillimeters(4);
barcode.getPadding().getRight().setMillimeters(4);
readOne(save(generator, 'size', 'physical-size.png'), DecodeType.CODE_39, 'SIZE-39');
```

## Fit the symbol into a fixed image

Set `AutoSizeMode.NEAREST` and specify the image bounds. Leave enough space for the symbol and its padding.

```javascript
const image = generate(EncodeTypes.CODE_39, 'SIZE-39', parameters => {
    parameters.setAutoSizeMode(AutoSizeMode.NEAREST);
    parameters.getImageWidth().setPixels(600);
    parameters.getImageHeight().setPixels(150);
});
assert.deepEqual(pngSize(image), { width: 600, height: 150 });
readOne(image, DecodeType.CODE_39, 'SIZE-39');
```
