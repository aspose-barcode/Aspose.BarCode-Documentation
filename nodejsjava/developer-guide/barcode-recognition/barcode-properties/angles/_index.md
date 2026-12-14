---
title: "Angles"
description: "Inspect the orientation and corner points of a recognized barcode."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/developer-guide/barcode-recognition/barcode-properties/angles/
---

# Angles

Inspect the orientation and corner points of a recognized barcode.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/angles.example.js" target="_blank" rel="noopener noreferrer">angles.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/barcode-properties/angles.example.js
```

## Read a rotated QR angle

Get the region from the result and use `getAngle()` when you need to know how the symbol is oriented. Use the four corner points to draw an overlay on the original image. Angle representations can differ for equivalent rotations.

```javascript
const result = readOne(fixture('rotated-qr.png'), DecodeType.QR, 'https://example.com/quick-start');
const region = result.getRegion();
const angle = region.getAngle();
assert.ok(Number.isFinite(angle));
assert.ok(Math.abs(angle) > 0);
assert.equal(region.getPoints().length, 4);
```
