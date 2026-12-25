---
title: "Minimum X-Dimension"
description: "Provide a scale hint for the expected minimum module or narrow bar width."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
url: /nodejsjava/developer-guide/barcode-recognition/performance/minimal-xdimension/
---

# Minimum X-Dimension

Provide a scale hint for the expected minimum module or narrow bar width.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/minimal-xdimension.example.js" target="_blank" rel="noopener noreferrer">minimal-xdimension.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/performance/minimal-xdimension.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { generate, readOne } = require('./examples/common/helpers');

const { EncodeTypes } = asposebarcode.generation;
const { DecodeType, QualitySettings, XDimensionMode } = asposebarcode.recognition;
```

## Set a minimum X-dimension in pixels

Select `USE_MINIMAL_X_DIMENSION` before setting the value. Measure the module in the input image, because this setting uses pixels.

```javascript
test("Set a minimum X-dimension in pixels", () => {
    for (const pixels of [2, 4]) {
        const image = generate(EncodeTypes.CODE_39, 'MODULE-39', parameters => {
            parameters.getBarcode().getXDimension().setPixels(pixels);
        });
        const quality = QualitySettings.getNormalQuality();
        quality.setXDimension(XDimensionMode.USE_MINIMAL_X_DIMENSION);
        quality.setMinimalXDimension(pixels);
        readOne(image, DecodeType.CODE_39, 'MODULE-39', {
            configure: reader => reader.setQualitySettings(quality)
        });
    }
});
```
