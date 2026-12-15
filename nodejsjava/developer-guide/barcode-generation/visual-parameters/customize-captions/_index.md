---
title: "Customize Barcode Captions"
description: "Add presentation labels to an image with independent text, alignment, size, color, and spacing."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
url: /nodejsjava/developer-guide/barcode-generation/visual-parameters/customize-captions/
---

# Customize Barcode Captions

Add presentation labels to an image with independent text, alignment, size, color, and spacing.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/customize-captions.example.js" target="_blank" rel="noopener noreferrer">customize-captions.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/visual-parameters/customize-captions.example.js
```

## Add captions above and below

Set the caption text and visibility to add a label to the image. The encoded payload remains the text passed to the generator.

```javascript
const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'BOX-39');
const parameters = generator.getParameters();
const caption = parameters.getCaptionAbove();
caption.setText('Warehouse inventory');
caption.setVisible(true);
caption.setAlignment(TextAlignment.CENTER);
caption.setTextColor('#234063');
caption.getFont().getSize().setPoint(12);
caption.getPadding().getBottom().setPixels(8);

const below = parameters.getCaptionBelow();
below.setText('Receiving');
below.setVisible(true);
readOne(save(generator, 'captions', 'two-captions.png'), DecodeType.CODE_39, 'BOX-39');
```
