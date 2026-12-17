---
title: "Strip FNC"
description: "Inspect how StripFNC changes Code 128 output and compare it with formatted GS1 output."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
url: /nodejsjava/developer-guide/barcode-recognition/special-parameters/strip-fnc/
---

# Strip FNC

Inspect how StripFNC changes Code 128 output and compare it with formatted GS1 output.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/strip-fnc.example.js" target="_blank" rel="noopener noreferrer">strip-fnc.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/special-parameters/strip-fnc.example.js
```

## Compare FNC1 output when reading GS1-128 as Code 128

The sample contains a GS1-128 symbol. Request Code 128 to see the function character representation in the decoded text. When stripping is enabled, the text omits the leading FNC1 marker.

```javascript
const file = fixture('gs1-128.png');
const payloads = [false, true].map(strip => {
    const reader = new BarCodeReader(file, null, DecodeType.CODE_128);
    reader.getBarcodeSettings().setStripFNC(strip);
    const results = reader.readBarCodes();
    assert.equal(results.length, 1);
    assert.equal(results[0].getCodeType(), DecodeType.CODE_128);
    return results[0].getCodeText();
});
assert.ok(payloads[0].startsWith('<FNC1>01'));
assert.ok(payloads[1].startsWith('01'));

const gs1 = readOne(file, DecodeType.GS_1_CODE_128, '(01)09506000134352(10)LOT123(21)SERIAL7');
assert.ok(gs1.getCodeText().startsWith('(01)09506000134352'));
```

Request the GS1 decode type for Application Identifier formatting. When your application needs function characters, check the recognized symbology and inspect the returned text or bytes with the desired recognition settings.
