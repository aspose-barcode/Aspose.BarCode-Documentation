---
title: "Read Barcode Properties and Metadata"
type: docs
description: "Inspect decoded text, raw bytes, geometry and format-specific fields on a BarCodeResult."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
url: /nodejsjava/read-barcode-properties/
---

# Read Barcode Properties and Metadata

Inspect decoded text, raw bytes, geometry and format-specific fields on a BarCodeResult.

## Read the common properties

| Method | What the application receives |
| --- | --- |
| `getCodeType()` | A type identifier that can be compared with `DecodeType` values. |
| `getCodeTypeName()` | A readable name for diagnostics. |
| `getCodeText()` | The decoded string. |
| `getCodeBytes()` | The payload bytes for binary processing. |
| `getRegion()` | The position and orientation of the detected symbol. |
| `getConfidence()` | The recognition confidence reported by the reader. |
| `getReadingQuality()` | A reading quality estimate for this detection. |

Treat the last two values as recognition diagnostics. Validate application fields independently. In particular, a high score cannot establish that a product identifier belongs to the expected order.

## Read extended properties

The first test verifies the version and error correction level of a QR Code. The second creates the first of two Macro PDF417 segments and reads its file and segment identifiers. The last two tests inspect the check character in Code 39 and the code sets used in Code 128.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/reading-metadata.example.js" target="_blank" rel="noopener noreferrer">reading-metadata.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/recognition/barcode-properties/reading-metadata.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, generate, licensed, readOne } = require('./examples/common/helpers');

const { EncodeTypes, QRErrorLevel, QRVersion } = asposebarcode.generation;
const { ChecksumValidation, DecodeType } = asposebarcode.recognition;

test("Read QR version and error level", () => {
    const image = generate(EncodeTypes.QR, 'Metadata QR', parameters => {
        const qr = parameters.getBarcode().getQR();
        qr.setVersion(QRVersion.VERSION_05);
        qr.setErrorLevel(QRErrorLevel.LEVEL_Q);
    });
    const result = readOne(image, DecodeType.QR, 'Metadata QR');
    const qr = result.getExtended().getQR();
    assert.equal(qr.getVersion(), QRVersion.VERSION_05);
    assert.equal(qr.getErrorLevel(), QRErrorLevel.LEVEL_Q);
});

test("Read Macro PDF417 metadata", () => {
    const image = generate(EncodeTypes.MACRO_PDF_417, 'Structured PDF417 Data', parameters => {
        const pdf = parameters.getBarcode().getPdf417();
        pdf.setMacroPdf417FileID(123);
        pdf.setMacroPdf417SegmentID(0);
        pdf.setMacroPdf417SegmentsCount(2);
    });
    const result = readOne(image, DecodeType.MACRO_PDF_417, 'Structured PDF417 Data');
    const pdf = result.getExtended().getPdf417();
    assert.equal(Number(pdf.getMacroPdf417FileID()), 123);
    assert.equal(pdf.getMacroPdf417SegmentID(), 0);
});

test("Separate the Code 39 value and check character", () => {
    const result = readOne(fixture('code39-checksum.png'), DecodeType.CODE_39, 'QUICK-START-39C', {
        configure: reader => reader.getBarcodeSettings().setChecksumValidation(ChecksumValidation.ON)
    });
    const oneD = result.getExtended().getOneD();
    assert.equal(oneD.getValue(), 'QUICK-START-39');
    assert.equal(oneD.getCheckSum(), 'C');
});

test("Inspect the code sets used in a Code 128 symbol", () => {
    const result = readOne(fixture('code128.png'), DecodeType.CODE_128, 'QUICK-START-128');
    const portions = result.getExtended().getCode128().getCode128DataPortions();
    assert.ok(portions.length > 0);
    for (const portion of portions) {
        assert.ok(Number.isInteger(portion.getCode128SubType()));
    }
    if (licensed) {
        assert.equal(portions.map(portion => portion.getData()).join(''), result.getCodeText());
    }
});
```

## Inspect a sequence or a composite symbol

- On a QR result, `getExtended().getQR()` exposes the structured append index, symbol count and parity byte. Check the sequence before joining the parts.
- On a DataBar result, `getExtended().getDataBar().is2DCompositeComponent()` reports the composite component flag.
- On a Macro PDF417 result, use `getExtended().getPdf417()` and keep segments with different file identifiers separate.

Use the accessor for the type returned by the reader.

## Interpret one-dimensional metadata

With checksum validation enabled for the Code 39 fixture, `getExtended().getOneD().getValue()` returns `QUICK-START-39` and `getCheckSum()` returns `C`. For Code 128, `getExtended().getCode128().getCode128DataPortions()` returns the individual portions. Each exposes `getCode128SubType()` and `getData()`.

For a byte comparison, build a Node.js buffer with `Buffer.from(result.getCodeBytes())`. If an application needs an overlay, use `getRegion().getRectangle()` for the enclosing bounds and `getRegion().getPoints()` for the actual corners.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/reading-code-text-raw.example.js" target="_blank" rel="noopener noreferrer">reading-code-text-raw.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/result-validation.example.js" target="_blank" rel="noopener noreferrer">result-validation.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/coordinates.example.js" target="_blank" rel="noopener noreferrer">coordinates.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/symbology-specifics/qr-structured-append.example.js" target="_blank" rel="noopener noreferrer">qr-structured-append.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/symbology-specifics/databar.example.js" target="_blank" rel="noopener noreferrer">databar.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcoderesult/" target="_blank" rel="noopener noreferrer">BarCodeResult</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodeextendedparameters/" target="_blank" rel="noopener noreferrer">BarCodeExtendedParameters</a>
