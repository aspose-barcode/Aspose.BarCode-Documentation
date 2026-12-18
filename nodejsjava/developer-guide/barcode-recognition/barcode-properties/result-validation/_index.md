---
title: "Result Validation"
description: "Verify the symbology, checksum behavior, confidence category, and application payload."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
url: /nodejsjava/developer-guide/barcode-recognition/barcode-properties/result-validation/
---

# Result Validation

Verify the symbology, checksum behavior, confidence category, and application payload.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/result-validation.example.js" target="_blank" rel="noopener noreferrer">result-validation.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/barcode-properties/result-validation.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { BarCodeConfidence, BarCodeReader, ChecksumValidation, DecodeType } = asposebarcode.recognition;
```

## Validate recognized data and confidence

Apply checksum policy through `BarcodeSettings`. Treat a confidence value as recognition information and validate the result against the format and values expected by your application.

```javascript
test("Validate recognized data and confidence", () => {
    const result = readOne(fixture('code39-checksum.png'), DecodeType.CODE_39, 'QUICK-START-39C', {
        configure: reader => reader.getBarcodeSettings().setChecksumValidation(ChecksumValidation.ON)
    });
    assert.ok(result.getConfidence() >= BarCodeConfidence.MODERATE);
    assert.match(result.getCodeText(), /^QUICK-START-39[A-Z]$/);

    const missingChecksum = new BarCodeReader(fixture('code39.png'), null, DecodeType.CODE_39);
    missingChecksum.getBarcodeSettings().setChecksumValidation(ChecksumValidation.ON);
    assert.deepEqual(missingChecksum.readBarCodes(), []);
});
```
