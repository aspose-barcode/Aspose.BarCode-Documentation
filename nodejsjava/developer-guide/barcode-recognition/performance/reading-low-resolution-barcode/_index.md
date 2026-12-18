---
title: "Read Low-Resolution Barcodes"
description: "Compare recognition on several pixel widths using the same barcode content."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 80
url: /nodejsjava/developer-guide/barcode-recognition/performance/reading-low-resolution-barcode/
---

# Read Low-Resolution Barcodes

Compare recognition on several pixel widths using the same barcode content.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/reading-low-resolution-barcode.example.js" target="_blank" rel="noopener noreferrer">reading-low-resolution-barcode.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/performance/reading-low-resolution-barcode.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, pngSize } = require('./examples/common/helpers');

const { BarCodeReader, DecodeType, QualitySettings } = asposebarcode.recognition;
```

## Compare clean and downscaled barcode images

Downscaling can merge neighboring bars. The test checks widths of 600, 150, 80 and 40 pixels and uses `QualitySettings.getMaxQuality()` for every scan. Only the 600-pixel baseline must be recognized. The test reports the number of results at each width and checks the type of every detected symbol.

```javascript
test("Measure recognition at four image widths", t => {
    for (const width of [600, 150, 80, 40]) {
        const file = fixture('code128-' + width + 'px.png', 'performance');
        assert.equal(pngSize(file).width, width);

        const reader = new BarCodeReader(file, null, DecodeType.CODE_128);
        reader.setQualitySettings(QualitySettings.getMaxQuality());
        const results = reader.readBarCodes();
        t.diagnostic(width + ' px | ' + results.length + ' found');
        assert.ok(results.length <= 1);
        if (width === 600) {
            assert.equal(results.length, 1);
        }
        for (const result of results) {
            assert.equal(result.getCodeType(), DecodeType.CODE_128);
            assert.ok(result.getCodeText().length > 0);
        }
    }
});
```

Treat the smallest widths as stress cases. Use the lowest resolution that preserves the necessary recognition rate for your real input pipeline.
