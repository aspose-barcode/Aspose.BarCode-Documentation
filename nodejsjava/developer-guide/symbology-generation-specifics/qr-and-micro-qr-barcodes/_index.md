---
title: "Generate QR Code and Micro QR Symbols"
type: docs
description: "Select a QR version, set the error correction level and encode multilingual text or a short numeric value."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
url: /nodejsjava/generate-qr-code/
---

# Generate QR Code and Micro QR Symbols

Select a QR version, set the error correction level and encode multilingual text or a short numeric value.

## Choose the symbol and version

Use `EncodeTypes.QR` for a regular QR Code and `EncodeTypes.MICRO_QR` for Micro QR. Access both through `getBarcode().getQR()`. A regular QR Code uses `setVersion()`. A Micro QR symbol uses `setMicroQRVersion()`. If a fixed version cannot fit the data, select a larger version or shorten the payload.

| QR version 5 | Micro QR version M4 |
| --- | --- |
| ![QR version 5](qrversion05.png) | ![Micro QR version M4](qrversionm4.png) |

## Select error correction and encoding

Regular QR supports levels L, M, Q and H. More error correction reduces the space available for data at a fixed version. Micro QR supports a subset of combinations, depending on the version. The basic generation tests use level Q for a URL, UTF-8 ECI for multilingual text and level L with version M3 for five digits.

For the complete example, see [Generate QR Codes](/barcode/nodejsjava/developer-guide/barcode-generation/generate-qr-code/) or open <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/overview/generate-qr-code.example.js" target="_blank" rel="noopener noreferrer">generate-qr-code.example.js</a> on GitHub.

With automatic version selection, increasing error correction can increase the grid size. Compare the four levels for regular QR Code.

| Level L | Level M |
| --- | --- |
| ![Level L](qrerrorlevell.png) | ![Level M](qrerrorlevelm.png) |

| Level Q | Level H |
| --- | --- |
| ![Level Q](qrerrorlevelq.png) | ![Level H](qrerrorlevelh.png) |

## Split a message across symbols

The structured append example splits an ASCII payload into two symbols. It computes the parity byte by XORing all original bytes, then sets `setTotalCount()`, `setSequenceIndicator()` and `setParityByte()` on `getStructuredAppend()`. The first sequence index is zero.

| First symbol in a sequence | Second symbol in a sequence |
| --- | --- |
| ![First symbol in a sequence](qrstructuredappendfirst.png) | ![Second symbol in a sequence](qrstructuredappendsecond.png) |

On the reading side, use `getExtended().getQR()` to inspect `getStructuredAppendModeBarCodeIndex()`, `getStructuredAppendModeBarCodesQuantity()` and `getStructuredAppendModeParityData()`. Check that all positions are present before reassembling the message.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/symbology-generation-specifics/qr-structured-append.example.js" target="_blank" rel="noopener noreferrer">qr-structured-append.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/symbology-generation-specifics/qr-structured-append.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;

test("Generate two QR symbols and read their structured append metadata", () => {
    const parts = ['PART1', 'PART2'];
    const bytes = Buffer.from(parts.join(''), 'ascii');
    const parity = bytes.reduce((value, byte) => value ^ byte, 0);
    for (const [index, text] of parts.entries()) {
        const generator = new BarcodeGenerator(EncodeTypes.QR, text);
        const barcode = generator.getParameters().getBarcode();
        barcode.getXDimension().setPixels(3);
        const sequence = barcode.getQR().getStructuredAppend();
        sequence.setTotalCount(parts.length);
        sequence.setSequenceIndicator(index);
        sequence.setParityByte(parity);
        const file = save(generator, 'qr', 'part-' + index + '.png');
        const result = readOne(file, DecodeType.QR, text);
        const metadata = result.getExtended().getQR();
        assert.equal(metadata.getStructuredAppendModeBarCodeIndex(), index);
        assert.equal(metadata.getStructuredAppendModeBarCodesQuantity(), parts.length);
        assert.equal(metadata.getStructuredAppendModeParityData(), parity);
    }
});
```

## Choose between text and bytes

Use `QREncodeMode.AUTO` for automatic encoding, `ECI` for an explicit character encoding, `BINARY` for byte input and `EXTENDED` for a payload that combines encoding instructions. In binary mode, pass a `Buffer` to `setCodeText()` and compare the returned bytes with the original data.

The QR version controls the module grid. The X-dimension controls the size of each module. Changing the version to fit more data can increase the printed dimensions at the same X-dimension.

These illustrations show different kinds of input. A visual check cannot establish the character encoding. Verify the decoded string or the raw bytes.

| Automatic mode | Text with ECI | Byte input |
| --- | --- | --- |
| ![Automatic mode](qrencodemodeauto.png) | ![Text with ECI](qrencodemodeeciencoding.png) | ![Byte input](qrencodemodebytes.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/reading-metadata.example.js" target="_blank" rel="noopener noreferrer">reading-metadata.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/qrparameters/" target="_blank" rel="noopener noreferrer">QrParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/qrstructuredappendparameters/" target="_blank" rel="noopener noreferrer">QrStructuredAppendParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/qrextendedparameters/" target="_blank" rel="noopener noreferrer">QRExtendedParameters</a>
