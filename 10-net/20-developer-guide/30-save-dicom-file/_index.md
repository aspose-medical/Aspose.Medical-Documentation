---
title: Save DICOM file
type: docs
weight: 30
url: /net/developer-guide/save-dicom-file/
---


# Save `DICOM` file

A `DICOM` file contains medical imaging data used in healthcare applications. `Aspose.Medical` provides an API to save `DICOM` files while allowing the user to customize certain save options.

`Aspose.Medical` exposes the following APIs in `Aspose.Medical.Dicom.DicomFile` and the options in `Aspose.Medical.Dicom.Writers`:
- `Aspose.Medical.Dicom.DicomFile.Save(string, Aspose.Medical.Dicom.Writers.SaveDicomToFileOptions?)`
- `Aspose.Medical.Dicom.DicomFile.Save(System.IO.Stream, Aspose.Medical.Dicom.Writers.SaveDicomToStreamOptions?)`
- `Aspose.Medical.Dicom.DicomFile.SaveAsync(System.IO.Pipelines.PipeWriter, bool, Aspose.Medical.Dicom.Writers.SaveDicomToPipeOptions?, System.Threading.CancellationToken)`
- `Aspose.Medical.Dicom.DicomFile.SaveAsync(System.IO.Pipelines.Pipe, bool, Aspose.Medical.Dicom.Writers.SaveDicomToPipeOptions?, System.Threading.CancellationToken)`

## Saving `DICOM` to Files


To save a `DICOM` file to a specific location, call `Aspose.Medical.Dicom.DicomFile.Save(string, Aspose.Medical.Dicom.Writers.SaveDicomToFileOptions?)`.
If the file already exists, it is replaced. When no options are provided, defaults are used.

The following example demonstrates how to save a `DICOM` file to a specified path using default options:

```csharp
// Create an instance of DicomFile (assuming a DICOM file is already created or loaded)
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("input.dcm");

// Define the output file path
string outputFilePath = "output.dcm";

// Save the DICOM file using default save options
dicomFile.Save(outputFilePath);
```

Save options in `Aspose.Medical.Dicom.Writers.SaveDicomToFileOptions` allow fine-grained control over how the `DICOM` file is saved. These options include:

* `KeepGroupLengths`: Defines whether to retain group length elements.
* `ExplicitLengthSequences`: Specifies if sequences should have an explicit length.
* `ExplicitLengthSequenceItems`: Specifies if sequence items should have an explicit length.

The following example demonstrates how to save a `DICOM` file to a specified path with custom options:

```csharp
// Create an instance of DicomFile (assuming a DICOM file is already created or loaded)
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("input.dcm");

// Define the output file path
string outputFilePath = "output.dcm";

// Define custom save options for file
Aspose.Medical.Dicom.Writers.SaveDicomToFileOptions options =
    new()
    {
        KeepGroupLengths = false,                 // Remove group length elements
        ExplicitLengthSequences = true,           // Use explicit length for sequences
        ExplicitLengthSequenceItems = true,       // Use explicit length for sequence items
        BufferTuningOptions = new Aspose.Medical.Dicom.Writers.WriteBufferTuningOptions
        {
            MinimumSegmentSizeBytes = 32 * 1024,     // 32 KiB (clamped & 4 KiB–aligned)
            ProducerFlushThresholdBytes = 128 * 1024 // 128 KiB (clamped & 4 KiB–aligned)
        }
    };

// Save the DICOM file using default custom options
dicomFile.Save(outputFilePath, options);
```

## Saving `DICOM` to Streams

It is possible to save a `DICOM` file to a stream by passing an open `System.IO.Stream` to `Save(System.IO.Stream, Aspose.Medical.Dicom.Writers.SaveDicomToStreamOptions?)`. The stream remains open after the call.

```csharp
// Create an instance of DicomFile (assuming a DICOM file is already created or loaded)
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("input.dcm");

// Create or open a stream
using System.IO.MemoryStream memoryStream = new();

// Define custom save options for stream
Aspose.Medical.Dicom.Writers.SaveDicomToStreamOptions options =
    new()
    {
        KeepGroupLengths = false,
        ExplicitLengthSequences = true,
        ExplicitLengthSequenceItems = true,
        BufferTuningOptions = new Aspose.Medical.Dicom.Writers.WriteBufferTuningOptions
        {
            MinimumSegmentSizeBytes = 64 * 1024,      // 64 KiB
            ProducerFlushThresholdBytes = 256 * 1024   // 256 KiB
        }
    };

// Save the DICOM file to the stream
dicomFile.Save(memoryStream, options);
```

## Saving `DICOM` to Pipelines

For producer/consumer scenarios, you can write directly to `System.IO.Pipelines` types.

### Save to `PipeWriter`

```csharp
// Create an instance of DicomFile (assuming a DICOM file is already created or loaded)
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("input.dcm");

// Adapt a destination stream to a pipe writer.
await using System.IO.FileStream output = File.Create("output.dcm");
System.IO.Pipelines.PipeWriter pipeWriter = PipeWriter.Create(
    output, new StreamPipeWriterOptions(leaveOpen: true));

// Define options for pipeline save
Aspose.Medical.Dicom.Writers.SaveDicomToPipeOptions options =
    new()
    {
        KeepGroupLengths = false,
        ExplicitLengthSequences = true,
        ExplicitLengthSequenceItems = true
    };

// Complete the writer after saving; the output stream remains caller-owned.
await dicomFile.SaveAsync(pipeWriter, completeOnDispose: true, options: options);
```

### Save to `Pipe`

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("input.dcm");
System.IO.Pipelines.Pipe pipe = new();
await using System.IO.FileStream output = File.Create("output.dcm");

// Start consuming before saving, so the producer can make progress under backpressure.
System.Threading.Tasks.Task drain = pipe.Reader.CopyToAsync(output);
try
{
    await dicomFile.SaveAsync(pipe, completeOnDispose: true);
    await drain;
}
finally
{
    await pipe.Reader.CompleteAsync();
}
```

Pipe destinations use `SaveAsync` and require the `completeOnDispose` argument. A live pipe needs a consumer running concurrently; otherwise a save can wait for buffer space. With `completeOnDispose: false`, the caller remains responsible for completing the writer when no more bytes will be produced.

## Asynchronous saving

`SaveAsync` supports file paths, streams, writers, and pipes, with an optional cancellation token. Synchronous `Save` supports file paths and streams. Await an asynchronous save before closing its destination or modifying the dataset. Stream overloads leave the supplied stream open.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("input.dcm");
using System.Threading.CancellationTokenSource cancellation = new(System.TimeSpan.FromSeconds(30));
await dicomFile.SaveAsync("output.dcm", cancellationToken: cancellation.Token);
```

## Options

All save options live in `namespace Aspose.Medical.Dicom.Writers;` and implement a common contract for DICOM serialization:

- `KeepGroupLengths` – keep (or remove) group length elements.
- `ExplicitLengthSequences` – write sequences with explicit lengths.
- `ExplicitLengthSequenceItems` – write sequence items with explicit lengths.

Options types (each exposes a `Default` instance):

- `Aspose.Medical.Dicom.Writers.SaveDicomToFileOptions`
- `Aspose.Medical.Dicom.Writers.SaveDicomToStreamOptions`
- `Aspose.Medical.Dicom.Writers.SaveDicomToPipeOptions`

### Buffer tuning for file/stream saves

For file/stream saves, you can fine‑tune write behavior using `Aspose.Medical.Dicom.Writers.WriteBufferTuningOptions` exposed from `SaveDicomToFileOptions.BufferTuningOptions` and `SaveDicomToStreamOptions.BufferTuningOptions`.

```csharp
// Limits (constants)
int minSeg = Aspose.Medical.Dicom.Writers.WriteBufferTuningOptions.MinSegmentSizeBytes;      // 4 KiB
int maxSeg = Aspose.Medical.Dicom.Writers.WriteBufferTuningOptions.MaxSegmentSizeBytes;      // 4 MiB
int minFlush = Aspose.Medical.Dicom.Writers.WriteBufferTuningOptions.MinFlushThresholdBytes; // 4 KiB
int maxFlush = Aspose.Medical.Dicom.Writers.WriteBufferTuningOptions.MaxFlushThresholdBytes; // 16 MiB

// Defaults (values are clamped to ranges above and aligned to 4 KiB)
Aspose.Medical.Dicom.Writers.WriteBufferTuningOptions tuning =
new()
{
    MinimumSegmentSizeBytes = 16 * 1024,
    ProducerFlushThresholdBytes = 64 * 1024
};
```

### Behavior summary

- **File path save:** existing files are deleted before writing the new content.
- **Stream save:** the provided stream remains open.
- **PipeWriter/Pipe saves:** when `completeOnDispose` is `true`, the writer is completed after the save completes; otherwise it is left open for further use.
