---
title: "Complete Complex Barcode Examples"
description: "Check carrier recognition and business fields in complete generation and decoding workflows."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
url: /nodejsjava/developer-guide/complex-barcode/examples/
---

# Complete Complex Barcode Examples

Check carrier recognition and business fields in complete generation and decoding workflows.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/examples/complex-barcode-examples.example.js" target="_blank" rel="noopener noreferrer">complex-barcode-examples.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/complex/examples/complex-barcode-examples.example.js
```

## Round-trip Swiss QR and HIBC PAS

Use the appropriate decoder for each business standard. For batch jobs, associate the expected carrier and parser with each entry rather than assuming a single parser can decode every image.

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

const pas = new HIBCPASCodetext();
pas.setBarcodeType(EncodeTypes.HIBC_DATA_MATRIX_PAS);
pas.setDataLocation(HIBCPASDataLocation.PATIENT);
pas.addRecord(HIBCPASDataType.LABELER_IDENTIFICATION_CODE, 'A123');
pas.addRecord(HIBCPASDataType.MANUFACTURER_SERIAL_NUMBER, 'SERIAL123');

    const cases = [
        [codetext, DecodeType.QR, ComplexCodetextReader.tryDecodeSwissQR],
        [pas, DecodeType.HIBC_DATA_MATRIX_PAS, ComplexCodetextReader.tryDecodeHIBCPAS]
    ];
    const models = cases.map(([source, type, decode]) => {
        const result = readOne(png(new ComplexBarcodeGenerator(source)), type);
        const text = licensed ? result.getCodeText() : source.getConstructedCodetext();
        return decode(text);
    });
    assert.equal(models[0].getBill().getReference(), '210000000003139471430009017');
    assert.equal(models[1].getRecords()[1].getData(), 'SERIAL123');
```
