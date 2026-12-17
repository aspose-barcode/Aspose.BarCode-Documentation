---
title: "Recognition vs Decoding"
description: "Distinguish image recognition from interpretation of complex barcode data."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 35
url: /nodejsjava/developer-guide/complex-barcode/concepts/recognition-decoding/
---

# Recognition vs Decoding

Distinguish image recognition from interpretation of complex barcode data.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/concepts/recognition-decoding.example.js" target="_blank" rel="noopener noreferrer">recognition-decoding.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/complex/concepts/recognition-decoding.example.js
```

## Recognize an ordinary QR and try the Swiss QR parser

Recognition returns the carrier symbology and payload. A standard-specific decoder can reject the payload if it does not conform to that standard, even when image recognition succeeds.

```javascript
const source = generate(EncodeTypes.QR, 'https://example.com/');
const result = readOne(source, DecodeType.QR, 'https://example.com/');
assert.equal(result.getCodeType(), DecodeType.QR);
const decoded = ComplexCodetextReader.tryDecodeSwissQR(result.getCodeText());
assert.equal(decoded, null);
```
