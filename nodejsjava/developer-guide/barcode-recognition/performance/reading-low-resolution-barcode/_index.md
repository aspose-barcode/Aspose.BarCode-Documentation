---
title: "Reading Low-Resolution Barcode"
description: "Compare recognition on several pixel widths using the same barcode content."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 80
url: /nodejsjava/developer-guide/barcode-recognition/performance/reading-low-resolution-barcode/
---

# Reading Low-Resolution Barcode

Compare recognition on several pixel widths using the same barcode content.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/reading-low-resolution-barcode.example.js" target="_blank" rel="noopener noreferrer">reading-low-resolution-barcode.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/performance/reading-low-resolution-barcode.example.js
```

## Compare clean and downscaled barcode images

At lower resolution, modules can merge or disappear. The example measures the input width from each PNG, uses a higher quality preset for the smaller images, and requires that the clean baseline remain readable.

```javascript
const expectedWidths = [600, 150, 80, 40];
const results = expectedWidths.map(width => {
    const file = fixture('code128-' + width + 'px.png', 'performance');
    const reader = new BarCodeReader(file, null, DecodeType.CODE_128);
    const settings = width === 600 ? QualitySettings.getNormalQuality() : QualitySettings.getMaxQuality();
    reader.setQualitySettings(settings);
    assert.equal(pngSize(file).width, width);
    return { width, found: reader.readBarCodes().length };
});
assert.equal(results[0].found, 1);
```

Treat the smallest widths as stress cases. Use the lowest resolution that preserves the necessary recognition rate for your real input pipeline.
