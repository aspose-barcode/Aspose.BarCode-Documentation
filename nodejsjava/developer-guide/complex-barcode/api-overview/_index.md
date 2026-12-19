---
title: "Complex Barcode API Overview"
description: "Identify the code-generation, image-recognition, and payload-decoding classes."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 4
url: /nodejsjava/developer-guide/complex-barcode/api-overview/
---

# Complex Barcode API Overview

Identify the code-generation, image-recognition, and payload-decoding classes.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/introduction/complex-barcode-api.example.js" target="_blank" rel="noopener noreferrer">complex-barcode-api.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/complex/introduction/complex-barcode-api.example.js
```

The sample data comes from <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/sample-models.js" target="_blank" rel="noopener noreferrer">sample-models.js</a>. The functions used here are included below.

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { licensed, png, readOne } = require('./examples/common/helpers');

const { DecodeType } = asposebarcode.recognition;
const { ComplexBarcodeGenerator, ComplexCodetextReader } = asposebarcode.complexBarcode;
const { EncodeTypes } = asposebarcode.generation;
const {
    HIBCPASCodetext,
    HIBCPASDataLocation,
    HIBCPASDataType
} = asposebarcode.complexBarcode;

function createHibcPas() {
    const pas = new HIBCPASCodetext();
    pas.setBarcodeType(EncodeTypes.HIBC_DATA_MATRIX_PAS);
    pas.setDataLocation(HIBCPASDataLocation.PATIENT);
    pas.addRecord(HIBCPASDataType.LABELER_IDENTIFICATION_CODE, 'A123');
    pas.addRecord(HIBCPASDataType.MANUFACTURER_SERIAL_NUMBER, 'SERIAL123');
    return pas;
}
```

## Recognize the carrier and decode the model

Pass a typed code text object to `ComplexBarcodeGenerator` to create the carrier image. Use `BarCodeReader` to recognize it. Select the matching `ComplexCodetextReader` method to interpret its text.

```javascript
test("Recognize the carrier and decode the model", () => {
    const pas = createHibcPas();

    const image = png(new ComplexBarcodeGenerator(pas));
    const result = readOne(image, DecodeType.HIBC_DATA_MATRIX_PAS);
    const payload = licensed ? result.getCodeText() : pas.getConstructedCodetext();
    const decoded = ComplexCodetextReader.tryDecodeHIBCPAS(payload);
    assert.ok(decoded);
    assert.equal(decoded.getRecords().length, 2);
});
```

Evaluation mode may mask recognized text. The linked examples verify carrier recognition and decode the constructed text in evaluation mode. With a license they decode the text returned by recognition.
