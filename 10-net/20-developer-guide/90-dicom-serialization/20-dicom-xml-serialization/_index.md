---
title: DICOM XML Serialization/Deserialization
type: docs
weight: 10
url: /net/developer-guide/90-dicom-serialization/20-dicom-xml-serialization/
---


# DICOM XML Serialization and Deserialization

`Aspose.Medical.Dicom.Serialization.DicomXmlSerializer` converts a DICOM `Dataset` to and from Native DICOM Model XML. The serializer supports synchronous and asynchronous text and stream workflows, caller-owned `PipeReader` and `PipeWriter` endpoints, incremental reading of consecutive XML fragments, cancellation-aware asynchronous operations, inline binary values, and external Bulk Data references.

Examples use application-supplied datasets (`dataset` and `responseDataset`), input streams, a `cancellationToken`, and an ASP.NET Core `httpContext` where applicable. `ProcessDatasetAsync` represents the application's dataset processing operation.

## Choose an API

| Scenario | Serialize | Deserialize |
|---|---|---|
| XML text in memory | `Serialize(Dataset, ...)` | `Deserialize(string, ...)` |
| General .NET I/O | `Serialize(Stream, ...)` or `SerializeAsync(Stream, ...)` | `Deserialize(Stream, ...)` or `DeserializeAsync(Stream, ...)` |
| Pipeline-based I/O | `SerializeAsync(PipeWriter, ...)` | `DeserializeAsync(PipeReader, ...)` |
| Consecutive XML fragments | Serialize individual documents, then omit their declarations when assembling a fragment sequence | `DeserializeAsyncEnumerable(Stream, ...)` or `DeserializeAsyncEnumerable(PipeReader, ...)` |

Native DICOM Model XML represents one dataset per document. Use the single-result deserialization methods for one document and `DeserializeAsyncEnumerable` to read consecutive Native DICOM Model XML fragments.

## Serialize and deserialize in memory

```csharp
var dicomFile = Aspose.Medical.Dicom.DicomFile.Open("input.dcm");
Aspose.Medical.Dicom.Dataset source = dicomFile.Dataset;

string xml = Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.Serialize(source);
Aspose.Medical.Dicom.Dataset restored =
    Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.Deserialize(xml);
```

The asynchronous text overloads accept a cancellation token:

```csharp
string xml = await Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.SerializeAsync(
    dataset,
    cancellationToken: cancellationToken);

Aspose.Medical.Dicom.Dataset restored =
    await Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.DeserializeAsync(
        xml,
        cancellationToken: cancellationToken);
```

## Use streams

Synchronous stream methods leave the supplied stream open:

```csharp
using (System.IO.FileStream output = File.Create("dataset.xml"))
{
    Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.Serialize(
        output,
        dataset);
}

using System.IO.FileStream input = File.OpenRead("dataset.xml");
Aspose.Medical.Dicom.Dataset restored =
    Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.Deserialize(input);
```

Asynchronous stream methods perform asynchronous I/O and propagate cancellation:

```csharp
await using (System.IO.FileStream output = File.Create("dataset.xml"))
{
    await Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.SerializeAsync(
        output,
        dataset,
        cancellationToken: cancellationToken);
}

await using System.IO.FileStream input = File.OpenRead("dataset.xml");
Aspose.Medical.Dicom.Dataset restored =
    await Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.DeserializeAsync(
        input,
        cancellationToken: cancellationToken);
```

Streams remain owned by the caller, which makes these overloads suitable for file streams, network streams, compression layers, and other composed .NET I/O.

## Use PipeReader and PipeWriter

Pipeline overloads allow Native DICOM XML to flow directly through `System.IO.Pipelines`, including ASP.NET Core request and response bodies. Serialization publishes XML incrementally and cooperates with pipe backpressure; deserialization consumes data as it becomes available.

```csharp
System.IO.Pipelines.Pipe pipe = new();
bool writerCompleted = false;

try
{
    System.Threading.Tasks.Task<Aspose.Medical.Dicom.Dataset> readTask =
        Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.DeserializeAsync(
            pipe.Reader,
            cancellationToken: cancellationToken);

    await Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.SerializeAsync(
        pipe.Writer,
        dataset,
        cancellationToken: cancellationToken);

    await pipe.Writer.CompleteAsync();
    writerCompleted = true;
    Aspose.Medical.Dicom.Dataset restored = await readTask;
}
finally
{
    if (!writerCompleted)
        await pipe.Writer.CompleteAsync();

    await pipe.Reader.CompleteAsync();
}
```

The serializer flushes the XML document but does not complete the `PipeWriter`. The deserializer does not complete the `PipeReader`. The caller remains responsible for both endpoints.

An XML reader may buffer beyond the document element. Supply one complete XML document to each `DeserializeAsync(PipeReader, ...)` invocation and signal the end of its input; the example completes the producer's writer before awaiting the result. Use `DeserializeAsyncEnumerable` when a stream or pipe contains consecutive Native DICOM Model XML fragments.

In ASP.NET Core, use the request and response pipelines directly:

```csharp
Aspose.Medical.Dicom.Dataset requestDataset =
    await Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.DeserializeAsync(
        httpContext.Request.BodyReader,
        cancellationToken: httpContext.RequestAborted);

httpContext.Response.ContentType = "application/dicom+xml";
await Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.SerializeAsync(
    httpContext.Response.BodyWriter,
    responseDataset,
    cancellationToken: httpContext.RequestAborted);
```

The web host owns these endpoints; application code should not complete them.

## Read consecutive XML fragments

`DeserializeAsyncEnumerable` reads one dataset for each Native DICOM Model XML fragment and leaves the stream open:

```csharp
await using System.IO.FileStream input = File.OpenRead("datasets.xml");

await foreach (Aspose.Medical.Dicom.Dataset dataset in
               Aspose.Medical.Dicom.Serialization.DicomXmlSerializer
                   .DeserializeAsyncEnumerable(
                       input,
                       cancellationToken: cancellationToken))
{
    await ProcessDatasetAsync(dataset, cancellationToken);
}
```

The `PipeReader` overload provides the same fragment-sequence behavior and leaves the caller responsible for completing the reader. Supply consecutive `NativeDicomModel` elements without XML declarations. The serializer's output includes a declaration, so remove document declarations before combining that output as a fragment sequence. HTTP multipart framing is a separate concern; the DICOMweb payload readers handle multipart XML bodies.

## Load Bulk Data

Native DICOM XML can represent an element value with a `<BulkData>` reference using a URI or UUID. If the input contains or may contain `<BulkData>` elements, explicitly set `BulkDataLoader` in `DicomXmlSerializerOptions`. If the serializer encounters a `<BulkData>` element without a configured loader, it throws `Aspose.Medical.Errors.MedicalApiException`.

`DefaultBulkDataLoader` supports unauthenticated `file`, `http`, and `https` URI references. It is not selected automatically; opt in explicitly when that behavior fits the application:

```csharp
Aspose.Medical.Dicom.Serialization.DicomXmlSerializerOptions options = new()
{
    BulkDataLoader =
        Aspose.Medical.Dicom.Serialization.DefaultBulkDataLoader.Instance
};

Aspose.Medical.Dicom.Dataset dataset =
    await Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.DeserializeAsync(
        xmlStream,
        options,
        cancellationToken);
```

Supply a custom loader for authenticated endpoints, UUID mapping, object storage, caching, databases, or another application-specific source.

`IBulkDataLoader` defines synchronous loading. For `DeserializeAsync` and `DeserializeAsyncEnumerable`, prefer a loader that implements `IAsyncBulkDataLoader`. Its `GetDataAsync` method lets the data source use asynchronous I/O and observe the deserialization cancellation token. A synchronous-only `IBulkDataLoader` can still be supplied to asynchronous methods, but it does not make the underlying retrieval asynchronous.

`IAsyncBulkDataLoader` also requires `Register(string uri)` to register a reference for later resolution. Registration can prepare a source or record an identifier; it does not require immediate retrieval. A file loader can leave it empty. Different references may be loaded concurrently, so protect any shared mutable loader state. Memory returned asynchronously may be retained and modified by the element and must remain valid while it is in use.

This loader resolves file URI references in either mode:

```csharp
Aspose.Medical.Dicom.Serialization.DicomXmlSerializerOptions options = new()
{
    BulkDataLoader = new FileBulkDataLoader()
};

Aspose.Medical.Dicom.Dataset dataset =
    await Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.DeserializeAsync(
        xmlStream,
        options,
        cancellationToken);

sealed class FileBulkDataLoader :
    Aspose.Medical.Dicom.Serialization.IAsyncBulkDataLoader
{
    public void Register(string uri)
    {
        // File references require no preparation before retrieval.
    }

    public System.Span<byte> GetData(string uri)
        => System.IO.File.ReadAllBytes(GetPath(uri));

    public async System.Threading.Tasks.ValueTask<System.Memory<byte>> GetDataAsync(
        string uri,
        System.Threading.CancellationToken cancellationToken)
    {
        byte[] data = await System.IO.File.ReadAllBytesAsync(
            GetPath(uri),
            cancellationToken).ConfigureAwait(false);

        return data;
    }

    private static string GetPath(string uri) => new System.Uri(uri).LocalPath;
}
```

Because the loader is selected through the serializer options, the same XML code can be integrated with different storage policies without changing the DICOM parsing workflow.

## Defer referenced value initialization

`DicomXmlSerializerOptions.DeferValueInitialization` controls automatic initialization of referenced values and defaults to `false`. Set it to `true` to read metadata before its external values are available. A loader is still required, and inline values remain available. Reading an unresolved value's `Data` or `Count` does not start retrieval.

If deferred value access throws `MedicalApiException` with the message `The buffer contents are unavailable because bootstrap has not completed successfully.`, check whether the required element or dataset bootstrap step was omitted after deserialization.

This example initializes only Pixel Data. The document in the Content Sequence remains deferred:

```csharp
string xml = """
    <NativeDicomModel>
      <DicomAttribute tag="00100020" vr="LO">
        <Value number="1">patient-1</Value>
      </DicomAttribute>
      <DicomAttribute tag="0040A730" vr="SQ">
        <Item number="1">
          <DicomAttribute tag="00420011" vr="OB">
            <BulkData uri="file:///C:/dicom/document.bin" />
          </DicomAttribute>
        </Item>
      </DicomAttribute>
      <DicomAttribute tag="7FE00010" vr="OB">
        <BulkData uri="file:///C:/dicom/pixel-data.bin" />
      </DicomAttribute>
    </NativeDicomModel>
    """;
Aspose.Medical.Dicom.Serialization.DicomXmlSerializerOptions options = new()
{
    BulkDataLoader = Aspose.Medical.Dicom.Serialization.DefaultBulkDataLoader.Instance,
    DeferValueInitialization = true
};

Aspose.Medical.Dicom.Dataset dataset =
    await Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.DeserializeAsync(
        xml,
        options,
        cancellationToken);
Aspose.Medical.Dicom.Elements.OtherByte pixelData =
    dataset.Get<Aspose.Medical.Dicom.Elements.OtherByte>(
        Aspose.Medical.Dicom.Tags.Tag.PixelData);

// Make the referenced pixel-data file available before this step.
await pixelData.BootstrapAsync(cancellationToken);
System.Memory<byte> bytes = pixelData.Data;
```

Alternatively, initialize all asynchronous deferred values, including those in nested datasets, with `Dataset.BootstrapAsync`. Choose this approach on a freshly deserialized dataset instead of initializing the same source twice:

```csharp
Aspose.Medical.Dicom.Dataset freshDataset =
    await Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.DeserializeAsync(
        xml,
        options,
        cancellationToken);

// Make both referenced files available before this step.
await freshDataset.BootstrapAsync(cancellationToken);
System.Memory<byte> pixelBytes =
    freshDataset.Get<Aspose.Medical.Dicom.Elements.OtherByte>(
        Aspose.Medical.Dicom.Tags.Tag.PixelData).Data;
System.Memory<byte> documentBytes =
    freshDataset.Get<Aspose.Medical.Dicom.Elements.Sequence>(
        Aspose.Medical.Dicom.Tags.Tag.ContentSequence).Items[0]
    .Get<Aspose.Medical.Dicom.Elements.OtherByte>(
        Aspose.Medical.Dicom.Tags.Tag.EncapsulatedDocument).Data;
```

Use `BootstrapAsync` after asynchronous deserialization. After synchronous `Deserialize`, use the concrete element's `Bootstrap`; `Sequence.Bootstrap` also initializes synchronous deferred values in its nested datasets. `Dataset.BootstrapAsync` initializes asynchronous sources and does not replace synchronous element initialization. Initialize values before operations that read them, including inline serialization, and keep the loader and its source usable until initialization finishes. Each deferred source supports one initialization attempt; after failure or cancellation, deserialize again before retrying.

## Discard externally referenced values

Select `DiscardingBulkDataLoader.Instance` explicitly when the referenced content is not needed. It supplies empty values without accessing the referenced sources. Using the same XML above with deferred initialization, apply those empty replacements before reading or processing the dataset:

```csharp
Aspose.Medical.Dicom.Serialization.DicomXmlSerializerOptions options = new()
{
    BulkDataLoader = Aspose.Medical.Dicom.Serialization.DiscardingBulkDataLoader.Instance,
    DeferValueInitialization = true
};
Aspose.Medical.Dicom.Dataset dataset =
    await Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.DeserializeAsync(
        xml,
        options,
        cancellationToken);

await dataset.BootstrapAsync(cancellationToken);
System.Memory<byte> pixelBytes =
    dataset.Get<Aspose.Medical.Dicom.Elements.OtherByte>(
        Aspose.Medical.Dicom.Tags.Tag.PixelData).Data;
System.Memory<byte> documentBytes =
    dataset.Get<Aspose.Medical.Dicom.Elements.Sequence>(
        Aspose.Medical.Dicom.Tags.Tag.ContentSequence).Items[0]
    .Get<Aspose.Medical.Dicom.Elements.OtherByte>(
        Aspose.Medical.Dicom.Tags.Tag.EncapsulatedDocument).Data;
string patientId = dataset.GetSingleValue<string>(Aspose.Medical.Dicom.Tags.Tag.PatientID);
// Both byte memories are empty; patientId is still "patient-1".
```

The element tags remain, and inline values are preserved. This is an opt-in replacement with empty values, not postponement of retrieval: the discarded content cannot later be recovered from this dataset. Without `DeferValueInitialization`, no manual bootstrap step is needed.

## Write Bulk Data references

Set `BulkDataConverter` to choose supported values that should be represented externally. Returning `null` keeps an element value inline:

```csharp
Aspose.Medical.Dicom.Serialization.DicomXmlSerializerOptions options = new()
{
    BulkDataConverter = new PixelDataUriConverter(
        "https://storage.example/studies/1/pixel-data")
};

string xml = Aspose.Medical.Dicom.Serialization.DicomXmlSerializer.Serialize(
    dataset,
    options);

sealed class PixelDataUriConverter(string pixelDataUri) :
    Aspose.Medical.Dicom.Serialization.IBulkDataConverter
{
    public string? GetBulkDataUri(Aspose.Medical.Dicom.Elements.IElement element)
        => element.Tag == Aspose.Medical.Dicom.Tags.Tag.PixelData
            ? pixelDataUri
            : null;
}
```

The resulting XML contains a `<BulkData uri="..." />` reference for Pixel Data. The converter supplies the reference only; the application remains responsible for storing the bytes and making them available to the corresponding loader or external consumer. Deserializing a reference does not configure the converter for a later serialization; supply a converter when the output must use external references again.

## Configure XML serialization

`DicomXmlSerializerOptions` contains:

| Property | Purpose |
|---|---|
| `BulkDataLoader` | Supplies values for URI or UUID Bulk Data references. It must be set explicitly when the input contains or may contain those references. |
| `BulkDataConverter` | Selects element values to represent as Bulk Data references during serialization. |
| `DeferValueInitialization` | Leaves referenced values for explicit initialization after deserialization. Defaults to `false`. |
| `Default` | Provides the default option set. |

The same options apply to string, stream, and pipeline overloads.

## Summary

`DicomXmlSerializer` supports in-memory XML, synchronous and asynchronous streams, and backpressure-aware `PipeReader`/`PipeWriter` integration for one Native DICOM XML dataset document. Cancellation-aware asynchronous methods fit request processing, network I/O, and storage workflows. Bulk Data loaders and converters let the application choose how external values are stored, authorized, fetched, cached, and buffered without changing the dataset-facing serialization code.
