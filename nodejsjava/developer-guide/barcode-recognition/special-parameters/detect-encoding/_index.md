---
title: "Detect Encoding"
description: "Enable automatic text encoding detection or take responsibility for decoding the raw bytes."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
url: /nodejsjava/developer-guide/barcode-recognition/special-parameters/detect-encoding/
---

# Detect Encoding

Enable automatic text encoding detection or take responsibility for decoding the raw bytes.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/detect-encoding.example.js" target="_blank" rel="noopener noreferrer">detect-encoding.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/special-parameters/detect-encoding.example.js
```

## Compare text detection and raw bytes

Use `setDetectEncoding(true)` to have the reader interpret text. Pass `false` when your application applies its own encoding rules to `getCodeBytes()`.

```javascript
const text = 'Café 東京';
const image = generate(EncodeTypes.QR, text, parameters => {
    const qr = parameters.getBarcode().getQR();
    qr.setEncodeMode(QREncodeMode.ECI);
    qr.setECIEncoding(ECIEncodings.UTF8);
});
readOne(image, DecodeType.QR, text, {
    configure: reader => reader.getBarcodeSettings().setDetectEncoding(true)
});

const raw = readOne(image, DecodeType.QR, undefined, {
    configure: reader => reader.getBarcodeSettings().setDetectEncoding(false)
});
const bytes = Buffer.from(raw.getCodeBytes());
assert.ok(bytes.length > 0);
if (licensed) {
    assert.equal(bytes.toString('utf8'), text);
}
```
