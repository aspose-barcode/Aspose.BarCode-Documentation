---
title: "Read Barcodes from an Image"
type: docs
description: "Use BarCodeReader to select an image, limit the search to expected barcode types and inspect the results."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/barcode-reading-basics/
---

# Read Barcodes from an Image

Use BarCodeReader to select an image, limit the search to expected barcode types and inspect the results.

## Choose the input and search area

Use `new BarCodeReader(source, area, types)`. The source can be a file path, an image `Buffer` or a Base64 string containing the image. For a readable stream, collect the image bytes into a `Buffer` first.

Pass `null` for the entire image. If a label always appears in the same position, pass an object with `x`, `y`, `width` and `height` in image pixels. An array of rectangles limits the search to several areas. Leave enough room for the quiet zones.

![Example of a label with multiple symbols](multiple_codes.png)

## Select one or more types

Use a `DecodeType` value for a known type or an array for a mixed label. The first test reads the Code 39 and QR symbols from `data/quickstart/mixed.png`. It checks the set of types because their order is immaterial. The second test reads separate images with known types.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/choose-symbology/work-with-symbology-types.example.js" target="_blank" rel="noopener noreferrer">work-with-symbology-types.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/recognition/choose-symbology/work-with-symbology-types.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { BarCodeReader, DecodeType, QualitySettings } = asposebarcode.recognition;

test("Scan for a known set of types", () => {
    const types = [DecodeType.CODE_39, DecodeType.QR];
    const reader = new BarCodeReader(fixture('mixed.png'), null, types);
    reader.setTimeout(10000);
    assert.equal(Number(reader.getTimeout()), 10000);
    const results = reader.readBarCodes();
    assert.equal(results.length, 2);
    const actual = new Set(results.map(result => result.getCodeType()));
    assert.deepEqual(actual, new Set(types));
});

test("Read common linear, 2D, and postal types", () => {
    const samples = [
        ['code128.png', DecodeType.CODE_128, 'QUICK-START-128'],
        ['ean13.png', DecodeType.EAN_13, '5901234123457'],
        ['datamatrix.png', DecodeType.DATA_MATRIX, 'QUICK-START-DM'],
        ['pdf417.png', DecodeType.PDF_417, 'QUICK-START-PDF417'],
        ['postnet.png', DecodeType.POSTNET, '12345']
    ];
    for (const [name, type, text] of samples) {
        readOne(fixture(name), type, text, {
            configure: reader => reader.setQualitySettings(QualitySettings.getHighQuality())
        });
    }
});
```

## Handle the outcome

`readBarCodes()` returns an array of `BarCodeResult` objects. Iterate over it or check its length before using the first element. An empty array means the reader returned no symbols for those settings. Handle unreadable input and recognition errors separately.

`setTimeout(10000)` sets a recognition time limit in milliseconds. The test reads the value back with `getTimeout()`. It does not deliberately trigger a timeout.

## Reuse a reader for a batch

When scanning several images, update the source with `setBarCodeImage()` before each call to `readBarCodes()`. Use `setBarCodeReadType()` if the candidate types change. Keep each returned result array with its source image. The [Quick Recognition examples](/barcode/nodejsjava/developer-guide/quick-start/quick-recognition-examples/) include a batch test.

The Node.js call to `readBarCodes()` runs synchronously. A timer callback on the same JavaScript thread cannot interrupt a scan while that call is blocking. Set the reader timeout before starting recognition.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/input-sources/input-sources.example.js" target="_blank" rel="noopener noreferrer">input-sources.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/roi/region-of-interest.example.js" target="_blank" rel="noopener noreferrer">region-of-interest.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/result-validation.example.js" target="_blank" rel="noopener noreferrer">result-validation.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodereader/" target="_blank" rel="noopener noreferrer">BarCodeReader</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcoderesult/" target="_blank" rel="noopener noreferrer">BarCodeResult</a>
