---
title: Requirements
type: docs
weight: 20
url: /net/getting-started/requirements/
---

# Environment Requirements for Aspose.Medical for .NET

To use Aspose.Medical for .NET effectively, ensure your development and runtime environment meet the following requirements:

1. .NET Version

   - This release targets `net10.0`. Install the [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) for development. Framework-dependent applications require the corresponding .NET runtime; self-contained deployments include it.

2. Supported Operating Systems

   - Use a Windows, Linux, or macOS version and architecture supported by .NET 10. Check Microsoft's [.NET 10 supported platforms](https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md) for the current requirements and native runtime dependencies.

3. Hardware Requirements

   - Size memory and storage for the files, decoded image frames, and concurrent operations your application handles. Compressed file size alone does not indicate the memory required for decoding or rendering.

4. Dependencies

   - The `Aspose.Medical` core package requires the .NET 10 runtime and has no additional NuGet package dependencies.
   - The separate `Aspose.Medical.Dicom.Web.AspNetCore` package requires the exact compatible `Aspose.Medical` package and the ASP.NET Core 10 shared framework (`Microsoft.AspNetCore.App`). NuGet restores the core dependency automatically. See the bridge [requirements and deployment guidance]({{< ref "/10-net/20-developer-guide/110-dicomweb/40-aspnet-core" >}}). The core library can be used without an ASP.NET Core host.

Ensure your environment is set up with the required runtime libraries.

If your application interacts with large `DICOM` files, ensure sufficient memory and storage resources to handle intensive operations.

## Development Environments

Aspose.Medical for .NET can be used to develop applications in any development environment that targets the .NET platform, but these environments are explicitly supported:

- The .NET 10 command-line SDK, or an IDE that supports it. For Visual Studio, .NET 10 requires [Visual Studio 2026 version 18.0 or later](https://learn.microsoft.com/en-us/dotnet/core/install/windows#install-with-visual-studio).
