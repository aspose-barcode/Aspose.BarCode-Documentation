---
title: "Reading Metadata"
description: "Read symbology-specific metadata from the recognition result."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
url: /nodejsjava/developer-guide/barcode-recognition/barcode-properties/reading-metadata/
---

# Reading Metadata

Read symbology-specific metadata from the recognition result.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/reading-metadata.example.js" target="_blank" rel="noopener noreferrer">reading-metadata.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/barcode-properties/reading-metadata.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, generate, licensed, readOne } = require('./examples/common/helpers');

const { EncodeTypes, QRErrorLevel, QRVersion } = asposebarcode.generation;
const { ChecksumValidation, DecodeType } = asposebarcode.recognition;
```

## Read QR version and error level

Branch on the recognized type before selecting an extended metadata object. For QR, `getExtended().getQR()` exposes information about the QR symbol.

```javascript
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
```

## Read Macro PDF417 metadata

For Macro PDF417, inspect the file ID and segment information to associate symbols in the same message.

```javascript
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
```

## Separate the Code 39 check character

Enable checksum validation before reading the label. For this sample, `getCodeText()` ends in `C`. The one-dimensional metadata exposes the value and the check character separately.

```javascript
test("Separate the Code 39 value and check character", () => {
    const result = readOne(fixture('code39-checksum.png'), DecodeType.CODE_39, 'QUICK-START-39C', {
        configure: reader => reader.getBarcodeSettings().setChecksumValidation(ChecksumValidation.ON)
    });
    const oneD = result.getExtended().getOneD();
    assert.equal(oneD.getValue(), 'QUICK-START-39');
    assert.equal(oneD.getCheckSum(), 'C');
});
```

## Inspect Code 128 code sets

A Code 128 symbol may switch code sets within the same message. Inspect the subtype of each portion in order. With a license, the test also joins the portions of this ordinary ASCII label and compares them with the decoded text.

```javascript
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
