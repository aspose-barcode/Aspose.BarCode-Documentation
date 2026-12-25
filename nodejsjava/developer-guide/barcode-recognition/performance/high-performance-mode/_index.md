---
title: "High Performance Mode"
description: "Start with a fast preset and limit recognition to the expected symbology on known inputs."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 30
url: /nodejsjava/developer-guide/barcode-recognition/performance/high-performance-mode/
---

# High Performance Mode

Start with a fast preset and limit recognition to the expected symbology on known inputs.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/high-performance-mode.example.js" target="_blank" rel="noopener noreferrer">high-performance-mode.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/performance/high-performance-mode.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { DecodeType, QualitySettings } = asposebarcode.recognition;
```

## Use high performance on a clean symbol

Use `getHighPerformance()` for clean images. Pass an explicit type or set of types to focus the search. Measure throughput using representative inputs on your target machine.

```javascript
test("Use high performance on a clean symbol", () => {
    const inputs = [
        ['qr.png', DecodeType.QR, 'https://example.com/quick-start'],
        ['code128.png', DecodeType.CODE_128, 'QUICK-START-128']
    ];
    for (const [file, type, text] of inputs) {
        readOne(fixture(file), type, text, {
            configure: reader => reader.setQualitySettings(QualitySettings.getHighPerformance())
        });
    }
});
```
