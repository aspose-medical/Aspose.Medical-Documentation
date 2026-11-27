---
title: DICOM Imaging Operations
type: docs
weight: 50
url: /net/developer-guide/dicom-imaging-operations/
---

# `DICOM` Imaging Operations

This documentation provides a step-by-step guide on how to render images (frames) stored in a `DICOM` file using the **`Aspose.Medical`** library. The **`Aspose.Medical.Dicom`** `API` allows us to load a `DICOM` file and render individual frames as raw images for further processing or display.

## Checking the Number of Frames

`DICOM` files may contain **multiple frames** (e.g., for CT or MRI scans). `NumberOfFrames` reads the Number of Frames attribute, defaulting to `1` when it is absent. This count does not guarantee that the dataset contains renderable Pixel Data.

```csharp
// Load DICOM file
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("path/to/dicom-file.dcm");

int frameCount = dicomFile.NumberOfFrames;
System.Console.WriteLine($"Total Frames in DICOM file: {frameCount}");
```

This information helps decide which frame to render.

## Rendering a Single Frame as an Image

The `Aspose.Medical.Dicom.DicomFile.RenderImage()` method renders a frame as `Aspose.Medical.Imaging.PixelImage<Aspose.Medical.Imaging.Pixels.Bgra32>`. By default, it renders the **first frame (index 0)**. Dispose each returned image after use to release its pixel buffers. This replaces the earlier `IRawImage` API; pixel types now use the `Aspose.Medical.Imaging.Pixels` namespace.

```csharp
// Load DICOM file
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("path/to/dicom-file.dcm");

using Aspose.Medical.Imaging.PixelImage<Aspose.Medical.Imaging.Pixels.Bgra32> rawImage = dicomFile.RenderImage(0);
```
The rendered image contains BGRA-32 display pixels and dimensions. These pixels have passed through DICOM rendering; they are not the original stored sample values.

### Accessing Image Properties

After rendering, we can inspect the generated image details. The following two fragments use the `rawImage` from the preceding example within its `using` scope:

```csharp
int width = rawImage.Width;
int height = rawImage.Height;

System.Console.WriteLine($"Rendered Frame Dimensions: {width} x {height}");
```
This gives us the size of the rendered image.

### Accessing Pixel Values

```csharp
// This example requires an image at least 11 pixels wide and high.
Aspose.Medical.Imaging.Pixels.Bgra32 pixelColor = rawImage[10, 10]; // Get pixel at (10,10)
System.Console.WriteLine($"Pixel at (10,10): R={pixelColor.R}, G={pixelColor.G}, B={pixelColor.B}");
```

This can be useful for **image analysis** or **displaying pixels** with custom processing.

## Rendering a Specific Frame

If the `DICOM` file contains multiple frames, we can specify which frame to render by its **zero-based index**.

```csharp
// Load DICOM file
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("path/to/dicom-file.dcm");

 // Render the frame # 43 (index 42)
int frameIndex = 42;
using Aspose.Medical.Imaging.PixelImage<Aspose.Medical.Imaging.Pixels.Bgra32> rawImage = dicomFile.RenderImage(frameIndex);
```
The requested index must be less than `dicomFile.NumberOfFrames`; this example requires at least 43 frames.

## Rendering a Frame with Custom Options

We can customize the rendering process using `Aspose.Medical.Dicom.Imaging.Options.RenderOptions`. These options control:

- **Overlay visibility**
- **Overlay color**

The defaults are `ShowOverlays = true` and a white overlay color. To render visible overlays in black, use:

```csharp
// Load DICOM file
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("path/to/dicom-file.dcm");

Aspose.Medical.Dicom.Imaging.Options.RenderOptions options = new()
{
    ShowOverlays = true,  // Ensure overlays are visible
    OverlayColor = Aspose.Medical.Imaging.Pixels.Bgra32.Black, // Set overlay color to black
};

using Aspose.Medical.Imaging.PixelImage<Aspose.Medical.Imaging.Pixels.Bgra32> rawImage = dicomFile.RenderImage(options, 0);
```

`RenderOptions` also overrides the VOI window (`Window`), selects one of the stored windows (`WindowIndex`) and scales the frame into a viewport (`Viewport`); see the Rendering Controls section of [Converting DICOM to JPEG, PNG, BMP and JPEG XL]({{< ref "10-net/20-developer-guide/55-converting-dicom-to-images/_index.md" >}}).

## Iterating Over All Frames in a Multi-Frame `DICOM` File

Some `DICOM` files contain multiple image frames. You can iterate over all frames using `DicomFile.NumberOfFrames` and render each one sequentially.

### Steps:

1. Open the DICOM file.
2. Determine the total number of frames using `NumberOfFrames`.
3. Loop through each frame and render it using `RenderImage(int frameIndex)`.

```csharp
// Open the DICOM file
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("path/to/dicom-file.dcm");

// Get the total number of frames in the DICOM file
int totalFrames = dicomFile.NumberOfFrames;
System.Console.WriteLine($"Total Frames: {totalFrames}");

// Iterate over all frames and render each one
for (int i = 0; i < totalFrames; i++)
{
    using Aspose.Medical.Imaging.PixelImage<Aspose.Medical.Imaging.Pixels.Bgra32> image = dicomFile.RenderImage(i);
    System.Console.WriteLine($"Rendered Frame {i + 1}: {image.Width}x{image.Height}");
}
```

## Accessing Raw Pixel Data

`Aspose.Medical.Dicom.Imaging.PixelData` exposes stored Pixel Data. `GetRawData()` returns its bytes in the stored representation; compressed data remains compressed. Use `GetFrame(index)` to obtain the stored bytes for an individual frame, or `RenderImage` to decode and render display pixels.

```csharp
// Open the DICOM file
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("path/to/dicom-file.dcm");

// Reads pixel data from Dataset
Aspose.Medical.Dicom.Imaging.PixelData pixelData = PixelData.Read(dicomFile.Dataset);

// Raw image data available using GetRawData method.
System.Span<byte> rawImageData = pixelData.GetRawData();
```

## Copying and Editing Rendered Pixels

`CopyPixelsTo` copies the rendered pixels into caller-owned storage, and `CopyPixelsRowTo` copies one row. `AccessPixelRows` provides synchronous access to writable rows without copying. The row accessor and its spans are valid only inside the callback; do not retain them or use them across an `await`.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("input.dcm");
using Aspose.Medical.Imaging.PixelImage<Aspose.Medical.Imaging.Pixels.Bgra32> image = dicomFile.RenderImage();

Aspose.Medical.Imaging.Pixels.Bgra32[] pixels = new Bgra32[checked(image.Width * image.Height)];
image.CopyPixelsTo(pixels);

image.AccessPixelRows(static rows =>
{
    if (rows.Height > 0)
        rows.GetRowSpan(0).Fill(Aspose.Medical.Imaging.Pixels.Bgra32.Black);
});
```

Changing the rendered image does not update the DICOM dataset or its Pixel Data.

## Saving a Rendered Image

To save a frame as JPEG, PNG, BMP or JPEG XL, use `DicomFile.SaveImage` or `PixelImage.Save`; see [Converting DICOM to JPEG, PNG, BMP and JPEG XL]({{< ref "10-net/20-developer-guide/55-converting-dicom-to-images/_index.md" >}}).

`SaveAsPnmAsync` exports a binary PPM image with 8-bit RGB samples. Keep the image alive until the asynchronous save completes.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("input.dcm");
using Aspose.Medical.Imaging.PixelImage<Aspose.Medical.Imaging.Pixels.Bgra32> image = dicomFile.RenderImage();
await image.SaveAsPnmAsync("frame.ppm", System.Threading.CancellationToken.None);
```

For a format without a built-in encoder, implement `Aspose.Medical.Imaging.Codecs.IPixelImageEncoder` and pass it to `SaveAsync`. The file overload owns its output file; the `PipeWriter` overload leaves completion of the supplied writer to the caller. Saving a rendered image exports display pixels, while `DicomFile.Save` writes a DICOM file.
