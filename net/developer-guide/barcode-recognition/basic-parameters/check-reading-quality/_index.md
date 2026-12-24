---
title: Check Barcode Recognition Quality
linktitle: Check Recognition Quality
type: docs
description: "This article describes how to verify barcode recognition quality"
keywords: "Read Barcode, Read Barcode from Stream, Scan Barcode from Image, Many Barcodes in One Image, Read PDF417 Barcode, Read PDF417 Metadata, Read Qr Code, Read QR Code Metadata, QR Code Structured Append, Aspose.BarCode, Read Barcode C#"
feedback: BARCODECOM
ai_search_scope: "barcode_dotnet_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 50
url: /net/check-recognition-quality/
---

{{% alert color="primary" %}}*If you need any clarifications, feel free to reach out to [Aspose Technical Support](/barcode/net/technical-support/): ask your questions at [Aspose.Barcode Forum](https://forum.aspose.com/c/barcode/13) or contact [Aspose Paid Support Helpdesk](https://helpdesk.aspose.com/).*{{% /alert %}}

## **Overview**

In many cases, it is necessary to estimate whether the barcode has been recognized accurately. In ***Aspose.BarCode for .NET***, this can be done using two specific properties of class [*BarCodeResult*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcoderesult): [*Confidence*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcoderesult/properties/confidence) and [*ReadingQuality*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcoderesult/properties/readingquality).  

## **Verify Barcode Reading Quality**

As a result of barcode reading, the [*Confidence*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcoderesult/properties/confidence) property returns a value from the [*BarCodeConfidence*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodeconfidence) enumeration that corresponds to the recognition confidence level. Possible values of the [*BarCodeConfidence*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodeconfidence) enumeration (*None*, *Moderate*, and *Strong*) are explained in the table below. The [*ReadingQuality*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcoderesult/properties/readingquality) parameter returns the estimate of recognition quality according to the identified confidence level: 0 for *None*; a value up to 100 for *Moderate*; 100 for *Strong*.
  
|Confidence Level|Reading Quality Value|Description|
|---|---|---|
|None|0|If the confidence level returns *None*, it usually means that the source barcode is incorrect and its input data has been decoded with errors. However, it is still possible to get its type and place orientation in the source image, as well as partially decode inputted data|
|Moderate|Up to 100|Is returned for 1D and postal barcodes with weak or missing checksum settings. In this case, it is required to analyze the value of [*ReadingQuality*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcoderesult/properties/readingquality); however, even in the case of high values (close to 100), the absolute correctness of barcode recognition is not guaranteed|
|Strong|100|Is returned for all 2D barcode types with Reed-Solomon error correction in case the quality setting has not been set to *QualitySettings.AllowIncorrectBarcodes*. When this confidence level is returned, it means that barcode text has been decoded correctly, and the recognition process has been completed successfully|
  
The following code snippet explains how to get the recognition quality estimate for a sample barcode image.
  
{{< highlight csharp>}}
//recognize image
Console.WriteLine("ReadExtQuality:");
using (BarCodeReader read = new BarCodeReader($"{path}qr_code128.png", DecodeType.QR, DecodeType.Code128))
{
    foreach (BarCodeResult result in read.ReadBarCodes())
    {
        Console.WriteLine($"CodeType:{result.CodeTypeName}");
        Console.WriteLine($"CodeText:{result.CodeText}");
        Console.WriteLine($"Confidence:{result.Confidence.ToString()}");
        Console.WriteLine($"ReadingQuality:{result.ReadingQuality.ToString()}");
    }
}
{{< /highlight >}}

## **Grade Symbol Quality by ISO/IEC 15415 and ISO/IEC 15416**

*Confidence* and *ReadingQuality* describe how reliable the recognition result is. To evaluate the quality of the barcode symbol itself, for example its contrast or damage, calculate the grades defined in ISO/IEC 15416 for 1D barcodes and ISO/IEC 15415 for 2D barcodes.

Set the [*CalculateSymbolQuality*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodesettings/calculatesymbolquality/) property to *true* before calling *ReadBarCodes*; it is disabled by default. The grades are then available through the [*IsoSymbolQuality*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcoderesult/isosymbolquality/) property of each result:

|Property|Grades|Supported Barcodes|
|---|---|---|
|[*OneDimensional*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/isosymbolquality/onedimensional/)|[*Iso15416Quality*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/iso15416quality/)|Most 1D barcodes|
|[*TwoDimensional*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/isosymbolquality/twodimensional/)|[*Iso15415Quality*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/iso15415quality/)|QR Code, Micro QR Code, and rMQR Code|

If grades are not available for a barcode, the corresponding property is *null*. For example, *TwoDimensional* is *null* for *Data Matrix* and *PDF417* barcodes, and both properties are *null* for postal barcodes such as *Planet*.

The *Grade* property returns the overall grade from 0 (lowest) to 4 (highest). Other properties, such as *SymbolContrast* and *Modulation*, return the grades of individual parameters, and *DetailedGrades* contains additional checks. For 2D barcodes, [*DecodeFailureReason*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/iso15415quality/decodefailurereason/) explains why the reference decode algorithm of the standard failed and is empty if it succeeded. The reference algorithm can fail even when the library has read the barcode text.

The following code snippet shows how to get the grades for 1D and 2D barcodes.

{{< highlight csharp>}}
//recognize image and calculate ISO/IEC symbol quality
Console.WriteLine("ReadIsoSymbolQuality:");
using (BarCodeReader read = new BarCodeReader($"{path}qr_code128.png", DecodeType.QR, DecodeType.Code128))
{
    read.BarcodeSettings.CalculateSymbolQuality = true;
    foreach (BarCodeResult result in read.ReadBarCodes())
    {
        Console.WriteLine($"CodeType:{result.CodeTypeName}");
        Console.WriteLine($"CodeText:{result.CodeText}");

        Iso15416Quality quality1D = result.IsoSymbolQuality?.OneDimensional;
        if (quality1D != null)
        {
            Console.WriteLine($"Grade:{quality1D.Grade}");
            Console.WriteLine($"SymbolContrast:{quality1D.SymbolContrast}");
            Console.WriteLine($"Decodability:{quality1D.Decodability}");
        }

        Iso15415Quality quality2D = result.IsoSymbolQuality?.TwoDimensional;
        if (quality2D != null)
        {
            Console.WriteLine($"Grade:{quality2D.Grade}");
            Console.WriteLine($"SymbolContrast:{quality2D.SymbolContrast}");
            Console.WriteLine($"UnusedErrorCorrection:{quality2D.UnusedErrorCorrection}");
            if (!string.IsNullOrEmpty(quality2D.DecodeFailureReason))
                Console.WriteLine($"DecodeFailureReason:{quality2D.DecodeFailureReason}");
        }
    }
}
{{< /highlight >}}
