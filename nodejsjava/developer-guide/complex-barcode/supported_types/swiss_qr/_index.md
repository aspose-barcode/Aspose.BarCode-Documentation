---
title: "Swiss QR Barcodes"
description: "Generate a Swiss QR Bill with payment amount, a structured creditor address, and a reference."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
url: /nodejsjava/developer-guide/complex-barcode/supported_types/swiss_qr/
---

# Swiss QR Barcodes

Generate a Swiss QR Bill with payment amount, a structured creditor address, and a reference.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/supported-types/swiss-qr.example.js" target="_blank" rel="noopener noreferrer">swiss-qr.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/complex/supported-types/swiss-qr.example.js
```

## Create and verify a Swiss QR payment model

Set the account, currency, amount, and creditor details. Use the reference type and value that match the account. The example uses sample payment data for demonstration.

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
    const file = save(generator, 'swiss-qr', 'bill.png');
    const result = readOne(file, DecodeType.QR);
    const payload = licensed ? result.getCodeText() : codetext.getConstructedCodetext();
    const decoded = ComplexCodetextReader.tryDecodeSwissQR(payload);
    assert.equal(decoded.getBill().getAccount(), bill.getAccount());
    assert.equal(decoded.getBill().getAmount(), 100.25);
    assert.equal(decoded.getBill().getCreditor().getTown(), 'Biel');
```
