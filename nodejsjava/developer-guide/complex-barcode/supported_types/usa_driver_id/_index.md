---
title: "USA Driver ID Barcodes"
description: "Use the Node.js AAMVA model to generate a PDF417 symbol and recover fields from its structured payload."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 90
url: /nodejsjava/developer-guide/complex-barcode/supported_types/usa_driver_id/
---

# USA Driver ID Barcodes

Use the Node.js AAMVA model to generate a PDF417 symbol and recover fields from its structured payload.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/supported-types/usa-driver-id.example.js" target="_blank" rel="noopener noreferrer">usa-driver-id.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/complex/supported-types/usa-driver-id.example.js
```

## Build and recognize a synthetic Driver ID payload

Set the issuer and version fields, add a DL subfile, and populate the exposed mandatory and optional elements. This fictional demonstration exercises selected fields of the Node.js API. Validate the complete record against your target AAMVA version before using it in an application.

```javascript
const codetext = new USADriveIdCodetext();
codetext.setIssuerIdentificationNumber('636026');
codetext.setAAMVAVersionNumber('08');
codetext.setJurisdictionVersionNumber('00');
codetext.setNumberOfEntries(1);
codetext.addSubfileDesignator(new SubfileProperties('DL'));
const fields = codetext.getMandatoryElements();
fields.setFamilyName('DOE');
fields.setFirstName('JORDAN');
fields.setDateOfBirth(new Date('1990-05-20T00:00:00Z'));
fields.setCustomerIDNumber('DEMO123');
codetext.getOptionalElements().setHairColor(USADriveIdHairColor.BROWN);

const result = readOne(png(new ComplexBarcodeGenerator(codetext)), DecodeType.PDF_417);
const payload = licensed ? result.getCodeText() : codetext.getConstructedCodetext();
const decoded = ComplexCodetextReader.tryDecodeUSADriveId(payload);
assert.equal(decoded.getMandatoryElements().getCustomerIDNumber(), 'DEMO123');
assert.equal(decoded.getMandatoryElements().getFirstName(), 'JORDAN');
```

The installed Node.js wrapper exposes `setDateOfBirth()`. Java examples that also call issue-date and expiration-date setters need adaptation to the fields exposed by the Node.js version.
