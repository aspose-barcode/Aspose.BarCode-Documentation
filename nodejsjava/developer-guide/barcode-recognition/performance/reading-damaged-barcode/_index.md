---
title: "Reading Damaged Barcode"
description: "Use noise and blur settings on images with different damage patterns."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 70
url: /nodejsjava/developer-guide/barcode-recognition/performance/reading-damaged-barcode/
---

# Reading Damaged Barcode

Use noise and blur settings on images with different damage patterns.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/reading-damaged-barcode.example.js" target="_blank" rel="noopener noreferrer">reading-damaged-barcode.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/performance/reading-damaged-barcode.example.js
```

## Recover recognizable data from degraded inputs

Try low barcode quality on the noisy linear symbol and slower deconvolution on the blurred QR. Verify recovered data against your own format requirements.

```javascript
const noisySettings = QualitySettings.getHighQuality();
noisySettings.setBarcodeQuality(BarcodeQualityMode.LOW);
readOne(fixture('code128-noisy.png', 'performance'), DecodeType.CODE_128, undefined, {
    configure: reader => reader.setQualitySettings(noisySettings)
});

const blurredSettings = QualitySettings.getHighQuality();
blurredSettings.setDeconvolution(DeconvolutionMode.SLOW);
readOne(fixture('qr-blurred-mild.png', 'performance'), DecodeType.QR, undefined, {
    configure: reader => reader.setQualitySettings(blurredSettings)
});
```
