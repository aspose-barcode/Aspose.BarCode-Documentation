---
title: Installation
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 30
url: /nodejsjava/installation/
---

### **Platform and Compatibility**

**Aspose.BarCode for Node.js via Java** runs on platforms supported by both the Java runtime and the native Node.js bridge. Install matching architectures of Node.js and the JDK.

### **System Requirements**

- **Node.js**: Version 18 or higher
- **Java**: JDK 1.8 or higher

It supports various JDK distributions, including but not limited to:
- **Oracle JDK**
- **BellSoft Liberica JDK**
- **Amazon Corretto**
- **OpenJDK**
- **Other compatible distributions**

### **Installation Options**

You can install the product in two main ways:

#### **1. Install via npm**
The recommended way is to install the package from npm:  
<a href="https://www.npmjs.com/package/aspose.barcode" target="_blank">Aspose.BarCode for Node.js on npm</a>

```bash
npm install aspose.barcode
```
or specific version
```bash
npm install aspose.barcode@26.11.0
```
The library will be installed to `node_modules`. To run the published examples, use Node.js 22 or later and follow the [Developer Guide Quick Start](/barcode/nodejsjava/developer-guide/quick-start/).
#### **2. Manual ZIP Installation**

If you do not want to use npm to install the package, you can download Aspose.BarCode for Node.js via Java as a ZIP archive from the  
<a href="https://releases.aspose.com/barcode/nodejs/" target="_blank">official Aspose website</a>.

1. **Download** the ZIP file and extract its contents.
This archive contains:

``doc`` — API documentation
``license`` — End User License Agreement and third-party licenses
``libs`` — Java JAR file and supporting files
``examples`` — code examples
``readme.txt`` — general instructions

2. **Copy the extracted folder** (for example, `libs` or `barcode-lib`) into your project directory.  
   You can rename it if you wish (for example, to `barcode-lib`).

   **Example project structure:**
<pre> 
    your-project/
    ├── barcode-lib/
    │ ├── index.js
    │ └── lib/
    │ ├── AsposeBarcode.js
    │ ├── ...other .js files
    │ └── aspose-barcode-nodejs-25.5.jar
    ├── node_modules/
    ├── package.json
    ├── index.js
    └── ...
</pre>
3. **Add the required dependency** to your project's `package.json` if it is not already there:
```json
"dependencies": {
  "java": "^0.12.1"
}
```
Then run:
```bash
npm install
```
4. Use the library in your code:

```javascript
const { AsposeBarcode } = require('./barcode-lib');
const { BarcodeGenerator, EncodeTypes, BarCodeImageFormat, BarCodeReader, License } = AsposeBarcode;
const license = new License();
license.setLicense('Aspose.BarCode.NodeJsviaJava.lic');
const generator = new BarcodeGenerator(EncodeTypes.CODE_11, "12345678");
const base64Image = generator.generateBarCodeImage(BarCodeImageFormat.PNG);
const reader = new BarCodeReader(base64Image);
const resultsArray = reader.readBarCodes();
const barCodeResult = resultsArray[0];
console.log("codeText", barCodeResult.getCodeText());
console.log("codeType", barCodeResult.getCodeTypeName());
process.exit(0);
```










