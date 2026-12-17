---
title: "Reading Color-Inverted Barcodes"
description: "Recognize a barcode with light modules on a dark background."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 90
url: /nodejsjava/developer-guide/barcode-recognition/performance/reading-color-inverted/
---

# Reading Color-Inverted Barcodes

Recognize a barcode with light modules on a dark background.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/reading-color-inverted.example.js" target="_blank" rel="noopener noreferrer">reading-color-inverted.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/performance/reading-color-inverted.example.js
```

## Enable inverse image recognition

Set `InverseImageMode.ENABLED` on a quality preset for known inverted inputs, then apply the settings to the reader.

```javascript
const settings = QualitySettings.getNormalQuality();
settings.setInverseImage(InverseImageMode.ENABLED);
readOne(fixture('inverted-qr.png'), DecodeType.QR, 'https://example.com/quick-start', {
    configure: reader => reader.setQualitySettings(settings)
});
```
