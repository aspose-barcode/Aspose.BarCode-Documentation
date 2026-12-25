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

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/supported-types/royal-mail-mailmark.example.js" target="_blank" rel="noopener noreferrer">royal-mail-mailmark.example.js</a>

After running `npm ci` in the repository root, run the example with the following command.

```bash
node --test examples/complex/supported-types/royal-mail-mailmark.example.js
```

To run the code below, save the JavaScript blocks in order in a single `sample.cjs` file in the repository root. Run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { fixture, licensed, png, pngSize, readOne, save } = require('./examples/common/helpers');

const { DecodeType, QualitySettings } = asposebarcode.recognition;
const {
    ComplexBarcodeGenerator,
    ComplexCodetextReader,
    Mailmark2DCodetext,
    Mailmark2DType,
    MailmarkCodetext
} = asposebarcode.complexBarcode;
```

## Generate and decode Mailmark 4-state

Fill the format, supply chain ID, item ID, and delivery point text. The test saves the generated symbol and verifies recognition from the reference fixture in evaluation mode, so the reference scan is independent of the evaluation watermark.

```javascript
test("Generate and decode Mailmark 4-state", () => {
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
});
```

## Generate and decode Mailmark 2D

Mailmark 2D uses a Data Matrix carrier. For evaluation-mode parser checks, remove the Data Matrix compaction marker from the constructed code text before decoding. The scanner already removes that marker from recognized text.

```javascript
test("Generate and decode Mailmark 2D", () => {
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
    const text = licensed ? result.getCodeText() : codetext.getConstructedCodetext().replace(/^\\c40:/, '');
    const decoded = ComplexCodetextReader.tryDecodeMailmark2D(text);
    assert.ok(decoded);
    assert.equal(decoded.getCustomerContent().trim(), 'ABC123');
});
```

With a license, both tests decode text read from the generated images. Without a license, each parser receives the original payload after any required preparation.
