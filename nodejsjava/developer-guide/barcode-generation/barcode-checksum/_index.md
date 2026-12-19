---
title: "Set Barcode Checksum"
description: "Configure optional checksums and supply valid check digits for symbologies that require them."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
url: /nodejsjava/developer-guide/barcode-generation/barcode-checksum/
---

# Set Barcode Checksum

Configure optional checksums and supply valid check digits for symbologies that require them.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/checksum/barcode-checksum.example.js" target="_blank" rel="noopener noreferrer">barcode-checksum.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/barcode-generation/checksum/barcode-checksum.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { generate, png, readOne } = require('./examples/common/helpers');

const { BarcodeGenerator, EnableChecksum, EncodeTypes } = asposebarcode.generation;
const { ChecksumValidation, DecodeType } = asposebarcode.recognition;
```

## Generate an optional Code 39 checksum

Turn on the optional Code 39 checksum with `setChecksumEnabled()`. Use the recognition-side `ChecksumValidation.ON` to verify the generated symbol. The fixture payload sums to the check character `C`.

```javascript
test("Generate an optional Code 39 checksum", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'QUICK-START-39');
    generator.getParameters().getBarcode().setChecksumEnabled(EnableChecksum.YES);
    const result = readOne(png(generator), DecodeType.CODE_39, 'QUICK-START-39C', {
        configure: reader => reader.getBarcodeSettings().setChecksumValidation(ChecksumValidation.ON)
    });
    assert.equal(result.getCodeType(), DecodeType.CODE_39);
});
```

## Generate EAN-13 with its mandatory check digit

EAN-13 includes a required check digit. Supply a complete valid 13-digit value when you already know the GTIN.

```javascript
test("Generate EAN-13 with its mandatory check digit", () => {
    const image = generate(EncodeTypes.EAN_13, '5901234123457');
    readOne(image, DecodeType.EAN_13, '5901234123457');
});
```
