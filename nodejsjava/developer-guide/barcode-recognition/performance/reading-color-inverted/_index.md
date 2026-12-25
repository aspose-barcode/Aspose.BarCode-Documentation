---
title: "Read Inverted Barcodes"
description: "Recognize a barcode with light modules on a dark background."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 90
url: /nodejsjava/developer-guide/barcode-recognition/performance/reading-color-inverted/
---

# Read Inverted Barcodes

Recognize a barcode with light modules on a dark background.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/reading-color-inverted.example.js" target="_blank" rel="noopener noreferrer">reading-color-inverted.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/performance/reading-color-inverted.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { DecodeType, InverseImageMode, QualitySettings } = asposebarcode.recognition;
```

## Enable inverse image recognition

Set `InverseImageMode.ENABLED` on a quality preset for known inverted inputs, then apply the settings to the reader.

```javascript
test("Enable inverse image recognition", () => {
    const settings = QualitySettings.getNormalQuality();
    settings.setInverseImage(InverseImageMode.ENABLED);
    readOne(fixture('inverted-qr.png'), DecodeType.QR, 'https://example.com/quick-start', {
        configure: reader => reader.setQualitySettings(settings)
    });
});
```
