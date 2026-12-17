---
title: "Work with symbology types"
description: "Choose one symbology, a list of candidates, or a predefined symbology group."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
url: /nodejsjava/developer-guide/barcode-recognition/barcode-properties/work-with-symbology-types/
---

# Work with symbology types

Choose one symbology, a list of candidates, or a predefined symbology group.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/choose-symbology/work-with-symbology-types.example.js" target="_blank" rel="noopener noreferrer">work-with-symbology-types.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/choose-symbology/work-with-symbology-types.example.js
```

## Scan for a known set of types

Give the reader an array of candidate types if a label can contain both a linear and a matrix code. Compare result types without assuming detection order.

```javascript
const types = [DecodeType.CODE_39, DecodeType.QR];
const reader = new BarCodeReader(fixture('mixed.png'), null, types);
const actual = new Set(reader.readBarCodes().map(result => result.getCodeType()));
assert.deepEqual(actual, new Set(types));
```

## Read common linear, 2D, and postal types

Choose the decode type that matches the application, and use a more exhaustive quality preset for the postal sample when needed.

```javascript
const samples = [
    ['code128.png', DecodeType.CODE_128, 'QUICK-START-128'],
    ['ean13.png', DecodeType.EAN_13, '5901234123457'],
    ['datamatrix.png', DecodeType.DATA_MATRIX, 'QUICK-START-DM'],
    ['pdf417.png', DecodeType.PDF_417, 'QUICK-START-PDF417'],
    ['postnet.png', DecodeType.POSTNET, '12345']
];
for (const [name, type, text] of samples) {
    readOne(fixture(name), type, text, {
        configure: reader => reader.setQualitySettings(QualitySettings.getHighQuality())
    });
}
```
