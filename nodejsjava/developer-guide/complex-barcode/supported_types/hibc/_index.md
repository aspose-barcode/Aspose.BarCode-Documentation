---
title: "HIBC Barcodes"
description: "Build combined HIBC Labeler Identification Code data or HIBC Provider Applications Standard records."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
url: /nodejsjava/developer-guide/complex-barcode/supported_types/hibc/
---

# HIBC Barcodes

Build combined HIBC Labeler Identification Code data or HIBC Provider Applications Standard records.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/supported-types/hibc.example.js" target="_blank" rel="noopener noreferrer">hibc.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/complex/supported-types/hibc.example.js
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
const { EncodeTypes } = asposebarcode.generation;
const {
    HIBCLICCombinedCodetext,
    HIBCLICDateFormat,
    HIBCPASCodetext,
    HIBCPASDataLocation,
    HIBCPASDataType,
    PrimaryData,
    SecondaryAndAdditionalData
} = asposebarcode.complexBarcode;

function createHibcLic() {
    const primary = new PrimaryData();
    primary.setLabelerIdentificationCode('A999');
    primary.setProductOrCatalogNumber('12345');
    primary.setUnitOfMeasureID(1);

    const secondary = new SecondaryAndAdditionalData();
    secondary.setExpiryDateFormat(HIBCLICDateFormat.YYYYMMDD);
    secondary.setExpiryDate(new Date('2027-12-31T00:00:00Z'));
    secondary.setLotNumber('LOT123');
    secondary.setQuantity(30);
    const codetext = new HIBCLICCombinedCodetext();
    codetext.setBarcodeType(EncodeTypes.HIBCQRLIC);
    codetext.setPrimaryData(primary);
    codetext.setSecondaryAndAdditionalData(secondary);
    return codetext;
}

function createHibcPas() {
    const pas = new HIBCPASCodetext();
    pas.setBarcodeType(EncodeTypes.HIBC_DATA_MATRIX_PAS);
    pas.setDataLocation(HIBCPASDataLocation.PATIENT);
    pas.addRecord(HIBCPASDataType.LABELER_IDENTIFICATION_CODE, 'A123');
    pas.addRecord(HIBCPASDataType.MANUFACTURER_SERIAL_NUMBER, 'SERIAL123');
    return pas;
}
```

## Generate and decode HIBC LIC

Use `PrimaryData` for the labeler and catalog number and `SecondaryAndAdditionalData` for the lot, quantity, and expiration date. Pass both to the combined LIC model.

```javascript
test("Generate and decode HIBC LIC", () => {
    const codetext = createHibcLic();

    const result = readOne(png(new ComplexBarcodeGenerator(codetext)), DecodeType.HIBCQRLIC);
    const payload = licensed ? result.getCodeText() : codetext.getConstructedCodetext();
    const decoded = ComplexCodetextReader.tryDecodeHIBCLIC(payload);
    assert.ok(decoded);
    assert.equal(decoded.getPrimaryData().getProductOrCatalogNumber(), '12345');
    assert.equal(decoded.getSecondaryAndAdditionalData().getLotNumber(), 'LOT123');
});
```

## Generate and decode HIBC PAS

Use PAS records when the application needs tagged data elements. Configure the data location, add records, and choose a PAS-compatible carrier.

```javascript
test("Generate and decode HIBC PAS", () => {
    const pas = createHibcPas();

    const result = readOne(png(new ComplexBarcodeGenerator(pas)), DecodeType.HIBC_DATA_MATRIX_PAS);
    const payload = licensed ? result.getCodeText() : pas.getConstructedCodetext();
    const decoded = ComplexCodetextReader.tryDecodeHIBCPAS(payload);
    assert.ok(decoded);
    assert.equal(decoded.getRecords()[1].getData(), 'SERIAL123');
});
```

With a license, the test decodes the recognized text. In evaluation mode the text may be masked, so the test verifies the carrier image and parses the original constructed payload separately.
