---
title: "Features"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: /nodejsjava/features/
description: "Generate barcode images and read their payloads using the generation, recognition and complexBarcode namespaces."
---

# Features

Generate barcode images and read their payloads using the generation, recognition and complexBarcode namespaces.

## Barcode generation

- Select a linear, matrix, stacked or postal format from the [supported barcode types](/barcode/nodejsjava/barcode-types/).
- Encode text, byte sequences and GS1 Application Identifiers. For compatible types, specify a character encoding with ECI.
- Configure the X-dimension, bar height, resolution, rotation, padding, text, captions and colors.
- Set optional checksums or error correction levels where the selected type supports them.
- [Save an image](/barcode/nodejsjava/save-barcodes/) to a file or convert its Base64 representation to a Node.js `Buffer`.

## Barcode recognition

- Read an image from a file, a `Buffer` or a Base64 string. Collect stream chunks into a buffer first.
- Search the full image or selected rectangles for one or more barcode types.
- Inspect decoded text, bytes, confidence, location and symbology-specific metadata.
- [Tune recognition](/barcode/nodejsjava/optimize-barcode-reading/) for damaged, blurred, low-resolution or inverted input.

## Complex barcodes

Build a model from application fields, generate a symbol, recognize its carrier and parse its text. The [complex barcode guide](/barcode/nodejsjava/developer-guide/complex-barcode/) includes Swiss QR, HIBC LIC and PAS, Royal Mail Mailmark, MaxiCode and driver ID examples.
