---
title: "Royal Mail Mailmark Barcodes"
description: "Generate the Royal Mail Mailmark 4-state and Data Matrix variants and recover their mailing fields."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 70
url: /nodejsjava/developer-guide/complex-barcode/supported_types/royal_mail_mailmark/
---

# Royal Mail Mailmark Barcodes

Generate the Royal Mail Mailmark 4-state and Data Matrix variants and recover their mailing fields.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/supported-types/royal-mail-mailmark.example.js" target="_blank" rel="noopener noreferrer">royal-mail-mailmark.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/complex/supported-types/royal-mail-mailmark.example.js
```

## Generate and decode Mailmark 4-state

Fill the format, supply chain ID, item ID, and delivery point text. The test saves the generated symbol and verifies recognition from the reference fixture in evaluation mode, so the reference scan is independent of the evaluation watermark.

```javascript
const codetext = new MailmarkCodetext();
codetext.setFormat(1);
codetext.setVersionID(1);
codetext.setClass_('1');
codetext.setSupplychainID(99);
codetext.setItemID(12345678);
codetext.setDestinationPostCodePlusDPS('XY11     ');
const generator = new ComplexBarcodeGenerator(codetext);
const file = save(generator, 'mailmark', 'mailmark-4-state.png');
assert.ok(pngSize(file).width > 0);
const input = licensed ? file : fixture('mailmark-4-state.png', 'complex');
const result = readOne(input, DecodeType.MAILMARK, undefined, {
    configure: reader => reader.setQualitySettings(QualitySettings.getHighQuality())
});
const payload = licensed ? result.getCodeText() : codetext.getConstructedCodetext();
const decoded = ComplexCodetextReader.tryDecodeMailmark(payload);
assert.equal(Number(decoded.getItemID()), 12345678);
```

## Generate and decode Mailmark 2D

Mailmark 2D uses a Data Matrix carrier. For evaluation-mode parser checks, remove the Data Matrix compaction marker from the constructed codetext before decoding. The scanner already removes that marker from recognized text.

```javascript
const codetext = new Mailmark2DCodetext();
codetext.setUPUCountryID('JGB ');
codetext.setInformationTypeID('0');
codetext.setVersionID('1');
codetext.setClass_('1');
codetext.setSupplyChainID(1234567);
codetext.setItemID(12345678);
codetext.setDestinationPostCodeAndDPS('XY11     ');
codetext.setRTSFlag('0');
codetext.setReturnToSenderPostCode('B1 1AA');
codetext.setCustomerContent('ABC123');
codetext.setDataMatrixType(Mailmark2DType.TYPE_7);
const result = readOne(png(new ComplexBarcodeGenerator(codetext)), DecodeType.DATA_MATRIX);
const text = licensed ? result.getCodeText() : codetext.getConstructedCodetext().replace(/^\c40:/, '');
const decoded = ComplexCodetextReader.tryDecodeMailmark2D(text);
assert.ok(decoded);
assert.equal(decoded.getCustomerContent().trim(), 'ABC123');
```
