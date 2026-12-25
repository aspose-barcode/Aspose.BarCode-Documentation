---
title: "Generate Codabar Barcodes"
type: docs
description: "Choose start and stop symbols and enable an optional check character for a Codabar label."
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 110
url: /nodejsjava/generate-codabar/
---

# Generate Codabar Barcodes

Choose start and stop symbols and enable an optional check character for a Codabar label.

## Configure the guards

Supply the data digits to the generator and choose the guards separately through `getCodabar()`. The available symbols are A, B, C and D. Check which pair the receiving application expects.

| Start A and stop A | Start D and stop D |
| --- | --- |
| ![Start A and stop A](codabarstartastopa.png) | ![Start D and stop D](codabarstartdstopd.png) |

The following examples use matching guards at both ends to show how the outer bars change while the digits stay the same.

| B at both ends | C at both ends |
| --- | --- |
| ![B at both ends](codabarstartbstopb.png) | ![C at both ends](codabarstartcstopc.png) |

## Select a checksum

The example uses B and D for the guards. It enables the optional checksum on the barcode and selects `CodabarChecksumMode.MOD_10` on the Codabar parameters. The test reads both guards from the detected Codabar symbol and checks the beginning of the decoded text.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/symbology-generation-specifics/codabar.example.js" target="_blank" rel="noopener noreferrer">codabar.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/symbology-generation-specifics/codabar.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const assert = require('node:assert/strict');
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, CodabarChecksumMode, CodabarSymbol, EnableChecksum, EncodeTypes } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;

test("Select Codabar guards and a modulo 10 checksum", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODABAR, '123456');
    const barcode = generator.getParameters().getBarcode();
    barcode.getXDimension().setPixels(3);
    barcode.setChecksumEnabled(EnableChecksum.YES);
    const codabar = barcode.getCodabar();
    codabar.setStartSymbol(CodabarSymbol.B);
    codabar.setStopSymbol(CodabarSymbol.D);
    codabar.setChecksumMode(CodabarChecksumMode.MOD_10);
    const file = save(generator, 'codabar', 'mod10.png');
    const result = readOne(file, DecodeType.CODABAR);
    const guards = result.getExtended().getCodabar();
    assert.equal(guards.getStartSymbol(), CodabarSymbol.B);
    assert.equal(guards.getStopSymbol(), CodabarSymbol.D);
    assert.ok(result.getCodeText().startsWith('1234'));
});
```

For a modulo 16 workflow select `CodabarChecksumMode.MOD_16`. To omit the optional checksum, disable it through `setChecksumEnabled(EnableChecksum.NO)`. Confirm that both ends of the workflow agree on the check character.

| No checksum | Modulo 10 | Modulo 16 |
| --- | --- | --- |
| ![No checksum](codabarchecksumnone.png) | ![Modulo 10](codabarchecksummod10.png) | ![Modulo 16](codabarchecksummod16.png) |

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/checksum/barcode-checksum.example.js" target="_blank" rel="noopener noreferrer">barcode-checksum.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/checksum-validation.example.js" target="_blank" rel="noopener noreferrer">checksum-validation.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/codabarparameters/" target="_blank" rel="noopener noreferrer">CodabarParameters</a>
