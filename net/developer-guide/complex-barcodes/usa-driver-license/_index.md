---
title: Generate and Read USA Driver License Barcodes in C#
linktitle: USA Driver License
type: docs
description: "This article explains how to generate and read PDF417 barcodes of U.S. driver licenses and ID cards in the AAMVA format using Aspose.BarCode for .NET."
keywords: "AAMVA Barcode, Driver License Barcode, ID Card Barcode, Read Driver License, PDF417, Aspose.BarCode, Generate Barcode C#"
ai_search_scope: "barcode_dotnet_doc"
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
weight: 70
feedback: BARCODECOM
url: /net/usa-driver-license-barcodes/
---

## **Overview**
Driver licenses and identification cards issued in the USA carry a *PDF417* barcode with the cardholder's data. The format of this data is defined by the [AAMVA DL/ID Card Design Standard](https://www.aamva.org/getmedia/81af105d-8b1b-45e1-aa46-f1800a259ed1/AAMVADLIDCardDesignStandard2025.pdf).

***Aspose.BarCode for .NET*** provides class [*USADriveIdCodetext*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/usadriveidcodetext/) to build and parse this data. You work with named fields, and the library creates the header and calculates the offsets and lengths of the data blocks.

{{% alert color="primary" %}}*If you need any clarifications, feel free to reach out [Aspose Technical Support](/barcode/net/technical-support/): ask your questions at [Aspose.Barcode Forum](https://forum.aspose.com/c/barcode/13) or contact [Aspose Paid Support Helpdesk](https://helpdesk.aspose.com/).*{{% /alert %}}

## **Data Structure**
The main properties of [*USADriveIdCodetext*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/usadriveidcodetext/) are listed below.

|Property|Description|
|---|---|
|*IssuerIdentificationNumber*|6-digit number of the issuing authority, assigned by AAMVA|
|*AAMVAVersionNumber*|Version of the AAMVA standard, 2 digits: *10* for the 2020 edition, *11* for the 2025 edition|
|*JurisdictionVersionNumber*|Version of the state's own format, 2 digits|
|*SubfileDesignator*|List of data blocks (subfiles) in the barcode: *DL* for a driver license, *ID* for an identification card, and a block starting with *Z* for data specific to the state|
|*MandatoryElements*|Fields required by the standard, such as the name, date of birth, address, and license number|
|*OptionalElements*|Optional fields, such as hair color and weight|
|*JurisdictionSpecificSubfile*|Fields defined by the state. Their three-letter identifiers start with the type of the block, for example, *ZFA* in the *ZF* block|

{{% alert color="primary" %}}Add each block that you use to *SubfileDesignator*. Fields of a block that is not listed there are left out of the barcode without an error.{{% /alert %}}

## **Generate a Barcode**
Fill in the fields and pass the object to [*ComplexBarcodeGenerator*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/complexbarcodegenerator/). The following code sample uses fictional data.

<p align="center"><img src="usadriverlicense.png"></p>

{{< highlight csharp>}}
USADriveIdCodetext license = new USADriveIdCodetext();
license.IssuerIdentificationNumber = "123456";
license.AAMVAVersionNumber = "10";
license.JurisdictionVersionNumber = "01";

//list the blocks; offsets and lengths are calculated automatically
license.SubfileDesignator.Add(new USADriveIdCodetext.SubfileProperties { Type = "DL" });
license.SubfileDesignator.Add(new USADriveIdCodetext.SubfileProperties { Type = "ZF" });

license.MandatoryElements.CustomerIDNumber = "99999999";
license.MandatoryElements.FamilyName = "SAMPLEFAMILYNAME";
license.MandatoryElements.FirstName = "SAMPLENAME";
license.MandatoryElements.MiddleName = "NONE";
license.MandatoryElements.FamilyNameTruncation = "N";
license.MandatoryElements.FirstNameTruncation = "N";
license.MandatoryElements.MiddleNameTruncation = "N";
license.MandatoryElements.DateOfBirth = new DateTime(1990, 1, 1);
license.MandatoryElements.IssueDate = new DateTime(2025, 1, 15);
license.MandatoryElements.ExpirationDate = new DateTime(2033, 1, 1);
license.MandatoryElements.Sex = USADriveIdSex.Female;
license.MandatoryElements.EyeColor = USADriveIdEyeColor.Brown;
license.MandatoryElements.Height = "065 in";
license.MandatoryElements.AddressStreet1 = "9999 SAMPLE ST";
license.MandatoryElements.AddressCity = "MIAMI";
license.MandatoryElements.AddressState = "FL";
license.MandatoryElements.AddressPostalCode = "331010000";
license.MandatoryElements.CountryIdentification = USADriveIdCountry.US;
license.MandatoryElements.DocumentDiscriminator = "SAMPLE0001";
license.MandatoryElements.VehicleClass = "E";
license.MandatoryElements.RestrictionCodes = "NONE";
license.MandatoryElements.EndorsementCodes = "NONE";
license.OptionalElements.HairColor = USADriveIdHairColor.Sandy;
license.OptionalElements.WeightPounds = 130;

//state-specific fields
license.JurisdictionSpecificSubfile.AddOrReplace("ZFA", "TEST");

using (ComplexBarcodeGenerator gen = new ComplexBarcodeGenerator(license))
{
    gen.Parameters.Barcode.Pdf417.Columns = 10;
    gen.Save($"{path}USADriverLicense.png", BarCodeImageFormat.Png);
}
{{< /highlight >}}

The library does not check the data against the standard:
- if a mandatory field is not set, the value *NONE* is written instead
- the length and characters of the values are not checked, so make sure they meet the requirements of the standard and the state
- letters of non-Latin scripts, such as Cyrillic, are not rejected, but the whole text of the barcode then becomes unreadable
- the size of the barcode and its error correction level are set in the same way as for other [PDF417](/barcode/net/pdf417-barcodes/) barcodes

Dates are written in the U.S. format (month, day, year). If *CountryIdentification* is set to *Canada*, the Canadian format is used (year, month, day).

## **Read a Barcode**
Read the *PDF417* barcode and pass its text to the [*TryDecodeUSADriveId*](https://reference.aspose.com/barcode/net/aspose.barcode.complexbarcode/complexcodetextreader/trydecodeusadriveid/) method. If the text is not valid driver license data, the method throws an exception. Its type depends on the text, so the example catches all exceptions.

{{< highlight csharp>}}
using (BarCodeReader reader = new BarCodeReader($"{path}USADriverLicense.png", DecodeType.Pdf417))
{
    foreach (BarCodeResult result in reader.ReadBarCodes())
    {
        try
        {
            USADriveIdCodetext license = ComplexCodetextReader.TryDecodeUSADriveId(result.CodeText);
            Console.WriteLine($"Number: {license.MandatoryElements.CustomerIDNumber}");
            Console.WriteLine($"Name: {license.MandatoryElements.FirstName} {license.MandatoryElements.FamilyName}");
            Console.WriteLine($"Date of birth: {license.MandatoryElements.DateOfBirth:yyyy-MM-dd}");
            Console.WriteLine($"State: {license.MandatoryElements.AddressState}");
            Console.WriteLine($"ZFA: {license.JurisdictionSpecificSubfile["ZFA"]?.Value}");
        }
        catch (Exception)
        {
            Console.WriteLine("Not a driver license barcode");
        }
    }
}
{{< /highlight >}}

```text
Number: 99999999
Name: SAMPLENAME SAMPLEFAMILYNAME
Date of birth: 1990-01-01
State: FL
ZFA: TEST
```

Real cards may not contain all the fields. For a missing field, text properties return *null*, dates return *DateTime.MinValue*, numbers return *0*, and enumerations return *None* or *NoInfo*. A text field can also contain the value *NONE*, which means that the issuer has no data for it.
