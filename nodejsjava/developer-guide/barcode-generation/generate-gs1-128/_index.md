---
title: "Generate GS1-128 Barcodes"
description: "Generate GS1-128 from Application Identifier data and preserve the structure of the GS1 element string."
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: /nodejsjava/developer-guide/barcode-generation/generate-gs1-128/
---

# Generate GS1-128 Barcodes

Generate GS1-128 from Application Identifier data and preserve the structure of the GS1 element string.

Complete example. <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/generation/overview/generate-gs1-128.example.js" target="_blank" rel="noopener noreferrer">generate-gs1-128.example.js</a>

Run the linked file with the Node.js test runner from the examples repository. Its imports and shared helpers are used in the snippets below.

```bash
node --test examples/generation/overview/generate-gs1-128.example.js
```

## Encode fixed- and variable-length GS1 fields

Supply the Application Identifiers in parentheses. In this example, `01` identifies a GTIN, `10` a lot, and `21` a serial number. The generator adds the FNC1 separators required by the field lengths.

```javascript
const text = '(01)09506000134352(10)LOT123(21)SERIAL7';
const generator = new BarcodeGenerator(EncodeTypes.GS_1_CODE_128, text);
generator.getParameters().getBarcode().getGs1().setValidationLevel(GS1ValidationLevel.CONTENT);
const file = save(generator, 'gs1-128', 'shipping-label.png');
readOne(file, DecodeType.GS_1_CODE_128, text);
```

Keep identifiers as strings so leading zeros survive. For a printed label, check the available width with a representative payload and verify the physical module size before printing.
