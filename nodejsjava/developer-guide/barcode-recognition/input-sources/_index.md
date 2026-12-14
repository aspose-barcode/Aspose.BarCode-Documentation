---
title: "Different Input Sources"
description: "Provide encoded image data as a file path, a Node.js Buffer, or Base64."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 30
url: /nodejsjava/developer-guide/barcode-recognition/input-sources/
---

# Different Input Sources

Provide encoded image data as a file path, a Node.js Buffer, or Base64.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/input-sources/input-sources.example.js" target="_blank" rel="noopener noreferrer">input-sources.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/input-sources/input-sources.example.js
```

## Read from a path, Buffer, or Base64 string

A file path is convenient for local images. A `Buffer` avoids a temporary file when the image already lives in memory. A Base64 string can be passed directly after removing any data URL prefix.

```javascript
const path = fixture('code39.png');
const bytes = readFileSync(path);
for (const input of [path, bytes, bytes.toString('base64')]) {
    readOne(input, DecodeType.CODE_39, 'QUICK-START-39');
}
```

## Read from a Node.js stream

Collect the encoded image bytes into a `Buffer` before passing them to `BarCodeReader`.

```javascript
const chunks = [];
for await (const chunk of createReadStream(fixture('code39.png'))) {
    chunks.push(chunk);
}
readOne(Buffer.concat(chunks), DecodeType.CODE_39, 'QUICK-START-39');
```
