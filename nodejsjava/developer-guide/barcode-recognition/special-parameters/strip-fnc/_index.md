---
title: "Strip FNC"
description: "Compare Code 128 text with and without FNC characters and inspect formatted GS1 output."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
url: /nodejsjava/developer-guide/barcode-recognition/special-parameters/strip-fnc/
---

# Strip FNC

Compare Code 128 text with and without FNC characters and inspect formatted GS1 output.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/strip-fnc.example.js" target="_blank" rel="noopener noreferrer">strip-fnc.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/recognition/special-parameters/strip-fnc.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, readOne } = require('./examples/common/helpers');

const { BarCodeReader, DecodeType } = asposebarcode.recognition;
```

## Compare FNC1 output when reading GS1-128 as Code 128

The sample contains a GS1-128 symbol. Request Code 128 to see the function character representation in the decoded text. By default, `getStripFNC()` returns `false`. In this sample the text begins with `<FNC1>01`. Call `reader.getBarcodeSettings().setStripFNC(true)` before reading to remove the marker. The text then begins with `01`.

```javascript
test("Compare FNC1 output when reading GS1-128 as Code 128", () => {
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
});
```

Request the GS1 decode type for Application Identifier formatting. When your application needs function characters, check the recognized symbology and inspect the returned text or bytes with the desired recognition settings.
