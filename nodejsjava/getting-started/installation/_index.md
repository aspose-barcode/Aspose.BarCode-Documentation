---
title: "Installation"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 30
url: /nodejsjava/installation/
description: "Install Aspose.BarCode for Node.js via Java in an application or run the published examples."
---

# Installation

Install Aspose.BarCode for Node.js via Java in an application or run the published examples.

## Check the runtime

The `aspose.barcode` 26.11.0 package declares Node.js 18 or later and requires a Java runtime version 11 or later. The examples repository requires **Node.js 22 or later**. The examples have been tested on Node.js 22 and 24 with JDK 21.

```bash
node --version
npm --version
java -version
```

The package uses `java-bridge` to load the JVM into the Node.js process. Install matching CPU architectures for Node.js and Java. If the bridge cannot locate Java, set `JAVA_HOME` to the Java installation directory and restart the shell. On Windows, install the Microsoft Visual C++ Redistributable required by the native bridge.

## Add the package to an application

Run this command in a project with a `package.json` file to use the same version as the examples.

```bash
npm install aspose.barcode@26.11.0
```

For the default version offered by npm, use `npm install aspose.barcode`. The package installs the bridge as a dependency. Keep the Java and JavaScript files from the same distribution together.

## Verify the installation

Save this CommonJS example as `verify.cjs` and run `node verify.cjs`. It creates a Code 39 image in memory, decodes the Base64 image to a Node.js buffer and checks the recognized text. It prints `QUICK-START-39` on success.

```javascript
const { asposebarcode } = require('aspose.barcode');
const { BarcodeGenerator, BarCodeImageFormat, EncodeTypes } = asposebarcode.generation;
const { BarCodeReader, DecodeType } = asposebarcode.recognition;

const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'QUICK-START-39');
const bytes = Buffer.from(generator.generateBarCodeImage(BarCodeImageFormat.PNG), 'base64');
const results = new BarCodeReader(bytes, null, DecodeType.CODE_39).readBarCodes();
if (results.length !== 1 || results[0].getCodeText() !== 'QUICK-START-39') {
    throw new Error('The Code 39 verification failed.');
}
console.log(results[0].getCodeText());
```

## Run the example project

Extract the examples ZIP or clone the repository. Open the directory containing `package-lock.json`. Install the locked dependencies and start the tests.

```bash
npm ci
npm test
```

`npm ci` installs the dependency versions in the lockfile. On Windows, you can run `.\scripts\install-dependencies.ps1` in PowerShell for this step. `npm test` runs the example suite. See [Run the Quick Start Examples](/barcode/nodejsjava/developer-guide/quick-start/) to run just the generation or recognition examples.

## Use a downloaded distribution

For the product ZIP, extract the entire distribution and follow the instructions shipped with that release. Its directory structure can vary by version. The product download, example project and HTML API reference are separate artifacts.

<a href="https://www.npmjs.com/package/aspose.barcode" target="_blank" rel="noopener noreferrer">npm package</a> · <a href="https://releases.aspose.com/barcode/nodejs/" target="_blank" rel="noopener noreferrer">Product downloads</a>

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/quickstart/quick-generation.example.js" target="_blank" rel="noopener noreferrer">quick-generation.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/quickstart/quick-recognition.example.js" target="_blank" rel="noopener noreferrer">quick-recognition.example.js</a>
