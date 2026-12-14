---
title: "Australian Post Parameters"
description: "Choose the customer information interpretation table for Australia Post barcodes."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: /nodejsjava/developer-guide/barcode-recognition/special-parameters/australian-post-parameters/
---

# Australian Post Parameters

Choose the customer information interpretation table for Australia Post barcodes.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/special-parameters/australian-post-parameters.example.js" target="_blank" rel="noopener noreferrer">australian-post-parameters.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/recognition/special-parameters/australian-post-parameters.example.js
```

## Read Australia Post customer information

Use `C_TABLE` for alphanumeric data encoded with the C table and `N_TABLE` for numeric data encoded with the N table. Choose `OTHER` when the customer area uses raw bar-state data.

```javascript
const cases = [
    ['australian-post-ctable.png', CustomerInformationInterpretingType.C_TABLE, '5912345678ABCde'],
    ['australian-post-ntable.png', CustomerInformationInterpretingType.N_TABLE, '59123456781234567'],
    ['australian-post-other.png', CustomerInformationInterpretingType.OTHER, '59123456780123012301230123']
];
for (const [file, interpretation, text] of cases) {
    readOne(fixture(file, 'special-parameters'), DecodeType.AUSTRALIA_POST, text, {
        configure: reader => {
            reader.setQualitySettings(QualitySettings.getHighQuality());
            reader.getBarcodeSettings().getAustraliaPost().setCustomerInformationInterpretingType(interpretation);
        }
    });
}
```
