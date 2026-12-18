---
title: "Format Barcode Text and Captions"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
description: "Control where the encoded value appears and add separate captions above or below a barcode."
url: /nodejsjava/set-barcode-text/
---

# Format Barcode Text and Captions

Control where the encoded value appears and add separate captions above or below a barcode.

The code text is the data supplied to the encoder. Human-readable text displays that data on the label. Captions are independent strings such as a department name or a handling instruction.

![Encoded text and caption positions on a label](barcode_text_scheme.png)

## Add two captions

Get the upper and lower caption objects from the image parameters. Set the text and visibility for each. The example reads the generated label to verify that its encoded value remains `BOX-39`.

Run <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/customize-captions.example.js" target="_blank" rel="noopener noreferrer">customize-captions.example.js</a> from the examples repository after `npm ci`.

```bash
node --test examples/generation/visual-parameters/customize-captions.example.js
```

To run this listing on its own, save it as `sample.cjs` in the repository root and run `node --test sample.cjs`.

```javascript
const { test } = require('node:test');
const { asposebarcode } = require('aspose.barcode');
const { readOne, save } = require('./examples/common/helpers');

const { BarcodeGenerator, EncodeTypes, TextAlignment } = asposebarcode.generation;
const { DecodeType } = asposebarcode.recognition;

test("Add captions above and below", () => {
    const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'BOX-39');
    const parameters = generator.getParameters();
    const caption = parameters.getCaptionAbove();
    caption.setText('Warehouse inventory');
    caption.setVisible(true);
    caption.setAlignment(TextAlignment.CENTER);
    caption.setTextColor('#234063');
    caption.getFont().getSize().setPoint(12);
    caption.getPadding().getBottom().setPixels(8);

    const below = parameters.getCaptionBelow();
    below.setText('Receiving');
    below.setVisible(true);
    readOne(save(generator, 'captions', 'two-captions.png'), DecodeType.CODE_39, 'BOX-39');
});
```

| Left alignment | Center alignment | Right alignment |
| --- | --- | --- |
| ![Left alignment](captionalignmentleft.png) | ![Center alignment](captionalignmentcenter.png) | ![Right alignment](captionalignmentright.png) |

## Move or hide the human-readable value

Obtain `getCodeTextParameters()` from the barcode parameters. Choose `CodeLocation.ABOVE`, `BELOW` or `NONE` through `setLocation()`. Hiding the visible text leaves the data encoded in the symbol.

| Text above | Text below | Text hidden |
| --- | --- | --- |
| ![Text above](codetextlocationabove.png) | ![Text below](codetextlocationbelow.png) | ![Text hidden](codetexthide.png) |

For a fixed font size, select `FontMode.MANUAL` and configure `getFont().getSize()`. Use `getSpace()` to separate text from bars and `setAlignment()` to align the line. Call `setNoWrap(true)` to keep a caption on one line. Use `setNoWrap(false)` to allow wrapping when space is limited.

| Single line | Wrapping enabled |
| --- | --- |
| ![Single line](captiontextnowrap.png) | ![Wrapping enabled](captiontextwrap.png) |

See [Customize Text and Font](/barcode/nodejsjava/developer-guide/barcode-generation/visual-parameters/customize-text-font/) for the complete text visibility test.

## Label a 2D symbol

For QR Code, Data Matrix, PDF417, Aztec, MaxiCode and DotCode, use `getCodeTextParameters().setTwoDDisplayText(label)` to display a short label instead of a long encoded string. Select a visible location. Read the symbol back to check the encoded value independently of the label.

Caption padding controls the space around the caption itself. For example, `getCaptionAbove().getPadding().getBottom().setPixels(8)` adds space below the upper caption. The barcode padding remains a separate setting.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/customize-text-font.example.js" target="_blank" rel="noopener noreferrer">customize-text-font.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/captionparameters/" target="_blank" rel="noopener noreferrer">CaptionParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/codetextparameters/" target="_blank" rel="noopener noreferrer">CodetextParameters</a>
