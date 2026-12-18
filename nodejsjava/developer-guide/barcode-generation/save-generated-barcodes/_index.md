---
title: "Save Generated Barcodes"
description: "Save a barcode as a raster image or as vector artwork and export encoded image data to a Node.js stream."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
url: /nodejsjava/developer-guide/barcode-generation/save-generated-barcodes/
---

# Save Generated Barcodes

Save a barcode as a raster image or as vector artwork and export encoded image data to a Node.js stream.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/save-options/save-generated-barcodes.example.js" target="_blank" rel="noopener noreferrer">save-generated-barcodes.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/generation/save-options/save-generated-barcodes.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { readFileSync } = require('node:fs');
const { Readable } = require('node:stream');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarCodeImageFormat, BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;
```

## Save raster and vector output

Select the format explicitly. PNG and GIF are raster formats. SVG is useful for scalable artwork. Verify a raster image with the reader and treat the vector file as output for a compatible renderer.

```javascript
test("Save raster and vector output", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'SAVE-39');
    const pngFile = save(generator, 'save-options', 'barcode.png', BarCodeImageFormat.PNG);
    const gifFile = save(generator, 'save-options', 'barcode.gif', BarCodeImageFormat.GIF);
    const svgFile = save(generator, 'save-options', 'barcode.svg', BarCodeImageFormat.SVG);

    readOne(pngFile, DecodeType.CODE_39, 'SAVE-39');
    assert.match(readFileSync(gifFile).subarray(0, 6).toString('ascii'), /^GIF8[79]a$/);
    assert.match(readFileSync(svgFile, 'utf8'), /<svg\b/);
});
```

## Return a PNG stream

`generateBarCodeImage()` returns Base64. Convert it to a `Buffer` before creating a Node.js readable stream or writing it to an HTTP response.

```javascript
test("Return a PNG stream", async () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'STREAM-39');
    const base64 = generator.generateBarCodeImage(BarCodeImageFormat.PNG);
    const stream = Readable.from([Buffer.from(base64, 'base64')]);
    const chunks = [];
    for await (const chunk of stream) {
        chunks.push(chunk);
    }
    readOne(Buffer.concat(chunks), DecodeType.CODE_39, 'STREAM-39');
});
```
