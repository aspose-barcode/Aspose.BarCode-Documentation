---
title: "Barcode Input Sources"
description: "Provide encoded image data as a file path, a Node.js Buffer, or Base64."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 30
url: /nodejsjava/developer-guide/barcode-recognition/input-sources/
---

# Barcode Input Sources

Provide encoded image data as a file path, a Node.js Buffer, or Base64.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/input-sources/input-sources.example.js" target="_blank" rel="noopener noreferrer">input-sources.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/input-sources/input-sources.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const { createReadStream, readFileSync } = require('node:fs');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { DecodeType } = asposebarcode.recognition;
```

## Read from a path, Buffer, or Base64 string

A file path is convenient for local images. A `Buffer` avoids a temporary file when the image already lives in memory. A Base64 string can be passed directly after removing any data URL prefix.

```javascript
test("Read from a path, Buffer, or Base64 string", () => {
    const path = fixture('code39.png');
    const bytes = readFileSync(path);
    for (const input of [path, bytes, bytes.toString('base64')]) {
        readOne(input, DecodeType.CODE_39, 'QUICK-START-39');
    }
});
```

## Read from a Node.js stream

Collect the encoded image bytes into a `Buffer` before passing them to `BarCodeReader`.

```javascript
test("Read from a Node.js stream", async () => {
    const chunks = [];
    for await (const chunk of createReadStream(fixture('code39.png'))) {
        chunks.push(chunk);
    }
    readOne(Buffer.concat(chunks), DecodeType.CODE_39, 'QUICK-START-39');
});
```
