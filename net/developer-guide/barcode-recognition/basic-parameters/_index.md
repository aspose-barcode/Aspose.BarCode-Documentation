---
title: Basic Barcode Recognition Parameters
linktitle: Basic Reading Parameters
type: docs
description: "This Article Describes How Basic Recognition Parameters"
keywords: "Read barcode, Read Barcode from Stream, Scan Barcode from Image, Many Barcodes in One Image, Read PDF417 Barcode, Barcode in WPF Project, Aspose.BarCode, Read Barcode C#"
feedback: BARCODECOM
ai_search_scope: "barcode_dotnet_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /net/basic-recognition-parameters/
aliases:
- /node/read-barcodes-with-aspose-barcode-apis/
- /net/read-barcodes-with-aspose-barcode-apis/
- /net/barcode-recognition-settings/

---
{{% alert color="primary" %}}[Read Barcodes Online](https://products.aspose.app/barcode/recognize): You can test the quality of ***Aspose.BarCode*** recognition functionality and view the results online.{{% /alert %}}

## **Overview**
***Aspose.BarCode for .NET*** provides class [*BarCodeReader*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader) that enables barcode recognition from given images for more than 60 symbologies. In general, to perform barcode reading, first, it is necessary to specify the source of an image with barcodes to be detected as a file, a bitmap object, a stream, or a camera frame. Then, it is recommended to set target symbologies in the [*DecodeType*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/decodetype) parameter; otherwise, the reader uses the default setting *DecodeType.MostCommonTypes* and does not look for barcode types outside this set. In addition, developers can explicitly set the target region/regions in an image for barcode reading. It can be done using a .NET [*Rectangle*](https://docs.microsoft.com/dotnet/api/system.drawing.rectangle) object and allows avoiding the unnecessary search for barcodes in the image areas with no barcodes presented by default.

{{% alert color="primary" %}}*If you need any clarifications, feel free to reach out to [Aspose Technical Support](/barcode/net/technical-support/): ask your questions at [Aspose.Barcode Forum](https://forum.aspose.com/c/barcode/13) or contact [Aspose Paid Support Helpdesk](https://helpdesk.aspose.com/).*{{% /alert %}}

## **Basic Recognition Parameters**
To read barcodes presented in an image using ***Aspose.BarCode for .NET***, the following steps need to be taken:
-	Specify the source to read barcodes (from an image file, a stream, a bitmap, or a camera frame), e.g. set the path to a source image
-	Select target symbologies for barcode recognition. By default, the reader uses [*DecodeType.MostCommonTypes*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/decodetype/mostcommontypes/), which does not include types such as *DotCode*, *MaxiCode*, *Han Xin Code*, *UPC-E*, *Codabar*, and *RM4SCC*. To read such barcodes, specify their types explicitly or use *DecodeType.AllSupportedTypes*, which covers all supported types but takes more time.  
  
In ***Aspose.BarCode for .NET***, barcode recognition is performed through the [*ReadBarCodes*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/methods/readbarcodes) method that returns recognition results in an array of the [*BarCodeResult*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcoderesult) type.  
  
The following code snippet explains how to specify several target barcode types to be recognized in a single image, in this case, *PDF417*, *DataMatrix*, *QR Code*, *Code 39*, *Code 128*, and *RM4SCC*, as can be seen in the sample image provided below. Barcodes of other types are skipped, except for types compatible with the requested ones. To exclude these too, see [Return Only Requested Types](/barcode/net/set-target-barcode-types/#return-only-requested-types).
  
{{< highlight csharp>}}
using (BarCodeReader reader = new BarCodeReader($"{path}multiple_codes.png", DecodeType.Pdf417, DecodeType.DataMatrix, DecodeType.QR,
    DecodeType.Code39FullASCII, DecodeType.Code128, DecodeType.RM4SCC))
{
    Console.WriteLine("ReadSimpleExample:");
    foreach (BarCodeResult result in reader.ReadBarCodes())
        Console.WriteLine($"{result.CodeTypeName}:{result.CodeText}");
}
{{< /highlight >}}
  
<p align="center"><img src="multiple_codes.png" height="50%" width="50%"></p>  


## **Get Recognition Results**
To get barcode recognition results, it is necessary to call the [*ReadBarCodes*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/methods/readbarcodes) method that will output an array of the [*BarCodeResult*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcoderesult) type. At the same time, it is possible to get access to the current barcode reading output by using the [*FoundBarCodes*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/properties/foundbarcodes) property that stores recognition results or the [*FoundCount*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/properties/foundcount) parameter that returns the number of barcodes that have been processed.  
  
The following code sample illustrates how to load recognition results for the image provided above.
  
{{< highlight csharp>}}
using (BarCodeReader reader = new BarCodeReader($"{path}multiple_codes.png", DecodeType.Pdf417, DecodeType.DataMatrix, DecodeType.QR,
    DecodeType.Code39FullASCII, DecodeType.Code128, DecodeType.RM4SCC))
{
    //Read barcodes
    reader.ReadBarCodes();
    Console.WriteLine("ReadFoundBarCodes:");
    Console.WriteLine($"BarCodes count:{reader.FoundCount.ToString()}");
    foreach (BarCodeResult result in reader.FoundBarCodes)
        Console.WriteLine($"{result.CodeTypeName}:{result.CodeText}");
}
{{< /highlight >}}

## **Manual and Timeout Methods of Recognition Abortion**
Class [*BarCodeReader*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader) allows aborting the recognition process in case it is not further feasible. It can be done in two ways. The first option is to use the [*TimeOut*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/properties/timeout) property to interrupt the recognition process in case of exceeding the timeout value. By default, [*TimeOut*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/properties/timeout) is set to 0.  
  
The second way is to call the [*Abort*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/methods/abort) method in case the recognition process has been launched in the other stream. This method does not block the entire process and returns control immediately.  
  
Both recognition abortion ways result in throwing an exception called [*RecognitionAbortedException*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/recognitionabortedexception) in the case when the recognition process has not been completed.
  
The following code snippet demonstrates an example of aborting the recognition process with the exception "*Recognition is aborted. Execution time: 342 ms*".
  
{{< highlight csharp>}}
using (BarCodeReader reader = new BarCodeReader($"{path}multiple_codes.png", DecodeType.Pdf417, DecodeType.DataMatrix, DecodeType.QR,
    DecodeType.Code39FullASCII, DecodeType.Code128, DecodeType.RM4SCC))
{
    Console.WriteLine("ReadWithTimeout:");
    reader.Timeout = 50;
    try
    {
        reader.ReadBarCodes();
    }
    catch(RecognitionAbortedException e)
    {
        Console.WriteLine(e.Message);
    }
}
{{< /highlight >}}
