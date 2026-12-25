---
title: Generate Barcodes with Custom Code in Power BI Report Server
type: docs
weight: 20
url: /reportingservices/custom-code-in-power-bi-report-server/
---

This guide describes how to use **Aspose.BarCode for Reporting Services** with **Microsoft Power BI Report Server (PBIRS)** by generating a barcode in embedded report code (Custom Code) and displaying it with the standard **Image** report item.

The report does not contain the Aspose `BarcodeGenerator` visual component. To use the visual component, see [Use BarcodeGenerator Visual Component in Power BI Report Server](/barcode/reportingservices/barcodegenerator-visual-component-in-power-bi-report-server/).

This guide applies only to Power BI Report Server. It does not cover Power BI Desktop or the Power BI service.

After you complete the guide, you can:

- generate a barcode from embedded VB.NET report code and display it in a standard RDL `Image` item;
- see the barcode in Visual Studio Preview;
- deploy the report to Power BI Report Server and view the barcode in the PBIRS web portal.

## Tested Configuration

The procedure in this guide is tested with the following configuration:

| Component | Version |
|---|---|
| Aspose.BarCode for Reporting Services | 26.9 |
| Power BI Report Server | September 2026 (version 1.27.9770.30560, build 15.0.1122.95) |
| Visual Studio | Visual Studio 2026 Community with the Microsoft Reporting Services Projects extension |

In this configuration, the barcode is rendered in Visual Studio Preview and in the PBIRS web portal.

{{% alert color="primary" %}}
**Note:** Other PBIRS releases may require a different Aspose.BarCode assembly or additional configuration.
{{% /alert %}}

## How This Workflow Works

1. The RDL report contains embedded VB.NET code.
2. The code creates an `Aspose.BarCode.Generation.BarcodeGenerator` object.
3. Aspose.BarCode generates the barcode image in memory.
4. The code returns the image as a byte array (`Byte()`).
5. A standard Reporting Services `Image` item displays the returned image.

{{< highlight txt >}}
Embedded VB.NET code
        ↓
Aspose.BarCode
        ↓
PNG image as a byte array
        ↓
Standard RDL Image item
{{< /highlight >}}

The general Aspose workflow is described here:

- [BarcodeGenerator Class](/barcode/reportingservices/barcodegenerator-class/)

## Prerequisites

The configuration involves two environments, which can be on the same computer or on different computers:

- the **report server computer**, where Power BI Report Server is installed;
- the **development computer**, where Visual Studio is installed and reports are designed.

You need local administrator rights on both.

On the report server computer:

1. **Power BI Report Server** with a configured report server database, Web Service URL, and web portal URL
2. **SQL Server Database Engine** that hosts the PBIRS report server database (it can be on another computer)

On the development computer:

1. **Visual Studio 2026**
2. [Microsoft Reporting Services Projects 2022](https://marketplace.visualstudio.com/items?itemName=ProBITools.MicrosoftReportProjectsforVisualStudio2022) extension, which also supports Visual Studio 2026
3. **Aspose.BarCode for Reporting Services 26.9 or later**

The default PBIRS URLs are:

{{< highlight txt >}}
http://<server-name>/ReportServer    (Web Service URL)
http://<server-name>/Reports         (web portal URL)
{{< /highlight >}}

The protocol, port, and virtual directory names can be different in your installation. You can find the actual URLs in **Report Server Configuration Manager**. Open both URLs in a browser and make sure that they work before you continue.

Install Aspose.BarCode for Reporting Services with the MSI package:

- [Install with MSI Installer](/barcode/reportingservices/install-with-msi-installer/)

The report server computer needs only the Aspose.BarCode server assembly. If the report server and Visual Studio are on different computers, either install the MSI package on the report server computer too, or copy the assembly from the computer where the package is installed.

If you use a commercial or temporary license, configure it according to:

- [Install License](/barcode/reportingservices/install-license/)

### Paths used in this guide

This guide uses the following placeholders. Replace them with the paths from your installation.

| Placeholder | Description | Default path |
|---|---|---|
| `<ASPOSE_INSTALL_DIR>` | Aspose.BarCode for Reporting Services installation directory | `C:\Program Files (x86)\Aspose\Aspose.BarCode for Reporting Services` |
| `<PBIRS_ROOT>` | Power BI Report Server instance directory | `C:\Program Files\Microsoft Power BI Report Server\PBIRS` |
| `<VS_IDE_DIR>` | Visual Studio 2026 IDE directory | `C:\Program Files\Microsoft Visual Studio\18\<Edition>\Common7\IDE` |

In `<VS_IDE_DIR>`, `<Edition>` is `Community`, `Professional`, or `Enterprise`. If Visual Studio is installed to a custom location, use that location instead of `C:\Program Files\Microsoft Visual Studio\18\<Edition>`.

## Configure Power BI Report Server

Perform the steps in this section on the report server computer.

{{% alert color="primary" %}}
**Note:** In a scale-out deployment, repeat these steps on every report server node.
{{% /alert %}}

### Copy the server assembly

The report server must be able to load `Aspose.BarCode.ReportingServices.dll`.

For Power BI Report Server, use the SSRS 2022 build of the assembly:

{{< highlight txt >}}
<ASPOSE_INSTALL_DIR>\Bin\SSRS2022\Aspose.BarCode.ReportingServices.dll
{{< /highlight >}}

Copy this DLL to:

{{< highlight txt >}}
<PBIRS_ROOT>\ReportServer\bin
{{< /highlight >}}

The general Aspose server installation procedure is described here:

- [Manual Package Installation for SSRS](/barcode/reportingservices/manual-package-installation-for-ssrs/)

For PBIRS, use the PBIRS directories from this guide instead of the SSRS directories from that article.

### Back up the policy file

The next two steps change the same policy file:

{{< highlight txt >}}
<PBIRS_ROOT>\ReportServer\rssrvpolicy.config
{{< /highlight >}}

Before you edit it, create a backup copy. Run PowerShell as Administrator. Change the path in the first line if PBIRS is not installed to the default directory.

{{< highlight powershell >}}
$dir = "C:\Program Files\Microsoft Power BI Report Server\PBIRS\ReportServer"
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"

Copy-Item "$dir\rssrvpolicy.config" "$dir\rssrvpolicy.config.$stamp.bak"
{{< /highlight >}}

The time stamp in the file name keeps the original backup if you run the commands again.

### Grant FullTrust to report expressions

Embedded report code runs with the permissions of the `Report_Expressions_Default_Permissions` code group. To call Aspose.BarCode, this code group needs the `FullTrust` permission set.

{{% alert color="primary" %}}
**Important:** `Report_Expressions_Default_Permissions` applies to the expressions and embedded code of **all** reports on the report server, not only to reports that use Aspose.BarCode. After this change, the code of any deployed report runs with full trust. Make sure that only trusted users can publish reports to the server.
{{% /alert %}}

In `rssrvpolicy.config`, find the code group with the following name:

{{< highlight xml >}}
Name="Report_Expressions_Default_Permissions"
{{< /highlight >}}

Its `PermissionSetName` attribute has a more restrictive value. For example, in PBIRS September 2026:

{{< highlight xml >}}
PermissionSetName="UnmanagedCodeAndExecution"
{{< /highlight >}}

Change only this attribute to:

{{< highlight xml >}}
PermissionSetName="FullTrust"
{{< /highlight >}}

Do not change the name of the code group or its membership condition.

Aspose also documents the FullTrust requirement for Custom Code:

- [BarcodeGenerator Class — Tips and Tricks](/barcode/reportingservices/barcodegenerator-class/#tips-and-tricks)
- [Possible Issues with Custom Code](/barcode/reportingservices/possible-issues-with-custom-code/)

### Grant the Aspose assembly FullTrust

The Aspose assembly also needs the `FullTrust` permission set. In the same `rssrvpolicy.config` file, find the code group with the description `This code group grants MyComputer code Execution permission.` and add the following code group inside it, after the existing nested code groups:

{{< highlight xml >}}
<CodeGroup class="UnionCodeGroup" version="1" PermissionSetName="FullTrust" Name="BarcodeGenerator" Description="Aspose.BarCode for Reporting Services">
	<IMembershipCondition class="StrongNameMembershipCondition" version="1" PublicKeyBlob="00240000048000009400000006020000002400005253413100040000010001005542E99CECD28842DAD186257B2C7B6AE9B5947E51E0B17B4AC6D8CECD3E01C4D20658C5E4EA1B9A6C8F854B2D796C4FDE740DAC65E834167758CFF283EED1BE5C9A812022B015A902E0B97D4E95569EB8C0971834744E633D9CB4C4A6D8EDA03C12F486E13A1A0CB1AA101AD94943236384CBBF5C679944B994DE9546E493BF"/>
</CodeGroup>
{{< /highlight >}}

If you have already configured the `BarcodeGenerator` visual component, this code group is already present. Do not add it again.

The `PublicKeyBlob` value is the public strong-name key of the Aspose assembly. It is not a license key and it is not secret information.

The position of this code group in the file is shown in [Manual Package Installation for SSRS](/barcode/reportingservices/manual-package-installation-for-ssrs/#add-permission-to-execute).

### Validate the PBIRS configuration file

Before you restart PBIRS, verify that the edited file is valid XML:

{{< highlight powershell >}}
$dir = "C:\Program Files\Microsoft Power BI Report Server\PBIRS\ReportServer"

[xml](Get-Content "$dir\rssrvpolicy.config") | Out-Null

"OK"
{{< /highlight >}}

If PowerShell prints `OK` without an XML parsing error, continue.

### Restart PBIRS

{{% alert color="primary" %}}
**Note:** Restarting the service interrupts all users of the report server. On a production server, restart the service during a maintenance window.
{{% /alert %}}

Run PowerShell as Administrator:

{{< highlight powershell >}}
Restart-Service PowerBIReportServer
{{< /highlight >}}

`PowerBIReportServer` is the default name of the PBIRS Windows service.

After the service starts, open the Web Service URL and the web portal URL again and make sure that both pages open.

## Configure Visual Studio 2026

Perform the steps in this section on the development computer.

### Copy the Visual Studio assembly

Aspose.BarCode for Reporting Services 26.9 and later contains a Visual Studio 2026 build of the assembly:

{{< highlight txt >}}
<ASPOSE_INSTALL_DIR>\Bin\VS2026SSRS16\Aspose.BarCode.ReportingServices.dll
{{< /highlight >}}

Copy this DLL to **both** of the following directories:

{{< highlight txt >}}
<VS_IDE_DIR>\CommonExtensions\Microsoft\SSRS
<VS_IDE_DIR>\PrivateAssemblies
{{< /highlight >}}

The first directory is the Reporting Services extension directory, which is used by Visual Studio Preview. The second directory makes the assembly available to the Visual Studio deployment process.

Both directories must contain the same version of the DLL.

Without the DLL in `PrivateAssemblies`, Visual Studio Preview may work, but deployment can fail with the `pvInvalidDefinition` error. See [Deployment fails with `pvInvalidDefinition`](#deployment-fails-with-pvinvaliddefinition).

The standard Aspose Visual Studio installation procedure is described here:

- [Manual Package Installation for VS](/barcode/reportingservices/manual-package-installation-for-vs/)

### Configure preview permissions

Visual Studio Preview uses its own policy file. The embedded code and the Aspose assembly need the same `FullTrust` permissions there.

Create a backup copy of the policy file. Run PowerShell as Administrator and change the path in the first line according to your Visual Studio edition and installation directory.

{{< highlight powershell >}}
$dir = "C:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\CommonExtensions\Microsoft\SSRS"
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"

Copy-Item "$dir\RSPreviewPolicy.config" "$dir\RSPreviewPolicy.config.$stamp.bak"
{{< /highlight >}}

Edit:

{{< highlight txt >}}
<VS_IDE_DIR>\CommonExtensions\Microsoft\SSRS\RSPreviewPolicy.config
{{< /highlight >}}

Find the code group with the following name:

{{< highlight xml >}}
Name="Report_Expressions_Default_Permissions"
{{< /highlight >}}

By default, it uses:

{{< highlight xml >}}
PermissionSetName="Execution"
{{< /highlight >}}

Change it to:

{{< highlight xml >}}
PermissionSetName="FullTrust"
{{< /highlight >}}

Then find the code group with the description `This code group grants MyComputer code Execution permission.` and add the same `BarcodeGenerator` code group inside it, if it is not already present:

{{< highlight xml >}}
<CodeGroup class="UnionCodeGroup" version="1" PermissionSetName="FullTrust" Name="BarcodeGenerator" Description="Aspose.BarCode for Reporting Services">
	<IMembershipCondition class="StrongNameMembershipCondition" version="1" PublicKeyBlob="00240000048000009400000006020000002400005253413100040000010001005542E99CECD28842DAD186257B2C7B6AE9B5947E51E0B17B4AC6D8CECD3E01C4D20658C5E4EA1B9A6C8F854B2D796C4FDE740DAC65E834167758CFF283EED1BE5C9A812022B015A902E0B97D4E95569EB8C0971834744E633D9CB4C4A6D8EDA03C12F486E13A1A0CB1AA101AD94943236384CBBF5C679944B994DE9546E493BF"/>
</CodeGroup>
{{< /highlight >}}

The change for report expressions is also described here:

- [BarcodeGenerator Class — Tips and Tricks](/barcode/reportingservices/barcodegenerator-class/#tips-and-tricks)

### Validate the Visual Studio configuration file

Verify that the edited file is valid XML:

{{< highlight powershell >}}
$dir = "C:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\CommonExtensions\Microsoft\SSRS"

[xml](Get-Content "$dir\RSPreviewPolicy.config") | Out-Null

"OK"
{{< /highlight >}}

If PowerShell prints `OK` without an XML parsing error, close all Visual Studio instances and start Visual Studio again.

## Create a Report

Create a new report in a **Report Server Project**, for example `CustomCodeTest.rdl`.

Right-click the report design area and select **Report Properties**.

## Add Assembly References

In the **Report Properties** dialog, open the **References** page.

Add the following assemblies:

{{< highlight txt >}}
Aspose.BarCode.ReportingServices
System.Drawing, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a
{{< /highlight >}}

These are the references used by the Aspose Custom Code workflow. See:

- [BarcodeGenerator Class — How to Generate Barcode Label with Custom Code](/barcode/reportingservices/barcodegenerator-class/#how-to-generate-barcode-label-with-custom-code)

## Add the Embedded Barcode Generation Code

In the **Report Properties** dialog, open the **Code** page.

Add the following code:

{{< highlight vb >}}
Public Function GetBarcodeImage(ByVal codetext As String) As Byte()
    Dim builder As New Aspose.BarCode.Generation.BarcodeGenerator(
        Aspose.BarCode.Generation.EncodeTypes.QR,
        codetext)

    builder.Parameters.Resolution = 300

    Dim bitmap As System.Drawing.Bitmap = builder.GenerateBarCodeImage()
    Dim ms As New System.IO.MemoryStream
    bitmap.Save(ms, System.Drawing.Imaging.ImageFormat.Png)

    Return ms.ToArray()
End Function
{{< /highlight >}}

This example creates a QR Code at 300 DPI and returns it as PNG binary data.

The Aspose documentation uses the same approach with the BMP format:

- [BarcodeGenerator Class](/barcode/reportingservices/barcodegenerator-class/#how-to-generate-barcode-label-with-custom-code)

PNG is a good default for barcode images because it is lossless and normally much smaller than BMP.

## Add the Standard Image Report Item

Drag the standard **Image** item from the Toolbox to the report.

In the **Image Properties** dialog, set the following values:

| Setting | Value |
|---|---|
| Select the image source | `Database` |
| Use this field | the expression `=Code.GetBarcodeImage("CUSTOM-CODE-TEST-123")` |
| Use this MIME type | `image/png` |

To enter the expression, click the **fx** button next to **Use this field**. After that, the field shows `«Expr»` instead of the expression text.

<img style="border:1px solid black;" src="custom_code_image_properties.png" alt="Image Properties dialog" />

The MIME type must match the format that the code returns. If the code saves the image as BMP instead of PNG, use `image/bmp`.

## Test in Visual Studio Preview

Open the **Preview** tab.

Expected result: the barcode is displayed.

If Preview fails with an expression error, see [Preview fails with an expression error](#preview-fails-with-an-expression-error).

## Deploy the Report to Power BI Report Server

Open the Report Server Project properties and set `TargetServerURL` to the PBIRS **Web Service URL** (not the web portal URL):

{{< highlight txt >}}
TargetServerURL = http://<server-name>/ReportServer
{{< /highlight >}}

Deploy the project.

A successful deployment finishes with a result similar to:

{{< highlight txt >}}
Deploy complete -- 0 errors, 0 warnings
{{< /highlight >}}

Open the PBIRS web portal:

{{< highlight txt >}}
http://<server-name>/Reports
{{< /highlight >}}

Open the deployed report.

Expected result: the barcode is displayed.

<img style="border:1px solid black;" src="custom_code_portal.png" alt="Report with a Custom Code barcode in the PBIRS web portal" />

If the image is empty, see [The image is empty in the PBIRS web portal](#the-image-is-empty-in-the-pbirs-web-portal).

For production use, also validate the export formats that your application requires.

## Use Dataset Values

The fixed value in the expression can be replaced with a dataset field. For example:

{{< highlight vb >}}
=Code.GetBarcodeImage(Fields!Serial.Value)
{{< /highlight >}}

The Image item can be placed inside a table or another data region to generate one barcode for each row.

The standard Aspose Custom Code example demonstrates this approach:

- [BarcodeGenerator Class — How to Generate Barcode Label with Custom Code](/barcode/reportingservices/barcodegenerator-class/#how-to-generate-barcode-label-with-custom-code)

## Configuration Summary

### Power BI Report Server

| Item | Required state |
|---|---|
| `<PBIRS_ROOT>\ReportServer\bin\Aspose.BarCode.ReportingServices.dll` | SSRS 2022 build of the assembly is present |
| `<PBIRS_ROOT>\ReportServer\rssrvpolicy.config` | `Report_Expressions_Default_Permissions` uses `PermissionSetName="FullTrust"`; the `BarcodeGenerator` code group is present |

### Visual Studio

| Item | Required state |
|---|---|
| `<VS_IDE_DIR>\CommonExtensions\Microsoft\SSRS\Aspose.BarCode.ReportingServices.dll` | Visual Studio 2026 build of the assembly is present |
| `<VS_IDE_DIR>\PrivateAssemblies\Aspose.BarCode.ReportingServices.dll` | The same DLL is present |
| `<VS_IDE_DIR>\CommonExtensions\Microsoft\SSRS\RSPreviewPolicy.config` | `Report_Expressions_Default_Permissions` uses `PermissionSetName="FullTrust"`; the `BarcodeGenerator` code group is present |

### Report

| Item | Required state |
|---|---|
| Assembly references | `Aspose.BarCode.ReportingServices` and `System.Drawing, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a` |
| Image source | `Database` |
| Image value | `=Code.GetBarcodeImage(...)` |
| Image MIME type | `image/png` |

## After Upgrading PBIRS or Visual Studio

An upgrade of Power BI Report Server, Visual Studio, or the Microsoft Reporting Services Projects extension can replace the policy files or remove the Aspose assembly.

After an upgrade, check the items from [Configuration Summary](#configuration-summary) on the upgraded side. If something is missing, repeat the corresponding section of this guide.

## Troubleshooting

### Preview fails with an expression error

Visual Studio Preview shows an error similar to:

{{< highlight txt >}}
[rsRuntimeErrorInExpression]
The Value expression for the image contains an error
{{< /highlight >}}

Make sure that `Report_Expressions_Default_Permissions` in `RSPreviewPolicy.config` uses `PermissionSetName="FullTrust"` and that the `BarcodeGenerator` code group is present, as described in [Configure preview permissions](#configure-preview-permissions), and that Visual Studio was restarted after the change.

### Deployment fails with `pvInvalidDefinition`

Visual Studio Preview works, but deployment fails with:

{{< highlight txt >}}
Error pvInvalidDefinition : The definition of the report '\CustomCodeTest.rdl' is invalid.
{{< /highlight >}}

Make sure that `Aspose.BarCode.ReportingServices.dll` is present in:

{{< highlight txt >}}
<VS_IDE_DIR>\PrivateAssemblies
{{< /highlight >}}

and that it is the same version as the DLL in `<VS_IDE_DIR>\CommonExtensions\Microsoft\SSRS`. Then restart Visual Studio and deploy the project again.

Aspose documents the same issue for Custom Code reports:

- [Possible Issues with Custom Code — Report with Custom Code cannot be Deployed](/barcode/reportingservices/possible-issues-with-custom-code/#report-with-custom-code-cannot-be-deployed)

### The image is empty in the PBIRS web portal

Deployment succeeds, but the Image item is empty when the report is opened in the PBIRS web portal.

Check both permissions in the server-side `rssrvpolicy.config`:

- `Report_Expressions_Default_Permissions` uses `PermissionSetName="FullTrust"`, as described in [Grant FullTrust to report expressions](#grant-fulltrust-to-report-expressions);
- the `BarcodeGenerator` code group is present, as described in [Grant the Aspose assembly FullTrust](#grant-the-aspose-assembly-fulltrust).

Then restart the service:

{{< highlight powershell >}}
Restart-Service PowerBIReportServer
{{< /highlight >}}

### PBIRS does not start after editing the configuration file

First, validate the XML file as described in [Validate the PBIRS configuration file](#validate-the-pbirs-configuration-file).

If necessary, restore the `.bak` copy that you created before the configuration change, and then restart the `PowerBIReportServer` service.

### Other issues

For other known issues of the Custom Code workflow, see:

- [Possible Issues with Custom Code](/barcode/reportingservices/possible-issues-with-custom-code/)
