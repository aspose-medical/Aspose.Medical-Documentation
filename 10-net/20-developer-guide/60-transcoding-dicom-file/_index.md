---
title: Transcoding DICOM file
type: docs
weight: 60
url: /net/developer-guide/transcoding-dicom-file/
---


# Transcoding `DICOM` file

`DICOM` files use various *Transfer Syntaxes*, which define how image data is encoded. To ensure compatibility across different systems, you may need to transcode (convert) a DICOM file from one transfer syntax to another.
`Aspose.Medical` provides a simple API to transcode `DICOM` files efficiently.

`Transcode` returns a new DICOM file and leaves the source file unchanged. Choose an output syntax whose encoder supports the source pixel layout and bit depth; decoding support alone does not make a syntax a valid encoding target. See [supported transfer syntaxes]({{< ref "10-net/20-developer-guide/1000-restrictions/10-supported-image-data-transfer-syntaxes/_index.md" >}}). Lossy transcoding can change pixel values, and transcoding requires a license that enables this operation.

To transcode a `DICOM` file, please follow the steps below:
1. Load an existing `DICOM` file.
2. To transcode the `DICOM` file to another format, use the `Aspose.Medical.Dicom.DicomFile.Transcode()` method.
3. Save the transcoded file for further use.

```csharp
// Load existing file
Aspose.Medical.Dicom.DicomFile dcm = DicomFile.Open("input.dcm");

// Transcode the loaded file to Jpeg 2000 Lossy Transfer Syntax.
Aspose.Medical.Dicom.DicomFile transcodedDcm = dcm.Transcode(TransferSyntax.Jpeg2000Lossy);

// Save the transcoded file
transcodedDcm.Save("output.dcm");
```

## Transcoding to JPEG XL

`Aspose.Medical` supports the JPEG XL transfer syntaxes. Encoding is available for:

- `JpegXLLossless` - lossless JPEG XL (`1.2.840.10008.1.2.4.110`).
- `JpegXL` - JPEG XL (`1.2.840.10008.1.2.4.112`); this encoder produces lossy output using XYB at distance 1.0. Use `JpegXLLossless` for lossless encoding.

`JpegXLJpegRecompression` (`1.2.840.10008.1.2.4.111`) can be decoded but not yet encoded, so it cannot be used as a transcoding target.

```csharp
// Load existing file
Aspose.Medical.Dicom.DicomFile dcm = DicomFile.Open("input.dcm");

// Transcode the loaded file to JPEG XL Lossless Transfer Syntax.
Aspose.Medical.Dicom.DicomFile transcodedDcm = dcm.Transcode(TransferSyntax.JpegXLLossless);

// Save the transcoded file
transcodedDcm.Save("output.dcm");
```

