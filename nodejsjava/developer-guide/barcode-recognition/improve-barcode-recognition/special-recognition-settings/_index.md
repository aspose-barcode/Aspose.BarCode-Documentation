---
title: "Read Damaged, Blurred and Inverted Barcodes"
type: docs
description: "Select a recognition setting based on the image defect and check the result on a known sample."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: /nodejsjava/read-damaged-barcodes/
---

# Read Damaged, Blurred and Inverted Barcodes

Select a recognition setting based on the image defect and check the result on a known sample.

## Identify the defect

| Missing ink in Code 128 | Noise in Data Matrix |
| --- | --- |
| ![Missing ink in Code 128](code128_whitespots.png) | ![Noise in Data Matrix](datamatrix_noised.png) |

Start with a known barcode type and a fresh preset for each experiment. The first sample contains noise. `BarcodeQualityMode.LOW` describes the expected quality of the input. The second image is blurred, so the example selects `DeconvolutionMode.SLOW`. Both settings refine the High Quality preset.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/reading-damaged-barcode.example.js" target="_blank" rel="noopener noreferrer">reading-damaged-barcode.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/recognition/performance/reading-damaged-barcode.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { BarcodeQualityMode, DecodeType, DeconvolutionMode, QualitySettings } = asposebarcode.recognition;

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

The helper checks that one symbol of the requested type was found. In an application, also verify the decoded value against the expected format.

## Read light bars on a dark background

![Normal and inverted Aztec symbols](aztec_regular_inverse.png)

Call `settings.setInverseImage(InverseImageMode.ENABLED)` and pass the settings to `reader.setQualitySettings(settings)`. The linked example tests a light-on-dark QR Code.

## Check the smallest module

A downscaled image can lose entire modules. Compare the same preset across sizes. If you know the smallest module width in pixels, use the X-dimension settings shown in the linked example. A minimum larger than a real module can exclude that symbol from the search.

## Review uncertain results

When allowing potentially incorrect results, record the confidence and check the payload independently. Compare against a stricter scan of the same input. A larger result count alone is insufficient evidence of successful recovery.

## Distinguish background clutter from symbol damage

For labels surrounded by patterns or other print, try `settings.setComplexBackground(ComplexBackgroundMode.ENABLED)`. Compare the results with a crop containing just the symbol and its quiet zones. If the cropped image is also unreadable, inspect the module edges, contrast and resolution before changing additional settings.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/reading-color-inverted.example.js" target="_blank" rel="noopener noreferrer">reading-color-inverted.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/reading-low-resolution-barcode.example.js" target="_blank" rel="noopener noreferrer">reading-low-resolution-barcode.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/deconvolution-mode.example.js" target="_blank" rel="noopener noreferrer">deconvolution-mode.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/minimal-xdimension.example.js" target="_blank" rel="noopener noreferrer">minimal-xdimension.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/allow-incorrect-barcodes.example.js" target="_blank" rel="noopener noreferrer">allow-incorrect-barcodes.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/qualitysettings/" target="_blank" rel="noopener noreferrer">QualitySettings</a>
