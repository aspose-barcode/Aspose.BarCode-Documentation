---
title: "Work with Symbology Types"
description: "Search for a list of candidate symbologies or choose a single expected type for each input."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
url: /nodejsjava/developer-guide/barcode-recognition/barcode-properties/work-with-symbology-types/
---

# Work with Symbology Types

Search for a list of candidate symbologies or choose a single expected type for each input.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/choose-symbology/work-with-symbology-types.example.js" target="_blank" rel="noopener noreferrer">work-with-symbology-types.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/choose-symbology/work-with-symbology-types.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { BarCodeReader, DecodeType, QualitySettings } = asposebarcode.recognition;
```

## Scan for a known set of types

Give the reader an array of candidate types if a label can contain both a linear and a matrix code. The example sets a 10-second recognition timeout and checks both types without assuming detection order.

```javascript
test("Scan for a known set of types", () => {
    const types = [DecodeType.CODE_39, DecodeType.QR];
    const reader = new BarCodeReader(fixture('mixed.png'), null, types);
    reader.setTimeout(10000);
    assert.equal(Number(reader.getTimeout()), 10000);
    const results = reader.readBarCodes();
    assert.equal(results.length, 2);
    const actual = new Set(results.map(result => result.getCodeType()));
    assert.deepEqual(actual, new Set(types));
});
```

## Read common linear, 2D, and postal types

The second test selects a single decode type for each file and uses the High Quality preset for all five inputs.

```javascript
test("Read common linear, 2D, and postal types", () => {
    const samples = [
        ['code128.png', DecodeType.CODE_128, 'QUICK-START-128'],
        ['ean13.png', DecodeType.EAN_13, '5901234123457'],
        ['datamatrix.png', DecodeType.DATA_MATRIX, 'QUICK-START-DM'],
        ['pdf417.png', DecodeType.PDF_417, 'QUICK-START-PDF417'],
        ['postnet.png', DecodeType.POSTNET, '12345']
    ];
    for (const [name, type, text] of samples) {
        readOne(fixture(name), type, text, {
            configure: reader => reader.setQualitySettings(QualitySettings.getHighQuality())
        });
    }
});
```
