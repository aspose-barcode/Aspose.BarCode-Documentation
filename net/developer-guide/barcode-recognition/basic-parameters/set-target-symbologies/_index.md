---
title: Set Target Barcode Types for Recognition
linktitle: Set Target Barcode Types
type: docs
feedback: BARCODECOM
description: "This Article Describes How to Set Target Barcode Types for Recognition"
keywords: "Read barcode, Read Barcode from Stream, Scan Barcode from Image, Many Barcodes in One Image, Read PDF417 Barcode, Barcode in WPF Project, Aspose.BarCode, Read Barcode C#"
ai_search_scope: "barcode_dotnet_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 20
url: /net/set-target-barcode-types/
---

{{% alert color="primary" %}}*If you need any clarifications, feel free to reach out to [Aspose Technical Support](/barcode/net/technical-support/): ask your questions at [Aspose.Barcode Forum](https://forum.aspose.com/c/barcode/13) or contact [Aspose Paid Support Helpdesk](https://helpdesk.aspose.com/).*{{% /alert %}}

## **Overview**
***Aspose.BarCode for .NET*** supports more than 60 barcode types for recognition. To minimize the time required to complete recognition and avoid attempts to recognize outdated barcodes that are still used as a legacy of some industrial systems, it is recommended to select target barcode symbologies that will be considered for recognition. However, in the case when there is no information about precise symbologies that can be presented in a source image, it is possible to assign *DecodeType.AllSupportedTypes* to the [*BarCodeReadType*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/barcodereadtype/) property so that the source image will be checked for the presence of all supported barcode types. This setting results in the increased time required to complete barcode recognition. If no types are specified, the reader uses *DecodeType.MostCommonTypes*. 

## **List Barcode Types Defined in DecodeType**
Target symbologies for barcode recognition can be specified as a list and passed to the [*BarCodeReader*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader) constructor or assigned to the [*BarCodeReadType*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/barcodereadtype/) property.  
  
The following code snippet demonstrates how to set target symbologies (*Code 39*, *Code 128*, and *RM4SCC*) using [*DecodeType*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/decodetype).
  
{{< highlight csharp>}}
using (BarCodeReader reader = new BarCodeReader($"{path}multiple_codes.png",
    DecodeType.Code39FullASCII, DecodeType.Code128, DecodeType.RM4SCC))
{
    Console.WriteLine("ReadDecodeTypeList:");
    foreach (BarCodeResult result in reader.ReadBarCodes())
        Console.WriteLine($"{result.CodeTypeName}:{result.CodeText}");
}
{{< /highlight >}}

## ***MultiDecodeType* Mode**
The other way to set target symbologies for recognition is to list the required barcode types in a constructor of class [*MultiDecodeType*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/multidecodetype) and then to pass an instance of this class to the [*BarCodeReader*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader) constructor or assign it to the [*BarCodeReadType*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/barcodereadtype/) property.  
  
The following code sample explains how to define target symbologies for barcode reading (in this case, *Code 39*, *Code 128*, and *RM4SCC*) through [*MultiDecodeType*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/multidecodetype).
  
{{< highlight csharp>}}
using (BarCodeReader reader = new BarCodeReader($"{path}multiple_codes.png"))
{
    reader.BarCodeReadType = new MultiDecodeType(DecodeType.Code39FullASCII, DecodeType.Code128, DecodeType.RM4SCC);
    Console.WriteLine("ReadMultiDecodeType:");
    foreach (BarCodeResult result in reader.ReadBarCodes())
        Console.WriteLine($"{result.CodeTypeName}:{result.CodeText}");
}
{{< /highlight >}}

## **Predefined Sets of Types**
Class [*DecodeType*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/decodetype) contains various predefined sets of symbologies for recognition, including the following ones:
-	*AllSupportedTypes* - all supported barcode types
-	*Types1D* - all supported 1D symbologies
-	*Types2D* - all supported 2D symbologies
-	*PostalTypes* - all supported postal symbologies that are mainly used by postal services
-	*MostCommonTypes* - a set of most widely used barcode standards defined according to the Aspose recommendations; used by default

 The required symbology set can be defined in the [*BarCodeReader*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader) constructor or assigned to the [*BarCodeReadType*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/barcodereadtype/) property.
  
The following code snippet illustrates how to specify target barcode types using the predefined set called *Types2D*.
  
{{< highlight csharp>}}
using (BarCodeReader reader = new BarCodeReader($"{path}multiple_codes.png", DecodeType.Types2D))
{
    Console.WriteLine("ReadTypes2D:");
    foreach (BarCodeResult result in reader.ReadBarCodes())
        Console.WriteLine($"{result.CodeTypeName}:{result.CodeText}");
}
{{< /highlight >}}

## **Return Only Requested Types**
Some barcode types share the same encoding. By default, the reader can therefore return a compatible type that was not requested. For example, a request for *UPC-A* also returns *EAN-13* barcodes, and a request for *GS1 QR Code* also returns regular *QR Code* barcodes.

To exclude such results, set the [*OnlyRequestedTypes*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodesettings/onlyrequestedtypes/) property of [*BarcodeSettings*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodesettings/) to *true*. The default value is *false*. Use this option when a barcode of another type would be an error in your workflow.

The following code snippet reads an *EAN-13* barcode while requesting only *UPC-A*.

{{< highlight csharp>}}
using (BarcodeGenerator gen = new BarcodeGenerator(EncodeTypes.EAN13, "2383823482894"))
    gen.Save($"{path}OnlyRequestedTypes.png", BarCodeImageFormat.Png);

foreach (bool onlyRequested in new[] { false, true })
{
    using (BarCodeReader reader = new BarCodeReader($"{path}OnlyRequestedTypes.png", DecodeType.UPCA))
    {
        reader.BarcodeSettings.OnlyRequestedTypes = onlyRequested;
        Console.WriteLine($"OnlyRequestedTypes: {onlyRequested}, barcodes read: {reader.ReadBarCodes().Length}");
        foreach (BarCodeResult result in reader.FoundBarCodes)
            Console.WriteLine($"{result.CodeTypeName}:{result.CodeText}");
    }
}
{{< /highlight >}}

```text
OnlyRequestedTypes: False, barcodes read: 1
EAN13:2383823482894
OnlyRequestedTypes: True, barcodes read: 0
```

The option checks the type that the reader reports, not the type used to create the barcode. For example, a *UPC-A* barcode is still returned as *EAN-13* if only *EAN-13* is requested.
