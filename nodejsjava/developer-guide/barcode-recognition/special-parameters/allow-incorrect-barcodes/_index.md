---
title: "Allow Incorrect Barcodes"
description: "Inspect how permissive recognition affects a damaged barcode and review results before using them."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/developer-guide/barcode-recognition/special-parameters/allow-incorrect-barcodes/
---

# Allow Incorrect Barcodes

Inspect how permissive recognition affects a damaged barcode and review results before using them.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/allow-incorrect-barcodes.example.js" target="_blank" rel="noopener noreferrer">allow-incorrect-barcodes.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/special-parameters/allow-incorrect-barcodes.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture } = require('./examples/common/helpers');

const { BarCodeReader, DecodeType, QualitySettings } = asposebarcode.recognition;
```

## Compare strict and permissive recognition

Compare the same damaged Code 39 image with `setAllowIncorrectBarcodes(false)` and `setAllowIncorrectBarcodes(true)`. The example logs the result counts and confidence values. It checks the known text `BROKEN999` and allows equal counts. Always validate a permissive result before using it.

```javascript
test("Compare strict and permissive recognition", t => {
    const file = fixture('code39-damaged.png', 'special-parameters');
    const counts = [false, true].map(allowIncorrect => {
        const quality = QualitySettings.getHighQuality();
        quality.setAllowIncorrectBarcodes(allowIncorrect);
        const reader = new BarCodeReader(file, null, DecodeType.CODE_39);
        reader.setQualitySettings(quality);
        const results = reader.readBarCodes();
        const confidence = results.map(result => result.getConfidence());
        t.diagnostic('allowIncorrect=' + allowIncorrect + ' | found=' + results.length + ' | confidence=' + confidence.join(','));
        for (const result of results) {
            assert.equal(result.getCodeType(), DecodeType.CODE_39);
            assert.equal(result.getCodeText(), 'BROKEN999');
        }
        return results.length;
    });
    assert.equal(counts[1], 1);
    assert.ok(counts[1] >= counts[0]);
});
```

The sample can yield the same result in both modes when the barcode is still readable. Measure the difference using the damaged labels and checksum policy typical of your application.
