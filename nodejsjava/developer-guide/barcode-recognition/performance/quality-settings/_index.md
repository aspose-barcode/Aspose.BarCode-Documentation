---
title: "Quality Settings"
description: "Compare performance and quality presets and adjust individual recognition settings where appropriate."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: /nodejsjava/developer-guide/barcode-recognition/performance/quality-settings/
---

# Quality Settings

Compare performance and quality presets and adjust individual recognition settings where appropriate.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/quality-settings/quality-settings.example.js" target="_blank" rel="noopener noreferrer">quality-settings.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/quality-settings/quality-settings.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { DecodeType, QualitySettings } = asposebarcode.recognition;
```

## Select a quality preset for a workload

Start with a preset for the workload. Adjust properties on the preset before assigning it to the reader.

```javascript
test("Select a quality preset for a workload", () => {
    const presets = [
        QualitySettings.getHighPerformance(),
        QualitySettings.getNormalQuality(),
        QualitySettings.getHighQuality(),
        QualitySettings.getMaxQuality()
    ];
    for (const quality of presets) {
        readOne(fixture('code39.png'), DecodeType.CODE_39, 'QUICK-START-39', {
            configure: reader => reader.setQualitySettings(quality)
        });
    }
});
```

For focused tuning, see the separate topics on inverse images, deconvolution, and minimum X-dimension within this section.
