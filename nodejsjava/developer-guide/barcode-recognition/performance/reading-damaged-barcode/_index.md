---
title: "Read Damaged Barcodes"
description: "Use noise and blur settings on images with different damage patterns."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 70
url: /nodejsjava/developer-guide/barcode-recognition/performance/reading-damaged-barcode/
---

# Read Damaged Barcodes

Use noise and blur settings on images with different damage patterns.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/reading-damaged-barcode.example.js" target="_blank" rel="noopener noreferrer">reading-damaged-barcode.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/performance/reading-damaged-barcode.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { BarcodeQualityMode, DecodeType, DeconvolutionMode, QualitySettings } = asposebarcode.recognition;
```

## Recover recognizable data from degraded inputs

Try low barcode quality on the noisy linear symbol and slower deconvolution on the blurred QR. Verify recovered data against your own format requirements.

```javascript
test("Recover recognizable data from degraded inputs", () => {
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
});
```
