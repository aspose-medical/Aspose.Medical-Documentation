---
title: Converting DICOM to JPEG, PNG, BMP and JPEG XL
type: docs
weight: 55
url: /net/developer-guide/converting-dicom-to-images/
---

# Converting `DICOM` to JPEG, PNG, BMP and JPEG XL

**`Aspose.Medical`** renders a frame of a `DICOM` instance and saves it as an ordinary image file or writes it to a stream, in one call. The output is the rendered 8-bit display image (Modality LUT, VOI window, polarity, palette and overlays applied), not the stored sample values.

## Quick Start

`SaveImage` renders the first frame and takes the image format from the file extension of the path. The extension is case-insensitive.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = Aspose.Medical.Dicom.DicomFile.Open("path/to/dicom-file.dcm");

dicomFile.SaveImage("frame.png");
```

Each extension selects an encoder with its default settings:

| Extension | Encoder | Default settings | Lossy |
|-----------|---------|------------------|-------|
| `.png` | `PngImageEncoder` | `CompressionLevel.Optimal`, greyscale detection on | No |
| `.bmp` | `BmpImageEncoder` | Uncompressed 24-bit, no options | No |
| `.ppm` | `PnmPixelImageEncoder` | Binary PPM, 8-bit RGB samples | No |
| `.jpg`, `.jpeg` | `JpegImageEncoder` | Quality 90, 4:4:4 chroma subsampling, greyscale detection on | Yes |
| `.jxl` | `JpegXlImageEncoder` | Lossy, quality 90, greyscale detection on | Yes |

A path with no extension or with another extension throws `System.ArgumentException` before the frame is rendered and before the file is created, unless an encoder is passed explicitly. An existing file at the path is overwritten.

The `.jxl` extension selects lossy JPEG XL. Lossless JPEG XL needs an explicit `JpegXlImageEncoder` with `Lossless = true` (see below).

## Choosing a Frame

The `frameIndex` parameter is the zero-based index of the frame. It is the second parameter, so pass the rest by name when you skip it.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = Aspose.Medical.Dicom.DicomFile.Open("path/to/dicom-file.dcm");

dicomFile.SaveImage("frame2.jpg", frameIndex: 1);
```

An instance whose `NumberOfFrames` is less than 1 throws `Aspose.Medical.Errors.MedicalApiException`. An invalid frame index fails as it does in `RenderImage`.

## Saving Every Frame

`SaveImages` renders every frame and writes one file per frame. It returns the full paths of the written files in frame order.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = Aspose.Medical.Dicom.DicomFile.Open("path/to/series.dcm");

System.Collections.Generic.IReadOnlyList<string> files = dicomFile.SaveImages("out/series.png");
```

For a path of the form `dir/name.ext`, the files are named `dir/name-N.ext`. `N` is the one-based frame number, zero-padded to the number of digits of `NumberOfFrames`: 9 frames give `-1` to `-9`, 96 frames give `-01` to `-96`. An instance with one frame writes `name-1.ext`. Existing files are overwritten and the directory must exist.

Frames are rendered and written one at a time. When a frame fails, the exception propagates, the files already written stay on disk, and the file of the failing frame is not created. Invalid arguments (an empty path, a missing or unsupported extension without an encoder) and an instance without frames are reported before any file is created.

## Encoder Options

To change the settings, pass an encoder object. The `encoder` parameter of `SaveImage` and `SaveImages` takes any `Aspose.Medical.Imaging.Codecs.IPixelImageEncoder`; when it is given, the file extension does not select the format.

The three encoders that write colour images (`JpegImageEncoder`, `PngImageEncoder` and `JpegXlImageEncoder`) have a `DetectGrayscale` property, `true` by default. When it is `true`, an image whose every pixel has equal red, green and blue components is written with one grey channel, and any other image is written as colour. When it is `false`, the image is always written as colour. The alpha channel is never written by any encoder.

All encoders write images with 8 bits per sample and accept images with one frame only; a rendered frame always has one.

### JPEG

`JpegImageEncoder` writes a baseline sequential JPEG with a JFIF header and optimised Huffman tables. `Quality` is from 1 (smallest file) to 100 (best image); the default is 90. `ChromaSubsampling` is one of `JpegChromaSubsampling.Ratio444` (default), `Ratio422` and `Ratio420`; it applies to colour images.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = Aspose.Medical.Dicom.DicomFile.Open("path/to/dicom-file.dcm");

dicomFile.SaveImage("frame.jpg", encoder: new Aspose.Medical.Imaging.Codecs.JpegImageEncoder
{
    Quality = 80,
    ChromaSubsampling = Aspose.Medical.Imaging.Codecs.JpegChromaSubsampling.Ratio420
});
```

A value outside the range or an undefined enumeration value throws `System.ArgumentOutOfRangeException` when the property is set. Each side of the image is limited to 65500 pixels, the limit of the JPEG format; a larger image throws `MedicalApiException`. The image is compressed in memory before it is written.

### PNG

`PngImageEncoder` writes a non-interlaced PNG. `CompressionLevel` is a `System.IO.Compression.CompressionLevel` (`Optimal` by default, also `Fastest`, `NoCompression` and `SmallestSize`). Any other value throws `ArgumentOutOfRangeException`. With `NoCompression`, the rows are not filtered. A greyscale image is written as 8-bit greyscale and a colour image as 8-bit RGB. The compressed image is built in memory before it is written.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = Aspose.Medical.Dicom.DicomFile.Open("path/to/dicom-file.dcm");

dicomFile.SaveImage("frame.png", encoder: new Aspose.Medical.Imaging.Codecs.PngImageEncoder
{
    CompressionLevel = System.IO.Compression.CompressionLevel.SmallestSize,
    DetectGrayscale = false
});
```

### BMP

`BmpImageEncoder` writes an uncompressed 24-bit BMP with bottom-up rows padded to 4 bytes. It has no options. An image whose file would be larger than `int.MaxValue` bytes throws `MedicalApiException`.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = Aspose.Medical.Dicom.DicomFile.Open("path/to/dicom-file.dcm");

dicomFile.SaveImage("frame.bmp", encoder: new Aspose.Medical.Imaging.Codecs.BmpImageEncoder());
```

### JPEG XL

`JpegXlImageEncoder` writes a bare JPEG XL codestream (the file starts with `FF 0A`) in sRGB, or in a one-channel grey space for a grey image. With `Lossless = true` the image is encoded losslessly and `Quality` is ignored. Otherwise `Quality` is from 1 (smallest file) to 100 (closest to the source); the default is 90. The encoder effort is fixed.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = Aspose.Medical.Dicom.DicomFile.Open("path/to/dicom-file.dcm");

// Lossless
dicomFile.SaveImage("frame.jxl", encoder: new Aspose.Medical.Imaging.Codecs.JpegXlImageEncoder { Lossless = true });

// Lossy at a chosen quality
dicomFile.SaveImage("frame-q75.jxl", encoder: new Aspose.Medical.Imaging.Codecs.JpegXlImageEncoder { Quality = 75 });
```

The encoder takes the whole image as one buffer of 8-bit samples. An image whose width times height times 3 is greater than `System.Array.MaxLength` throws `MedicalApiException`.

## Saving to a Stream

`SaveImage` has an overload that writes to a `System.IO.Stream`. The encoder is required because there is no extension to take it from. The data is written from the current position of the stream, and the stream is flushed and left open.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = Aspose.Medical.Dicom.DicomFile.Open("path/to/dicom-file.dcm");

using System.IO.MemoryStream stream = new();
dicomFile.SaveImage(stream, new Aspose.Medical.Imaging.Codecs.PngImageEncoder(), frameIndex: 0);
```

When the frame cannot be rendered or encoded, nothing is written to the stream.

## Asynchronous Methods and Cancellation

`SaveImageAsync` and `SaveImagesAsync` have the same parameters as their synchronous counterparts plus a trailing `CancellationToken`. After other optional parameters, pass the token by name.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = Aspose.Medical.Dicom.DicomFile.Open("path/to/series.dcm");
using System.Threading.CancellationTokenSource cts = new();

await dicomFile.SaveImageAsync("frame.jpg", frameIndex: 1, cancellationToken: cts.Token);

System.Collections.Generic.IReadOnlyList<string> files = await dicomFile.SaveImagesAsync("out/series.png", cancellationToken: cts.Token);

using System.IO.MemoryStream stream = new();
await dicomFile.SaveImageAsync(stream, new Aspose.Medical.Imaging.Codecs.JpegImageEncoder(), cancellationToken: cts.Token);
```

Rendering is synchronous; only writing is asynchronous. In `SaveImagesAsync` the token is checked before each frame and passed to the encoder. Cancellation throws `System.OperationCanceledException`.

### What Stays on Disk After a Failure

- Synchronous `SaveImage` and `SaveImages` encode into memory first. When rendering or encoding fails, the file of that frame is not created, and an existing file at the path is not touched.
- Asynchronous methods write the file while the image is encoded. When encoding fails or is canceled, the partially written file is deleted after it is closed. A file that existed at the path was already overwritten when writing started, so it is gone as well.
- `SaveImages` and `SaveImagesAsync` leave the files of the frames that were already written.

## Rendering Controls

`RenderOptions` is the optional `options` parameter of every save method. The same object is used by `RenderImage`. `ShowOverlays` and `OverlayColor` are described in [DICOM Imaging Operations]({{< ref "10-net/20-developer-guide/50-dicom-imaging-operations/_index.md" >}}); the properties below control the VOI window and the size.

### Overriding the Window

`RenderOptions.Window` is a `Aspose.Medical.Dicom.Imaging.Options.VoiWindow` that replaces the Window Center and Window Width stored in the instance and a stored VOI LUT Sequence. It is `null` by default, which uses the stored VOI transformation.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = Aspose.Medical.Dicom.DicomFile.Open("path/to/ct.dcm");

Aspose.Medical.Dicom.Imaging.Options.RenderOptions options = new()
{
    Window = new Aspose.Medical.Dicom.Imaging.Options.VoiWindow(
        Center: 40,
        Width: 400,
        Function: Aspose.Medical.Dicom.LookUpTables.VoiLutFunction.Linear)
};

dicomFile.SaveImage("soft-tissue.png", options: options);
```

`VoiWindow` has the parameters `Center`, `Width` and `Function`; `Function` defaults to `Linear`. The Modality LUT is applied before the window, so the centre and the width are in the units of Window Center (for example Hounsfield units for CT), and the display polarity is applied after it.

| `VoiLutFunction` | DICOM value | Width |
|------------------|-------------|-------|
| `Linear` (default) | `LINEAR` | At least 1 |
| `Sigmoid` | `SIGMOID` | Greater than 0 |
| `LinearExact` | `LINEAR_EXACT` | Greater than 0 |

The window is checked when it is assigned to `RenderOptions.Window`, which throws `ArgumentOutOfRangeException` for a centre or width that is not a finite number, a width that is not greater than 0, a width below 1 for `Linear`, or an undefined function. The window applies to MONOCHROME1 and MONOCHROME2 images only; it has no effect on colour and PALETTE COLOR images.

### Choosing a Stored Window

An instance can store several Window Center and Window Width pairs. `RenderOptions.WindowIndex` is the zero-based index of the pair to use.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = Aspose.Medical.Dicom.DicomFile.Open("path/to/ct.dcm");

Aspose.Medical.Dicom.Imaging.Options.RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("window-1.png", options: options);
```

- `null` (the default): a stored VOI LUT Sequence is used when there is one, otherwise the first stored window, otherwise Smallest Image Pixel Value and Largest Image Pixel Value. The next section describes an image that stores none of these.
- A value: an explicit request for that stored window. It takes precedence over a stored VOI LUT Sequence, and the stored VOI LUT Function (0028,1056) is applied to it. Rendering throws `MedicalApiException` when the instance does not store a window of that index (also for `0` when it stores none), or when the stored width is not valid for the stored function.

A negative value throws `ArgumentOutOfRangeException`. `WindowIndex` is ignored when `Window` is set, and it has no effect on colour and PALETTE COLOR images. Only the top-level Window Center and Window Width attributes are considered; windows in the functional group sequences of enhanced multi-frame instances (Frame VOI LUT Sequence) are not.

### Images Without a Stored Window

A greyscale image that stores no VOI LUT Sequence, no usable window and no Smallest and Largest Image Pixel Value is rendered by the number of its stored bits (Bits Stored, 0028,0101):

- Up to 8 bits: every possible value keeps its place between black and white. This is the identity VOI transformation that DICOM PS3.3 C.11.2 defines for an image without one, so an 8-bit value is shown as it is stored, and the frames of a cine loop keep their relative brightness.
- More than 8 bits: the values present in the rendered frame take the whole output range, from the smallest (black) to the largest (white). Pixel Padding Value (0028,0120), with Pixel Padding Range Limit (0028,0121) when it is present, takes no part in the range. Each frame is rendered from its own values; a frame of a single value is shown on the whole range of the stored bits.

The range is taken after the Modality LUT or Rescale Slope and Intercept. To render every frame of such an image with the same window, set `RenderOptions.Window`.

### Viewport

`RenderOptions.Viewport` is a `System.Drawing.Size`. The frame is scaled up or down so that it fits inside the viewport with its aspect ratio kept, and it touches the viewport on at least one side. The other side is rounded to the nearest pixel and is at least 1. A viewport of the frame's aspect ratio gives exactly the viewport size, and a viewport equal to the frame size leaves the pixels unchanged.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = Aspose.Medical.Dicom.DicomFile.Open("path/to/dicom-file.dcm");

Aspose.Medical.Dicom.Imaging.Options.RenderOptions options = new()
{
    Viewport = new System.Drawing.Size(256, 256)
};

dicomFile.SaveImage("thumbnail.jpg", options: options);
```

Scaling uses a bilinear (triangle) filter after the overlays are drawn, so overlays are scaled with the image. A width or height that is not greater than 0 throws `ArgumentOutOfRangeException`. Rendering throws `MedicalApiException` when the scaled image would have more pixels than `System.Array.MaxLength`.

## Working with a Rendered Image

To inspect or change the pixels before saving, render the frame and save the `PixelImage` yourself. `PixelImage<Bgra32>` is disposable.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = Aspose.Medical.Dicom.DicomFile.Open("path/to/dicom-file.dcm");

using Aspose.Medical.Imaging.PixelImage<Aspose.Medical.Imaging.Pixels.Bgra32> image = dicomFile.RenderImage(frameIndex: 0);

// The format is taken from the extension
image.Save("frame.png");

// An explicit encoder
image.Save("frame.jpg", new Aspose.Medical.Imaging.Codecs.JpegImageEncoder { Quality = 95 });

// A stream, asynchronously
using System.IO.MemoryStream stream = new();
await image.SaveAsync(stream, new Aspose.Medical.Imaging.Codecs.BmpImageEncoder());
```

`Save(string)` and `SaveAsync(string, CancellationToken)` choose the encoder by extension exactly as `SaveImage` does. The other overloads take the encoder, and a `PipeWriter` overload leaves completing the writer to the caller. `Save` encodes into memory, so no file is created when encoding fails; the synchronous overloads block the calling thread until the encoder completes.

To write another format, implement `Aspose.Medical.Imaging.Codecs.IPixelImageEncoder`, which has one method, `EncodeAsync<TPixel>(PixelImage<TPixel> image, System.IO.Pipelines.PipeWriter output, CancellationToken cancellationToken)`. Pass an instance of it wherever an encoder is accepted.

## Evaluation Mode

When the library is not licensed, every image produced by the methods on this page carries the evaluation watermark, in every format. A license file and a metered license of the whole product remove the watermark; a metered license of a plugin does not. See [Licensing]({{< ref "/10-net/10-getting-started/40-licensing" >}}) for how to apply a license.

- `RenderImage` draws the watermark on the rendered frame, after the viewport scaling and the overlays, so `SaveImage` and `SaveImages` write it too.
- The encoders of the library (JPEG, PNG, BMP, JPEG XL and PPM) draw the watermark on any image that does not carry it yet, for example an image built from your own pixels or a rendered image whose rows you have edited through `AccessPixelRows`. The image in memory is not changed; only the encoded output has the watermark. An image that `RenderImage` has already watermarked is not watermarked once more.
- An encoder of your own (`IPixelImageEncoder`) receives the image as it is.

The watermark is placed in the centre of the image. It is white with a black outline, so it is visible on dark and on light images and a greyscale frame stays greyscale: the encoders that detect greyscale still write a greyscale file. Its form depends on the image size:

| Image | Watermark |
| --- | --- |
| The text fits at least 300 pixels wide (a square image from about 334 pixels) | "Evaluation only. Created with Aspose.Medical for .NET. Copyright Aspose Pty Ltd." on three lines |
| Smaller, down to about 100 pixels wide | "Evaluation only" on one line |
| Smaller than that, such as icons and thumbnails | Two diagonal lines from corner to corner |

The text takes 90% of the image width or height, whichever is reached first.

## Limitations

- The output has 8 bits per sample; the stored bit depth is not preserved. This is a display image, not a lossless copy of the pixel data.
- The alpha channel is not written by any encoder.
- One frame is written to one file; the encoders reject images with more than one frame. Use `SaveImages` for a multi-frame instance.
- The window override and `WindowIndex` apply to MONOCHROME1 and MONOCHROME2 images only, and only top-level window attributes are considered.
- JPEG: each side is limited to 65500 pixels. JPEG XL: the samples of the whole image must fit in one buffer. BMP: the file must not be larger than `int.MaxValue` bytes.
- The JPEG, PNG and JPEG XL encoders build the compressed image in memory before writing it.
- Lossless JPEG XL is not selected by the `.jxl` extension; pass `Lossless = true`.
- `SaveImage` and `SaveImages` render the frame again on every call; `RenderImage` once and `Save` several times when you need several formats of the same frame.
