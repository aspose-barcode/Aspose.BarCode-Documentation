---
title: "Read Raw Barcode Bytes"
description: "Use the decoded bytes for binary data and inspect raw GS1 field separators when necessary."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
url: /nodejsjava/developer-guide/barcode-recognition/barcode-properties/reading-code-text-raw/
---

# Read Raw Barcode Bytes

Use the decoded bytes for binary data and inspect raw GS1 field separators when necessary.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/reading-code-text-raw.example.js" target="_blank" rel="noopener noreferrer">reading-code-text-raw.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/barcode-properties/reading-code-text-raw.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { licensed, png } = require('./examples/common/helpers');

const { BarcodeGenerator, DataMatrixEncodeMode, EncodeTypes, Pdf417EncodeMode } = asposebarcode.generation;
const { BarCodeReader, DecodeType } = asposebarcode.recognition;
```

## Recover binary Data Matrix and PDF417 payloads

Normalize the value of `getCodeBytes()` to a Node.js `Buffer`. This preserves zero bytes and bytes outside the ASCII range. The sample verifies the entire binary payload when a license is available.

```javascript
test("Recover binary Data Matrix and PDF417 payloads", () => {
    const bytes = Buffer.from([0x41, 0x00, 0xfe, 0x7f]);
    const dataMatrix = new BarcodeGenerator(EncodeTypes.DATA_MATRIX, '');
    dataMatrix.getParameters().getBarcode().getDataMatrix().setEncodeMode(DataMatrixEncodeMode.BINARY);
    dataMatrix.setCodeText(bytes);
    const pdf417 = new BarcodeGenerator(EncodeTypes.PDF_417, '');
    pdf417.getParameters().getBarcode().getPdf417().setEncodeMode(Pdf417EncodeMode.BINARY);
    pdf417.setCodeText(bytes);

    for (const [generator, type] of [[dataMatrix, DecodeType.DATA_MATRIX], [pdf417, DecodeType.PDF_417]]) {
        const reader = new BarCodeReader(png(generator), null, type);
        const results = reader.readBarCodes();
        assert.equal(results.length, 1);
        assert.equal(results[0].getCodeType(), type);
        const raw = Buffer.from(results[0].getCodeBytes());
        assert.ok(raw.length > 0);
        if (licensed) {
            assert.deepEqual(raw, bytes);
        }
    }
});
```

For GS1 data, recognize the correct GS1 symbology before deciding whether to consume the formatted text or raw bytes. Preserve leading zeros and inspect ASCII Group Separator (0x1D) where the selected recognition settings retain it.
