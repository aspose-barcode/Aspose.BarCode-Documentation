---
title: "Configure X-Dimension"
description: "Set X-dimension for a narrow bar in a linear code or for a module in a 2D code."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 100
url: /nodejsjava/developer-guide/barcode-generation/xdimension/
---

# Configure X-Dimension

Set X-dimension for a narrow bar in a linear code or for a module in a 2D code.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/size/xdimension.example.js" target="_blank" rel="noopener noreferrer">xdimension.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/size/xdimension.example.js
```

## Compare output at two module sizes

Generate the same payload at two sizes to isolate the effect of X-dimension. Use a larger value if the expected imaging or printing conditions require more robust modules.

```javascript
const widths = [2, 4].map(size => {
    const image = generate(EncodeTypes.CODE_39, 'MODULE-39', parameters => {
        parameters.getBarcode().getXDimension().setPixels(size);
    });
    readOne(image, DecodeType.CODE_39, 'MODULE-39');
    return pngSize(image).width;
});
assert.ok(widths[1] > widths[0]);
```

## Configure module size for QR

For QR, X-dimension sets the side length of an individual module. Use `BarWidthReduction` only when compensating for a measured print effect and verify readability after adjustment.

```javascript
const image = generate(EncodeTypes.QR, 'QR module size', parameters => {
    parameters.getBarcode().getXDimension().setPixels(5);
});
readOne(image, DecodeType.QR, 'QR module size');
```
