---
title: "Coordinates"
description: "Locate recognized barcodes in source image pixel coordinates."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: /nodejsjava/developer-guide/barcode-recognition/barcode-properties/coordinates/
---

# Coordinates

Locate recognized barcodes in source image pixel coordinates.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/coordinates.example.js" target="_blank" rel="noopener noreferrer">coordinates.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/barcode-properties/coordinates.example.js
```

## Read rectangle and corner coordinates

Use the enclosing rectangle for a quick crop. The quadrangle and its corner points follow the barcode shape more closely on rotated or skewed images. Coordinates refer to the original input image.

```javascript
const result = readOne(fixture('qr.png'), DecodeType.QR, 'https://example.com/quick-start');
const region = result.getRegion();
const rectangle = region.getRectangle();
const quadrangle = region.getQuadrangle();
const points = region.getPoints();

assert.ok(rectangle.width > 0 && rectangle.height > 0);
assert.ok(quadrangle);
assert.equal(points.length, 4);
assert.ok(points.every(point => Number.isFinite(point.x) && Number.isFinite(point.y)));
```
