---
title: "Using ComplexBarcodeGenerator"
description: "Choose a regular or complex barcode generator according to the payload."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 25
url: /nodejsjava/developer-guide/complex-barcode/concepts/complex-generator/
---

# Using ComplexBarcodeGenerator

Choose a regular or complex barcode generator according to the payload.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/concepts/complex-generator.example.js" target="_blank" rel="noopener noreferrer">complex-generator.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/complex/concepts/complex-generator.example.js
```

The sample data comes from <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/sample-models.js" target="_blank" rel="noopener noreferrer">sample-models.js</a>.

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { png, readOne } = require('./examples/common/helpers');
const { createSwissQR } = require('./examples/complex/sample-models');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
const { ComplexBarcodeGenerator } = asposebarcode.complexBarcode;
```

## Render a payment model as a QR image

Use `BarcodeGenerator` when you already have ordinary text or bytes. Use `ComplexBarcodeGenerator` when a typed model needs to construct industry-specific text before rendering.

```javascript
test("Render a payment model as a QR image", () => {
    const codetext = createSwissQR();

    const generated = png(new ComplexBarcodeGenerator(codetext));
    readOne(generated, DecodeType.QR);
    const ordinary = png(new BarcodeGenerator(EncodeTypes.QR, 'https://example.com/'));
    readOne(ordinary, DecodeType.QR, 'https://example.com/');
});
```
