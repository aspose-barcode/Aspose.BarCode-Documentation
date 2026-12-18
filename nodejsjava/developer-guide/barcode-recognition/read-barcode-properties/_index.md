---
title: "Read Barcode Properties and Metadata"
type: docs
description: "Inspect decoded text, raw bytes, geometry and format-specific fields on a BarCodeResult."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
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

For the complete example, see [Reading Metadata](/barcode/nodejsjava/developer-guide/barcode-recognition/barcode-properties/reading-metadata/) or open <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/reading-metadata.example.js" target="_blank" rel="noopener noreferrer">reading-metadata.example.js</a> on GitHub.

## Inspect a sequence or a composite symbol

- On a QR result, `getExtended().getQR()` exposes the structured append index, symbol count and parity byte. Check the sequence before joining the parts.
- On a DataBar result, `getExtended().getDataBar().is2DCompositeComponent()` reports the composite component flag.
- On a Macro PDF417 result, use `getExtended().getPdf417()` and keep segments with different file identifiers separate.

Use the accessor for the type returned by the reader.

## Interpret one-dimensional metadata

With checksum validation enabled for the Code 39 fixture, `getExtended().getOneD().getValue()` returns `QUICK-START-39` and `getCheckSum()` returns `C`. For Code 128, `getExtended().getCode128().getCode128DataPortions()` returns the individual portions. Each exposes `getCode128SubType()` and `getData()`.

For a byte comparison, build a Node.js buffer with `Buffer.from(result.getCodeBytes())`. If an application needs an overlay, use `getRegion().getRectangle()` for the enclosing bounds and `getRegion().getPoints()` for the actual corners.

## Choose what to verify

Check the type and position of each result on a mixed label. For text, compare characters using the intended encoding. For arbitrary binary data, compare bytes.

| Two symbols at different angles | QR Code with multilingual text | Binary PDF417 |
| --- | --- | --- |
| ![Two symbols at different angles](qr_code128.png) | ![QR Code with multilingual text](extunicodecodetext.png) | ![Binary PDF417](extcodebytes.png) |

Inspect format-specific metadata after identifying the symbol. A QR version and a PDF417 segment identifier describe different properties.

| QR Code | PDF417 | GS1 DataBar |
| --- | --- | --- |
| ![QR Code](extqrmeta.png) | ![PDF417](extpdf417meta.png) | ![GS1 DataBar](extdatabarmeta.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/reading-code-text-raw.example.js" target="_blank" rel="noopener noreferrer">reading-code-text-raw.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/result-validation.example.js" target="_blank" rel="noopener noreferrer">result-validation.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/coordinates.example.js" target="_blank" rel="noopener noreferrer">coordinates.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/symbology-specifics/qr-structured-append.example.js" target="_blank" rel="noopener noreferrer">qr-structured-append.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/symbology-specifics/databar.example.js" target="_blank" rel="noopener noreferrer">databar.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcoderesult/" target="_blank" rel="noopener noreferrer">BarCodeResult</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodeextendedparameters/" target="_blank" rel="noopener noreferrer">BarCodeExtendedParameters</a>
