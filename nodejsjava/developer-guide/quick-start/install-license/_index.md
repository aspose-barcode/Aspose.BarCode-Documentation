---
title: "Apply a License"
description: "Apply a license before generating or recognizing barcodes in a Node.js process."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /nodejsjava/developer-guide/quick-start/install-license/
---

# Apply a License

Apply a license before generating or recognizing barcodes in a Node.js process.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/common/license.js" target="_blank" rel="noopener noreferrer">license.js</a>

## Load a license once

Set an environment variable to the absolute path of your license file. Call `setLicense()` before creating a reader or generator.

```javascript
const { asposebarcode } = require('aspose.barcode');
const licensePath = process.env.ASPOSE_BARCODE_NODEJS_LICENSE;
if (licensePath) {
    new asposebarcode.License().setLicense(licensePath);
}
```

The example project calls `applyLicense()` when Node.js first loads `examples/common/helpers.js` in each process. Set `ASPOSE_BARCODE_NODEJS_LICENSE` before starting the tests. The standalone script above calls `setLicense()` directly. In evaluation mode, generated images can carry a watermark and recognition can mask part of the text for types other than standard Code 39. See <a href="https://docs.aspose.com/barcode/nodejsjava/licensing/" target="_blank" rel="noopener noreferrer">Licensing</a> for evaluation details and <a href="https://purchase.aspose.com/temporary-license/" target="_blank" rel="noopener noreferrer">Temporary license</a> for evaluation without those restrictions.
