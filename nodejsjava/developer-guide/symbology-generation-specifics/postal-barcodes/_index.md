---
title: "Generate Postal Barcodes"
type: docs
description: "Create a POSTNET label and use the same customer information table for Australia Post generation and recognition."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 170
url: /nodejsjava/generate-postal-barcodes/
---

# Generate Postal Barcodes

Create a POSTNET label and use the same customer information table for Australia Post generation and recognition.

## Choose the postal format

A postal barcode follows the rules of the selected postal service. Start with the required layout, identifier length and customer data. The sample values below are for testing.

| POSTNET | PLANET | Royal Mail 4-State |
| --- | --- | --- |
| ![POSTNET](postalpostnetbarcode.png) | ![PLANET](postalplanetbarcode.png) | ![Royal Mail 4-State](postalrm4sccbarcode.png) |

## Set bar heights and interpret customer data

The first test adjusts the short bars in POSTNET through `getPostal().getShortBarHeight()`. The second uses the Australia Post format control code `59`, an eight-digit delivery point identifier and customer data. The generator and the reader both select `CustomerInformationInterpretingType.C_TABLE`.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/symbology-specifics/postal.example.js" target="_blank" rel="noopener noreferrer">postal.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/generation/symbology-specifics/postal.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { CustomerInformationInterpretingType, DecodeType, QualitySettings } = asposebarcode.recognition;

test("Configure short bars on a POSTNET symbol", () => {
    const generator = new BarcodeGenerator(EncodeTypes.POSTNET, '12345');
    const barcode = generator.getParameters().getBarcode();
    barcode.getXDimension().setPixels(3);
    barcode.getPostal().getShortBarHeight().setPixels(8);
    const file = save(generator, 'postal', 'postnet.png');
    readOne(file, DecodeType.POSTNET);
});

test("Match the Australia Post customer information table", () => {
    const table = CustomerInformationInterpretingType.C_TABLE;
    const text = '5912345678ABCde';
    const generator = new BarcodeGenerator(EncodeTypes.AUSTRALIA_POST, text);
    const barcode = generator.getParameters().getBarcode();
    barcode.getXDimension().setPixels(3);
    barcode.getAustralianPost().setEncodingTable(table);
    const file = save(generator, 'postal', 'australia-post.png');
    readOne(file, DecodeType.AUSTRALIA_POST, text, {
        configure: reader => {
            reader.setQualitySettings(QualitySettings.getHighQuality());
            reader.getBarcodeSettings().getAustraliaPost().setCustomerInformationInterpretingType(table);
        }
    });
});
```

## Match the encoding table

Use `getAustralianPost()` on the generator and `getAustraliaPost()` on the reader's barcode settings. Select the table specified by the sender. Reading the delivery point identifier successfully does not guarantee that the customer information was interpreted correctly.

| Australia Post with the C table | Australia Post with the N table |
| --- | --- |
| ![Australia Post with the C table](postalaustraliapostfcc62ctable.png) | ![Australia Post with the N table](postalaustraliapostfcc62ntable.png) |

For structured Mailmark fields, follow the Royal Mail example linked below.

## Check the postal data

The format control code determines how much customer information can follow the delivery point identifier in an Australia Post symbol. Select `N_TABLE` for numeric data, `C_TABLE` for its supported alphanumeric characters or `OTHER` for a raw bar-state representation. The linked recognition example reads one sample for each table.

For POSTNET and PLANET, compare the short-bar height with the full height set through `getBarHeight()`. Leave a clear difference between the two heights after rasterization.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/australian-post-parameters.example.js" target="_blank" rel="noopener noreferrer">australian-post-parameters.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/supported-types/royal-mail-mailmark.example.js" target="_blank" rel="noopener noreferrer">royal-mail-mailmark.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/postalparameters/" target="_blank" rel="noopener noreferrer">PostalParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/australianpostparameters/" target="_blank" rel="noopener noreferrer">AustralianPostParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/australiapostsettings/" target="_blank" rel="noopener noreferrer">AustraliaPostSettings</a>
