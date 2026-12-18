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

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { licensed, png, readOne } = require('./examples/common/helpers');

const { DecodeType, QualitySettings } = asposebarcode.recognition;
const {
    ComplexBarcodeGenerator,
    ComplexCodetextReader,
    MaxiCodeCodetextMode2,
    MaxiCodeCodetextMode3,
    MaxiCodeStructuredSecondMessage
} = asposebarcode.complexBarcode;
```

## Generate MaxiCode modes 2 and 3

Use mode 2 for numeric postal codes and mode 3 when the postal code includes letters. Set the country and service category and attach a secondary message.

```javascript
test("Generate MaxiCode modes 2 and 3", () => {
    const cases = [
        [new MaxiCodeCodetextMode2(), '524032140'],
        [new MaxiCodeCodetextMode3(), 'B1050']
    ];
    for (const [codetext, postalCode] of cases) {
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
        const result = readOne(png(generator), DecodeType.MAXI_CODE, undefined, {
            configure: reader => reader.setQualitySettings(QualitySettings.getHighQuality())
        });
        const mode = result.getExtended().getMaxiCode().getMode();
        const payload = licensed ? result.getCodeText() : codetext.getConstructedCodetext();
        const decoded = ComplexCodetextReader.tryDecodeMaxiCode(mode, payload);
        assert.equal(decoded.getPostalCode().trim(), postalCode);
    }
});
```

With a license, the test decodes the recognized text. In evaluation mode the text may be masked, so the test verifies the carrier image and parses the original constructed payload separately.
