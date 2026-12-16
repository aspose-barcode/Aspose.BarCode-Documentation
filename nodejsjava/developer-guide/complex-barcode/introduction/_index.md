---
title: "Introduction to Complex Barcodes"
description: "Use complex barcode classes for industry-specific data and a standard barcode symbology as a carrier."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/developer-guide/complex-barcode/introduction/
---

# Introduction to Complex Barcodes

Use complex barcode classes for industry-specific data and a standard barcode symbology as a carrier.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/introduction/complex-barcodes.example.js" target="_blank" rel="noopener noreferrer">complex-barcodes.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/complex/introduction/complex-barcodes.example.js
```

## Build a typed payload

Build business fields in their native model before creating an image. A Swiss QR payment model, for example, constructs a payment payload in a QR carrier.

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

    const generator = new ComplexBarcodeGenerator(codetext);
    readOne(png(generator), DecodeType.QR);
    const decoded = ComplexCodetextReader.tryDecodeSwissQR(codetext.getConstructedCodetext());
    assert.equal(decoded.getBill().getCurrency(), 'CHF');
```

The guide covers Swiss QR, HIBC LIC and PAS, Royal Mail Mailmark, MaxiCode, and AAMVA Driver ID data.
