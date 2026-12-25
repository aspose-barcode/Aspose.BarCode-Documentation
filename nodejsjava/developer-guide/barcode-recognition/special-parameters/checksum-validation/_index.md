---
title: "Checksum Validation"
description: "Use DEFAULT, ON, and OFF for recognition-side checksum handling."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 30
url: /nodejsjava/developer-guide/barcode-recognition/special-parameters/checksum-validation/
---

# Checksum Validation

Use DEFAULT, ON, and OFF for recognition-side checksum handling.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/checksum-validation.example.js" target="_blank" rel="noopener noreferrer">checksum-validation.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/special-parameters/checksum-validation.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { BarCodeReader, ChecksumValidation, DecodeType } = asposebarcode.recognition;
```

## Compare checksum modes

`DEFAULT` uses the symbology policy. `ON` requires validation where applicable, and `OFF` turns off the optional validation. The example uses Code 39 because its checksum is optional.

```javascript
test("Compare checksum modes", () => {
    const file = fixture('code39.png');
    for (const mode of [ChecksumValidation.DEFAULT, ChecksumValidation.OFF]) {
        readOne(file, DecodeType.CODE_39, 'QUICK-START-39', {
            configure: reader => reader.getBarcodeSettings().setChecksumValidation(mode)
        });
    }
    const required = new BarCodeReader(file, null, DecodeType.CODE_39);
    required.getBarcodeSettings().setChecksumValidation(ChecksumValidation.ON);
    assert.deepEqual(required.readBarCodes(), []);
    readOne(fixture('code39-checksum.png'), DecodeType.CODE_39, 'QUICK-START-39C', {
        configure: reader => reader.getBarcodeSettings().setChecksumValidation(ChecksumValidation.ON)
    });
});
```
