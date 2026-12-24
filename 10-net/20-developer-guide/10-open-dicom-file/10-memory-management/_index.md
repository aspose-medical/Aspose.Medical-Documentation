---
title: Memory Management
type: docs
weight: 10
url: /net/developer-guide/open-dicom-file/memory-management
---


# Optimized Reading of Large `DICOM` Files

The `Aspose.Medical.Dicom` library offers several advanced strategies for reading data from `DICOM` files efficiently. This is especially useful when dealing with large datasets where memory optimization is critical.

## Overview

`DICOM` files may contain large tag values (e.g., image pixel data or long annotations) that can lead to excessive memory usage if loaded all at once. To address this, the library introduces memory-optimized reading strategies to control how tag data is accessed.

## Key Concepts

### Tag Data Reading Strategy

The tag data reading strategy defines how `DICOM` tags are loaded into memory. The `Aspose.Medical.Dicom.Readers.TagDataReadingStrategies` class provides three built-in strategies:

| Strategy | Description |
|---------|-------------|
| ReadAll | Eagerly loads all tag data into memory. |
| ReadLargeOnDemand | Loads large tags only when explicitly accessed. |
| SkipLargeTags | Skips reading large tags entirely. |

---

## API Usage

### Load Full `DICOM` File (All Tags Immediately)

This strategy is suitable for small to moderate DICOM files.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open(
    "file.dcm",
    options: new Aspose.Medical.Dicom.Readers.ReadDicomFileOptions
    {
        FallbackEncoding = System.Text.Encoding.UTF8
    },
    strategy: Aspose.Medical.Dicom.Readers.TagDataReadingStrategies.ReadAll()
);
```

### Load DICOM File with Deferred Loading of Large Tags

This strategy loads small values immediately and defers large values until accessed. It requires a license of the whole product (a license file or a metered license) and is unsupported for a deflated dataset transfer syntax; use `ReadAll` or `SkipLargeTags` for deflated input. For path-based reading, keep the original file available and unchanged until all deferred values have been read. For stream-based reading, the stream must support seeking and remain open and unchanged for that period. Do not overwrite the input file while deferred values still refer to it.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open(
    "large_file.dcm",
    options: new Aspose.Medical.Dicom.Readers.ReadDicomFileOptions
    {
        FallbackEncoding = System.Text.Encoding.UTF8
    },
    strategy: Aspose.Medical.Dicom.Readers.TagDataReadingStrategies.ReadLargeOnDemand(largeObjectSizeKb: 128) // Values >= 128 KiB will be deferred
);
```

Later, using `dicomFile` from the previous example, access a deferred value while its original source is still available. This example requires an ICC Profile element in the input file.
```csharp
Aspose.Medical.Dicom.Dataset dataset = dicomFile.Dataset;
Aspose.Medical.Dicom.Elements.OtherByte iccProfile =
    dataset.Get<OtherByte>(
        Aspose.Medical.Dicom.Tags.Tag.ICCProfile);

System.Span<byte> profileBytes = iccProfile.Data.Span;
```

### Skip Loading Large Tags

For scenarios where memory footprint must be minimized, and large tag data is not needed.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open(
    "large_file.dcm",
    options: new Aspose.Medical.Dicom.Readers.ReadDicomFileOptions
    {
        FallbackEncoding = System.Text.Encoding.UTF8
    },
    strategy: Aspose.Medical.Dicom.Readers.TagDataReadingStrategies.SkipLargeTags(largeObjectSizeKb: 256) // Skip values >= 256 KiB
);
```

---

## Threshold Configuration

For both `ReadLargeOnDemand()` and `SkipLargeTags()`, you can customize the size threshold:

- Parameter: `largeObjectSizeKb` (type: `int`)
- Default: 64 kilobytes
- Usage:

  - A tag is considered “large” if its value is greater than or equal to the threshold.
  - If `0` or not specified, the default 64 KB threshold will apply.
  - Supply a positive threshold whose byte equivalent fits in `int`; one kilobyte here means 1024 bytes.

---


## Advanced: Load `DICOM` from Stream

File and stream overloads support these strategies. Deferred reading requires a seekable stream that stays open for subsequent value access. `Pipe` and `PipeReader` overloads support `ReadAll` and `SkipLargeTags`, and reject `ReadLargeOnDemand`.

```csharp
using System.IO.FileStream fileStream = File.OpenRead("file.dcm");
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open(
    fileStream,
    options: new Aspose.Medical.Dicom.Readers.ReadDicomStreamOptions
    {
        FallbackEncoding = System.Text.Encoding.UTF8
    },
    strategy: Aspose.Medical.Dicom.Readers.TagDataReadingStrategies.ReadLargeOnDemand(largeObjectSizeKb: 512)
);
```

---

## Strategy Summary

| Strategy | Retained values | Later access |
| --- | --- | --- |
| `ReadAll()` | All read values are retained in memory. | No deferred source reads. |
| `ReadLargeOnDemand(largeObjectSizeKb)` | Large values retain a reference to their source until read. | First access reads the value from the original file or stream. |
| `SkipLargeTags(largeObjectSizeKb)` | Large values are omitted. | Reopen the original input with another strategy if those values are needed. |

Actual memory use and load time depend on the transfer syntax, value sizes, and which values the application accesses. A skipped dataset is incomplete and should not be used as a lossless copy of the original file.

---

## Default Behavior

If `strategy` is not specified, the default behavior is to read all tags. It is strongly recommended to specify an appropriate strategy explicitly when dealing with large files.

---

## Best Practices

- Use `ReadAll` only for small to medium `DICOM` files where memory is not constrained.
- For large imaging files (MRI/CT), prefer `ReadLargeOnDemand` to conserve memory.
- Use `SkipLargeTags` if tag data is not needed (e.g., when inspecting metadata only).
