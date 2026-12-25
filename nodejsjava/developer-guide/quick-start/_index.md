---
title: "Run the Quick Start Examples"
description: "Generate your first barcode, read an image, and apply a product license when needed."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/developer-guide/quick-start/
---

# Run the Quick Start Examples

Generate your first barcode, read an image, and apply a product license when needed.

## Run the examples

Use Node.js 22 or later and Java 11 or later. See [Installation](/barcode/nodejsjava/installation/) for setup. From the examples repository root, install the locked dependencies and run either suite.

```bash
npm ci
npm run quickstart:generation
npm run quickstart:recognition
```

`npm test` runs every `*.example.js` file under `examples/`. The input images are in `data/quickstart/` and the generation suite writes to `output/quickstart/`.

## In this section

- [Apply a License](/barcode/nodejsjava/developer-guide/quick-start/install-license/). Apply a license before generating or recognizing barcodes in a Node.js process.
- [Quick Generation Examples](/barcode/nodejsjava/developer-guide/quick-start/quick-generation-examples/). Save QR Code, Code 128 and EAN-13 images as PNG files and generate a Code 39 image in memory.
- [Quick Recognition Examples](/barcode/nodejsjava/developer-guide/quick-start/quick-recognition-examples/). Read symbols from files and image buffers, choose decode types, and adjust recognition settings.
