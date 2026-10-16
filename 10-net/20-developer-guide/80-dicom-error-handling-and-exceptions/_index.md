---
title: DICOM Error Handling and Exceptions
type: docs
weight: 80
url: /net/developer-guide/dicom-error-handling-and-exceptions/
---


# `DICOM` Error Handling and Exceptions

`Aspose.Medical` provides a set of custom exceptions to handle various errors related to `DICOM` file processing and validation.

## Exception Hierarchy

The following hierarchy shows the principal exceptions for DICOM file and element processing:

```
System.Exception
│
└── Aspose.Medical.Errors.MedicalApiException
    │
    ├── Aspose.Medical.Dicom.Errors.BadDicomFileException
    ├── Aspose.Medical.Dicom.ValueValidation.DicomValidationException
```

## Understanding the Exception Classes

### `MedicalApiException`
`Aspose.Medical.Errors.MedicalApiException` is the base class for product-specific file and element processing errors. Standard .NET exceptions can also occur, including file I/O, argument, unsupported-operation, and cancellation exceptions.

### `BadDicomFileException`
`Aspose.Medical.Dicom.Errors.BadDicomFileException` indicates that input cannot be recognized as a valid DICOM file or has an invalid file structure.

### `DicomValidationException`

`Aspose.Medical.Dicom.ValueValidation.DicomValidationException` reports invalid element values, incompatible value representations, or incorrect value multiplicity. It does not represent a complete validation of an instance against its DICOM IOD.

## Basic usage

The following example demonstrates how to correctly handle exceptions when working with `DICOM` files using `Aspose.Medical`:

```csharp
try
{
    Aspose.Medical.Dicom.DicomFile file = DicomFile.Open("invalid.dcm");
    System.Console.WriteLine($"Loaded {file.NumberOfFrames} frame(s).");
}
catch (Aspose.Medical.Dicom.Errors.BadDicomFileException ex)
{
    // Handle the case where the file is invalid or corrupted.
    System.Console.WriteLine("Error: The DICOM file is corrupted or has an invalid format.");
    System.Console.WriteLine($"Details: {ex.Message}");
}
catch (Aspose.Medical.Dicom.ValueValidation.DicomValidationException ex)
{
    // Handle validation issues in the DICOM file.
    System.Console.WriteLine("Error: DICOM element validation failed.");
    System.Console.WriteLine($"Details: {ex.Message}");
}
catch (Aspose.Medical.Errors.MedicalApiException ex)
{
    // Handle any other generic DICOM-related errors.
    System.Console.WriteLine("Error: A general issue occurred while processing the DICOM file.");
    System.Console.WriteLine($"Details: {ex.Message}");
}
```

`BadDicomFileException` and `DicomValidationException` are sibling types, so either may appear first. Both must precede their `MedicalApiException` base catch. Handle standard .NET exceptions separately when the application has a recovery path for them.

For association and DIMSE failures, see [DICOM networking errors]({{< ref "10-net/20-developer-guide/100-dicom-networking/_index.md" >}}#handle-errors). DICOMweb transport and HTTP failures have their own [client error contract]({{< ref "10-net/20-developer-guide/110-dicomweb/50-client/_index.md" >}}).
