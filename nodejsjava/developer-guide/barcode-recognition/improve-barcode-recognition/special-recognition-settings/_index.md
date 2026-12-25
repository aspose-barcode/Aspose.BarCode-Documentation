---
title: "Read Damaged, Blurred and Inverted Barcodes"
type: docs
description: "Select a recognition setting based on the image defect and check the result on a known sample."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: /nodejsjava/read-damaged-barcodes/
---

# Read Damaged, Blurred and Inverted Barcodes

Select a recognition setting based on the image defect and check the result on a known sample.

## Identify the defect

| Missing ink in Code 128 | Noise in Data Matrix |
| --- | --- |
| ![Missing ink in Code 128](code128_whitespots.png) | ![Noise in Data Matrix](datamatrix_noised.png) |

Start with a known barcode type and a fresh preset for each experiment. In the linked tests, `BarcodeQualityMode.LOW` describes the expected quality of a noisy input. For a blurred input, the example selects `DeconvolutionMode.SLOW`. Both settings refine the High Quality preset.

For the complete example, see [Read Damaged Barcodes](/barcode/nodejsjava/developer-guide/barcode-recognition/performance/reading-damaged-barcode/) or open <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/reading-damaged-barcode.example.js" target="_blank" rel="noopener noreferrer">reading-damaged-barcode.example.js</a> on GitHub.

The helper checks that one symbol of the requested type was found. In an application, also verify the decoded value against the expected format.

## Read light bars on a dark background

![Normal and inverted Aztec symbols](aztec_regular_inverse.png)

Call `settings.setInverseImage(InverseImageMode.ENABLED)` and pass the settings to `reader.setQualitySettings(settings)`. The linked example tests a light-on-dark QR Code.

## Check the smallest module

A downscaled image can lose entire modules. Compare the same preset across sizes. If you know the smallest module width in pixels, use the X-dimension settings shown in the linked example. A minimum larger than a real module can exclude that symbol from the search.

## Review uncertain results

When allowing potentially incorrect results, record the confidence and check the payload independently. Compare against a stricter scan of the same input. A larger result count alone is insufficient evidence of successful recovery.

## Distinguish background clutter from symbol damage

For labels surrounded by patterns or other print, try `settings.setComplexBackground(ComplexBackgroundMode.ENABLED)`. Compare the results with a crop containing just the symbol and its quiet zones. If the cropped image is also unreadable, inspect the module edges, contrast and resolution before changing additional settings.

## Distinguish noise from lost data

Scattered noise and missing bars present different problems. Compare the decoded value with a known reference. If essential bars are missing, request another image.

| Scattered pixel noise | Partially erased Code 128 |
| --- | --- |
| ![Scattered pixel noise](saltandpaper.png) | ![Partially erased Code 128](code128_wipedbars.png) |

| Noise on a PLANET symbol | Obstructions on PDF417 and QR Code |
| --- | --- |
| ![Noise on a PLANET symbol](planet_noised.png) | ![Obstructions on PDF417 and QR Code](pdf417_qr_corrupted.png) |

When a curved label or an oblique camera angle distorts the grid, try a front-facing capture on a flatter surface. For colored symbols, check the contrast after conversion to grayscale.

| Distorted Data Matrix | Micro QR viewed at an angle | Colored QR Code |
| --- | --- | --- |
| ![Distorted Data Matrix](datamatrix_waved.png) | ![Micro QR viewed at an angle](microqr_3d_distorted.png) | ![Colored QR Code](qr_color.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/reading-color-inverted.example.js" target="_blank" rel="noopener noreferrer">reading-color-inverted.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/reading-low-resolution-barcode.example.js" target="_blank" rel="noopener noreferrer">reading-low-resolution-barcode.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/deconvolution-mode.example.js" target="_blank" rel="noopener noreferrer">deconvolution-mode.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/minimal-xdimension.example.js" target="_blank" rel="noopener noreferrer">minimal-xdimension.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/allow-incorrect-barcodes.example.js" target="_blank" rel="noopener noreferrer">allow-incorrect-barcodes.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/qualitysettings/" target="_blank" rel="noopener noreferrer">QualitySettings</a>
