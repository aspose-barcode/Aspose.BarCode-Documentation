---
title: "Set Barcode Dimensions and Resolution"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
description: "Convert physical label requirements into image settings with the Unit class."
url: /nodejsjava/set-barcode-parameters/
---

# Set Barcode Dimensions and Resolution

Convert physical label requirements into image settings with the Unit class.

Start with the output device. A printer uses a fixed number of dots per inch. A file intended for screen display is often easier to size directly in pixels.

## Decide which dimension to change

| Requirement | Object to configure |
| --- | --- |
| Overall resolution | `generator.getParameters().setResolution(dpi)` |
| Image bounds | `getImageWidth()` and `getImageHeight()` on the image parameters |
| Narrow module | `getBarcode().getXDimension()` |
| Height of linear bars | `getBarcode().getBarHeight()` |
| Extra space on one side | A side of `getBarcode().getPadding()` |

Each dimension is a `Unit`. Use `setPixels()`, `setInches()`, `setMillimeters()` or `setPoint()` according to the source measurement. At 300 dpi, 1 mm is about 11.81 pixels. Raster output rounds positions to the available pixel grid.

| One millimeter at 96 dpi | One millimeter at 300 dpi |
| --- | --- |
| ![One millimeter at 96 dpi](unitin1millimeterresolution96.png) | ![One millimeter at 300 dpi](unitin1millimeterresolution300.png) |

A physical measurement depends on the target resolution. A pixel measurement specifies the raster grid directly.

| 2 mm modules | 3 px modules |
| --- | --- |
| ![2 mm modules](unitin2millimeters.png) | ![3 px modules](unitin3pixels.png) |

## Mix units deliberately

This example requests a four-pixel module, bars 12 mm high and a left margin of 0.15 inches. The assertion checks the module width before rendering. The reader then checks the image.

For the complete example, see [Unit Class](/barcode/nodejsjava/developer-guide/barcode-generation/visual-parameters/unit-class/) or open <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/visual-parameters/unit-class.example.js" target="_blank" rel="noopener noreferrer">unit-class.example.js</a> on GitHub.

For a fixed-size label, choose a sizing mode and supply the image bounds as shown in [Customize Barcode Appearance](/barcode/nodejsjava/customize-barcodes/). Test a printout at its actual scale.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/size/barcode-size.example.js" target="_blank" rel="noopener noreferrer">barcode-size.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/appearance/printing.example.js" target="_blank" rel="noopener noreferrer">printing.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/size/xdimension.example.js" target="_blank" rel="noopener noreferrer">xdimension.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/unit/" target="_blank" rel="noopener noreferrer">Unit</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/basegenerationparameters/" target="_blank" rel="noopener noreferrer">BaseGenerationParameters</a>
