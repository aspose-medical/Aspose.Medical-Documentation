---
title: Custom Handlers
type: docs
weight: 20
url: /net/developer-guide/dicomweb/custom-handlers/
---

# Custom transaction handlers

Use a custom handler when the standard engine's validation, persistence boundary, or response policy does not fit a transaction. The application still selects the standard route, validates its request envelope, and dispatches a typed message. This includes route and query validation, request Content-Type checks, and required Accept presence; the custom handler chooses and produces the response representation. Your handler implements `IRequestHandler<DicomWebRequest<TTransaction>, DicomWebApplicationResult>` and returns either an HTTP `DicomWebResponse` or, for a WebSocket transaction, a `DicomWebNotificationSession`. The typed wrapper's `Request` exposes the resolved `DicomWebRequest`; its `Route` and `PathParameters` are available after dispatch resolution. A handler reads the forward-only `Body` through `ReadDatasetAsync`, `ReadDatasetsAsync`, `ReadDicomFileAsync`, or `ReadDicomFilesAsync` as appropriate, and honors the cancellation token.

The same modality worklist search can be supplied by the [standard provider]({{< ref "/10-net/20-developer-guide/110-dicomweb/10-standard-services" >}}) or by a complete replacement handler. This custom implementation returns an empty result in the accepted DICOM JSON or multipart XML representation and does not use the standard matching engine:

```csharp
public sealed class EmptyWorklistHandler :
    Aspose.Medical.Communication.Messages.IRequestHandler<
        Aspose.Medical.Dicom.Web.DicomWebRequest<Aspose.Medical.Dicom.Web.Transactions.SearchModalityScheduledProcedureSteps>,
        Aspose.Medical.Dicom.Web.DicomWebApplicationResult>
{
    public System.Threading.Tasks.ValueTask<Aspose.Medical.Dicom.Web.DicomWebApplicationResult> Handle(
        Aspose.Medical.Dicom.Web.DicomWebRequest<Aspose.Medical.Dicom.Web.Transactions.SearchModalityScheduledProcedureSteps> message,
        System.Threading.CancellationToken cancellationToken)
    {
        cancellationToken.ThrowIfCancellationRequested();
        Aspose.Medical.Dicom.Web.DicomWebRequest request = message.Request;
        string accept = request.Headers.GetCommaSeparatedValue("Accept") ?? string.Empty;
        using System.Net.Http.HttpRequestMessage negotiation = new();
        negotiation.Headers.Accept.ParseAdd(accept);
        System.Net.Http.Headers.MediaTypeHeaderValue? selected = null;
        double bestQuality = 0;
        string[] responseMediaTypes =
        [
            Aspose.Medical.Dicom.Web.DicomWebMediaTypes.ApplicationDicomJson,
            Aspose.Medical.Dicom.Web.DicomWebMediaTypes.MultipartRelatedDicomXml
        ];
        foreach (string offeredText in responseMediaTypes)
        {
            System.Net.Http.Headers.MediaTypeHeaderValue offered =
                System.Net.Http.Headers.MediaTypeHeaderValue.Parse(offeredText);
            int controllingSpecificity = -1;
            int controllingParameterCount = -1;
            double offeredQuality = 0;
            foreach (System.Net.Http.Headers.MediaTypeWithQualityHeaderValue range in negotiation.Headers.Accept)
            {
                double quality = range.Quality ?? 1;
                if (quality is < 0 or > 1)
                    throw new System.FormatException("Accept quality must be between 0 and 1.");
                string[] rangeParts = (range.MediaType ?? string.Empty).Split('/');
                string[] offeredParts = (offered.MediaType ?? string.Empty).Split('/');
                if (rangeParts.Length != 2 || offeredParts.Length != 2)
                    continue;
                bool allTypes = rangeParts[0] == "*";
                bool allSubTypes = rangeParts[1] == "*";
                if ((allTypes && !allSubTypes) ||
                    (!allTypes && !rangeParts[0].Equals(offeredParts[0], System.StringComparison.OrdinalIgnoreCase)) ||
                    (!allSubTypes && !rangeParts[1].Equals(offeredParts[1], System.StringComparison.OrdinalIgnoreCase)))
                    continue;

                int parameterCount = 0;
                bool parametersMatch = true;
                foreach (System.Net.Http.Headers.NameValueHeaderValue parameter in range.Parameters)
                {
                    if (parameter.Name.Equals("q", System.StringComparison.OrdinalIgnoreCase))
                        break;
                    parameterCount++;
                    bool found = false;
                    foreach (System.Net.Http.Headers.NameValueHeaderValue offeredParameter in offered.Parameters)
                        if (parameter.Name.Equals(offeredParameter.Name, System.StringComparison.OrdinalIgnoreCase) &&
                            string.Equals(parameter.Value?.Trim('"'), offeredParameter.Value?.Trim('"'), System.StringComparison.OrdinalIgnoreCase))
                        {
                            found = true;
                            break;
                        }
                    parametersMatch &= found;
                }
                if (!parametersMatch)
                    continue;

                int specificity = allTypes ? 0 : allSubTypes ? 1 : 2;
                if (specificity > controllingSpecificity ||
                    (specificity == controllingSpecificity && parameterCount > controllingParameterCount))
                {
                    controllingSpecificity = specificity;
                    controllingParameterCount = parameterCount;
                    offeredQuality = quality;
                }
            }
            if (offeredQuality > bestQuality)
            {
                selected = offered;
                bestQuality = offeredQuality;
            }
        }
        if (selected is null)
            return System.Threading.Tasks.ValueTask.FromResult<Aspose.Medical.Dicom.Web.DicomWebApplicationResult>(
                new Aspose.Medical.Dicom.Web.DicomWebResponse(System.Net.HttpStatusCode.NotAcceptable));

        Aspose.Medical.Dicom.Web.DicomWebContent content =
            Aspose.Medical.Dicom.Web.DicomWebContent.FromDatasets(EmptyResults(), selected);
        Aspose.Medical.Dicom.Web.DicomWebApplicationResult result =
            Aspose.Medical.Dicom.Web.DicomWebResponse.Ok(content);
        return System.Threading.Tasks.ValueTask.FromResult(result);
    }

    private static async System.Collections.Generic.IAsyncEnumerable<Aspose.Medical.Dicom.Dataset> EmptyResults()
    {
        await System.Threading.Tasks.Task.CompletedTask;
        yield break;
    }
}
```

The handler offers the two response envelopes it produces: a DICOM JSON array or multipart XML. `DicomWebContent.FromDatasets` packages XML collections as multipart content, so the handler does not offer bare `application/dicom+xml` and then change the selected envelope while writing. It selects each offered representation's quality from its most specific matching `Accept` range before comparing the offers. An explicit `q=0` exclusion therefore takes precedence over a positive wildcard, as required by [HTTP Accept precedence](https://www.rfc-editor.org/rfc/rfc9110.html#section-12.5.1). It also distinguishes `application/dicom+json` from `application/json`. The example covers header media-type selection; a production replacement must also implement the DICOMweb negotiation query controls and character-set policy it accepts. The standard engine already owns those policies for its transactions.

On the hosting-neutral builder, call `AddSingletonHandler(new EmptyWorklistHandler())` for a stateless, thread-safe instance. `AddHandlerFactory<TTransaction>(factory)` creates a handler for a dispatch when it needs request-specific state. `Use<TTransaction>(behavior)` and `Use<TTransaction>(factory)` add typed Communication pipeline behaviors; `Use(IOpenRequestBehaviorFactory)` adds an open request behavior. A shared instance must be safe for concurrent requests. On the ASP.NET Core builder, `AddHandler<TTransaction,THandler>(ServiceLifetime)` and `AddHandlerFactory<TTransaction,TFactory>(ServiceLifetime)` register the implementation in dependency injection; `AddOpenRequestBehavior<TFactory>(ServiceLifetime)` registers an open behavior factory. The default lifetime is `Scoped`.

| Decision | Standard handler with provider | Custom handler |
| --- | --- | --- |
| Route and envelope validation | Library | Library |
| DICOM matching, search projection, pagination | Library | Application |
| Transaction-specific validation and response semantics | Library | Application |
| Persistence, search candidates, rendering, workflow backend | Application provider | Application handler and its dependencies |
| Typical choice | Built-in behavior fits the application | A transaction needs different semantics or an existing service abstraction |

Registrations can be combined. A later handler registration for the **same transaction** replaces its earlier handler; other standard transactions remain. Register the standard service first, then the selected replacement. There is no replacement for the built-in `RetrieveCapabilities` handler. `Enable` and `Disable` operate on routes and generated capabilities; a route without a handler is omitted when `Build()` snapshots the configuration. `Build()` returns a configured application; later builder changes do not retroactively change it.
