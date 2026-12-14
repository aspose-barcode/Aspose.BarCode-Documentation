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

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/quality-mode.example.js" target="_blank" rel="noopener noreferrer">quality-mode.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/performance/quality-mode.example.js
```

## Set the expected barcode quality

`BarcodeQualityMode` describes the quality of the input expected by the reader. Start with a preset and set `LOW` for a noisy or degraded input. Compare settings against a clean baseline.

```javascript
for (const [file, mode] of [['code128-clean.png', BarcodeQualityMode.HIGH], ['code128-noisy.png', BarcodeQualityMode.LOW]]) {
    const quality = QualitySettings.getHighQuality();
    quality.setBarcodeQuality(mode);
    readOne(fixture(file, 'performance'), DecodeType.CODE_128, undefined, {
        configure: reader => reader.setQualitySettings(quality)
    });
}
```
