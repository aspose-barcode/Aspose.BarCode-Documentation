---
title: "Allow incorrect barcodes"
description: "Inspect how permissive recognition affects a damaged barcode and review results before using them."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/developer-guide/barcode-recognition/special-parameters/allow-incorrect-barcodes/
---

# Allow incorrect barcodes

Inspect how permissive recognition affects a damaged barcode and review results before using them.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/allow-incorrect-barcodes.example.js" target="_blank" rel="noopener noreferrer">allow-incorrect-barcodes.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/special-parameters/allow-incorrect-barcodes.example.js
```

## Compare strict and permissive recognition

Apply `setAllowIncorrectBarcodes()` on the quality settings. Treat any permissive result as a candidate for further verification.

```javascript
const file = fixture('code39-damaged.png', 'special-parameters');
const counts = [false, true].map(allowIncorrect => {
    const quality = QualitySettings.getHighQuality();
    quality.setAllowIncorrectBarcodes(allowIncorrect);
    const reader = new BarCodeReader(file, null, DecodeType.CODE_39);
    reader.setQualitySettings(quality);
    return reader.readBarCodes().length;
});
assert.ok(counts[1] >= counts[0]);
```

The sample can yield the same result in both modes when the barcode is still readable. Measure the difference using the damaged labels and checksum policy typical of your application.
