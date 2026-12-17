---
title: "Region of Interest"
description: "Restrict recognition to known zones using pixel coordinates."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
url: /nodejsjava/developer-guide/barcode-recognition/region-of-interest/
---

# Region of Interest

Restrict recognition to known zones using pixel coordinates.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/roi/region-of-interest.example.js" target="_blank" rel="noopener noreferrer">region-of-interest.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/roi/region-of-interest.example.js
```

## Scan a single region or multiple regions

Pass a rectangle or an array of rectangles as the second argument to `BarCodeReader`. The sample image contains Code 39 in the left region and QR in the right region.

```javascript
const left = { x: 0, y: 0, width: 940, height: 300 };
const right = { x: 960, y: 0, width: 240, height: 300 };
const file = fixture('mixed.png');
const types = [DecodeType.CODE_39, DecodeType.QR];

const rightReader = new BarCodeReader(file, right, types);
const rightTypes = rightReader.readBarCodes().map(result => result.getCodeType());
assert.deepEqual(rightTypes, [DecodeType.QR]);

const zonesReader = new BarCodeReader(file, [left, right], types);
const found = new Set(zonesReader.readBarCodes().map(result => result.getCodeType()));
assert.deepEqual(found, new Set(types));
```
