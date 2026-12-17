---
title: "Minimal XDimension"
description: "Provide a scale hint for the expected minimum module or narrow bar width."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
url: /nodejsjava/developer-guide/barcode-recognition/performance/minimal-xdimension/
---

# Minimal XDimension

Provide a scale hint for the expected minimum module or narrow bar width.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/minimal-xdimension.example.js" target="_blank" rel="noopener noreferrer">minimal-xdimension.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/performance/minimal-xdimension.example.js
```

## Set a minimum X-dimension in pixels

Select `USE_MINIMAL_X_DIMENSION` before setting the value. Measure the module in the input image, because this setting uses pixels.

```javascript
for (const pixels of [2, 4]) {
    const image = generate(EncodeTypes.CODE_39, 'MODULE-39', parameters => {
        parameters.getBarcode().getXDimension().setPixels(pixels);
    });
    const quality = QualitySettings.getNormalQuality();
    quality.setXDimension(XDimensionMode.USE_MINIMAL_X_DIMENSION);
    quality.setMinimalXDimension(pixels);
    readOne(image, DecodeType.CODE_39, 'MODULE-39', {
        configure: reader => reader.setQualitySettings(quality)
    });
}
```
