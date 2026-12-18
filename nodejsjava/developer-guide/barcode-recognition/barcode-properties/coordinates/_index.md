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

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/coordinates.example.js" target="_blank" rel="noopener noreferrer">coordinates.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/barcode-properties/coordinates.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { DecodeType } = asposebarcode.recognition;
```

## Read rectangle and corner coordinates

Use the enclosing rectangle for a quick crop. The quadrangle and its corner points follow the barcode shape more closely on rotated or skewed images. Coordinates refer to the original input image.

```javascript
test("Read rectangle and corner coordinates", () => {
    const result = readOne(fixture('qr.png'), DecodeType.QR, 'https://example.com/quick-start');
    const region = result.getRegion();
    const rectangle = region.getRectangle();
    const quadrangle = region.getQuadrangle();
    const points = region.getPoints();

    assert.ok(rectangle.width > 0 && rectangle.height > 0);
    assert.ok(quadrangle);
    assert.equal(points.length, 4);
    assert.ok(points.every(point => Number.isFinite(point.x) && Number.isFinite(point.y)));
});
```
