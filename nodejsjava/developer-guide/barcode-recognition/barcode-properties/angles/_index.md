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

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/angles.example.js" target="_blank" rel="noopener noreferrer">angles.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/barcode-properties/angles.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { DecodeType } = asposebarcode.recognition;
```

## Read a rotated QR angle

Get the region from the result and use `getAngle()` when you need to know how the symbol is oriented. Use the four corner points to draw an overlay on the original image. Angle representations can differ for equivalent rotations.

```javascript
test("Read a rotated QR angle", () => {
    const result = readOne(fixture('rotated-qr.png'), DecodeType.QR, 'https://example.com/quick-start');
    const region = result.getRegion();
    const angle = region.getAngle();
    assert.ok(Number.isFinite(angle));
    assert.ok(Math.abs(angle) > 0);
    assert.equal(region.getPoints().length, 4);
});
```
