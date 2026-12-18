---
title: "Generate Complex Barcodes"
description: "Build a typed HIBC LIC payload, customize the generated symbol, and export its image."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: /nodejsjava/developer-guide/complex-barcode/generate/
---

# Generate Complex Barcodes

Build a typed HIBC LIC payload, customize the generated symbol, and export its image.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/generate/generate-complex-barcodes.example.js" target="_blank" rel="noopener noreferrer">generate-complex-barcodes.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/complex/generate/generate-complex-barcodes.example.js
```

The sample data comes from <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/sample-models.js" target="_blank" rel="noopener noreferrer">sample-models.js</a>. The functions used here are included below.

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { licensed, readOne, save } = require('./examples/common/helpers');

const { DecodeType } = asposebarcode.recognition;
const { ComplexBarcodeGenerator, ComplexCodetextReader } = asposebarcode.complexBarcode;
const { EncodeTypes } = asposebarcode.generation;
const {
    HIBCLICCombinedCodetext,
    HIBCLICDateFormat,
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
```

## Generate an HIBC LIC label

Fill the primary fields and optional secondary information in their own objects. Pick a supported carrier, then use the normal layout parameters on the complex generator.

```javascript
test("Generate an HIBC LIC label", () => {
    const codetext = createHibcLic();

    const generator = new ComplexBarcodeGenerator(codetext);
    generator.getParameters().getBarcode().getXDimension().setPixels(5);
    const file = save(generator, 'complex-hibc', 'hibc-lic.png');
    const result = readOne(file, DecodeType.HIBCQRLIC);
    const payload = licensed ? result.getCodeText() : codetext.getConstructedCodetext();
    const decoded = ComplexCodetextReader.tryDecodeHIBCLIC(payload);
    assert.ok(decoded);
    assert.equal(decoded.getPrimaryData().getProductOrCatalogNumber(), '12345');
});
```

For in-memory output, use the Base64 returned by `generateBarCodeImage(BarCodeImageFormat.PNG)` and convert it with `Buffer.from(base64, "base64")`.

With a license, the test decodes the recognized text. In evaluation mode the text may be masked, so the test verifies the carrier image and parses the original constructed payload separately.
