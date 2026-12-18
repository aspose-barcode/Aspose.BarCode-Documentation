---
title: "Choose a Recognition Preset"
type: docs
description: "Compare four QualitySettings presets on the same clean and low-contrast Code 39 images."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/barcode-reading-presets/
---

# Choose a Recognition Preset

Compare four QualitySettings presets on the same clean and low-contrast Code 39 images.

## Select a starting point

| Factory method | Suggested starting point |
| --- | --- |
| `QualitySettings.getHighPerformance()` | Clean images where latency matters. |
| `QualitySettings.getNormalQuality()` | A baseline for everyday input. |
| `QualitySettings.getHighQuality()` | Images where the baseline misses symbols. |
| `QualitySettings.getMaxQuality()` | Difficult samples for which additional processing time is acceptable. |

![Examples of differences in barcode image quality](barcodes_different_quality.png)

## Measure the same operation

Each preset is applied to both files. The test measures only `readBarCodes()` and checks the type and text of all eight results. The test runner prints the file name, preset, number of detections and elapsed time.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/recognition-presets.example.js" target="_blank" rel="noopener noreferrer">recognition-presets.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/recognition/performance/recognition-presets.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture } = require('./examples/common/helpers');

const { BarCodeReader, DecodeType, QualitySettings } = asposebarcode.recognition;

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

A single measurement includes warm-up effects. For a production comparison, repeat the measurements on representative images after warm-up. Compare correct reads, false positives and latency. If the presets behave alike on clean labels, include difficult labels before choosing a default.

## Tune one setting at a time

Start from a fresh preset. For example, adjust `setBarcodeQuality()` when the printed symbol is degraded or `setDeconvolution()` when the image is blurred. Apply the resulting settings to the reader before scanning.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/quality-mode.example.js" target="_blank" rel="noopener noreferrer">quality-mode.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/high-performance-mode.example.js" target="_blank" rel="noopener noreferrer">high-performance-mode.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/quality-settings/quality-settings.example.js" target="_blank" rel="noopener noreferrer">quality-settings.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/qualitysettings/" target="_blank" rel="noopener noreferrer">QualitySettings</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodereader/" target="_blank" rel="noopener noreferrer">BarCodeReader</a>
