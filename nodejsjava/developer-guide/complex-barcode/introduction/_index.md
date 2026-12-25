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

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/introduction/complex-barcodes.example.js" target="_blank" rel="noopener noreferrer">complex-barcodes.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/complex/introduction/complex-barcodes.example.js
```

The sample data comes from <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/sample-models.js" target="_blank" rel="noopener noreferrer">sample-models.js</a>. The functions used here are included below.

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { licensed, png, readOne } = require('./examples/common/helpers');

const { DecodeType } = asposebarcode.recognition;
const { ComplexBarcodeGenerator, ComplexCodetextReader } = asposebarcode.complexBarcode;
const {
    Address,
    QrBillStandardVersion,
    SwissQRCodetext
} = asposebarcode.complexBarcode;

function createSwissQR() {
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
    return codetext;
}
```

## Build a typed payload

Build business fields in their native model before creating an image. For example, a Swiss QR payment model supplies the structured text encoded in a QR Code.

```javascript
test("Build a typed payload", () => {
    const codetext = createSwissQR();

    const generator = new ComplexBarcodeGenerator(codetext);
    const result = readOne(png(generator), DecodeType.QR);
    const payload = licensed ? result.getCodeText() : codetext.getConstructedCodetext();
    const decoded = ComplexCodetextReader.tryDecodeSwissQR(payload);
    assert.ok(decoded);
    assert.equal(decoded.getBill().getCurrency(), 'CHF');
});
```

The guide covers Swiss QR, HIBC LIC and PAS, Royal Mail Mailmark, MaxiCode, and US Driver ID (AAMVA) data.

With a license, the test decodes the recognized text. In evaluation mode the text may be masked, so the test verifies the carrier image and parses the original constructed payload separately.
