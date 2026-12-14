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

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/recognition-presets.example.js" target="_blank" rel="noopener noreferrer">recognition-presets.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/performance/recognition-presets.example.js
```

## Compare recognition presets on two inputs

Run the same images with a fast preset and a higher-quality preset. Record elapsed time for comparison and validate the expected result independently of timing.

```javascript
const presets = [
    ['HighPerformance', QualitySettings.getHighPerformance()],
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
assert.equal(comparisons[0].results[0].getCodeText(), 'QUICK-START-39');
assert.equal(comparisons.at(-1).results[0].getCodeText(), 'QUICK-START-39');
```
