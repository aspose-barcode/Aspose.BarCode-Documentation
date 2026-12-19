---
title: "Supported Image Formats"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 70
feedback: BARCODECOM
url: /nodejsjava/image-formats/
description: "Choose a raster format for recognition or export a barcode as vector artwork or a PDF document."
---

# Supported Image Formats

Choose a raster format for recognition or export a barcode as vector artwork or a PDF document.

| Format | BarCodeImageFormat member | Generate | Recognize directly |
| --- | --- | --- | --- |
| BMP | `BMP` | Yes | Yes |
| GIF | `GIF` | Yes | Yes |
| JPEG | `JPEG` | Yes | Yes |
| PNG | `PNG` | Yes | Yes |
| TIFF | `TIFF` | Yes | Yes |
| TIFF with CMYK colors | `TIFF_IN_CMYK` | Yes | Yes |
| Enhanced Metafile | `EMF` | Yes | No |
| Scalable Vector Graphics | `SVG` | Yes | No |
| PDF document | `PDF` | Yes | No |

For clean barcode edges, start with a lossless PNG. If an application supplies a PDF or vector file, render it as a raster image at a resolution that preserves the narrowest modules before recognition.

Use `generator.save(path, format)` for file output. To work with image bytes in memory, convert the Base64 string returned by `generateBarCodeImage(format)` with `Buffer.from(value, 'base64')`. See [Save Generated Barcodes](/barcode/nodejsjava/developer-guide/barcode-generation/save-generated-barcodes/) for the full examples.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/save-options/save-generated-barcodes.example.js" target="_blank" rel="noopener noreferrer">save-generated-barcodes.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/input-sources/input-sources.example.js" target="_blank" rel="noopener noreferrer">input-sources.example.js</a>
