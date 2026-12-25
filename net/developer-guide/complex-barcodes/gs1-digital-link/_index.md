---
title: Generate and Read GS1 Element Strings and GS1 Digital Links in C#
linktitle: GS1 and GS1 Digital Link
type: docs
description: "This article explains how to build, validate, encode, and read GS1 element strings and GS1 Digital Link URIs using Aspose.BarCode for .NET."
keywords: "GS1 Digital Link, GS1 Element String, GS1 Application Identifiers, Validate GS1 Data, Generate GS1 Barcode, Aspose.BarCode, Generate Barcode C#"
ai_search_scope: "barcode_dotnet_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 60
feedback: BARCODECOM
url: /net/gs1-digital-link-barcodes/
---

## **Overview**
GS1 data consists of Application Identifiers (AIs) and their values, for example, a GTIN (AI 01) and a serial number (AI 21). The same data can be written in two forms:
- **Element string**, for example, `(01)12345678901231(21)ASPOSE`. It is encoded in GS1 barcode types, such as *GS1 Data Matrix* or *GS1 Code 128*.
- **GS1 Digital Link**, for example, `https://example.com/01/12345678901231/21/ASPOSE`. It is a web address that is encoded in regular barcode types, such as *QR Code*, so a smartphone can open it.

***Aspose.BarCode for .NET*** provides classes [*GS1Codetext*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1codetext/) and [*GS1DigitalLink*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1digitallink/) to build, validate, and parse these forms and to convert one into the other. To encode the data without these classes, see [GS1 Barcodes](/barcode/net/gs1-barcodes/).

{{% alert color="primary" %}}*If you need any clarifications, feel free to reach out [Aspose Technical Support](/barcode/net/technical-support/): ask your questions at [Aspose.Barcode Forum](https://forum.aspose.com/c/barcode/13) or contact [Aspose Paid Support Helpdesk](https://helpdesk.aspose.com/).*{{% /alert %}}

## **GS1 Element Strings**

### **Generate a Barcode**
Create a [*GS1Codetext*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1codetext/) object, add each AI with its value, and pass the object to [*ComplexBarcodeGenerator*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/complexbarcodegenerator/). The [*BarcodeType*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1codetext/barcodetype/) property accepts GS1 and GS1 DataBar barcode types, except GS1 Composite and UPC-A coupons; the default is *GS1Code128*.

The [*Add*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1codetext/add/) method checks the value, including its length, characters, and check digit, and throws [*GS1ValidationException*](https://reference.aspose.com/barcode/net/aspose.barcode.common/gs1validationexception/) if it is not valid. Parentheses inside a value do not need to be escaped here.

<p align="center"><img src="gs1codetextdatamatrix.png"></p>

{{< highlight csharp>}}
//create GS1 data
GS1Codetext codetext = new GS1Codetext();
codetext.BarcodeType = EncodeTypes.GS1DataMatrix;
codetext.Add("01", "12345678901231"); //GTIN
codetext.Add("17", "271231"); //expiration date, YYMMDD
codetext.Add("10", "LOT1"); //batch or lot number
codetext.Add("21", "ASPOSE"); //serial number

//encode GS1 data
using (ComplexBarcodeGenerator generator = new ComplexBarcodeGenerator(codetext))
{
    generator.Parameters.Barcode.XDimension.Pixels = 8;
    generator.Save($"{path}GS1CodetextDataMatrix.png");
}
{{< /highlight >}}

### **Read a Barcode**
Recognize the barcode with [*BarCodeReader*](https://reference.aspose.com/barcode/net/aspose.barcode.barcoderecognition/barcodereader/), and then parse the text with the [*TryParse*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1codetext/tryparse/) method. If the text is not valid GS1 data, the method returns *false* and a list of errors. [*GetFirst*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1codetext/getfirst/) returns the value of an AI, or *null* if the AI is absent.

{{< highlight csharp>}}
using (BarCodeReader reader = new BarCodeReader($"{path}GS1CodetextDataMatrix.png", DecodeType.GS1DataMatrix))
{
    foreach (BarCodeResult result in reader.ReadBarCodes())
    {
        if (!GS1Codetext.TryParse(result.CodeText, out GS1Codetext codetext, out Aspose.BarCode.Common.GS1ValidationResult validation))
            continue;

        string gtin = codetext.GetFirst("01");
        Console.WriteLine($"GTIN:{gtin}");
        foreach (Aspose.BarCode.Common.GS1Element element in codetext.Elements)
            Console.WriteLine($"({element.ApplicationIdentifier}):{element.Value}");
    }
}
{{< /highlight >}}

### **Validate Data without Generating a Barcode**
The [*Validate*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1codetext/validate/) method checks an element string and returns the errors it finds instead of throwing an exception. Each error contains a [code](https://reference.aspose.com/barcode/net/aspose.barcode.common/gs1validationerrorcode/), the related AI, and a message. In an element string, an opening parenthesis inside a value must be written as `\(`.

The following code snippet checks a string with an incorrect check digit and an impossible date.

{{< highlight csharp>}}
Aspose.BarCode.Common.GS1ValidationResult validation = GS1Codetext.Validate("(01)12345678901234(17)261399");
Console.WriteLine($"IsValid:{validation.IsValid}");
foreach (Aspose.BarCode.Common.GS1ValidationIssue issue in validation.Issues)
    Console.WriteLine($"{issue.Code}: {issue.Message}");
{{< /highlight >}}

``` text
IsValid:False
InvalidChecksum: Invalid check digit for AI 01.
InvalidDate: AI 17 contains an invalid YYMMDD date.
```

## **GS1 Digital Link**

### **Generate a Barcode**
Pass the beginning of the web address to the [*GS1DigitalLink*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1digitallink/) constructor and add AIs in the same way as for an element string. The address must use HTTP or HTTPS. The library places each AI in the path or in the query string of the resulting URI. The [*BarcodeType*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1digitallink/barcodetype/) property accepts regular barcode types, such as *QR*, *DataMatrix*, or *Aztec*; the default is *QR*.

<p align="center"><img src="gs1digitallinkqr.png"></p>

{{< highlight csharp>}}
//create GS1 Digital Link
GS1DigitalLink link = new GS1DigitalLink("https://example.com");
link.Add("01", "12345678901231"); //GTIN
link.Add("10", "LOT1"); //batch or lot number
link.Add("21", "ASPOSE"); //serial number
link.Add("17", "271231"); //expiration date, YYMMDD
Console.WriteLine(link.ToUriString());

//encode GS1 Digital Link
using (ComplexBarcodeGenerator generator = new ComplexBarcodeGenerator(link))
{
    generator.Parameters.Barcode.XDimension.Pixels = 4;
    generator.Save($"{path}GS1DigitalLinkQR.png");
}
{{< /highlight >}}

``` text
https://example.com/01/12345678901231/10/LOT1/21/ASPOSE?17=271231
```

A Digital Link needs one primary key: the AI that identifies the item, such as a GTIN (01) or an SSCC (00). If the data contains exactly one such AI, the library selects it automatically. If there are several, specify the primary key in the constructor: `new GS1DigitalLink("https://example.com", "01")`. If there are none, or the choice is ambiguous, *GS1ValidationException* is thrown when the URI is built.

### **Read a Barcode**
Recognize the barcode as a regular one, and then parse the address with the [*TryParse*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1digitallink/tryparse/) method. It returns *false* for addresses that are not GS1 Digital Links. Other query parameters with non-numeric names, such as `utm_source`, are ignored. Compressed Digital Links are not supported.

{{< highlight csharp>}}
using (BarCodeReader reader = new BarCodeReader($"{path}GS1DigitalLinkQR.png", DecodeType.QR))
{
    foreach (BarCodeResult result in reader.ReadBarCodes())
    {
        if (!GS1DigitalLink.TryParse(result.CodeText, out GS1DigitalLink link, out Aspose.BarCode.Common.GS1ValidationResult validation))
            continue;

        Console.WriteLine($"Primary key:{link.PrimaryApplicationIdentifier}");
        foreach (Aspose.BarCode.Common.GS1Element element in link.Elements)
            Console.WriteLine($"({element.ApplicationIdentifier}):{element.Value}");
    }
}
{{< /highlight >}}

### **Convert between Element Strings and Digital Links**
Use [*Create*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1digitallink/create/) to turn an element string into a Digital Link and [*ToGS1Codetext*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/gs1digitallink/togs1codetext/) for the reverse conversion. The web address itself is not kept in the element string.

{{< highlight csharp>}}
GS1Codetext codetext = GS1Codetext.Parse("(01)12345678901231(21)ASPOSE");
GS1DigitalLink link = GS1DigitalLink.Create("https://example.com", codetext);
Console.WriteLine(link.ToUriString());
Console.WriteLine(link.ToGS1Codetext().ToString());
{{< /highlight >}}

``` text
https://example.com/01/12345678901231/21/ASPOSE
(01)12345678901231(21)ASPOSE
```
