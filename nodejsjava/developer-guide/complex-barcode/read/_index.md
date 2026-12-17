---
title: "Read Complex Barcodes"
description: "Read a carrier barcode, pass its text to the correct decoder, and inspect business fields."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 30
url: /nodejsjava/developer-guide/complex-barcode/read/
---

# Read Complex Barcodes

Read a carrier barcode, pass its text to the correct decoder, and inspect business fields.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/read/read-complex-barcodes.example.js" target="_blank" rel="noopener noreferrer">read-complex-barcodes.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/complex/read/read-complex-barcodes.example.js
```

## Recognize and interpret Swiss QR payment data

Request QR recognition for Swiss QR. Use `tryDecodeSwissQR()` on the recognized text and check the returned model before reading the bill.

```javascript
const codetext = new SwissQRCodetext();
const bill = codetext.getBill();
bill.setVersion(QrBillStandardVersion.V2_0);
bill.setAccount('CH4431999123000889012');
bill.setAmount(100.25);
bill.setCurrency('CHF');
const creditor = new Address();
creditor.setName('Demo Supplies AG');
creditor.setStreet('Rue du Lac');
creditor.setHouseNo('12');
creditor.setPostalCode('2501');
creditor.setTown('Biel');
creditor.setCountryCode('CH');
bill.setCreditor(creditor);
bill.setReference('210000000003139471430009017');
bill.setUnstructuredMessage('Invoice DEMO-1');

    const result = readOne(png(new ComplexBarcodeGenerator(codetext)), DecodeType.QR);
    const payload = licensed ? result.getCodeText() : codetext.getConstructedCodetext();
    const decoded = ComplexCodetextReader.tryDecodeSwissQR(payload);
    assert.ok(decoded);
    assert.equal(decoded.getBill().getAmount(), 100.25);
    assert.equal(decoded.getBill().getReference(), '210000000003139471430009017');
```

The example uses the constructed payload for parser verification in evaluation mode, because the library may mask recognized QR text.
