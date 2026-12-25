---
title: "Configure X-Dimension"
description: "Set X-dimension for a narrow bar in a linear code or for a module in a 2D code."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 70
url: /nodejsjava/developer-guide/barcode-generation/xdimension/
---

# Configure X-Dimension

Set X-dimension for a narrow bar in a linear code or for a module in a 2D code.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/size/xdimension.example.js" target="_blank" rel="noopener noreferrer">xdimension.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/barcode-generation/size/xdimension.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { generate, pngSize, readOne } = require('./examples/common/helpers');

const { EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
```

## Compare output at two module sizes

Generate the same payload at two sizes to isolate the effect of X-dimension. Use a larger value if the expected imaging or printing conditions require more robust modules.

```javascript
test("Compare output at two module sizes", () => {
    const widths = [2, 4].map(size => {
        const image = generate(EncodeTypes.CODE_39, 'MODULE-39', parameters => {
            parameters.getBarcode().getXDimension().setPixels(size);
        });
        readOne(image, DecodeType.CODE_39, 'MODULE-39');
        return pngSize(image).width;
    });
    assert.ok(widths[1] > widths[0]);
});
```

## Configure module size for QR

For QR, X-dimension sets the side length of an individual module. To compensate for measured ink spread, adjust the value returned by `getBarWidthReduction()` and check readability again.

```javascript
test("Configure module size for QR", () => {
    const image = generate(EncodeTypes.QR, 'QR module size', parameters => {
        parameters.getBarcode().getXDimension().setPixels(5);
    });
    readOne(image, DecodeType.QR, 'QR module size');
});
```
