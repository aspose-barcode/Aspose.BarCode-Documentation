---
title: "Generate PDF417 and Micro PDF417 Barcodes"
type: docs
description: "Choose a PDF417 variant and configure the column count, compaction mode and error correction."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
url: /nodejsjava/generate-pdf417-barcodes/
---

# Generate PDF417 and Micro PDF417 Barcodes

Choose a PDF417 variant and configure the column count, compaction mode and error correction.

## Select a variant

Use `EncodeTypes.PDF_417` for a standard symbol. For a truncated PDF417 symbol, call `getPdf417().setTruncate(true)`. Micro PDF417 has its own encoding type and supported layouts. Check that the target scanner accepts the chosen variant.

| PDF417 | Truncated PDF417 | Micro PDF417 |
| --- | --- | --- |
| ![PDF417](pdf417basic.png) | ![Truncated PDF417](compactpdf417basic.png) | ![Micro PDF417](micropdf417basic.png) |

## Adjust the layout

The first test sets four data columns, automatic compaction and error correction level 2. The second uses the Micro PDF417 type with three columns. Both tests save PNG files and read them back with the corresponding decoder.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/symbology-generation-specifics/pdf417.example.js" target="_blank" rel="noopener noreferrer">pdf417.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/symbology-generation-specifics/pdf417.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes, Pdf417EncodeMode, Pdf417ErrorLevel } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;

test("Control PDF417 columns and error correction", () => {
    const text = 'Packing list 42713';
    const generator = new BarcodeGenerator(EncodeTypes.PDF_417, text);
    const barcode = generator.getParameters().getBarcode();
    barcode.getXDimension().setPixels(3);
    const pdf = barcode.getPdf417();
    pdf.setColumns(4);
    pdf.setErrorLevel(Pdf417ErrorLevel.LEVEL_2);
    pdf.setEncodeMode(Pdf417EncodeMode.AUTO);
    readOne(save(generator, 'pdf417', 'standard.png'), DecodeType.PDF_417, text);
});

test("Generate a Micro PDF417 label", () => {
    const generator = new BarcodeGenerator(EncodeTypes.MICRO_PDF_417, 'INV-4561');
    const barcode = generator.getParameters().getBarcode();
    barcode.getXDimension().setPixels(3);
    barcode.getPdf417().setColumns(3);
    readOne(save(generator, 'pdf417', 'micro.png'), DecodeType.MICRO_PDF_417, 'INV-4561');
});
```

Use `setRows()` and `setColumns()` together only when the layout has sufficient capacity. `setAspectRatio()` adjusts row proportions. Additional error correction takes space, which can change the required number of rows.

| Aspect ratio 2 | Aspect ratio 5 |
| --- | --- |
| ![Aspect ratio 2](pdf417aspectratio2.png) | ![Aspect ratio 5](pdf417aspectratio5.png) |

These layouts illustrate the choices available for a narrow label or a label with a fixed height. They are independent of the column settings in the tests above.

| Two columns | Six rows | Nine rows and four columns |
| --- | --- | --- |
| ![Two columns](pdf417columns2.png) | ![Six rows](pdf417row6.png) | ![Nine rows and four columns](pdf417row9columns4.png) |

A higher error correction level requires more codewords. Allow space for the additional rows when keeping the column count fixed.

| Error correction level 2 | Error correction level 5 |
| --- | --- |
| ![Error correction level 2](pdf417errorlevel2.png) | ![Error correction level 5](pdf417errorlevel5.png) |

## Identify Macro PDF417 segments

For a message spanning several symbols, use `EncodeTypes.MACRO_PDF_417`. Give each segment the same file ID and a distinct zero-based segment ID. Supply the total number of segments if known. The metadata example writes the file ID, segment ID and segment count, then reads back the two identifiers.

## Configure the payload and Macro PDF417 fields

Select `Pdf417EncodeMode.AUTO` for automatic encoding. For raw data, choose `Pdf417EncodeMode.BINARY` and pass the bytes to `setCodeText()`. With `Pdf417EncodeMode.ECI`, set the character encoding through `setECIEncoding()`. The `EXTENDED` mode supports an extended payload.

A Macro PDF417 file can include optional metadata. For example, call `setMacroPdf417FileName()`, `setMacroPdf417Sender()` or `setMacroPdf417Addressee()` on the PDF417 parameters. Read the matching fields on `result.getExtended().getPdf417()`. Group segments by file ID and check for missing or duplicate indices before joining their data.

Select compaction according to the payload. Compare the output with automatic compaction on your own data before fixing a mode.

| Text compaction | Numeric compaction | Binary compaction |
| --- | --- | --- |
| ![Text compaction](pdf417compactiontext.png) | ![Numeric compaction](pdf417compactionnumeric.png) | ![Binary compaction](pdf417compactionbinary.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/reading-metadata.example.js" target="_blank" rel="noopener noreferrer">reading-metadata.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/reading-code-text-raw.example.js" target="_blank" rel="noopener noreferrer">reading-code-text-raw.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/pdf417parameters/" target="_blank" rel="noopener noreferrer">Pdf417Parameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/pdf417extendedparameters/" target="_blank" rel="noopener noreferrer">Pdf417ExtendedParameters</a>
