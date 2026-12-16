---
title: "MaxiCode Barcodes"
description: "Build structured MaxiCode shipments, inspect the recognized mode, and decode the postal code."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 80
url: /nodejsjava/developer-guide/complex-barcode/supported_types/maxicode/
---

# MaxiCode Barcodes

Build structured MaxiCode shipments, inspect the recognized mode, and decode the postal code.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/supported-types/maxicode.example.js" target="_blank" rel="noopener noreferrer">maxicode.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/complex/supported-types/maxicode.example.js
```

## Generate MaxiCode modes 2 and 3

Use mode 2 for numeric postal codes and mode 3 when the postal code includes letters. Set the country and service category and attach a secondary message.

```javascript
const cases = [
    [new MaxiCodeCodetextMode2(), '524032140'],
    [new MaxiCodeCodetextMode3(), 'B1050']
];
for (const [codetext, postalCode] of cases) {
    codetext.setPostalCode(postalCode);
    codetext.setCountryCode(56);
    codetext.setServiceCategory(999);
    const message = new MaxiCodeStructuredSecondMessage();
    message.setYear(26);
    message.add('DEMO SHIPMENT');
    message.add('WAREHOUSE 12');
    codetext.setSecondMessage(message);
    const generator = new ComplexBarcodeGenerator(codetext);
    generator.getParameters().getBarcode().getXDimension().setPixels(8);
    const result = readOne(png(generator), DecodeType.MAXI_CODE, undefined, {
        configure: reader => reader.setQualitySettings(QualitySettings.getHighQuality())
    });
    const mode = result.getExtended().getMaxiCode().getMode();
    const payload = licensed ? result.getCodeText() : codetext.getConstructedCodetext();
    const decoded = ComplexCodetextReader.tryDecodeMaxiCode(mode, payload);
    assert.equal(decoded.getPostalCode().trim(), postalCode);
}
```
