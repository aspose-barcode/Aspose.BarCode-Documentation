---
title: "Using ComplexBarcodeGenerator"
description: "Choose a regular or complex barcode generator according to the payload."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 25
url: /nodejsjava/developer-guide/complex-barcode/concepts/complex-generator/
---

# Using ComplexBarcodeGenerator

Choose a regular or complex barcode generator according to the payload.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/concepts/complex-generator.example.js" target="_blank" rel="noopener noreferrer">complex-generator.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/complex/concepts/complex-generator.example.js
```

## Render a payment model as a QR image

Use `BarcodeGenerator` when you already have ordinary text or bytes. Use `ComplexBarcodeGenerator` when a typed model needs to construct industry-specific text before rendering.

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

    const generated = png(new ComplexBarcodeGenerator(codetext));
    readOne(generated, DecodeType.QR);
    const ordinary = png(new BarcodeGenerator(EncodeTypes.QR, 'https://example.com/'));
    readOne(ordinary, DecodeType.QR, 'https://example.com/');
```
