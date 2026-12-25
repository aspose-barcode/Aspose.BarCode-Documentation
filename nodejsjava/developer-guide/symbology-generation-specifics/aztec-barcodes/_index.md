---
title: "Generate Aztec Codes"
type: docs
description: "Compare compact and full-range Aztec symbols and set their error correction level."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 70
url: /nodejsjava/generate-aztec-code/
---

# Generate Aztec Codes

Compare compact and full-range Aztec symbols and set their error correction level.

## Choose a symbol mode

Obtain `getAztec()` from the barcode parameters. Use `AztecSymbolMode.AUTO` for automatic selection, `COMPACT` for a small payload or `FULL_RANGE` when the regular layout is required. `RUNE` is a separate mode for a small numeric value.

| Compact Aztec | Full-range Aztec |
| --- | --- |
| ![Compact Aztec](aztecsymbolmodecompact.png) | ![Full-range Aztec](aztecsymbolmodefullrange.png) |

## Keep the payload constant

The example sets the module width to three pixels and requests 33 percent error correction for each symbol. It writes the two images to separate files and checks that both can be read as Aztec.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/symbology-generation-specifics/aztec.example.js" target="_blank" rel="noopener noreferrer">aztec.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/symbology-generation-specifics/aztec.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { AztecSymbolMode, BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;

test("Select compact and full-range Aztec symbols", () => {
    for (const [label, mode] of [['compact', AztecSymbolMode.COMPACT], ['full', AztecSymbolMode.FULL_RANGE]]) {
        const generator = new BarcodeGenerator(EncodeTypes.AZTEC, 'AZ-125');
        const barcode = generator.getParameters().getBarcode();
        barcode.getXDimension().setPixels(3);
        const aztec = barcode.getAztec();
        aztec.setSymbolMode(mode);
        aztec.setErrorLevel(33);
        const file = save(generator, 'aztec', label + '.png');
        readOne(file, DecodeType.AZTEC, 'AZ-125');
    }
});
```

## Balance size and redundancy

Increasing the error correction percentage can require additional layers. When choosing a fixed layer count with `setLayersCount()`, check that the data and error correction fit the selected mode. Use square modules and inspect the final output at its intended resolution.

| 5 percent error correction | 50 percent error correction |
| --- | --- |
| ![5 percent error correction](aztecerrorlevel5.png) | ![50 percent error correction](aztecerrorlevel50.png) |

Use square modules for a conventional Aztec symbol. A ratio below 1 compresses the grid vertically. Check any scaling applied by a label template or printer.

| Aspect ratio 1 | Aspect ratio 0.5 |
| --- | --- |
| ![Aspect ratio 1](aztecaspectratio1.png) | ![Aspect ratio 0.5](aztecaspectratio0.5.png) |

## Specify the data encoding

Use `AztecEncodeMode.AUTO` for automatic selection. For Unicode data, select `AztecEncodeMode.ECI` and set the encoding through `setECIEncoding()`. For binary input, select `AztecEncodeMode.BINARY` and pass a `Buffer` to the generator. Keep the input and the error correction level fixed when comparing symbol modes.

Verify multilingual text as characters and binary input as bytes. The label displayed below the symbol can differ from the encoded data.

| Multilingual text | Binary input |
| --- | --- |
| ![Multilingual text](azteccodetextencoding.png) | ![Binary input](aztecbytesencoding.png) |

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/aztecparameters/" target="_blank" rel="noopener noreferrer">AztecParameters</a>
