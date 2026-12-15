---
title: "Rotate Barcode Images"
description: "Rotate output images and verify that the resulting symbols remain readable."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 70
url: /nodejsjava/developer-guide/barcode-generation/visual-parameters/rotation/
---

# Rotate Barcode Images

Rotate output images and verify that the resulting symbols remain readable.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/rotation.example.js" target="_blank" rel="noopener noreferrer">rotation.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/visual-parameters/rotation.example.js
```

## Rotate a barcode at generation time

Use `setRotationAngle()` on the generation parameters. Test positive and negative angles with the intended image bounds. When combining rotation and fixed dimensions, allow room for the rotated symbol and its quiet zones.

```javascript
for (const angle of [90, 180, -90, 30]) {
    const generator = new BarcodeGenerator(EncodeTypes.QR, 'Rotated barcode');
    generator.getParameters().setRotationAngle(angle);
    generator.getParameters().getBarcode().getXDimension().setPixels(5);
    const file = save(generator, 'rotation', 'qr-' + angle + '.png');
    readOne(file, DecodeType.QR, 'Rotated barcode');
}
```
