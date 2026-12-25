---
title: Use BarcodeGenerator Visual Component in Power BI Report Server
type: docs
weight: 10
url: /reportingservices/barcodegenerator-visual-component-in-power-bi-report-server/
---

This guide describes how to use **Aspose.BarCode for Reporting Services** with **Microsoft Power BI Report Server (PBIRS)** by using the `BarcodeGenerator` custom report item.

This guide applies only to Power BI Report Server. It does not cover Power BI Desktop or the Power BI service.

To generate barcodes from embedded report code instead of the visual component, see [Generate Barcodes with Custom Code in Power BI Report Server](/barcode/reportingservices/custom-code-in-power-bi-report-server/).

After you complete the guide, you can:

- add `BarcodeGenerator` to an RDL report in Visual Studio and see the barcode in Visual Studio Preview;
- deploy the report to Power BI Report Server and view the barcode in the PBIRS web portal;
- export the report with the barcode from PBIRS.

## Tested Configuration

The procedure in this guide is tested with the following configuration:

| Component | Version |
|---|---|
| Aspose.BarCode for Reporting Services | 26.9 |
| Power BI Report Server | September 2026 (version 1.27.9770.30560, build 15.0.1122.95) |
| Visual Studio | Visual Studio 2026 Community with the Microsoft Reporting Services Projects extension |

In this configuration, the barcode is rendered in Visual Studio Preview, in the PBIRS web portal, and in PDF and Excel export.

{{% alert color="primary" %}}
**Note:** Other PBIRS releases may require a different Aspose.BarCode assembly or additional configuration. If you use another PBIRS release, see [Assembly version error on another PBIRS release](#assembly-version-error-on-another-pbirs-release).
{{% /alert %}}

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

For PBIRS installation and initial configuration, use the Microsoft guide:

- [Install Power BI Report Server](https://learn.microsoft.com/en-us/power-bi/report-server/install-report-server)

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
| `<VS_SSRS_DIR>` | Reporting Services extension directory of Visual Studio 2026 | `C:\Program Files\Microsoft Visual Studio\18\<Edition>\Common7\IDE\CommonExtensions\Microsoft\SSRS` |

In `<VS_SSRS_DIR>`, `<Edition>` is `Community`, `Professional`, or `Enterprise`. If Visual Studio is installed to a custom location, use that location instead of `C:\Program Files\Microsoft Visual Studio\18\<Edition>`.

## Why This Guide Uses Manual Configuration

Aspose.BarCode for Reporting Services normally uses **ConfigTool** to detect installed Reporting Services instances and configure them automatically.

If ConfigTool does not show your Power BI Report Server instance in the **Select from detected versions** list, configure the report server manually, as described in this guide. The guide also describes the manual configuration of Visual Studio 2026. If ConfigTool has already configured Visual Studio, check that the entries from this guide are present and do not add them again.

The manual setup uses the same configuration mechanism that Aspose.BarCode uses for SSRS:

- copy the correct `Aspose.BarCode.ReportingServices.dll`;
- register the `BarcodeGenerator` custom report item;
- grant the assembly the required execution permission.

The XML configuration is the same as for SSRS. The steps below contain the fragments that you need to add.

## Configure Power BI Report Server

Perform the steps in this section on the report server computer.

{{% alert color="primary" %}}
**Note:** In a scale-out deployment, repeat these steps on every report server node.
{{% /alert %}}

### Locate the PBIRS directories

The steps below use the following directories and files:

{{< highlight txt >}}
<PBIRS_ROOT>\ReportServer
<PBIRS_ROOT>\ReportServer\bin
<PBIRS_ROOT>\ReportServer\rsreportserver.config
<PBIRS_ROOT>\ReportServer\rssrvpolicy.config
{{< /highlight >}}

### Back up the PBIRS configuration

Before you change the configuration, create backup copies of both configuration files.

Run PowerShell as Administrator. Change the path in the first line if PBIRS is not installed to the default directory.

{{< highlight powershell >}}
$dir = "C:\Program Files\Microsoft Power BI Report Server\PBIRS\ReportServer"
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"

Copy-Item "$dir\rsreportserver.config" "$dir\rsreportserver.config.$stamp.bak"
Copy-Item "$dir\rssrvpolicy.config" "$dir\rssrvpolicy.config.$stamp.bak"
{{< /highlight >}}

The time stamp in the file name keeps the original backup if you run the commands again.

### Copy the server assembly

For Power BI Report Server, use the SSRS 2022 build of the assembly:

{{< highlight txt >}}
<ASPOSE_INSTALL_DIR>\Bin\SSRS2022\Aspose.BarCode.ReportingServices.dll
{{< /highlight >}}

The Aspose.BarCode package does not contain a separate PBIRS build. For details about how PBIRS loads the SSRS 2022 build, see [Assembly version error on another PBIRS release](#assembly-version-error-on-another-pbirs-release).

Copy this DLL to:

{{< highlight txt >}}
<PBIRS_ROOT>\ReportServer\bin
{{< /highlight >}}

The general Aspose procedure for selecting and copying the server assembly is described here:

- [Manual Package Installation for SSRS — Locate dll directory](/barcode/reportingservices/manual-package-installation-for-ssrs/#locate-dll-directory)
- [Manual Package Installation for SSRS — Locate and copy dll to Report Server installation directory](/barcode/reportingservices/manual-package-installation-for-ssrs/#locate-and-copy-dll-to-report-server-installation-directory)

For PBIRS, use the PBIRS directories listed above instead of the SSRS directories from that article.

### Register `BarcodeGenerator` in PBIRS

Edit:

{{< highlight txt >}}
<PBIRS_ROOT>\ReportServer\rsreportserver.config
{{< /highlight >}}

Register the Aspose `BarcodeGenerator` custom report item inside the existing `<Extensions>` section.

Add the following fragment:

{{< highlight xml >}}
<ReportItems>
	<ReportItem Name="BarcodeGenerator" Type="Aspose.BarCode.ReportingServices.BarCodeReportItem, Aspose.BarCode.ReportingServices"/>
</ReportItems>
{{< /highlight >}}

The position of this fragment in the file is shown in:

- [Manual Package Installation for SSRS — Register Visual Component](/barcode/reportingservices/manual-package-installation-for-ssrs/#register-visual-component)

Do not create a second `<Extensions>` section. If the section already contains `<ReportItems>`, add only the `<ReportItem>` element to it.

### Grant the Aspose assembly FullTrust

Edit:

{{< highlight txt >}}
<PBIRS_ROOT>\ReportServer\rssrvpolicy.config
{{< /highlight >}}

Find the code group with the description `This code group grants MyComputer code Execution permission.` and add the following code group inside it, after the existing nested code groups:

{{< highlight xml >}}
<CodeGroup class="UnionCodeGroup" version="1" PermissionSetName="FullTrust" Name="BarcodeGenerator" Description="Aspose.BarCode for Reporting Services">
	<IMembershipCondition class="StrongNameMembershipCondition" version="1" PublicKeyBlob="00240000048000009400000006020000002400005253413100040000010001005542E99CECD28842DAD186257B2C7B6AE9B5947E51E0B17B4AC6D8CECD3E01C4D20658C5E4EA1B9A6C8F854B2D796C4FDE740DAC65E834167758CFF283EED1BE5C9A812022B015A902E0B97D4E95569EB8C0971834744E633D9CB4C4A6D8EDA03C12F486E13A1A0CB1AA101AD94943236384CBBF5C679944B994DE9546E493BF"/>
</CodeGroup>
{{< /highlight >}}

If ConfigTool has already added this code group, do not add it again.

The position of this code group in the file is shown in:

- [Manual Package Installation for SSRS — Add Permission to Execute](/barcode/reportingservices/manual-package-installation-for-ssrs/#add-permission-to-execute)

The `PublicKeyBlob` in this configuration is the public strong-name key of the Aspose assembly. It is not a license key and it is not secret information.

### Validate the PBIRS configuration files

Before you restart PBIRS, verify that both edited files are valid XML:

{{< highlight powershell >}}
$dir = "C:\Program Files\Microsoft Power BI Report Server\PBIRS\ReportServer"

[xml](Get-Content "$dir\rsreportserver.config") | Out-Null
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

After the service starts, open the Web Service URL and the web portal URL again:

{{< highlight txt >}}
http://<server-name>/ReportServer
http://<server-name>/Reports
{{< /highlight >}}

If both pages open, the service has started. The test report below verifies the barcode configuration.

## Configure Visual Studio 2026

Perform the steps in this section on the development computer.

The server configuration is not enough to create or edit a report with the `BarcodeGenerator` visual component. Visual Studio also needs the Aspose design-time integration.

### Locate the Reporting Services extension directory

The Reporting Services extension directory of Visual Studio 2026 is `<VS_SSRS_DIR>`:

{{< highlight txt >}}
C:\Program Files\Microsoft Visual Studio\18\<Edition>\Common7\IDE\CommonExtensions\Microsoft\SSRS
{{< /highlight >}}

The directory contains files such as:

{{< highlight txt >}}
RSReportDesigner.config
RSPreviewPolicy.config
Microsoft.ReportingServices.Design.dll
{{< /highlight >}}

If the directory does not exist, make sure that the Microsoft Reporting Services Projects extension is installed.

### Back up the Visual Studio configuration

Run PowerShell as Administrator. Change the path in the first line according to your Visual Studio edition and installation directory.

{{< highlight powershell >}}
$dir = "C:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\CommonExtensions\Microsoft\SSRS"
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"

Copy-Item "$dir\RSReportDesigner.config" "$dir\RSReportDesigner.config.$stamp.bak"
Copy-Item "$dir\RSPreviewPolicy.config" "$dir\RSPreviewPolicy.config.$stamp.bak"
{{< /highlight >}}

### Copy the Visual Studio assembly

Aspose.BarCode for Reporting Services 26.9 and later contains a Visual Studio 2026 build of the assembly:

{{< highlight txt >}}
<ASPOSE_INSTALL_DIR>\Bin\VS2026SSRS16\Aspose.BarCode.ReportingServices.dll
{{< /highlight >}}

Copy this DLL to the Visual Studio Reporting Services extension directory:

{{< highlight txt >}}
<VS_SSRS_DIR>
{{< /highlight >}}

The general Aspose procedure is described in:

- [Manual Package Installation for VS — Locate dll directory](/barcode/reportingservices/manual-package-installation-for-vs/#locate-dll-directory)
- [Manual Package Installation for VS — Locate and copy dll to Reporting Services Extension directory](/barcode/reportingservices/manual-package-installation-for-vs/#locate-and-copy-dll-to-reporting-services-extension-directory)

For Visual Studio 2026, use the `VS2026SSRS16` assembly and the `<VS_SSRS_DIR>` directory described above.

### Register the visual component

Edit:

{{< highlight txt >}}
<VS_SSRS_DIR>\RSReportDesigner.config
{{< /highlight >}}

Register both:

- the `BarcodeGenerator` report item designer;
- the `BarcodeGenerator` report item.

Add the following fragments inside the existing `<Extensions>` section:

{{< highlight xml >}}
<ReportItemDesigner>
	<ReportItem Name="BarcodeGenerator" Type="Aspose.BarCode.ReportingServices.BarCodeReportItemDesigner, Aspose.BarCode.ReportingServices"/>
</ReportItemDesigner>
<ReportItems>
	<ReportItem Name="BarcodeGenerator" Type="Aspose.BarCode.ReportingServices.BarCodeReportItem, Aspose.BarCode.ReportingServices"/>
</ReportItems>
{{< /highlight >}}

The position of these fragments in the file is shown in:

- [Manual Package Installation for VS — Register Visual Component](/barcode/reportingservices/manual-package-installation-for-vs/#register-visual-component)

If the section already contains `<ReportItemDesigner>` or `<ReportItems>`, add only the corresponding `<ReportItem>` element to it.

### Configure preview permission

Edit:

{{< highlight txt >}}
<VS_SSRS_DIR>\RSPreviewPolicy.config
{{< /highlight >}}

Find the code group with the description `This code group grants MyComputer code Execution permission.` and add the following code group inside it, after the existing nested code groups:

{{< highlight xml >}}
<CodeGroup class="UnionCodeGroup" version="1" PermissionSetName="FullTrust" Name="BarcodeGenerator" Description="Aspose.BarCode for Reporting Services">
	<IMembershipCondition class="StrongNameMembershipCondition" version="1" PublicKeyBlob="00240000048000009400000006020000002400005253413100040000010001005542E99CECD28842DAD186257B2C7B6AE9B5947E51E0B17B4AC6D8CECD3E01C4D20658C5E4EA1B9A6C8F854B2D796C4FDE740DAC65E834167758CFF283EED1BE5C9A812022B015A902E0B97D4E95569EB8C0971834744E633D9CB4C4A6D8EDA03C12F486E13A1A0CB1AA101AD94943236384CBBF5C679944B994DE9546E493BF"/>
</CodeGroup>
{{< /highlight >}}

If ConfigTool has already added this code group, do not add it again.

The position of this code group in the file is shown in:

- [Manual Package Installation for VS — Add Permission to Execute](/barcode/reportingservices/manual-package-installation-for-vs/#add-permission-to-execute)

The same article also describes an additional permission change for **Custom Code**. This guide covers only the `BarcodeGenerator` visual component. For Custom Code, see [Generate Barcodes with Custom Code in Power BI Report Server](/barcode/reportingservices/custom-code-in-power-bi-report-server/).

### Validate the Visual Studio configuration files

Verify that both edited files are valid XML:

{{< highlight powershell >}}
$dir = "C:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\CommonExtensions\Microsoft\SSRS"

[xml](Get-Content "$dir\RSReportDesigner.config") | Out-Null
[xml](Get-Content "$dir\RSPreviewPolicy.config") | Out-Null

"OK"
{{< /highlight >}}

If PowerShell prints `OK` without an XML parsing error, close all Visual Studio instances and start Visual Studio again.

## Add `BarcodeGenerator` to the Visual Studio Toolbox

The component may not appear in the Toolbox automatically after the DLL and the configuration files are installed. In this case, add it manually.

Create or open a **Report Server Project**, open an `.rdl` report, and add `BarcodeGenerator` to the Toolbox.

Use the standard Aspose procedure:

- [Add Visual Component to Toolbox — Choose Items](/barcode/reportingservices/add-visual-component-to-toolbox/#add-visual-component-to-toolbox-by-choose-items)

For Visual Studio 2026, browse to:

{{< highlight txt >}}
<VS_SSRS_DIR>\Aspose.BarCode.ReportingServices.dll
{{< /highlight >}}

Select **Aspose BarcodeGenerator** from the **.NET Framework Components** list.

After this, `BarcodeGenerator` is available in the Toolbox.

## Create a Test Report

Create a new report, for example `BarcodeTest.rdl`.

Drag `BarcodeGenerator` from the Toolbox to the report.

For a basic test, set:

{{< highlight txt >}}
CodeText = POWER-BI-TEST-123
{{< /highlight >}}

You can keep the other properties at their default values.

<img style="border:1px solid black;" src="visual_component_design.png" alt="BarcodeGenerator visual component in Visual Studio 2026" />

For more information about using and configuring the visual component, see:

- [BarcodeGenerator Visual Component](/barcode/reportingservices/barcodegenerator-visual-component/)

Open the **Preview** tab.

Expected result: the barcode is rendered without an error.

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

Expected result: the barcode is rendered by Power BI Report Server.

<img style="border:1px solid black;" src="visual_component_portal.png" alt="Report with the BarcodeGenerator visual component in the PBIRS web portal" />

## Validate Export

Export the report from the PBIRS web portal, for example to PDF and Excel, and make sure that the exported file contains the barcode.

This confirms that the barcode is not only visible in the interactive report viewer but is also processed by the PBIRS export renderers.

For production use, validate all export formats that your application requires.

## Data-Bound Barcodes

After the basic test works, `CodeText` can use an RDL expression and a dataset field instead of a fixed value.

For example, a `BarcodeGenerator` can be placed inside a table and generate one barcode for each row.

Use the existing Aspose guide:

- [Display Barcodes from Dataset](/barcode/reportingservices/display-barcodes-from-dataset/)

This works with the same PBIRS server configuration that is described above.

## Report Builder Limitation

For full support of the Aspose custom report item, create and edit reports in Visual Studio with the Microsoft Reporting Services Projects extension.

Microsoft Report Builder has limitations when working with custom report items and custom assemblies.

See:

- [Microsoft Report Builder and Aspose.BarCode for Reporting Services](/barcode/reportingservices/microsoft-report-builder-and-aspose-barcode-for-reporting-services/)

A report created in Visual Studio can still be deployed to PBIRS and rendered by the server.

## After Upgrading PBIRS or Visual Studio

An upgrade of Power BI Report Server, Visual Studio, or the Microsoft Reporting Services Projects extension can replace the configuration files or remove the Aspose assembly.

After an upgrade, make sure that `Aspose.BarCode.ReportingServices.dll` and the Aspose entries in the configuration files are still present on the upgraded side. If they are missing, repeat the corresponding section of this guide.

## Troubleshooting

### ConfigTool does not show Power BI Report Server

Use the manual configuration described in this guide, with the following assemblies:

{{< highlight txt >}}
Server DLL:        <ASPOSE_INSTALL_DIR>\Bin\SSRS2022\Aspose.BarCode.ReportingServices.dll
Visual Studio DLL: <ASPOSE_INSTALL_DIR>\Bin\VS2026SSRS16\Aspose.BarCode.ReportingServices.dll
{{< /highlight >}}

### PBIRS does not start after editing a configuration file

First, validate the XML files as described in [Validate the PBIRS configuration files](#validate-the-pbirs-configuration-files).

If necessary, restore the `.bak` copies that you created before the configuration changes.

Then restart the service:

{{< highlight powershell >}}
Restart-Service PowerBIReportServer
{{< /highlight >}}

### Visual Studio does not show `BarcodeGenerator`

Make sure that:

- the Aspose DLL is present in `<VS_SSRS_DIR>`;
- `RSReportDesigner.config` contains the Aspose registration;
- `RSPreviewPolicy.config` contains the Aspose FullTrust code group;
- Visual Studio was restarted after the configuration change.

Then add the component manually with **Toolbox → Choose Items → .NET Framework Components → Browse**.

See:

- [Add Visual Component to Toolbox](/barcode/reportingservices/add-visual-component-to-toolbox/)

### Visual Studio Preview works, but PBIRS does not render the barcode

Visual Studio and PBIRS use separate copies of the assembly and separate configuration files.

Check the PBIRS side again:

{{< highlight txt >}}
<PBIRS_ROOT>\ReportServer\bin\Aspose.BarCode.ReportingServices.dll
<PBIRS_ROOT>\ReportServer\rsreportserver.config
<PBIRS_ROOT>\ReportServer\rssrvpolicy.config
{{< /highlight >}}

Then restart the `PowerBIReportServer` service.

If the barcode is still missing, check the latest `ReportingServicesService_*.log` file in `<PBIRS_ROOT>\LogFiles`. The following error means that the Aspose assembly does not have the `FullTrust` permission:

{{< highlight txt >}}
An error has occurred during processing of the CustomReportItem 'BarcodeGenerator1' with the 'BarcodeGenerator' extension. System.Security.SecurityException: That assembly does not allow partially trusted callers.
{{< /highlight >}}

In this case, check the `BarcodeGenerator` code group in `rssrvpolicy.config`, as described in [Grant the Aspose assembly FullTrust](#grant-the-aspose-assembly-fulltrust).

### Assembly version error on another PBIRS release

The Aspose.BarCode SSRS 2022 assembly references the SSRS 2022 version of the Reporting Services processing assembly:

{{< highlight txt >}}
Microsoft.ReportingServices.ProcessingCore, Version=2022.1.0.0
{{< /highlight >}}

Power BI Report Server provides a newer version of this assembly. For example, PBIRS September 2026 provides:

{{< highlight txt >}}
Microsoft.ReportingServices.ProcessingCore, Version=2026.9.0.0
{{< /highlight >}}

PBIRS contains an assembly binding redirect that maps older supported `ProcessingCore` versions to the installed version. This redirect allows PBIRS to load the Aspose.BarCode SSRS 2022 assembly.

If a different PBIRS release reports an assembly load error, check its binding redirect before you assume that the Aspose assembly is incompatible:

{{< highlight powershell >}}
$dir = "C:\Program Files\Microsoft Power BI Report Server\PBIRS\ReportServer"

Select-String `
  -Path "$dir\web.config" `
  -Pattern "Microsoft.ReportingServices.ProcessingCore" `
  -Context 1,3
{{< /highlight >}}
