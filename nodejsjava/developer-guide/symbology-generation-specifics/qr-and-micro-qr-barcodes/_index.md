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

Regular QR supports levels L, M, Q and H. More error correction reduces the space available for data at a fixed version. Micro QR supports a subset of combinations, depending on the version. The tests below use level Q for a URL, UTF-8 ECI for multilingual text and level L with version M3 for five digits.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/overview/generate-qr-code.example.js" target="_blank" rel="noopener noreferrer">generate-qr-code.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/generation/overview/generate-qr-code.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { generate, readOne, save } = require('./examples/common/helpers');

const {
    BarcodeGenerator,
    ECIEncodings,
    EncodeTypes,
    MicroQRVersion,
    QREncodeMode,
    QRErrorLevel
} = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;

test("Generate QR with error correction", () => {
    const generator = new BarcodeGenerator(EncodeTypes.QR, 'https://example.com/quick-start');
    const barcode = generator.getParameters().getBarcode();
    barcode.getXDimension().setPixels(5);
    barcode.getQR().setErrorLevel(QRErrorLevel.LEVEL_Q);
    readOne(save(generator, 'qr', 'url.png'), DecodeType.QR, 'https://example.com/quick-start');
});

test("Encode Unicode using UTF-8 ECI", () => {
    const text = 'QR Café 東京';
    const image = generate(EncodeTypes.QR, text, parameters => {
        const qr = parameters.getBarcode().getQR();
        qr.setEncodeMode(QREncodeMode.ECI);
        qr.setECIEncoding(ECIEncodings.UTF8);
    });
    readOne(image, DecodeType.QR, text);
});

test("Generate a Micro QR symbol", () => {
    const image = generate(EncodeTypes.MICRO_QR, '12345', parameters => {
        const barcode = parameters.getBarcode();
        barcode.getXDimension().setPixels(6);
        barcode.getQR().setMicroQRVersion(MicroQRVersion.M3);
        barcode.getQR().setErrorLevel(QRErrorLevel.LEVEL_L);
    });
    readOne(image, DecodeType.MICRO_QR, '12345');
});
```

## Split a message across symbols

The structured append example splits an ASCII payload into two symbols. It computes the parity byte by XORing all original bytes, then sets `setTotalCount()`, `setSequenceIndicator()` and `setParityByte()` on `getStructuredAppend()`. The first sequence index is zero.

| First symbol in a sequence | Second symbol in a sequence |
| --- | --- |
| ![First symbol in a sequence](qrstructuredappendfirst.png) | ![Second symbol in a sequence](qrstructuredappendsecond.png) |

On the reading side, use `getExtended().getQR()` to inspect `getStructuredAppendModeBarCodeIndex()`, `getStructuredAppendModeBarCodesQuantity()` and `getStructuredAppendModeParityData()`. Check that all positions are present before reassembling the message.

## Choose between text and bytes

Use `QREncodeMode.AUTO` for automatic encoding, `ECI` for an explicit character encoding, `BINARY` for byte input and `EXTENDED` for a payload that combines encoding instructions. In binary mode, pass a `Buffer` to `setCodeText()` and compare the returned bytes with the original data.

The QR version controls the module grid. The X-dimension controls the size of each module. Changing the version to fit more data can increase the printed dimensions at the same X-dimension.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/symbology-specifics/qr-structured-append.example.js" target="_blank" rel="noopener noreferrer">qr-structured-append.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/reading-metadata.example.js" target="_blank" rel="noopener noreferrer">reading-metadata.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/qrparameters/" target="_blank" rel="noopener noreferrer">QrParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/qrstructuredappendparameters/" target="_blank" rel="noopener noreferrer">QrStructuredAppendParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/qrextendedparameters/" target="_blank" rel="noopener noreferrer">QRExtendedParameters</a>
