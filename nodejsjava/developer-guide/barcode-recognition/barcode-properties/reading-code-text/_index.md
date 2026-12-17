---
title: "Reading Code Text"
description: "Read the decoded text and compare it to the original payload bytes."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 30
url: /nodejsjava/developer-guide/barcode-recognition/barcode-properties/reading-code-text/
---

# Reading Code Text

Read the decoded text and compare it to the original payload bytes.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/barcode-properties/reading-code-text.example.js" target="_blank" rel="noopener noreferrer">reading-code-text.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/barcode-properties/reading-code-text.example.js
```

## Read text and bytes from a barcode

Use `getCodeText()` for a textual payload. Use `getCodeBytes()` when byte-level information matters, such as for binary data or GS1 separators.

```javascript
const result = readOne(fixture('code39.png'), DecodeType.CODE_39, 'QUICK-START-39');
const text = result.getCodeText();
const bytes = Buffer.from(result.getCodeBytes());
assert.equal(text, 'QUICK-START-39');
assert.deepEqual(bytes, Buffer.from(text, 'ascii'));
```

## Read a GS1 element string

Read the GS1 symbol with a GS1 decode type to get its structured representation. Evaluation mode can mask part of the text from symbols such as GS1-128.

```javascript
const expected = '(01)09506000134352(10)LOT123(21)SERIAL7';
for (const [file, type] of [['gs1-128.png', DecodeType.GS_1_CODE_128], ['gs1-datamatrix.png', DecodeType.GS_1_DATA_MATRIX]]) {
    readOne(fixture(file), type, expected);
}
```
