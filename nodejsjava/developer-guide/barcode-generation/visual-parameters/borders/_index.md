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

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/borders.example.js" target="_blank" rel="noopener noreferrer">borders.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/visual-parameters/borders.example.js
```

## Add an outer image border

Turn on the image border with `setVisible(true)`. Set its width and style, then leave padding between it and the barcode area.

```javascript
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
```

## Configure ITF-14 bearer bars

ITF-14 bearer bars belong to the symbol layout. Select the bearer bar type through the ITF parameters.

```javascript
const image = generate(EncodeTypes.ITF_14, '10012345678902', parameters => {
    parameters.getBarcode().getITF().setBorderType(ITF14BorderType.FRAME);
});
readOne(image, DecodeType.ITF_14, '10012345678902');
```
