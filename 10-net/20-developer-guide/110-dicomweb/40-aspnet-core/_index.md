---
title: ASP.NET Core Integration
type: docs
weight: 40
url: /net/developer-guide/dicomweb/aspnet-core/
---

# ASP.NET Core integration

[Aspose.Medical.Dicom.Web.AspNetCore](https://www.nuget.org/packages/Aspose.Medical.Dicom.Web.AspNetCore) is a separate NuGet package for hosting Aspose.Medical DICOMweb applications in ASP.NET Core. It registers application services with dependency injection, maps a DICOMweb service root to endpoints, writes HTTP responses, and connects notification sessions to WebSockets. The core `Aspose.Medical` package supplies the DICOM data model, transaction dispatch, standard handlers, provider contracts, and client APIs.

## Requirements

- **Development:** the .NET 10 SDK and a project targeting `net10.0`.
- **Hosting:** ASP.NET Core 10 (`Microsoft.AspNetCore.App`). Framework-dependent deployments require the ASP.NET Core runtime on the server; self-contained deployments include the required runtime components. The .NET runtime alone is insufficient for this host.
- **Project type:** an ASP.NET Core application using `Microsoft.NET.Sdk.Web` references the ASP.NET Core shared framework automatically. The bridge declares its shared-framework requirement in the package; do not install `Microsoft.AspNetCore.App` as a NuGet package. See Microsoft's [shared-framework guidance](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/target-aspnetcore?view=aspnetcore-10.0#use-the-aspnet-core-shared-framework).

Use an operating system and architecture supported by .NET 10, as described in the main [requirements guide]({{< ref "/10-net/10-getting-started/20-requirements" >}}). The host supplies TLS, authentication, authorization, CORS, request limits, and any application storage or workflow services used by its handlers.

## Installation

Create an ASP.NET Core application and install the bridge package:

```shell
dotnet new web -n DicomWebServer --framework net10.0
cd DicomWebServer
dotnet add package Aspose.Medical.Dicom.Web.AspNetCore
```

For an existing ASP.NET Core project, run only the `dotnet add package` command in its project directory. In Visual Studio, open **Tools > NuGet Package Manager > Manage NuGet Packages for Solution**, search for `Aspose.Medical.Dicom.Web.AspNetCore`, and install it into the server project.

### Core package dependency

NuGet automatically restores `Aspose.Medical` as a separate dependency. Each bridge release declares an exact compatible core version; a constraint such as `[26.10.0]` requires core version `26.10.0`. Check the selected bridge version's **Dependencies** on its NuGet page when upgrading, and align any direct `Aspose.Medical` reference in your project with that requirement.

The bridge package contains its own assembly and XML API documentation. It does not embed the core assembly or core source code. Publish and deploy the application with both restored packages; copying only `Aspose.Medical.Dicom.Web.AspNetCore.dll` is insufficient. The DICOMweb APIs keep the `Aspose.Medical.Dicom.Web` namespace, including the ASP.NET Core registration and endpoint extensions.

## Evaluation and licensing

Installing the bridge package does not activate an Aspose.Medical license. DICOM processing through the bridge uses the core library's licensing state and remains subject to its evaluation and feature-specific restrictions. See the main [licensing guide]({{< ref "/10-net/10-getting-started/40-licensing" >}}) for license loading and evaluation limits, or [request a temporary license](https://purchase.aspose.com/temporary-license/) for evaluation.

Apply your Aspose.Medical license once during application startup, before accepting requests that process DICOM data. For a license file, add the following before `app.RunAsync()` in `Program.cs`:

```csharp
Aspose.Medical.License license = new();
license.SetLicense("Aspose.Medical.lic");
```

The bridge has no separate license activation API. If using metered licensing, call `SetMeteredKey` on an `Aspose.Medical.Metered` instance during startup instead of loading a license file. Do not initialize or reset licensing for each HTTP request.

## How the adapter uses dependency injection

`AddDicomWeb()` registers a scoped `DicomWebApplication`. When a request needs that application, the adapter uses the host's request services to assemble the configured handlers and providers. For example, `AddStandardModalityWorklistService()` requires an `IDicomWebModalityWorklistProvider`. Register its implementation in `builder.Services` before building the web app. If the provider is missing, DI cannot construct the scoped DICOMweb application.

ASP.NET Core routing selects the mapped service root. Within that root, `DicomWebApplication` matches the HTTP method and resource path to a DICOMweb transaction and dispatches it to the configured handler.

```text
Incoming HTTP request
  |
  +-- MapDicomWeb(root)               -> DicomWebApplication from request services
  |   MapDicomWeb(root, application)  -> application supplied by the host
  |
  +-- Either mapping                  -> DicomWebPayloadReader over the HTTP body
                                         with IAsyncBulkDataLoader from request services,
                                         if an unkeyed loader is registered
```

Set transport values such as the WebSocket close timeout in `DicomWebAspNetCoreOptions`. Supply the request-body loader through DI just as you would an archive provider. Register an implementation type to have the container construct it and inject its dependencies, supply a factory to select or create it, or register an existing singleton instance.

The adapter resolves `IAsyncBulkDataLoader` from `HttpContext.RequestServices` when it constructs the body reader. The host chooses the lifetime. A scoped loader can share the current caller's archive session with a handler in the same HTTP request. A transient type registration creates a new loader on each DI resolution, even within one HTTP request. A singleton is shared across concurrent requests and must be safe for concurrent use. [ASP.NET Core service lifetimes](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes)

## Complete minimal application: standard handler

This `Program.cs` is a working read-only MWL-RS server with an intentionally empty in-memory worklist. It demonstrates the complete provider contract and responds to search requests without installing persistence:

`AddDicomWeb()` registers a scoped DICOMweb application and returns `DicomWebAspNetCoreBuilder`. Its overload accepts an `Action<DicomWebAspNetCoreOptions>`. `ConfigureApplication(Action<DicomWebApplicationBuilder>)` configures the application built for each request scope.

```csharp
Microsoft.AspNetCore.Builder.WebApplicationBuilder builder =
    Microsoft.AspNetCore.Builder.WebApplication.CreateBuilder(args);
Microsoft.Extensions.DependencyInjection.ServiceCollectionServiceExtensions.AddScoped<
    Aspose.Medical.Dicom.Web.Providers.IDicomWebModalityWorklistProvider,
    EmptyModalityWorklist>(builder.Services);
Aspose.Medical.Dicom.Web.DicomWebServiceCollectionExtensions.AddDicomWeb(builder.Services)
    .AddStandardModalityWorklistService();

Microsoft.AspNetCore.Builder.WebApplication app = builder.Build();
Aspose.Medical.Dicom.Web.DicomWebEndpointRouteBuilderExtensions.MapDicomWeb(app, "/dicomweb");
await app.RunAsync();

public sealed class EmptyModalityWorklist : Aspose.Medical.Dicom.Web.Providers.IDicomWebModalityWorklistProvider
{
    public async System.Collections.Generic.IAsyncEnumerable<Aspose.Medical.Dicom.Dataset> FindCandidatesAsync(
        Aspose.Medical.Dicom.Web.Providers.DicomWebSearchContext search,
        [System.Runtime.CompilerServices.EnumeratorCancellation] System.Threading.CancellationToken cancellationToken = default)
    {
        cancellationToken.ThrowIfCancellationRequested();
        await System.Threading.Tasks.Task.CompletedTask;
        yield break;
    }
}
```

For a real worklist, query the backend in stable order from `FindCandidatesAsync`; the library performs final matching and projection. The equivalent hosting-neutral setup is `DicomWebApplication.CreateBuilder().AddStandardModalityWorklistService(new EmptyModalityWorklist()).Build()`.

To expose Studies instead, use the complete `InMemoryStudies` and `NoRenderedRepresentations` classes in [standard services]({{< ref "/10-net/20-developer-guide/110-dicomweb/10-standard-services" >}}) and replace the worklist registrations above with:

```csharp
Microsoft.Extensions.DependencyInjection.ServiceCollectionServiceExtensions.AddSingleton<
    Aspose.Medical.Dicom.Web.Providers.IDicomWebStudiesProvider,
    InMemoryStudies>(builder.Services);
Microsoft.Extensions.DependencyInjection.ServiceCollectionServiceExtensions.AddSingleton<
    Aspose.Medical.Dicom.Web.Providers.IDicomWebRepresentationProvider,
    NoRenderedRepresentations>(builder.Services);
Aspose.Medical.Dicom.Web.DicomWebServiceCollectionExtensions.AddDicomWeb(builder.Services)
    .AddStandardStudiesService();
```

The singleton in-memory archive survives request scopes for the lifetime of this demo process. Use application-managed persistence and an appropriate DI lifetime in a real service.

## Complete custom handler for the same transaction

Replace the provider registration and standard registration above with this DI registration, and use `EmptyWorklistHandler` from [custom handlers]({{< ref "/10-net/20-developer-guide/110-dicomweb/20-custom-handlers" >}}):

```csharp
Aspose.Medical.Dicom.Web.DicomWebServiceCollectionExtensions.AddDicomWeb(builder.Services)
    .AddHandler<Aspose.Medical.Dicom.Web.Transactions.SearchModalityScheduledProcedureSteps,
                EmptyWorklistHandler>();
```

`AddHandler<TTransaction,THandler>` and `AddHandlerFactory<TTransaction,TFactory>` accept a `ServiceLifetime` (default `Scoped`); `AddOpenRequestBehavior<TFactory>` registers a Communication pipeline behavior factory. `ConfigureApplication` can additionally enable/disable services or add hosting-neutral behaviors. A scoped `DicomWebApplication` is built from registration callbacks using the request scope's services. Use a handler factory when a new handler instance is required for each dispatch. A directly registered DI handler is resolved when its application scope is constructed. A later registration for the same transaction replaces the earlier one; register the standard service first when replacing only one of its transactions. The standard handlers receive their providers from the same scope.

## Endpoint mapping and transport

`MapDicomWeb(pattern)` resolves the scoped application from request services. `MapDicomWeb(pattern, application)` uses the explicitly built immutable application. Both map the root and all resource paths beneath a **static service-root path**, such as `/dicomweb`, and return an `IEndpointConventionBuilder` so endpoint conventions can be applied to the group. The relative DICOMweb resource path excludes the service root. The base URI used for result links includes the request scheme, host, path base, and mapped root; configure [ASP.NET Core forwarded headers](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/proxy-load-balancer?view=aspnetcore-10.0) in the host before relying on proxy-supplied origin values. The route group and host's middleware supply ordinary ASP.NET Core endpoint features.

The adapter parses ordered query parameters and headers, wraps `HttpRequest.BodyReader` in a `DicomWebPayloadReader`, passes `RequestAborted` to `ProcessAsync`, and writes status, response headers, Content-Type, optional Content-Length, and content to `HttpResponse.BodyWriter`. The adapter disposes its payload reader without completing the host-owned request pipe. A malformed query string receives HTTP 400. `DicomWebResponse` content writing may stream after handler completion, so scoped providers and request services must remain valid for the entire response. Exceptions not converted into an application response follow the host's exception handling pipeline.

`DicomWebAspNetCoreOptions.NotificationCloseTimeout` defaults to **5 seconds** and must be positive. It limits waiting for the peer to complete the WebSocket close handshake after server notification enumeration finishes. It does not configure ASP.NET Core request-body, WebSocket, authentication, or response timeouts.

### Bulk data references in request bodies

For both `MapDicomWeb` overloads, the body reader uses the host's `IAsyncBulkDataLoader` to retrieve externally referenced values in DICOM JSON or XML. The adapter requests the interface without a key, so an ordinary interface registration made for another feature also applies to incoming DICOMweb requests. `AddDicomWeb()` leaves the loader registration to the host. Without one, a read that requires external bulk data fails without fetching it.

The client supplies the JSON `BulkDataURI` or XML `BulkData` reference. Before opening a file or sending an HTTP request, the loader must ensure that the caller may read the referenced resource. For example, two files under an approved archive root can belong to different tenants. A file-backed loader can map each identifier through the caller's authorized archive. An HTTP loader must also restrict destinations, including redirects. `DefaultBulkDataLoader.Instance` reads `file`, `http`, and `https` URIs using the server's access and supplies no archive or caller-specific checks. Reserve it for trusted references.

Enforce the access check in the loader regardless of its DI lifetime. The standard Create Workitem handler, for example, reads the dataset before it calls the workitem provider. By the time that provider can validate the dataset, the loader may already have retrieved the bytes.

Multipart metadata readers use matching bulk data parts from the request first. The standard STOW-RS Store handler requires all referenced parts in the upload and rejects a missing part even when an external loader is registered.

The adapter requests one `IAsyncBulkDataLoader`. If several implementations are registered without a key, the built-in .NET container returns the last unkeyed registration for that lookup. Choose the registration according to who needs the bytes.

| Host requirement | Registration | What the request body reader receives |
| --- | --- | --- |
| Accept only self-contained metadata | Leave the interface unregistered | No external loader. Inline values and matching multipart parts can still be read. |
| [Read metadata and discard external values](#discard-external-values-for-a-metadata-only-workflow) | Unkeyed singleton | The shared discarding loader. |
| [Read approved archive values](#resolve-a-known-reference-with-a-scoped-loader) | Unkeyed scoped implementation | The loader for this HTTP request. |
| [Keep loader state separate for each consumer](#give-each-consumer-a-transient-loader) | Unkeyed transient implementation | One instance for the body reader. Another DI resolution gets a new instance. |
| [Load data only for a trusted importer](#give-a-trusted-importer-its-own-keyed-loader) | Register the importer's loader under a key | Only the unkeyed loader, if the host configured one. |
| [Use different policies at two mapped roots](#select-the-request-loader-by-mapped-service-root) | Unkeyed scoped factory | The loader the factory selects for the matched endpoint. |

#### Discard external values for a metadata-only workflow

If a workflow needs the metadata and can accept empty values for externally referenced elements, register `DiscardingBulkDataLoader.Instance` before `builder.Build()`. This loader is available in Aspose.Medical 26.11 and later. The registration examples below use the default implicit namespaces of a .NET 10 ASP.NET Core web project.

```csharp
builder.Services.AddSingleton<Aspose.Medical.Dicom.Serialization.IAsyncBulkDataLoader>(
    Aspose.Medical.Dicom.Serialization.DiscardingBulkDataLoader.Instance);
```

Both mappings now supply this singleton to the request body reader. For example, when a custom handler calls `message.Request.ReadDatasetAsync(cancellationToken)` on single-part DICOM JSON, an element with a `BulkDataURI` receives an empty value. The loader makes no file or HTTP request. Choose this policy only when the downstream handler can accept the missing bytes.

#### Resolve a known reference with a scoped loader

Use this registration in place of the discarding loader when the handler needs the referenced bytes. This example exposes one public calibration value by its archive identifier. It rejects every other identifier. An application archive can use the same interface with a caller-aware storage service injected into the loader's constructor. Add the service registration to `Program.cs` and place the class in its own file.

```csharp
builder.Services.AddScoped<Aspose.Medical.Dicom.Serialization.IAsyncBulkDataLoader,
                           CalibrationBulkDataLoader>();

public sealed class CalibrationBulkDataLoader : Aspose.Medical.Dicom.Serialization.IAsyncBulkDataLoader
{
    public void Register(string uri) { }

    public System.Span<byte> GetData(string uri) => ReadCalibration(uri);

    public System.Threading.Tasks.ValueTask<System.Memory<byte>> GetDataAsync(
        string uri, System.Threading.CancellationToken cancellationToken)
    {
        cancellationToken.ThrowIfCancellationRequested();
        return System.Threading.Tasks.ValueTask.FromResult<System.Memory<byte>>(ReadCalibration(uri));
    }

    private static byte[] ReadCalibration(string uri)
    {
        if (uri != "urn:example:dicom:calibration")
            throw new System.IO.InvalidDataException("Unknown calibration reference.");

        return [0x12, 0x34];
    }
}
```

For a single-part request, the standard MPPS Create handler reads one dataset and the standard UPS Create Workitem handler reads a dataset list. Both reads use the request body's loader. A DICOM JSON byte element referring to `urn:example:dicom:calibration` receives the two calibration bytes in either handler. A scoped handler that requests this `IAsyncBulkDataLoader` through its constructor receives the same instance as the body reader. The next HTTP request gets a new instance.

#### Give each consumer a transient loader

If the reader and a DI handler should keep separate loader state, replace the scoped registration in the preceding example with a transient registration for the same type.

```csharp
builder.Services.AddTransient<Aspose.Medical.Dicom.Serialization.IAsyncBulkDataLoader,
                              CalibrationBulkDataLoader>();
```

The body reader receives one `CalibrationBulkDataLoader` and uses it for all external references it resolves. A scoped handler that requests `IAsyncBulkDataLoader` in its constructor receives a different instance in the same HTTP request.

#### Give a trusted importer its own keyed loader

A server can also run an import job that reads trusted manifests from disk. A separate DI scope gives the job its own scoped instances, but it still sees the host's service registrations. The job can supply a private loader directly in its serializer options. To have DI supply it, register the loader with a string key and request that key in the importer's constructor, as shown below. Place the class in its own file.

```csharp
builder.Services.AddKeyedSingleton<Aspose.Medical.Dicom.Serialization.IAsyncBulkDataLoader>(
    "trusted-import", Aspose.Medical.Dicom.Serialization.DefaultBulkDataLoader.Instance);
builder.Services.AddScoped<TrustedDicomImport>();

public sealed class TrustedDicomImport(
    [Microsoft.Extensions.DependencyInjection.FromKeyedServices("trusted-import")]
    Aspose.Medical.Dicom.Serialization.IAsyncBulkDataLoader loader)
{
    public System.Threading.Tasks.ValueTask<Aspose.Medical.Dicom.Dataset?> ReadAsync(
        System.IO.Stream manifest, System.Threading.CancellationToken cancellationToken)
    {
        Aspose.Medical.Dicom.Serialization.DicomJsonSerializerOptions options = new() { BulkDataLoader = loader };
        return Aspose.Medical.Dicom.Serialization.DicomJsonSerializer.DeserializeAsync(manifest, options, cancellationToken);
    }
}
```

When DI constructs `TrustedDicomImport`, it injects the instance registered under `trusted-import`. The adapter requests the interface without a key. With only the keyed registration, DICOMweb has no external loader. If the host also registers `CalibrationBulkDataLoader` as the unkeyed interface, DICOMweb uses that loader and the importer continues to use its keyed instance. [Keyed services in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/overview#keyed-services)

#### Select the request loader by mapped service root

A host that maps the same transactions under two roots can select the loader with a scoped DI factory. In this example, the loader for `/calibration` uses the [calibration loader](#resolve-a-known-reference-with-a-scoped-loader) to resolve the public archive value. The loader for `/dicomweb` discards externally referenced values. Inline values and matching multipart parts remain available at both roots. The host marks the calibration endpoints at startup. The factory reads that marker from the endpoint ASP.NET Core selected for this request.

```csharp
// Add before builder.Build(), alongside the DICOMweb service and handler registrations.
builder.Services.AddHttpContextAccessor();
builder.Services.AddScoped<CalibrationBulkDataLoader>();
builder.Services.AddScoped<Aspose.Medical.Dicom.Serialization.IAsyncBulkDataLoader>(services =>
{
    var context = services.GetRequiredService<Microsoft.AspNetCore.Http.IHttpContextAccessor>().HttpContext;
    if (context?.GetEndpoint()?.Metadata.GetMetadata<CalibrationEndpoint>() is not null)
        return services.GetRequiredService<CalibrationBulkDataLoader>();

    return Aspose.Medical.Dicom.Serialization.DiscardingBulkDataLoader.Instance;
});

// Replace the single endpoint mapping in Program.cs with these two mappings.
var app = builder.Build();
Aspose.Medical.Dicom.Web.DicomWebEndpointRouteBuilderExtensions.MapDicomWeb(app, "/dicomweb");
Aspose.Medical.Dicom.Web.DicomWebEndpointRouteBuilderExtensions.MapDicomWeb(app, "/calibration")
    .WithMetadata(new CalibrationEndpoint());
await app.RunAsync();

public sealed class CalibrationEndpoint { }
```

Use the factory as the unkeyed registration in this variant. The container calls it on the first resolution in a scope and reuses the result in that scope. Resolve the interface after routing so the selected endpoint is available. An unmarked endpoint or a scope without an HTTP request gets the discarding loader. The marker selects a loading policy. Apply the host's normal authorization rules to each root. [Endpoint metadata in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing?view=aspnetcore-10.0#endpoint-metadata)

## Notification WebSockets and host policy

When UPS notifications are registered, call the host's WebSocket middleware and map the DICOMweb endpoints in the usual ASP.NET Core pipeline. A `DicomWebNotificationSession` supplies handshake headers and ordered event-report datasets. The adapter accepts the WebSocket, writes each dataset as one DICOM JSON text message, and initiates a close handshake after the sequence ends. Request abortion cancels enumeration and transmission. The host must provide authenticated requester identity and appropriate authorization; it also owns CORS, TLS, forwarded headers, upload limits, and WebSocket policy. CORS does not restrict WebSocket origins; configure the host's [WebSocket origin policy](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/websockets?view=aspnetcore-10.0#websocket-origin-restriction) separately. `IDicomWebSubscriptionProvider` owns subscription persistence and notification queues.

Place the middleware before the DICOMweb endpoint when using notification connections:

```csharp
Microsoft.AspNetCore.Builder.WebSocketMiddlewareExtensions.UseWebSockets(app);
Aspose.Medical.Dicom.Web.DicomWebEndpointRouteBuilderExtensions.MapDicomWeb(app, "/dicomweb");
```

An explicitly built application can be mapped without `AddDicomWeb`:

```csharp
Aspose.Medical.Dicom.Web.DicomWebApplication application =
    Aspose.Medical.Dicom.Web.DicomWebApplication.CreateBuilder()
        .AddStandardModalityWorklistService(new EmptyModalityWorklist())
        .Build();
Aspose.Medical.Dicom.Web.DicomWebEndpointRouteBuilderExtensions.MapDicomWeb(app, "/dicomweb", application);
```

In that form the caller owns the application and its providers. Use the DI form to construct them from request-scoped dependencies. The HTTP adapter still obtains the optional request-body loader from the current request scope in either form.
