---
title: "Developer Guide"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: /nodejsjava/developer-guide/
description: "Generate, recognize, and decode barcodes with practical Aspose.BarCode for Node.js via Java workflows."
---

# Developer Guide

Generate, recognize, and decode barcodes with practical Aspose.BarCode for Node.js via Java workflows.

## Run examples

See [Installation](/barcode/nodejsjava/installation/) for requirements. Run `npm ci` in the example project and then `npm test`. Individual articles also provide commands for running a single file.

The examples use `node:test` and three shared modules. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/common/paths.js" target="_blank" rel="noopener noreferrer">paths.js</a> locates test images and creates output directories. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/common/license.js" target="_blank" rel="noopener noreferrer">license.js</a> loads an optional product license. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/common/helpers.js" target="_blank" rel="noopener noreferrer">helpers.js</a> handles PNG conversion, saving and recognition checks. These functions belong to the example project.

The `readOne()` helper expects exactly one barcode of the requested type. When an expected value is supplied, it compares the full text for standard Code 39 or for a licensed run. In other cases it checks that the decoded text is nonempty. See [Licensing](/barcode/nodejsjava/licensing/) for evaluation restrictions.

## In this section

- [Run the Quick Start Examples](/barcode/nodejsjava/developer-guide/quick-start/). Generate your first barcode, read an image, and apply a product license when needed.
- [Barcode Generation](/barcode/nodejsjava/generate-barcodes/). Create barcode images, choose a symbology, adjust the layout, and save the output.
- [Barcode Settings by Symbology](/barcode/nodejsjava/barcode-type-specifics/). Choose a symbology and learn which parameters affect its data, layout and readability.
- [Barcode Recognition](/barcode/nodejsjava/barcode-recognition/). Read barcodes from images, interpret results, and adapt recognition settings to your input.
- [Linear Barcodes Overview](/barcode/nodejsjava/developer-guide/linear-barcodes-overview/). Choose a linear barcode for product identifiers, inventory data, or structured GS1 fields.
- [Complex Barcodes](/barcode/nodejsjava/developer-guide/complex-barcode/). Work with barcodes carrying industry-specific data models, from Swiss QR payments to postal labels.
