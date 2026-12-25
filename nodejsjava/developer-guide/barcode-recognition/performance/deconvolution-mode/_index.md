---
title: "Deconvolution Mode"
description: "Choose the amount of deconvolution used for blur recovery."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
url: /nodejsjava/developer-guide/barcode-recognition/performance/deconvolution-mode/
---

# Deconvolution Mode

Choose the amount of deconvolution used for blur recovery.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/deconvolution-mode.example.js" target="_blank" rel="noopener noreferrer">deconvolution-mode.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/performance/deconvolution-mode.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { DecodeType, DeconvolutionMode, QualitySettings } = asposebarcode.recognition;
```

## Apply slow deconvolution to a blurred QR

Start with a quality preset, then adjust `setDeconvolution()` for the blur in your inputs. Compare `FAST`, `NORMAL`, and `SLOW` on representative images before adopting the more expensive setting.

```javascript
test("Apply slow deconvolution to a blurred QR", () => {
    const quality = QualitySettings.getHighQuality();
    quality.setDeconvolution(DeconvolutionMode.SLOW);
    readOne(fixture('qr-blurred-mild.png', 'performance'), DecodeType.QR, undefined, {
        configure: reader => reader.setQualitySettings(quality)
    });
});
```
