---
title: "Customize Barcode Appearance"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 80
description: "Control the space occupied by a barcode, its quiet zones, rotation and border."
url: /nodejsjava/customize-barcodes/
---

# Customize Barcode Appearance

Control the space occupied by a barcode, its quiet zones, rotation and border.

The image width and height describe the whole label. The X-dimension, bar height and surrounding space determine how much of the label the symbol occupies. Set the print resolution before assigning physical units.

![Parts of a barcode label and the space around the symbol](barcode_view_scheme.png)

## Choose a sizing mode

| Mode | When to use it |
| --- | --- |
| `AutoSizeMode.NONE` | Let the symbol and its layout determine the image dimensions. |
| `AutoSizeMode.NEAREST` | Fit a symbol to specified bounds while keeping modules aligned with the pixel grid. |
| `AutoSizeMode.INTERPOLATION` | Scale the rendered image to the requested dimensions. Check the resulting edges with the target reader. |

| Automatic dimensions | Nearest fit | Interpolated fit |
| --- | --- | --- |
| ![Automatic dimensions](autosizemodenone.png) | ![Nearest fit](autosizemodenearest.png) | ![Interpolated fit](autosizemodeinterpolation.png) |

The first test controls the module width and bar height of Code 39. The second uses a fixed 600 × 150 pixel canvas. If a longer value no longer fits, increase the available width or reconsider the module size. Keep sufficient blank space to the left and right.

For the complete example, see [Customize Barcode Size](/barcode/nodejsjava/developer-guide/barcode-generation/visual-parameters/barcode-size/) or open <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/size/barcode-size.example.js" target="_blank" rel="noopener noreferrer">barcode-size.example.js</a> on GitHub.

## Adjust the surrounding layout

Use `getBarcode().getPadding()` to set the margins. Padding is part of the rendered image. Reserve the quiet zones required by the symbology even if the label already has a decorative border.

| Padding in pixels | Padding in millimeters |
| --- | --- |
| ![Padding in pixels](padding10pixels.png) | ![Padding in millimeters](padding10millimeters.png) |

Set the rotation angle through `setRotationAngle()` on the image parameters. A diagonal symbol can require space in both axes. Recheck the final size after rotation.

| 45 degrees | 90 degrees |
| --- | --- |
| ![45 degrees](rotationangle+45.png) | ![90 degrees](rotationangle+90.png) |

Use negative angles to rotate in the opposite direction.

| −45 degrees | −90 degrees | 180 degrees |
| --- | --- | --- |
| ![−45 degrees](rotationangle-45.png) | ![−90 degrees](rotationangle-90.png) | ![180 degrees](rotationangle180.png) |

The image border and the bearer bars of an ITF-14 symbol serve different purposes. Change them independently. For measured ink spread on the target printer, use `getBarWidthReduction().setPixels()` to specify the reduction.

| Solid border | Dashed border | Dotted border |
| --- | --- | --- |
| ![Solid border](bordersolid.png) | ![Dashed border](borderdash.png) | ![Dotted border](borderdot.png) |

## Compensate for ink spread

Compare the original symbol with a reduced version at the same print resolution. Excessive reduction can break narrow bars or leave gaps in a matrix. Print and scan a test sheet before choosing a value.

| Code 128 without reduction | Code 128 with a 3 px reduction |
| --- | --- |
| ![Code 128 without reduction](code128barwidthreduction0.png) | ![Code 128 with a 3 px reduction](code128barwidthreduction3.png) |

| Data Matrix without reduction | Data Matrix with a 4 px reduction |
| --- | --- |
| ![Data Matrix without reduction](datamatrixbarwidthreduction0.png) | ![Data Matrix with a 4 px reduction](datamatrixbarwidthreduction4.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/visual-parameters/image-and-layout-parameters.example.js" target="_blank" rel="noopener noreferrer">image-and-layout-parameters.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/visual-parameters/rotation.example.js" target="_blank" rel="noopener noreferrer">rotation.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/visual-parameters/borders.example.js" target="_blank" rel="noopener noreferrer">borders.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/size/xdimension.example.js" target="_blank" rel="noopener noreferrer">xdimension.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/basegenerationparameters/" target="_blank" rel="noopener noreferrer">BaseGenerationParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodeparameters/" target="_blank" rel="noopener noreferrer">BarcodeParameters</a>
