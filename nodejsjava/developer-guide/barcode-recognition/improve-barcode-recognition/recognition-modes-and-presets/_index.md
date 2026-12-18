---
title: "Choose a Recognition Preset"
type: docs
description: "Compare four QualitySettings presets on the same clean and low-contrast Code 39 images."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/barcode-reading-presets/
---

# Choose a Recognition Preset

Compare four QualitySettings presets on the same clean and low-contrast Code 39 images.

## Select a starting point

| Factory method | Suggested starting point |
| --- | --- |
| `QualitySettings.getHighPerformance()` | Clean images where latency matters. |
| `QualitySettings.getNormalQuality()` | A baseline for everyday input. |
| `QualitySettings.getHighQuality()` | Images where the baseline misses symbols. |
| `QualitySettings.getMaxQuality()` | Difficult samples for which additional processing time is acceptable. |

![Examples of differences in barcode image quality](barcodes_different_quality.png)

## Measure the same operation

Each preset is applied to both files. The test measures only `readBarCodes()` and checks the type and text of all eight results. The test runner prints the file name, preset, number of detections and elapsed time.

For the complete example, see [Recognition Presets](/barcode/nodejsjava/developer-guide/barcode-recognition/performance/recognition-presets/) or open <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/recognition-presets.example.js" target="_blank" rel="noopener noreferrer">recognition-presets.example.js</a> on GitHub.

A single measurement includes warm-up effects. For a production comparison, repeat the measurements on representative images after warm-up. Compare correct reads, false positives and latency. If the presets behave alike on clean labels, include difficult labels before choosing a default.

## Tune one setting at a time

Start from a fresh preset. For example, adjust `setBarcodeQuality()` when the printed symbol is degraded or `setDeconvolution()` when the image is blurred. Apply the resulting settings to the reader before scanning.

## Choose representative samples

Time single-symbol and multi-symbol images separately. A fast result on a clean label tells you little about a full page containing many symbols. Check the count and payloads on every run.

| Single Code 128 | Many Code 128 symbols |
| --- | --- |
| ![Single Code 128](code128_hq.png) | ![Many Code 128 symbols](many_code128.png) |

Vary one condition at a time. Small modules and reversed foreground and background colors can require different settings.

| Two module sizes | Normal and inverted Aztec symbols |
| --- | --- |
| ![Two module sizes](code128_big_and_small.png) | ![Normal and inverted Aztec symbols](aztec_regular_inverse.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/quality-mode.example.js" target="_blank" rel="noopener noreferrer">quality-mode.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/high-performance-mode.example.js" target="_blank" rel="noopener noreferrer">high-performance-mode.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/quality-settings/quality-settings.example.js" target="_blank" rel="noopener noreferrer">quality-settings.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/qualitysettings/" target="_blank" rel="noopener noreferrer">QualitySettings</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/barcodereader/" target="_blank" rel="noopener noreferrer">BarCodeReader</a>
