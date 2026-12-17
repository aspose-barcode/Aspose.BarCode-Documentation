---
title: "Result Validation"
description: "Verify the symbology, checksum behavior, confidence category, and application payload."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
url: /nodejsjava/developer-guide/barcode-recognition/barcode-properties/result-validation/
---

# Result Validation

Verify the symbology, checksum behavior, confidence category, and application payload.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/result-validation.example.js" target="_blank" rel="noopener noreferrer">result-validation.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/barcode-properties/result-validation.example.js
```

## Validate recognized data and confidence

Apply checksum policy through `BarcodeSettings`. Treat a confidence value as recognition information and validate the result against the format and values expected by your application.

```javascript
const result = readOne(fixture('code39-checksum.png'), DecodeType.CODE_39, 'QUICK-START-39C', {
    configure: reader => reader.getBarcodeSettings().setChecksumValidation(ChecksumValidation.ON)
});
assert.ok(result.getConfidence() >= BarCodeConfidence.MODERATE);
assert.match(result.getCodeText(), /^QUICK-START-39[A-Z]$/);

const missingChecksum = new BarCodeReader(fixture('code39.png'), null, DecodeType.CODE_39);
missingChecksum.getBarcodeSettings().setChecksumValidation(ChecksumValidation.ON);
assert.deepEqual(missingChecksum.readBarCodes(), []);
```
