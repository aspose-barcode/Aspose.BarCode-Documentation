---
title: "Format Barcode Text and Captions"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 90
description: "Control where the encoded value appears and add separate captions above or below a barcode."
url: /nodejsjava/set-barcode-text/
---

# Format Barcode Text and Captions

Control where the encoded value appears and add separate captions above or below a barcode.

The code text is the data supplied to the encoder. Human-readable text displays that data on the label. Captions are independent strings such as a department name or a handling instruction.

![Encoded text and caption positions on a label](barcode_text_scheme.png)

## Add two captions

Get the upper and lower caption objects from the image parameters. Set the text and visibility for each. The example reads the generated label to verify that its encoded value remains `BOX-39`.

For the complete example, see [Customize Barcode Captions](/barcode/nodejsjava/developer-guide/barcode-generation/visual-parameters/customize-captions/) or open <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/visual-parameters/customize-captions.example.js" target="_blank" rel="noopener noreferrer">customize-captions.example.js</a> on GitHub.

| Left alignment | Center alignment | Right alignment |
| --- | --- | --- |
| ![Left alignment](captionalignmentleft.png) | ![Center alignment](captionalignmentcenter.png) | ![Right alignment](captionalignmentright.png) |

Position each caption independently. Padding changes the gap between the caption and the symbol.

| Upper caption | Lower caption |
| --- | --- |
| ![Upper caption](captionvisibleabove.png) | ![Lower caption](captionvisiblebelow.png) |

| 5 px padding | 40 px padding |
| --- | --- |
| ![5 px padding](captionpadding5pixels.png) | ![40 px padding](captionpadding40pixels.png) |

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

The alignment applies to the visible text within the available width. Text spacing changes the distance from the bars.

| Left | Center | Right |
| --- | --- | --- |
| ![Left](codetextaligmentleft.png) | ![Center](codetextaligmentcenter.png) | ![Right](codetextaligmentright.png) |

| 5 px spacing | 40 px spacing |
| --- | --- |
| ![5 px spacing](codetextspace5pixels.png) | ![40 px spacing](codetextspace40pixels.png) |

For a long value, check that the chosen font and wrapping policy keep all characters visible.

| Automatic font sizing | Manual font sizing |
| --- | --- |
| ![Automatic font sizing](codetextfontmodeauto.png) | ![Manual font sizing](codetextfontmodemanual.png) |

| Single line | Wrapped text |
| --- | --- |
| ![Single line](codetextlongtextnowrap.png) | ![Wrapped text](codetextlongtextwrap.png) |

## Label a 2D symbol

For QR Code, Data Matrix, PDF417, Aztec, MaxiCode and DotCode, use `getCodeTextParameters().setTwoDDisplayText(label)` to display a short label instead of a long encoded string. Select a visible location. Read the symbol back to check the encoded value independently of the label.

![PDF417 with a separate display label](codetexttwoddisplaytext.png)

Caption padding controls the space around the caption itself. For example, `getCaptionAbove().getPadding().getBottom().setPixels(8)` adds space below the upper caption. The barcode padding remains a separate setting.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/visual-parameters/customize-text-font.example.js" target="_blank" rel="noopener noreferrer">customize-text-font.example.js</a>

**API reference**  
<a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/captionparameters/" target="_blank" rel="noopener noreferrer">CaptionParameters</a> · <a href="https://reference.aspose.com/barcode/nodejs/aspose.barcode/codetextparameters/" target="_blank" rel="noopener noreferrer">CodetextParameters</a>
