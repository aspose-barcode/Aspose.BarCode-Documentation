---
title: "US Driver ID Barcodes"
description: "Use the Node.js AAMVA model to generate a PDF417 symbol and recover fields from its structured payload."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 90
url: /nodejsjava/developer-guide/complex-barcode/supported_types/usa_driver_id/
---

# US Driver ID Barcodes

Use the Node.js AAMVA model to generate a PDF417 symbol and recover fields from its structured payload.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/supported-types/usa-driver-id.example.js" target="_blank" rel="noopener noreferrer">usa-driver-id.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/complex/supported-types/usa-driver-id.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { licensed, png, readOne } = require('./examples/common/helpers');

const { DecodeType } = asposebarcode.recognition;
const {
    ComplexBarcodeGenerator,
    ComplexCodetextReader,
    SubfileProperties,
    USADriveIdCodetext,
    USADriveIdHairColor
} = asposebarcode.complexBarcode;
```

## Build and recognize a synthetic Driver ID payload

Set the issuer and version fields, add a DL subfile, and populate the exposed mandatory and optional elements. The example uses synthetic data and a subset of the available fields. Validate the complete record against your target AAMVA version before using it in an application.

```javascript
test("Build and recognize a synthetic Driver ID payload", () => {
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
});
```

The sample calls `setDateOfBirth()` on the mandatory fields. Keep the date format consistent with the issuing jurisdiction.

With a license, the test decodes the recognized text. In evaluation mode the text may be masked, so the test verifies the carrier image and parses the original constructed payload separately.
