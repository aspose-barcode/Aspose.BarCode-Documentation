---
title: "Customize Text and Font"
description: "Control the position, font size, alignment, color, and spacing of the human-readable code text."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
url: /nodejsjava/developer-guide/barcode-generation/visual-parameters/customize-text-font/
---

# Customize Text and Font

Control the position, font size, alignment, color, and spacing of the human-readable code text.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/visual-parameters/customize-text-font.example.js" target="_blank" rel="noopener noreferrer">customize-text-font.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/visual-parameters/customize-text-font.example.js
```

## Style the human-readable code text

Use `getCodeTextParameters()` to configure the printed representation of the payload. Select `FontMode.MANUAL` to set an explicit font size.

```javascript
const generator = new BarcodeGenerator(EncodeTypes.CODE_39, 'TEXT-39');
const codeText = generator.getParameters().getBarcode().getCodeTextParameters();
codeText.setLocation(CodeLocation.ABOVE);
codeText.setFontMode(FontMode.MANUAL);
codeText.getFont().getSize().setPoint(12);
codeText.setAlignment(TextAlignment.CENTER);
codeText.setColor('#334A65');
codeText.getSpace().setPixels(6);
readOne(save(generator, 'text-font', 'text-above.png'), DecodeType.CODE_39, 'TEXT-39');
```

## Hide the printed payload

Use `CodeLocation.NONE` to hide human-readable text while keeping the encoded data in the symbol.

```javascript
const image = generate(EncodeTypes.CODE_39, 'TEXT-39', parameters => {
    parameters.getBarcode().getCodeTextParameters().setLocation(CodeLocation.NONE);
});
readOne(image, DecodeType.CODE_39, 'TEXT-39');
```
