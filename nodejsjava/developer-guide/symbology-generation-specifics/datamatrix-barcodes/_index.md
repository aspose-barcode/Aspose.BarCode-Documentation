---
title: "Generate Data Matrix Barcodes"
type: docs
description: "Use Data Matrix ECC 200 with a fixed symbol size and an encoding mode suitable for the payload."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
url: /nodejsjava/generate-datamatrix/
---

# Generate Data Matrix Barcodes

Use Data Matrix ECC 200 with a fixed symbol size and an encoding mode suitable for the payload.

## Select a size

Obtain `getDataMatrix()` from the barcode parameters. `setEccType()` selects the error correction family. `setVersion()` selects a supported symbol layout. For example, `DataMatrixVersion.ECC200_20x20` describes a square grid of 20 by 20 modules. Set the physical module size separately with `getXDimension()`.

| Square ECC 200 example | Rectangular ECC 200 example |
| --- | --- |
| ![Square ECC 200 example](datamatrixrows22columns22ecc200.png) | ![Rectangular ECC 200 example](datamatrixrows12columns36ecc200.png) |

## Encode a short identifier

The example explicitly selects ASCII mode for `DM-2026`. Let the encoder choose the size if the identifier can grow beyond the fixed grid.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/symbology-generation-specifics/data-matrix.example.js" target="_blank" rel="noopener noreferrer">data-matrix.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/symbology-generation-specifics/data-matrix.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, DataMatrixEccType, DataMatrixEncodeMode, DataMatrixVersion, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;

test("Choose an ECC 200 Data Matrix size and encoding", () => {
    const generator = new BarcodeGenerator(EncodeTypes.DATA_MATRIX, 'DM-2026');
    const barcode = generator.getParameters().getBarcode();
    barcode.getXDimension().setPixels(3);
    const dataMatrix = barcode.getDataMatrix();
    dataMatrix.setEccType(DataMatrixEccType.ECC_200);
    dataMatrix.setVersion(DataMatrixVersion.ECC200_20x20);
    dataMatrix.setEncodeMode(DataMatrixEncodeMode.ASCII);
    const file = save(generator, 'data-matrix', 'ecc200-20x20.png');
    readOne(file, DecodeType.DATA_MATRIX, 'DM-2026');
});
```

## Select another encoding

- Use `DataMatrixEncodeMode.AUTO` for automatic mode selection.
- Consider `C40` for uppercase text and `TEXT` for lowercase text. The best fit depends on the complete message.
- For binary data, choose `BINARY` and preserve the payload bytes when reading it back.
- For an explicit character encoding, use `ECI` and `setECIEncoding()`.

When using structured append, allow space for the extra header in each symbol.

The samples illustrate different encoding choices. Keep the payload constant when measuring the effect of an encoding mode on symbol size.

| Automatic mode | C40 for uppercase data | Byte input |
| --- | --- | --- |
| ![Automatic mode](datamatrixencodemodeauto.png) | ![C40 for uppercase data](datamatrixencodemodec40.png) | ![Byte input](datamatrixencodemodefullbytes.png) |

## Handle specialized Data Matrix payloads

`DataMatrixEccType` includes `ECC_000`, `ECC_050`, `ECC_080`, `ECC_100` and `ECC_140` for older profiles. Use a version compatible with the ECC family. For new ECC 200 labels, always check the scanner requirements before fixing a version.

Choose `DataMatrixEncodeMode.EDIFACT` for a suitable uppercase alphabet or `ANSIX12` for ANSI X12 data. Use `EXTENDED` and `DataMatrixExtCodetextBuilder` when separate portions require different encoding schemes. Call `getExtendedCodetext()` on the builder to obtain the input text.

For an application requiring a Macro 05 or Macro 06 envelope, call `setMacroCharacters()` with `MacroCharacter.MACRO_05` or `MacroCharacter.MACRO_06`. For a multi-symbol message, call `setStructuredAppendBarcodeId()` and `setStructuredAppendBarcodesCount()`. Assign the same file ID to every part with `setStructuredAppendFileId()`. Inspect the corresponding values through `getExtended().getDataMatrix()` on the result.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/reading-code-text-raw.example.js" target="_blank" rel="noopener noreferrer">reading-code-text-raw.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/datamatrixparameters/" target="_blank" rel="noopener noreferrer">DataMatrixParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/datamatrixextendedparameters/" target="_blank" rel="noopener noreferrer">DataMatrixExtendedParameters</a>
