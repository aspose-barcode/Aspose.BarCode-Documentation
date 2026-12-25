---
title: "MaxiCode Barcodes"
description: "Build structured MaxiCode shipments, inspect the recognized mode, and decode the postal code."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 80
url: /nodejsjava/developer-guide/complex-barcode/supported_types/maxicode/
---

# MaxiCode Barcodes

Build structured MaxiCode shipments, inspect the recognized mode, and decode the postal code.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/supported-types/maxicode.example.js" target="_blank" rel="noopener noreferrer">maxicode.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/complex/supported-types/maxicode.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

## Verify a shipment

Both tests use the default recognition settings. The shared function builds the primary shipment fields and adds a structured secondary message. It reads the mode from `getExtended().getMaxiCode().getMode()`, checks it against the expected mode and passes the detected value to `tryDecodeMaxiCode()`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { licensed, png, readOne } = require('./examples/common/helpers');

const { DecodeType } = asposebarcode.recognition;
const { MaxiCodeMode } = asposebarcode.generation;
const {
    ComplexBarcodeGenerator,
    ComplexCodetextReader,
    MaxiCodeCodetextMode2,
    MaxiCodeCodetextMode3,
    MaxiCodeStructuredSecondMessage
} = asposebarcode.complexBarcode;

function verifyShipment(codetext, postalCode, expectedMode) {
    codetext.setPostalCode(postalCode);
    codetext.setCountryCode(56);
    codetext.setServiceCategory(999);

    const message = new MaxiCodeStructuredSecondMessage();
    message.setYear(26);
    message.add('DEMO SHIPMENT');
    message.add('WAREHOUSE 12');
    codetext.setSecondMessage(message);

    const generator = new ComplexBarcodeGenerator(codetext);
    generator.getParameters().getBarcode().getXDimension().setPixels(8);
    const result = readOne(png(generator), DecodeType.MAXI_CODE);
    const mode = result.getExtended().getMaxiCode().getMode();
    assert.equal(mode, expectedMode);

    const payload = licensed ? result.getCodeText() : codetext.getConstructedCodetext();
    const decoded = ComplexCodetextReader.tryDecodeMaxiCode(mode, payload);
    assert.ok(decoded);
    assert.equal(decoded.getPostalCode().trim(), postalCode);
}
```

## Mode 2 with a numeric postal code

Use `MaxiCodeCodetextMode2` for the nine digits `524032140`. Supply a string to preserve any leading zeros. The reader must report `MaxiCodeMode.MODE_2`.

```javascript
test("Read a numeric postal code in MaxiCode mode 2", () => {
    verifyShipment(new MaxiCodeCodetextMode2(), '524032140', MaxiCodeMode.MODE_2);
});
```

## Mode 3 with an alphanumeric postal code

Use `MaxiCodeCodetextMode3` for `B1050`. The second test checks for `MaxiCodeMode.MODE_3` and trims the padding before comparing the postal code.

```javascript
test("Read an alphanumeric postal code in MaxiCode mode 3", () => {
    verifyShipment(new MaxiCodeCodetextMode3(), 'B1050', MaxiCodeMode.MODE_3);
});
```

With a license, both tests recover the postal code from the recognized text. In evaluation mode, the reader can mask part of that text. The tests still recognize the image and check the mode, then verify the parser separately using the original constructed message.
