---
title: "Complex Barcode API Overview"
description: "Identify the code-generation, image-recognition, and payload-decoding classes."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 4
url: /nodejsjava/developer-guide/complex-barcode/api-overview/
---

# Complex Barcode API Overview

Identify the code-generation, image-recognition, and payload-decoding classes.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/introduction/complex-barcode-api.example.js" target="_blank" rel="noopener noreferrer">complex-barcode-api.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/complex/introduction/complex-barcode-api.example.js
```

## Recognize the carrier and decode the model

Pass a typed codetext object to `ComplexBarcodeGenerator` to create the carrier image. Use `BarCodeReader` to recognize it. Select the matching `ComplexCodetextReader` method to interpret its text.

```javascript
const pas = new HIBCPASCodetext();
pas.setBarcodeType(EncodeTypes.HIBC_DATA_MATRIX_PAS);
pas.setDataLocation(HIBCPASDataLocation.PATIENT);
pas.addRecord(HIBCPASDataType.LABELER_IDENTIFICATION_CODE, 'A123');
pas.addRecord(HIBCPASDataType.MANUFACTURER_SERIAL_NUMBER, 'SERIAL123');

    const image = png(new ComplexBarcodeGenerator(pas));
    const result = readOne(image, DecodeType.HIBC_DATA_MATRIX_PAS);
    const payload = licensed ? result.getCodeText() : pas.getConstructedCodetext();
    const decoded = ComplexCodetextReader.tryDecodeHIBCPAS(payload);
    assert.equal(decoded.getRecords().length, 2);
```

Evaluation mode may mask recognized text. The linked examples verify carrier recognition and decode the constructed text in evaluation mode. With a license they decode the text returned by recognition.
