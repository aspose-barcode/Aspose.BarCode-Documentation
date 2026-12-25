---
title: "Complete Complex Barcode Examples"
description: "Check carrier recognition and business fields in complete generation and decoding workflows."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
url: /nodejsjava/developer-guide/complex-barcode/examples/
---

# Complete Complex Barcode Examples

Check carrier recognition and business fields in complete generation and decoding workflows.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/examples/complex-barcode-examples.example.js" target="_blank" rel="noopener noreferrer">complex-barcode-examples.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/complex/examples/complex-barcode-examples.example.js
```

The sample data comes from <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/sample-models.js" target="_blank" rel="noopener noreferrer">sample-models.js</a>.

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { licensed, png, readOne } = require('./examples/common/helpers');
const { createSwissQR, createHibcPas } = require('./examples/complex/sample-models');

const { DecodeType } = asposebarcode.recognition;
const { ComplexBarcodeGenerator, ComplexCodetextReader } = asposebarcode.complexBarcode;
```

## Verify Swiss QR and HIBC PAS data

Use the appropriate decoder for each business standard. For batch jobs, associate the expected carrier and parser with each entry.

```javascript
test("Verify Swiss QR and HIBC PAS carriers and structured fields", () => {
    const codetext = createSwissQR();
    const pas = createHibcPas();

    const cases = [
        [codetext, DecodeType.QR, ComplexCodetextReader.tryDecodeSwissQR],
        [pas, DecodeType.HIBC_DATA_MATRIX_PAS, ComplexCodetextReader.tryDecodeHIBCPAS]
    ];
    const models = cases.map(([source, type, decode]) => {
        const result = readOne(png(new ComplexBarcodeGenerator(source)), type);
        const text = licensed ? result.getCodeText() : source.getConstructedCodetext();
        const model = decode(text);
        assert.ok(model);
        return model;
    });
    assert.equal(models[0].getBill().getReference(), '210000000003139471430009017');
    assert.equal(models[1].getRecords()[1].getData(), 'SERIAL123');
});
```

With a license, the test decodes the recognized text. In evaluation mode the text may be masked, so the test verifies the carrier image and parses the original constructed payload separately.
