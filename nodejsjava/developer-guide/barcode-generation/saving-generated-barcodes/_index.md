---
title: "Choose a Barcode Image Format"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 70
description: "Select a raster or vector format for a file, a print workflow or a Node.js stream."
url: /nodejsjava/save-barcodes/
---

# Choose a Barcode Image Format

Select a raster or vector format for a file, a print workflow or a Node.js stream.

## Choose the output format

| Target | `BarCodeImageFormat` | Practical consideration |
| --- | --- | --- |
| Lossless image for recognition | `PNG`, `BMP` or `GIF` | PNG is a convenient default for high-contrast edges. |
| Photographic workflow | `JPEG` | Lossy compression can blur narrow modules. Test the compressed image. |
| Raster printing | `TIFF` or `TIFF_IN_CMYK` | Choose the color model required by the print workflow. |
| Vector artwork | `SVG` or `EMF` | Check that the destination application supports the selected format. |
| Document output | `PDF` | Check page layout and scaling in the target viewer. |

![Example raster barcode](rasterimagepng.png)

## Save a file or return image bytes

Pass a file path and an explicit format to `generator.save(path, format)`. The repository helper `save()` creates the output directory first. Its default format is PNG.

For in-memory PNG output, `generateBarCodeImage(BarCodeImageFormat.PNG)` returns Base64 text. Decode the text with `Buffer.from(base64, 'base64')` before writing it to a stream or HTTP response. The second test uses an asynchronous callback because it iterates over a readable stream.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/save-options/save-generated-barcodes.example.js" target="_blank" rel="noopener noreferrer">save-generated-barcodes.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/generation/save-options/save-generated-barcodes.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { readFileSync } = require('node:fs');
const { Readable } = require('node:stream');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarCodeImageFormat, BarcodeGenerator, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;

test("Save raster and vector output", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'SAVE-39');
    const pngFile = save(generator, 'save-options', 'barcode.png', BarCodeImageFormat.PNG);
    const gifFile = save(generator, 'save-options', 'barcode.gif', BarCodeImageFormat.GIF);
    const svgFile = save(generator, 'save-options', 'barcode.svg', BarCodeImageFormat.SVG);

    readOne(pngFile, DecodeType.CODE_39, 'SAVE-39');
    assert.match(readFileSync(gifFile).subarray(0, 6).toString('ascii'), /^GIF8[79]a$/);
    assert.match(readFileSync(svgFile, 'utf8'), /<svg\b/);
});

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

## Verify the output

A PNG can be passed to `BarCodeReader`. The tests check the GIF signature and the SVG markup independently. To verify the appearance of vector artwork, render it with the intended application and inspect the result at the final size.

The [file and stream examples](/barcode/nodejsjava/developer-guide/barcode-generation/save-generated-barcodes/) show the two output paths separately.

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodegenerator/" target="_blank" rel="noopener noreferrer">BarcodeGenerator</a>
