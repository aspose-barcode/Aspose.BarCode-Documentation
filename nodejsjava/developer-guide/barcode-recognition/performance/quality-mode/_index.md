---
title: "Barcode Quality Mode"
description: "Tune the quality analysis after choosing an overall recognition preset."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
url: /nodejsjava/developer-guide/barcode-recognition/performance/quality-mode/
---

# Barcode Quality Mode

Tune the quality analysis after choosing an overall recognition preset.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/quality-mode.example.js" target="_blank" rel="noopener noreferrer">quality-mode.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/performance/quality-mode.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { BarcodeQualityMode, DecodeType, QualitySettings } = asposebarcode.recognition;
```

## Set the expected barcode quality

The test applies `HIGH` and `LOW` to each of two Code 128 images while keeping the High Quality preset fixed. Each diagnostic line reports the input, the assumed quality and the confidence returned by the reader.

```javascript
test("Compare the expected quality on the same two inputs", t => {
    for (const file of ['code128-clean.png', 'code128-noisy.png']) {
        for (const mode of ['HIGH', 'LOW']) {
            const quality = QualitySettings.getHighQuality();
            quality.setBarcodeQuality(BarcodeQualityMode[mode]);
            const result = readOne(fixture(file, 'performance'), DecodeType.CODE_128, undefined, {
                configure: reader => reader.setQualitySettings(quality)
            });
            t.diagnostic([file, mode, 'confidence ' + result.getConfidence()].join(' | '));
        }
    }
});
```
