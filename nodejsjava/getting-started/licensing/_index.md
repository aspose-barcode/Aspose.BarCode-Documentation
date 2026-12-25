---
title: "Licensing"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
url: /nodejsjava/licensing/
description: "Apply a product license before creating a barcode reader or generator in each Node.js process."
---

# Licensing

Apply a product license before creating a barcode reader or generator in each Node.js process.

## Evaluation mode

Without a license, generated images can include an evaluation watermark. Standard Code 39 returns its full text. For other symbologies, part of the recognized text may be masked. This can prevent a structured payload from being parsed even if the reader identifies the correct symbol.

The example suite checks the complete standard Code 39 value in evaluation mode. For other types, the shared recognition helper checks the detected type and a nonempty value. With a license, it compares the full value whenever the test supplies one.

## Set the license path

Keep the signed license file unchanged and outside version control. The examples read its absolute path from `ASPOSE_BARCODE_NODEJS_LICENSE`. In PowerShell, set the variable in the session where you start Node.js.

```powershell
$env:ASPOSE_BARCODE_NODEJS_LICENSE = 'C:\licenses\Aspose.BarCode.lic'
npm test
```

In Bash, you can set it for a single command.

```bash
ASPOSE_BARCODE_NODEJS_LICENSE=/path/to/Aspose.BarCode.lic npm test
```

In your own application, pass the file path to `new asposebarcode.License().setLicense(licensePath)`. The [license example](/barcode/nodejsjava/developer-guide/quick-start/install-license/) shows the import and initialization code. If an environment variable is set but the file is invalid, fix the path or file before continuing.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/common/license.js" target="_blank" rel="noopener noreferrer">license.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/license/" target="_blank" rel="noopener noreferrer">License</a>

To evaluate the full functionality, request a <a href="https://purchase.aspose.com/temporary-license/" target="_blank" rel="noopener noreferrer">temporary license</a>.
