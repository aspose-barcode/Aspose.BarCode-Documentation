---
title: "Supported Barcode Types"
type: docs
ai_search_scope: "barcode_nodejsjava_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
feedback: BARCODECOM
description: "Choose an EncodeTypes member when generating a barcode and a DecodeType member when recognizing it."
url: /nodejsjava/barcode-types/
---

# Supported Barcode Types

Choose an EncodeTypes member when generating a barcode and a DecodeType member when recognizing it.

The two enumerations are in different namespaces. For Code 128, the identifiers are `asposebarcode.generation.EncodeTypes.CODE_128` and `asposebarcode.recognition.DecodeType.CODE_128`. Always choose the value from the enumeration required by the operation.

## Members shared by both enumerations

| Family | Member names |
| --- | --- |
| Retail and publication identifiers | `EAN_13`, `EAN_14`, `EAN_8`, `ISBN`, `ISMN`, `ISSN`, `UPCA`, `UPCE` |
| Code 39, Code 93 and Code 128 | `CODE_128`, `CODE_39`, `CODE_39_FULL_ASCII`, `CODE_93` |
| Two of five and ITF | `DATA_LOGIC_2_OF_5`, `IATA_2_OF_5`, `INTERLEAVED_2_OF_5`, `ITF_14`, `ITF_6`, `MATRIX_2_OF_5`, `STANDARD_2_OF_5` |
| Other linear and specialized formats | `CODABAR`, `CODE_11`, `CODE_32`, `MSI`, `OPC`, `PATCH_CODE`, `PHARMACODE`, `PZN`, `SCC_14`, `SSCC_18`, `VIN` |
| Matrix symbols | `AZTEC`, `DATA_MATRIX`, `DOT_CODE`, `HAN_XIN`, `MAXI_CODE`, `MICRO_QR`, `QR`, `RECT_MICRO_QR` |
| Stacked symbols and PDF417 | `CODABLOCK_F`, `CODE_16_K`, `MACRO_PDF_417`, `MICRO_PDF_417`, `PDF_417` |
| Postal and routing labels | `AUSTRALIAN_POSTE_PARCEL`, `AUSTRALIA_POST`, `DEUTSCHE_POST_IDENTCODE`, `DEUTSCHE_POST_LEITCODE`, `DUTCH_KIX`, `ITALIAN_POST_25`, `JAPAN_POST`, `MAILMARK`, `ONE_CODE`, `PLANET`, `POSTNET`, `RM_4_SCC`, `SWISS_POST_PARCEL` |
| GS1 DataBar | `DATABAR_EXPANDED`, `DATABAR_EXPANDED_STACKED`, `DATABAR_LIMITED`, `DATABAR_OMNI_DIRECTIONAL`, `DATABAR_STACKED`, `DATABAR_STACKED_OMNI_DIRECTIONAL`, `DATABAR_TRUNCATED` |
| Other GS1 types | `GS_1_AZTEC`, `GS_1_CODE_128`, `GS_1_COMPOSITE_BAR`, `GS_1_DATA_MATRIX`, `GS_1_DOT_CODE`, `GS_1_HAN_XIN`, `GS_1_MICRO_PDF_417`, `GS_1_QR` |
| HIBC LIC | `HIBCQRLIC`, `HIBC_AZTEC_LIC`, `HIBC_CODE_128_LIC`, `HIBC_CODE_39_LIC`, `HIBC_DATA_MATRIX_LIC` |
| HIBC PAS | `HIBCQRPAS`, `HIBC_AZTEC_PAS`, `HIBC_CODE_128_PAS`, `HIBC_CODE_39_PAS`, `HIBC_DATA_MATRIX_PAS` |

## Names specific to one enumeration

| Enumeration | Additional members |
| --- | --- |
| `EncodeTypes` | `GS_1_CODABLOCK_F`, `SINGAPORE_POST`, `UPCA_GS_1_CODE_128_COUPON`, `UPCA_GS_1_DATABAR_COUPON` |
| `DecodeType` | `COMPACT_PDF_417`, `MICR_E_13_B`, `SUPPLEMENT` |

These differences refer to the **constant names**. For example, to create Compact PDF417, select `EncodeTypes.PDF_417` and call `getPdf417().setTruncate(true)`. Recognition provides `DecodeType.COMPACT_PDF_417`.

For a mixed image, pass an array of decode types or select a group such as `DecodeType.TYPES_1D`, `DecodeType.TYPES_2D`, `DecodeType.POSTAL_TYPES`, `DecodeType.MOST_COMMON_TYPES` or `DecodeType.ALL_SUPPORTED_TYPES`.

## Choose the right payload model

GS1 barcodes use Application Identifiers to describe data fields. HIBC LIC and PAS have industry-specific structures. A Swiss QR payment uses a QR carrier with a structured payment payload. See [Barcode Settings by Symbology](/barcode/nodejsjava/barcode-type-specifics/) for layout options and [Complex Barcodes](/barcode/nodejsjava/developer-guide/complex-barcode/) for structured data.

**Source on GitHub**  
<a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/recognition/choose-symbology/work-with-symbology-types.example.js" target="_blank" rel="noopener noreferrer">work-with-symbology-types.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/barcode-generation/overview/generate-gs1-128.example.js" target="_blank" rel="noopener noreferrer">generate-gs1-128.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/supported-types/hibc.example.js" target="_blank" rel="noopener noreferrer">hibc.example.js</a> · <a href="https://github.com/aspose-barcode/Aspose.BarCode-for-Node.js/blob/master/examples/complex/supported-types/swiss-qr.example.js" target="_blank" rel="noopener noreferrer">swiss-qr.example.js</a>
