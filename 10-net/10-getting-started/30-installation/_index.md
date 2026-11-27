---
title: Installation
type: docs
weight: 30
url: /net/getting-started/installation/
---

# Installation

Use a project targeting .NET 10 for this release. Install the core `Aspose.Medical` package for DICOM processing, DIMSE networking, DICOMweb clients, or hosting-neutral DICOMweb services. For an ASP.NET Core DICOMweb server, install `Aspose.Medical.Dicom.Web.AspNetCore`; it restores the compatible core package automatically.

## Installing via NuGet

### Installing in Visual Studio

1. Open your project in Visual Studio.
2. Open the NuGet Package Manager by navigating to:
   - Tools > NuGet Package Manager > Manage NuGet Packages for Solution...
3. Search for Aspose.Medical in the NuGet Package Manager.
4. Select the package from the search results and click Install.
5. Confirm the installation and wait for the process to complete.

### Installing via Terminal

1. Open a terminal or command prompt.
2. Navigate to the directory containing your project.
3. Run the following command:
   - `dotnet add package Aspose.Medical`

## ASP.NET Core DICOMweb hosting

In an ASP.NET Core project targeting .NET 10, install the separate [bridge package](https://www.nuget.org/packages/Aspose.Medical.Dicom.Web.AspNetCore):

```shell
dotnet add package Aspose.Medical.Dicom.Web.AspNetCore
```

A separate core installation command is unnecessary: the bridge declares an exact `Aspose.Medical` dependency. If the project already references the core package directly, align its version with the bridge's dependency requirement. Follow the bridge [requirements, dependency, licensing, and server setup guide]({{< ref "/10-net/20-developer-guide/110-dicomweb/40-aspnet-core" >}}).



## Installing from ZIP

1. Download the ZIP file containing the Aspose.Medical for .NET library from the [official Aspose website](https://releases.aspose.com/medical/net/).
2. Extract the contents of the ZIP file to a folder on your system.
3. Add a reference to the extracted DLL in your .NET project:
   - In Visual Studio, right-click your project in the Solution Explorer and select Add Reference.
   - Browse to the extracted folder, select the DLL, and click OK.
4. Verify the .NET runtime requirements on the [requirements page]({{< ref "/10-net/10-getting-started/20-requirements" >}}). For the separate ASP.NET Core bridge, use NuGet installation above to restore its exact core dependency.

