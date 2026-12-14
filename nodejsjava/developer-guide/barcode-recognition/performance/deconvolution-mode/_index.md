---
title: "Deconvolution Mode"
description: "Choose the amount of deconvolution used for blur recovery."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
url: /nodejsjava/developer-guide/barcode-recognition/performance/deconvolution-mode/
---

# Deconvolution Mode

Choose the amount of deconvolution used for blur recovery.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/performance/deconvolution-mode.example.js" target="_blank" rel="noopener noreferrer">deconvolution-mode.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/performance/deconvolution-mode.example.js
```

## Apply slow deconvolution to a blurred QR

Start with a quality preset, then adjust `setDeconvolution()` for the blur in your inputs. Compare `FAST`, `NORMAL`, and `SLOW` on representative images before adopting the more expensive setting.

```javascript
const quality = QualitySettings.getHighQuality();
quality.setDeconvolution(DeconvolutionMode.SLOW);
readOne(fixture('qr-blurred-mild.png', 'performance'), DecodeType.QR, undefined, {
    configure: reader => reader.setQualitySettings(quality)
});
```
