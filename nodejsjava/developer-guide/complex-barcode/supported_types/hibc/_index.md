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

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/supported-types/hibc.example.js" target="_blank" rel="noopener noreferrer">hibc.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/complex/supported-types/hibc.example.js
```

## Generate and decode HIBC LIC

Use `PrimaryData` for the labeler and catalog number and `SecondaryAndAdditionalData` for the lot, quantity, and expiration date. Pass both to the combined LIC model.

```javascript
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

    const result = readOne(png(new ComplexBarcodeGenerator(codetext)), DecodeType.HIBCQRLIC);
    const payload = licensed ? result.getCodeText() : codetext.getConstructedCodetext();
    const decoded = ComplexCodetextReader.tryDecodeHIBCLIC(payload);
    assert.equal(decoded.getPrimaryData().getProductOrCatalogNumber(), '12345');
    assert.equal(decoded.getSecondaryAndAdditionalData().getLotNumber(), 'LOT123');
```

## Generate and decode HIBC PAS

Use PAS records when the application needs tagged data elements. Configure the data location, add records, and choose a PAS-compatible carrier.

```javascript
const pas = new HIBCPASCodetext();
pas.setBarcodeType(EncodeTypes.HIBC_DATA_MATRIX_PAS);
pas.setDataLocation(HIBCPASDataLocation.PATIENT);
pas.addRecord(HIBCPASDataType.LABELER_IDENTIFICATION_CODE, 'A123');
pas.addRecord(HIBCPASDataType.MANUFACTURER_SERIAL_NUMBER, 'SERIAL123');

    const result = readOne(png(new ComplexBarcodeGenerator(pas)), DecodeType.HIBC_DATA_MATRIX_PAS);
    const payload = licensed ? result.getCodeText() : pas.getConstructedCodetext();
    const decoded = ComplexCodetextReader.tryDecodeHIBCPAS(payload);
    assert.equal(decoded.getRecords()[1].getData(), 'SERIAL123');
```
