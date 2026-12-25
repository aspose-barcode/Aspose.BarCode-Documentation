---
title: "Choose a Barcode Image Format"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 130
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

For in-memory PNG output, `generateBarCodeImage(BarCodeImageFormat.PNG)` returns Base64 text. Decode the text with `Buffer.from(base64, 'base64')` before writing it to a stream or HTTP response. The entire image is in memory before the stream starts delivering bytes.

For the complete example, see [Save Generated Barcodes](/barcode/nodejsjava/developer-guide/barcode-generation/save-generated-barcodes/) or open <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/save-options/save-generated-barcodes.example.js" target="_blank" rel="noopener noreferrer">save-generated-barcodes.example.js</a> on GitHub.

## Verify the output

A PNG can be passed to `BarCodeReader`. The tests check the GIF signature and the SVG markup independently. To verify the appearance of vector artwork, render it with the intended application and inspect the result at the final size.

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodegenerator/" target="_blank" rel="noopener noreferrer">BarcodeGenerator</a>
