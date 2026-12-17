---
title: "Generate Code 128 Barcodes"
description: "Generate Code 128 for identifiers such as inventory codes and control its size and encoding mode."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/developer-guide/barcode-generation/generate-code128/
---

# Generate Code 128 Barcodes

Generate Code 128 for identifiers such as inventory codes and control its size and encoding mode.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/overview/generate-code128.example.js" target="_blank" rel="noopener noreferrer">generate-code128.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/overview/generate-code128.example.js
```

## Generate Code 128 at 300 DPI

Choose `CODE_128` for ordinary Code 128. Configure the module width and bar height in millimeters when the barcode has physical size requirements.

```javascript
const generator = new BarcodeGenerator(EncodeTypes.CODE_128, 'ABC-12345');
const parameters = generator.getParameters();
parameters.setResolution(300);
const barcode = parameters.getBarcode();
barcode.getXDimension().setMillimeters(0.33);
barcode.getBarHeight().setMillimeters(18);
barcode.getCodeTextParameters().setLocation(CodeLocation.BELOW);

const file = save(generator, 'code128', 'print.png');
readOne(file, DecodeType.CODE_128, 'ABC-12345');
```

## Use numeric compaction

Code Set C encodes pairs of digits. Use an even-length numeric payload for explicit Code Set C. Automatic selection is convenient for mixed content.

```javascript
const image = generate(EncodeTypes.CODE_128, '0123456789', parameters => {
    parameters.getBarcode().getCode128().setEncodeMode(Code128EncodeMode.CODE_C);
});
readOne(image, DecodeType.CODE_128, '0123456789');
```
