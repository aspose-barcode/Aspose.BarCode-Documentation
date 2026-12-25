---
title: "Recognition Presets"
description: "Compare speed and recognition results for clean and low-contrast samples."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/developer-guide/barcode-recognition/performance/recognition-presets/
---

# Recognition Presets

Compare speed and recognition results for clean and low-contrast samples.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/recognition-presets.example.js" target="_blank" rel="noopener noreferrer">recognition-presets.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/performance/recognition-presets.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture } = require('./examples/common/helpers');

const { BarCodeReader, DecodeType, QualitySettings } = asposebarcode.recognition;
```

## Compare four presets on two inputs

Each of the four presets processes both the original and low-contrast Code 39 images. The test prints the elapsed time and result count for each scan, then checks the type and text. Repeat the measurements after warm-up before comparing speeds.

```javascript
test("Compare recognition presets on two inputs", t => {
    const presets = [
        ['HighPerformance', QualitySettings.getHighPerformance()],
        ['NormalQuality', QualitySettings.getNormalQuality()],
        ['HighQuality', QualitySettings.getHighQuality()],
        ['MaxQuality', QualitySettings.getMaxQuality()]
    ];
    const comparisons = presets.flatMap(([preset, settings]) =>
        ['code39.png', 'low-contrast-code39.png'].map(file => {
            const reader = new BarCodeReader(fixture(file), null, DecodeType.CODE_39);
            reader.setQualitySettings(settings);
            const started = performance.now();
            const results = reader.readBarCodes();
            return { preset, file, results, elapsedMs: performance.now() - started };
        })
    );
    for (const { preset, file, results, elapsedMs } of comparisons) {
        t.diagnostic([preset, file, results.length + ' found', elapsedMs.toFixed(1) + ' ms'].join(' | '));
        assert.equal(results.length, 1);
        assert.equal(results[0].getCodeType(), DecodeType.CODE_39);
        assert.equal(results[0].getCodeText(), 'QUICK-START-39');
    }
});
```
