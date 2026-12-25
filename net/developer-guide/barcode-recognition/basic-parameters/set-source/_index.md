---
title: Set Barcode Source
type: docs
description: "This Article Describes How to Set Barcode Source for Recognition"
keywords: "Read barcode, Read Barcode from Stream, Scan Barcode from Image, Many Barcodes in One Image, Read PDF417 Barcode, Barcode in WPF Project, Aspose.BarCode, Read Barcode C#"
feedback: BARCODECOM
ai_search_scope: "barcode_dotnet_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 10
url: /net/set-barcode-source/

---

{{% alert color="primary" %}}*If you need any clarifications, feel free to reach out to [Aspose Technical Support](/barcode/net/technical-support/): ask your questions at [Aspose.Barcode Forum](https://forum.aspose.com/c/barcode/13) or contact [Aspose Paid Support Helpdesk](https://helpdesk.aspose.com/).*{{% /alert %}}

## **Overview**

In ***Aspose.BarCode for .NET***, a source for barcode recognition can be defined in four different ways: as an image file, as a stream, as a bitmap, or as a camera frame. Reading barcodes from files can be done using five supported image formats: BMP, PNG, JPEG, GIF, or TIFF. The implementation details for these modes are provided further. 

## **Read Barcodes from File**
To set the barcode recognition source as an image file, it is necessary to specify the full or relative path to this file in the [*BarCodeReader*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader) constructor or call the [*SetBarCodeImage*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/setbarcodeimage/) method to pass the path to the already existing object of [*BarCodeReader*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader).  
  
The following code snippet shows how to set the barcode reading source as a file by specifying the path to the required image.

{{< highlight csharp>}}
using (BarCodeReader reader = new BarCodeReader($"{path}multiple_codes.png", DecodeType.Pdf417, DecodeType.DataMatrix, DecodeType.QR,
    DecodeType.Code39FullASCII, DecodeType.Code128, DecodeType.RM4SCC))
{
    Console.WriteLine("ReadFromFile:");
    foreach (BarCodeResult result in reader.ReadBarCodes())
        Console.WriteLine($"{result.CodeTypeName}:{result.CodeText}");
}
{{< /highlight >}}
  
The code sample below illustrates how to define the path to the already created recognition source object.
  
{{< highlight csharp>}}
using (BarCodeReader reader = new BarCodeReader())
{
    //set path to image
    reader.SetBarCodeImage($"{path}multiple_codes.png");
    reader.BarCodeReadType = new MultiDecodeType(DecodeType.Pdf417, DecodeType.DataMatrix, DecodeType.QR, DecodeType.Code39FullASCII, DecodeType.Code128, DecodeType.RM4SCC);
    Console.WriteLine("ReadSetBarCodeImageFromFile:");
    foreach (BarCodeResult result in reader.ReadBarCodes())
        Console.WriteLine($"{result.CodeTypeName}:{result.CodeText}");
}
{{< /highlight >}}

## **Read Barcodes from Bitmap**
In ***Aspose.BarCode for .NET***, it is possible to get a barcode image for reading in the form of a graphical object, namely, a bitmap. IN the .NET framework, bitmap objects are used to process images composed of pixel data. To set the recognition source as a bitmap, it is necessary to pass the created bitmap object to the [*BarCodeReader*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader) constructor or the [*SetBarCodeImage*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/setbarcodeimage/) method similarly to the case of using a raster image file.
  
{{< highlight csharp>}}
using (Bitmap bmp = new Bitmap($"{path}multiple_codes.png"))
using (BarCodeReader reader = new BarCodeReader(bmp, DecodeType.Pdf417, DecodeType.DataMatrix, DecodeType.QR,
    DecodeType.Code39FullASCII, DecodeType.Code128, DecodeType.RM4SCC))
{
    Console.WriteLine("ReadFromBitmap:");
    foreach (BarCodeResult result in reader.ReadBarCodes())
        Console.WriteLine($"{result.CodeTypeName}:{result.CodeText}");
}
{{< /highlight >}}

## **Read Barcodes from Stream**
***Aspose.BarCode for .NET*** enables the possibility to load the source barcode image from a stream (in a binary format) that is viewed as an abstraction of a byte sequence. In many cases, it may be convenient to set a recognition source as a stream object that is universal and can be accessed without a file system. In ***Aspose.BarCode for .NET***, the source stream for barcode recognition can be passed to the [*BarCodeReader*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader) constructor or the [*SetBarCodeImage*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/setbarcodeimage/) method.
  
The following code snippet explains how to set a source stream for barcode recognition.

{{< highlight csharp>}}
using (Stream stream = new FileStream($"{path}multiple_codes.png", FileMode.Open, FileAccess.Read))
using (BarCodeReader reader = new BarCodeReader(stream, DecodeType.Pdf417, DecodeType.DataMatrix, DecodeType.QR,
    DecodeType.Code39FullASCII, DecodeType.Code128, DecodeType.RM4SCC))
{
    Console.WriteLine("ReadFromStream:");
    foreach (BarCodeResult result in reader.ReadBarCodes())
        Console.WriteLine($"{result.CodeTypeName}:{result.CodeText}");
}
{{< /highlight >}}

## **Read Barcodes from Camera Frames**
Camera APIs usually deliver frames as raw pixel data. Class [*LuminanceFrame*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/luminanceframe/) passes such data directly to [*BarCodeReader*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/), so there is no need to convert each frame to a bitmap or an image file.

A frame contains one byte of brightness per pixel, from 0 (black) to 255 (white). In the common YUV 4:2:0 camera formats, such as NV12, NV21, and I420, this is the Y plane. It comes first in the buffer, and the color data after it is ignored. RGB data must be converted to grayscale first.

The [*LuminanceFrame*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/luminanceframe/luminanceframe/) constructor takes the following parameters:
- *data* - the brightness bytes, row by row
- *width* and *height* - the frame size in pixels, before rotation
- *rowStride* - the distance in bytes between the starts of adjacent rows. Cameras often add padding to each row; in this case, pass the stride reported by the camera, otherwise the image is distorted and barcodes are not read. Omit this parameter if rows have no padding
- *rotationDegrees* - the clockwise rotation that makes the frame upright: 0, 90, 180, or 270. The default value is 0, but if you pass *rowStride*, you must also pass *rotationDegrees*; otherwise, the stride is taken as the rotation

The following code snippet reads a barcode from a frame that is turned on its side and has padded rows. To run without a camera, it builds the frame from a generated barcode image.

{{< highlight csharp>}}
byte[] data;
int width, height, rowStride;

//simulate a camera frame; in an application, the camera API provides these values
using (BarcodeGenerator gen = new BarcodeGenerator(EncodeTypes.Code128, "Aspose"))
{
    gen.Parameters.RotationAngle = 270;
    using (Bitmap bmp = gen.GenerateBarCodeImage())
    {
        width = bmp.Width;
        height = bmp.Height;
        rowStride = width + 16;
        data = new byte[rowStride * height];
        for (int y = 0; y < height; y++)
            for (int x = 0; x < width; x++)
                data[y * rowStride + x] = bmp.GetPixel(x, y).R;
    }
}

//rotate the frame 90 degrees clockwise to make it upright
LuminanceFrame frame = new LuminanceFrame(data, width, height, rowStride, 90);
using (BarCodeReader reader = new BarCodeReader(frame, DecodeType.Code128, DecodeType.QR))
{
    Console.WriteLine("ReadFromLuminanceFrame:");
    foreach (BarCodeResult result in reader.ReadBarCodes())
        Console.WriteLine($"{result.CodeTypeName}:{result.CodeText}");
}
{{< /highlight >}}

```text
ReadFromLuminanceFrame:
Code128:Aspose
```

To process a sequence of frames, create one reader and call [*SetBarCodeImage*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/setbarcodeimage/) for each frame. The method can also limit recognition to a part of the frame, which reduces the area to scan.

{{< highlight csharp>}}
public class FrameScanner : IDisposable
{
    private readonly BarCodeReader reader = new BarCodeReader();

    public FrameScanner()
    {
        reader.BarCodeReadType = new MultiDecodeType(DecodeType.Code128, DecodeType.QR);
    }

    public BarCodeResult[] Scan(LuminanceFrame frame, Rectangle area)
    {
        reader.SetBarCodeImage(frame, area);
        return reader.ReadBarCodes();
    }

    public void Dispose()
    {
        reader.Dispose();
    }
}
{{< /highlight >}}

If the frame is rotated, note the difference in coordinates:
- the *area* rectangle is set in the original frame, before rotation
- [*Region*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcoderesult/region/) in the results refers to the upright frame, after rotation
