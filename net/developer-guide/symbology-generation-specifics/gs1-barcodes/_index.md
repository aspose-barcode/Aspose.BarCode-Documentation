---
title: GS1 Barcode Types
linktitle: GS1 Barcodes
type: docs
ai_search_scope: "barcode_dotnet_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 40
feedback: BARCODECOM
url: /net/gs1-barcodes/
aliases:
- /net/generating-barcodes-using-new-barcode-generation-api/
---
{{% alert color="primary" %}}[Generate GS1 Code 128 and](https://products.aspose.app/barcode/generate/code128?type=gs1code128) [GS1 DataMatrix Barcodes Online](https://products.aspose.app/barcode/generate/datamatrix?type=gs1datamatrix): You can test the quality of ***Aspose.BarCode*** generation for GS1 barcodes and view the results online.{{% /alert %}}

## **Overview**
GS1 is a non-profit international organization that is aimed at developing encoding standards for automatic identification and data capture (AIDC) that refers to the methods of machine data reading used in trading and transportation of goods. To facilitate item tracking, GS1 has introduced multiple identification codes (so called application identifiers) that are used to encode various information about goods. GS1 Application Identifiers (AIs) are defined as prefixes included in barcodes and RFID tags to specify the context and format of the data to be encoded. For barcodes that correspond to one of the most widely used item identification methods, GS1 also has developed its own data encoding standards for different barcode types.  
  
The table below outlines the barcode types that support all GS1 Application Identifiers and those that are compatible only with the GS1AI_01 type.  
  
|<p align="center">**Compatibility with GS1 AIs**</p>|<p align="center">**Barcode Types**</p>|
|---|---|
|All GS1 Application Identifiers Are Supported|DataBar Expanded, DataBar Expanded Stacked, GS1 Codablock-F, GS1 Code 128, GS1 DataMatrix, GS1 QR Code, UPC-A GS1 DataBar Coupon, UPC-A GS1 Code 128 Coupon|
|Only GS1AI_01 Is Supported|DataBar OmniDirectional, DataBar Stacked OmniDirectional, DatabarLimited, DataBar Truncated, DataBar Stacked, EAN14, ITF14|

For *ITF14*, pass only the 14 digits of the GTIN, without the "(01)" prefix.
  
{{% alert color="primary" %}}*If you need any clarifications, feel free to reach out [Aspose Technical Support](/barcode/net/technical-support/): ask your questions at [Aspose.Barcode Forum](https://forum.aspose.com/c/barcode/13) or contact [Aspose Paid Support Helpdesk](https://helpdesk.aspose.com/).*{{% /alert %}}

## **Barcode Generation according to GS1 Standards**
***Aspose.BarCode for .NET*** enables barcode generation in formats that are compatible with GS1 standards. To do this for the barcode types that support GS encoding, it is required to initialize the [*CodeText*](https://reference.aspose.com/barcode/net/aspose.barcode.generation/barcodegenerator/properties/codetext) parameter of class [*BarcodeGenerator*](https://reference.aspose.com/barcode/net/aspose.barcode.generation/barcodegenerator) as a string formulated using the predefined format:  
<p align="center"><mark>"(Application_Identifier_1)Application_Data(Application_Identifier_2)Application_Data"</mark></p> 

For example, [*CodeText*](https://reference.aspose.com/barcode/net/aspose.barcode.generation/barcodegenerator/properties/codetext) can take the following value: "(01)12345678901231(21)ASPOSE(30)9876".  
  
Further, you can see the code snippets provided as examples to illustrate how to generate GS1-compatible barcodes for *Code 128* and *DataMatrix* symbologies along with corresponding sample barcode labels.  
  
**GS1 Code 128**  
   
{{< highlight csharp>}}
BarcodeGenerator gen = new BarcodeGenerator(EncodeTypes.GS1Code128, "(01)12345678901231(21)ASPOSE(30)9876");
gen.Parameters.Barcode.XDimension.Pixels = 2;
gen.Save($"{path}GS1Code128Example.png", BarCodeImageFormat.Png);
{{< /highlight >}}
  
<p align="center"><img src="gs1code128example.png"></p>
  
**GS1 Data Matrix**  
  
{{< highlight csharp>}}
BarcodeGenerator gen = new BarcodeGenerator(EncodeTypes.GS1DataMatrix, "(01)12345678901231(21)ASPOSE(30)9876");
gen.Parameters.Barcode.XDimension.Pixels = 8;
gen.Parameters.Barcode.DataMatrix.Version = DataMatrixVersion.ECC200_12x36;
gen.Save($"{path}Gs1DataMatrixExample.png", BarCodeImageFormat.Png);
{{< /highlight >}}
  
<p align="center"><img src="gs1datamatrixexample.png"></p>
  
## **GS1 Data Validation**
For most GS1 barcode types, the library checks the data before it generates a barcode and throws an exception, usually [*GS1ValidationException*](https://reference.aspose.com/barcode/net/aspose.barcode.common/gs1validationexception/), if the data is not valid. The [*ValidationLevel*](https://reference.aspose.com/barcode/net/aspose.barcode.generation/gs1parameters/validationlevel/) property sets how strict the check is:

|Validation Level|What Is Checked|
|---|---|
|*Syntax*|The format of the text, Application Identifiers, and the length of their values|
|*Content* (default)|Everything that *Syntax* checks, and also allowed characters, check digits, dates, and other rules for the values|

Use *Syntax* only if you need to encode existing data that does not fully comply with GS1 rules, because other systems may reject such barcodes.

In the following code snippet, the value of AI 17 is not a valid date. With the default level, the library throws an exception; with *Syntax*, it generates the barcode.

{{< highlight csharp>}}
using (BarcodeGenerator gen = new BarcodeGenerator(EncodeTypes.GS1Code128))
{
    gen.CodeText = "(01)12345678901231(17)261399";
    try
    {
        gen.GenerateBarCodeImage();
    }
    catch (Aspose.BarCode.Common.GS1ValidationException e)
    {
        Console.WriteLine(e.Message);
    }

    gen.Parameters.Barcode.GS1.ValidationLevel = GS1ValidationLevel.Syntax;
    gen.Save($"{path}GS1SyntaxValidation.png", BarCodeImageFormat.Png);
}
{{< /highlight >}}

GS1 data in *UPC-A GS1 DataBar Coupon* barcodes is not checked. Validate it yourself with the [*GS1Codetext.Validate*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1codetext/validate/) method before you generate the barcode.

To check data without generating a barcode or to work with GS1 Digital Links, see [GS1 and GS1 Digital Link](/barcode/net/gs1-digital-link-barcodes/).

## **GS1 QR Code Separators**
In GS1 barcodes, a separator marks the end of a variable-length element. In alphanumeric mode, the QR Code standard represents the separator as the *%* character, and a *%* in the data as *%%*. Some older scanners do not support this rule and may return *%* instead of the separator.

If your scanner has this problem, set the [*EncodeGS1SeparatorInByteMode*](https://reference.aspose.com/barcode/net/aspose.barcode.generation/qrparameters/encodegs1separatorinbytemode/) property of class [*QrParameters*](https://reference.aspose.com/barcode/net/aspose.barcode.generation/qrparameters/) to *true*. The separators and *%* characters are then encoded in byte mode, with the separator as the byte 0x1D. The default value is *false*. The encoded data stays the same, but the barcode may become larger.

{{< highlight csharp>}}
using (BarcodeGenerator gen = new BarcodeGenerator(EncodeTypes.GS1QR, "(10)ASPOSE2001(21)ASPOSE2026"))
{
    gen.Parameters.Barcode.QR.EncodeGS1SeparatorInByteMode = true;
    gen.Save($"{path}GS1QRSeparatorInByteMode.png", BarCodeImageFormat.Png);
}
{{< /highlight >}}

## **GS1 UPC-A Coupon Generation**
For the *UPC-A* symbology, ***Aspose.BarCode for .NET*** allows generating a barcode label with an additional coupon barcode (*DataBar Expanded Stacked* or *GS1 Code128*) placed in the same image. This operation can be also performed by generating two barcodes separately and then combining them in an image using an appropriate graphic library; however, the feature provided by ***Aspose.BarCode for .NET*** facilitates generating such barcodes in a much simpler and faster way.  
  
As mentioned above, in ***Aspose.BarCode for .NET***, it is possible to generate two types of coupon barcodes:
- *UPC-A GS1 DataBar Coupon* that allows combining *UPC-A* and *DataBar Expanded Stacked*
- *UPC-A GS1 Code 128 Coupon* that allows merging *UPC-A* and *GS1 Code128*
  
In the library, these two barcode types can be specified by initializing instances of the [*EncodeTypes*](https://reference.aspose.com/barcode/net/aspose.barcode.generation/encodetypes) class using the following fields: ["*UpcaGs1Code128Coupon*"](https://reference.aspose.com/barcode/net/aspose.barcode.generation/encodetypes/fields/upcags1code128coupon) and ["*UpcaGs1DatabarCoupon*"](https://reference.aspose.com/barcode/net/aspose.barcode.generation/encodetypes/fields/upcags1databarcoupon). To generate a barcode with coupon, it is necessary to initialize the [*CodeText*](https://reference.aspose.com/barcode/net/aspose.barcode.generation/barcodegenerator/properties/codetext) parameter of class [*BarcodeGenerator*](https://reference.aspose.com/barcode/net/aspose.barcode.generation/barcodegenerator) using an input string in the following format:  
<p align="center"><mark>"UPC-A Input Data(Application Identifier)GS1 Barcode Text"</mark></p>  
  
For example, [*CodeText*](https://reference.aspose.com/barcode/net/aspose.barcode.generation/barcodegenerator/properties/codetext) can take the following value: "123456789012(8110)106141416543213500110000". 
  
Below, the code samples are provided to explain how to generate barcodes with coupons for *UpcaGs1DatabarCoupon* and *UpcaGs1Code128Coupon* barcode types along with corresponding sample barcode labels.  
  
### **UPC-A + DataBar Expanded Stacked**
{{< highlight csharp>}}
BarcodeGenerator gen = new BarcodeGenerator(EncodeTypes.UpcaGs1DatabarCoupon, "123456789012(8110)106141416543213500110000");
gen.Parameters.Barcode.XDimension.Pixels = 2;
gen.Save($"{path}Gs1CouponUpcaDatabar.png", BarCodeImageFormat.Png);
{{< /highlight >}}

<p align="center"><img src="gs1couponupcadatabar.png"></p>

### **UPC-A + GS1 Code 128**
{{< highlight csharp>}}
BarcodeGenerator gen = new BarcodeGenerator(EncodeTypes.UpcaGs1Code128Coupon, "123456789012(8110)106141416543213500110000");
gen.Parameters.Barcode.XDimension.Pixels = 2;
gen.Save($"{path}Gs1CouponUpcaCode128.png", BarCodeImageFormat.Png);
{{< /highlight >}}

<p align="center"><img src="gs1couponupcacode128.png"></p>

## **Coupon Spacing Settings**
In ***Aspose.BarCode for .NET***, it is possible to adjust the size of spacing between coupon barcodes placed in the same image. It can be done by setting the [*SupplementSpace*](https://reference.aspose.com/barcode/net/aspose.barcode.generation/couponparameters/properties/supplementspace) property in class [*CouponParameters*](https://reference.aspose.com/barcode/net/aspose.barcode.generation/couponparameters).  
  
Sample barcode images provided below have been generated using the *UPC-A GS1 DataBar Coupon* standard and applying different spacing settings.
     
|Supplement Space|Is Set to 30 Pixels|Is Set to 50 Pixels|
| :-: | :-: | :-: |
| |<img src="gs1couponspace30pixels.png">|<img src="gs1couponspace50pixels.png">|
  
The following code snippet shows how to modify the size of spacing between coupon barcodes.
    
{{< highlight csharp>}}
BarcodeGenerator gen = new BarcodeGenerator(EncodeTypes.UpcaGs1DatabarCoupon, "123456789012(8110)106141416543213500110000");
gen.Parameters.Barcode.XDimension.Pixels = 2;
//set coupon supplement space 30 pixels
gen.Parameters.Barcode.Coupon.SupplementSpace.Pixels = 30;
gen.Save($"{path}Gs1CouponSpace30Pixels.png", BarCodeImageFormat.Png);
//set coupon supplement space 50 pixels
gen.Parameters.Barcode.Coupon.SupplementSpace.Pixels = 50;
gen.Save($"{path}Gs1CouponSpace50Pixels.png", BarCodeImageFormat.Png);
{{< /highlight >}}