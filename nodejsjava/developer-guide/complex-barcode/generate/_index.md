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

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/generate/generate-complex-barcodes.example.js" target="_blank" rel="noopener noreferrer">generate-complex-barcodes.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/complex/generate/generate-complex-barcodes.example.js
```

## Generate an HIBC LIC label

Fill the primary fields and optional secondary information in their own objects. Pick a supported carrier, then use the normal layout parameters on the complex generator.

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

    const generator = new ComplexBarcodeGenerator(codetext);
    generator.getParameters().getBarcode().getXDimension().setPixels(5);
    const file = save(generator, 'complex-hibc', 'hibc-lic.png');
    readOne(file, DecodeType.HIBCQRLIC);
    const decoded = ComplexCodetextReader.tryDecodeHIBCLIC(codetext.getConstructedCodetext());
    assert.equal(decoded.getPrimaryData().getProductOrCatalogNumber(), '12345');
```

For in-memory output, use the Base64 returned by `generateBarCodeImage(BarCodeImageFormat.PNG)` and convert it with `Buffer.from(base64, "base64")`.
