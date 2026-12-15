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

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/save-options/save-generated-barcodes.example.js" target="_blank" rel="noopener noreferrer">save-generated-barcodes.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/save-options/save-generated-barcodes.example.js
```

## Save raster and vector output

Select the format explicitly. PNG and GIF are raster formats. SVG is useful for scalable artwork. Verify a raster image with the reader and treat the vector file as output for a compatible renderer.

```javascript
const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'SAVE-39');
const pngFile = save(generator, 'save-options', 'barcode.png', BarCodeImageFormat.PNG);
const gifFile = save(generator, 'save-options', 'barcode.gif', BarCodeImageFormat.GIF);
const svgFile = save(generator, 'save-options', 'barcode.svg', BarCodeImageFormat.SVG);

readOne(pngFile, DecodeType.CODE_39, 'SAVE-39');
assert.match(readFileSync(gifFile).subarray(0, 6).toString('ascii'), /^GIF8[79]a$/);
assert.match(readFileSync(svgFile, 'utf8'), /<svg\b/);
```

## Return a PNG stream

`generateBarCodeImage()` returns Base64. Convert it to a `Buffer` before creating a Node.js readable stream or writing it to an HTTP response.

```javascript
const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'STREAM-39');
const base64 = generator.generateBarCodeImage(BarCodeImageFormat.PNG);
const stream = Readable.from([Buffer.from(base64, 'base64')]);
const chunks = [];
for await (const chunk of stream) {
    chunks.push(chunk);
}
readOne(Buffer.concat(chunks), DecodeType.CODE_39, 'STREAM-39');
```
