---
title: Getting DICOM data
type: docs
weight: 10
url: /net/developer-guide/dicom-data-manipulation/getting-dicom-data/
---


# Getting DICOM data

`Aspose.Medical` provides an easy-to-use API for reading and extracting information from `DICOM` files.

## Checking for Data Availability

There could be scenarios when you need to check if the dataset contains the required tag before retrieving specific data from a `DICOM` file. Method `Aspose.Medical.Dicom.Dataset.Contains` allows checking if data is available or not.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("path/to/dicom/file.dcm");
Aspose.Medical.Dicom.Dataset dataset = dicomFile.Dataset;

// Define the DICOM tag for Patient Name (0010,0010)
Aspose.Medical.Dicom.Tags.Tag patientNameTag = Tag.PatientName;

// Check if the dataset contains the tag
if (dataset.Contains(patientNameTag))
{
    System.Console.WriteLine("Patient Name tag is available.");
}
else
{
    System.Console.WriteLine("Patient Name tag is not found in the DICOM file.");
}
```

## Retrieving Single Values from a `DICOM` File

Use `Aspose.Medical.Dicom.Dataset.GetSingleValue<T>` when the stored element must contain exactly one value. It throws if the tag is absent, the element is empty or has multiple values, or the value cannot be converted to `T`.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("path/to/dicom/file.dcm");
Aspose.Medical.Dicom.Dataset dataset = dicomFile.Dataset;

// Define the tag for Patient's Name
Aspose.Medical.Dicom.Tags.Tag patientNameTag = Tag.PatientName;

// Retrieve the patient's name
string patientName = dataset.GetSingleValue<string>(patientNameTag);
```

**NOTE**: The method fails with an exception if the specified tag is absent in the dataset.

## Retrieving Multiple Values from a `DICOM` File

Some `DICOM` tags contain multiple values—for example, Image Positions or Pixel Spacing. Use `Aspose.Medical.Dicom.Dataset.GetValues<T>` to retrieve multiple values.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("path/to/dicom/file.dcm");
Aspose.Medical.Dicom.Dataset dataset = dicomFile.Dataset;

// Define the tag for Pixel Spacing
Aspose.Medical.Dicom.Tags.Tag pixelSpacingTag = Tag.PixelSpacing;

// Retrieve multiple values
System.Span<double> pixelSpacingValues = dataset.GetValues<double>(pixelSpacingTag);

System.Console.WriteLine("Pixel Spacing:");
foreach (double value in pixelSpacingValues)
{
    System.Console.WriteLine(value);
}
```

**NOTE**: The method fails with an exception if the specified tag is absent in the dataset. `Aspose.Medical.Dicom.Dataset.FindValues<T>` returns an empty `System.Span<T>` if the tag is absent. Both methods can fail if a stored value cannot be converted to `T`. A returned span can refer to element storage or converted values; do not rely on it to update the dataset. Use the concrete element's indexer or `Data.Span` for direct mutation, as described in [Working with DICOM data elements]({{< ref "/10-net/20-developer-guide/40-data-manipulation/30-manage-dicom-data-elements" >}}).

## Retrieving a Default Value if a `Tag` is Missing

Sometimes, a `DICOM` tag may be missing from the file. The `Aspose.Medical.Dicom.Dataset.GetSingleValueOrDefault<T>` method allows you to specify a default value when the tag is absent.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("path/to/dicom/file.dcm");
Aspose.Medical.Dicom.Dataset dataset = dicomFile.Dataset;

// Define the tag for Institution Name (0008,0080)
Aspose.Medical.Dicom.Tags.Tag institutionNameTag = Tag.InstitutionName;

// Retrieve the institution name or return "Unknown" if not found
string institutionName = dataset.GetSingleValueOrDefault<string>(institutionNameTag, "Unknown");

System.Console.WriteLine("Institution Name: " + institutionName);
```

**NOTE**: The method returns the supplied default value when the tag is absent, no value can be extracted, or the retrieved value is `null`. A returned empty string is still a value and is not replaced with the default. An element with multiple values still causes an exception, as can some type conversions.

## Retrieving a Specific Value from a Multi-Valued `Tag`

For DICOM tags that contain multiple values, use the `Aspose.Medical.Dicom.Dataset.GetValue<T>` method to access a specific value at a given index.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("path/to/dicom/file.dcm");
Aspose.Medical.Dicom.Dataset dataset = dicomFile.Dataset;

// Define the tag for Image Position
Aspose.Medical.Dicom.Tags.Tag imagePositionTag = Tag.ImagePositionPatient;

// Retrieve the first value from the Image Position Patient array
double imagePositionX = dataset.GetValue<double>(imagePositionTag, 0);

System.Console.WriteLine("First Image Position X: " + imagePositionX);
```

**NOTE**: The method fails with an exception if the specified tag is absent in the dataset.

## Using TryGet Methods for Safe Data Retrieval

`Aspose.Medical.Dicom.Dataset.TryGetSingleValue<T>` returns `false` when the tag is absent or a value cannot be extracted. It still enforces single-value access: multiple values cause an exception, and some type conversions can also throw. Use `TryGetValue<T>` when accessing an optional value at a specified index.

```csharp
Aspose.Medical.Dicom.DicomFile dicomFile = DicomFile.Open("path/to/dicom/file.dcm");
Aspose.Medical.Dicom.Dataset dataset = dicomFile.Dataset;

// Try to get the patient's name safely
Aspose.Medical.Dicom.Tags.Tag tag = Tag.PatientName;
if (dataset.TryGetSingleValue(tag, out string? patientName))
{
    // Value exists - work with it
}
else
{
    // The tag was not found or a value could not be extracted.
}
```

## Resolving a Tag from Text

`Aspose.Medical.Dicom.Tags.Tag.TryParse` accepts an eight-character hexadecimal identifier such as `00100010` or a registered keyword such as `PatientName`. Both `string` and `Microsoft.Extensions.Primitives.StringSegment` overloads are available. Numeric identifiers can parse successfully even when the dictionary has no metadata for the tag.

```csharp
string input = "PatientName";
if (Aspose.Medical.Dicom.Tags.Tag.TryParse(
        input, out Aspose.Medical.Dicom.Tags.Tag? tag))
{
    System.Console.WriteLine(tag); // (0010,0010)
}
```

`TryParse` does not accept the parenthesized, comma-separated form `(0010,0010)`. Use `Tag.Parse` for that format or for text that includes a private creator. `TagDictionary.Default.FindByKeyword` searches keywords only and returns `null` when no matching keyword exists; its `StringSegment` parameter also accepts a string through implicit conversion.
