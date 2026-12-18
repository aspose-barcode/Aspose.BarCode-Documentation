---
title: "Region of Interest"
description: "Restrict recognition to known zones using pixel coordinates."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 30
url: /nodejsjava/developer-guide/barcode-recognition/region-of-interest/
---

# Region of Interest

Restrict recognition to known zones using pixel coordinates.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/roi/region-of-interest.example.js" target="_blank" rel="noopener noreferrer">region-of-interest.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/roi/region-of-interest.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { BarCodeReader, DecodeType } = asposebarcode.recognition;
```

## Scan a single region or multiple regions

Pass a rectangle or an array of rectangles as the second argument to `BarCodeReader`. The sample image contains Code 39 in the left region and QR in the right region.

```javascript
test("Scan a single region or multiple regions", () => {
    const left = { x: 0, y: 0, width: 940, height: 300 };
    const right = { x: 960, y: 0, width: 240, height: 300 };
    const file = fixture('mixed.png');
    const types = [DecodeType.CODE_39, DecodeType.QR];

    const qr = readOne(file, DecodeType.QR, 'https://example.com/quick-start', { area: right });
    assert.equal(qr.getRegion().getPoints().length, 4);

    const zonesReader = new BarCodeReader(file, [left, right], types);
    const results = zonesReader.readBarCodes();
    assert.equal(results.length, 2);
    const found = new Set(results.map(result => result.getCodeType()));
    assert.deepEqual(found, new Set(types));
});
```
