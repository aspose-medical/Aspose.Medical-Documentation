---
title: Supported Image Data Transfer Syntaxes
type: docs
weight: 20
url: /net/developer-guide/restrictions/supported-image-data-transfer-syntaxes/
---

# Supported Image Data Transfer Syntaxes

The library supports the image transfer syntaxes below, subject to each codec's pixel layout and bit-depth limits. Codec support governs decoding, rendering, and transcoding; a recognized UID alone does not guarantee that its Pixel Data can be decoded.

The table covers supported image transfer syntaxes and selected unsupported alternatives. It is not an exhaustive list of DICOM transfer syntaxes.

| Transfer Syntax Name                                                                    | UID                     | Description                                 | Support Status | Notes                                                 |
| --------------------------------------------------------------------------------------- | ----------------------- | ------------------------------------------- | -------------- | ----------------------------------------------------- |
| **Uncompressed Transfer Syntaxes**                                                      |                         |                                             |                |                                                       |
| Implicit VR Little Endian                                                               | 1.2.840.10008.1.2       | Default DICOM transfer syntax               | Supported      |                                                       |
| Explicit VR Little Endian                                                               | 1.2.840.10008.1.2.1     | Explicit VR with little endian              | Supported      |                                                       |
| Encapsulated Uncompressed Explicit VR Little Endian                                     | 1.2.840.10008.1.2.1.98  | Encapsulated uncompressed                   | Not Supported  | Currently not implemented in Aspose.Medical for .NET  |
| Explicit VR Big Endian                                                                  | 1.2.840.10008.1.2.2     | Explicit VR with big endian                 | Supported      | Retired in DICOM standard                             |
| Deflated Explicit VR Little Endian                                                      | 1.2.840.10008.1.2.1.99  | Deflated explicit VR                        | Supported      |                                                       |
| **JPEG Baseline Process 1 Transfer Syntaxes**                                           |                         |                                             |                |                                                       |
| JPEG Baseline (Process 1)                                                               | 1.2.840.10008.1.2.4.50  | Lossy JPEG 8-bit                            | Supported      |                                                       |
| JPEG Extended (Process 2 & 4)                                                           | 1.2.840.10008.1.2.4.51  | Lossy JPEG 12-bit                           | Not Supported  | Currently not implemented in Aspose.Medical for .NET  |
| **JPEG Lossless Transfer Syntaxes**                                                     |                         |                                             |                |                                                       |
| JPEG Lossless, Non-Hierarchical (Process 14)                                            | 1.2.840.10008.1.2.4.57  | Lossless JPEG                               | Supported      | Support limited to 8-bit images only                  |
| JPEG Lossless, Non-Hierarchical, First-Order Prediction (Process 14, Selection Value 1) | 1.2.840.10008.1.2.4.70  | Lossless JPEG                               | Supported      | Support limited to 8-bit images only                  |
| **JPEG-LS Transfer Syntaxes**                                                           |                         |                                             |                |                                                       |
| JPEG-LS Lossless                                                                        | 1.2.840.10008.1.2.4.80  | Lossless JPEG-LS                            | Supported      |                                                       |
| JPEG-LS Near-Lossless                                                                   | 1.2.840.10008.1.2.4.81  | Near-lossless JPEG-LS                       | Supported      |                                                       |
| **JPEG 2000 Transfer Syntaxes**                                                         |                         |                                             |                |                                                       |
| JPEG 2000 Lossless Only                                                                 | 1.2.840.10008.1.2.4.90  | Lossless JPEG 2000                          | Supported      | Encode supports 16-bit monochrome                     |
| JPEG 2000                                                                               | 1.2.840.10008.1.2.4.91  | Lossy or lossless JPEG 2000                 | Supported      | Encode supports 16-bit monochrome                     |
| JPEG 2000 Part 2 Multicomponent Lossless Only                                           | 1.2.840.10008.1.2.4.92  | Lossless JPEG 2000 multi-component          | Not Supported  | Currently not implemented in Aspose.Medical for .NET  |
| JPEG 2000 Part 2 Multicomponent                                                         | 1.2.840.10008.1.2.4.93  | Lossy or lossless JPEG 2000 multi-component | Not Supported  | Currently not implemented in Aspose.Medical for .NET  |
| **JPEG XL Transfer Syntaxes**                                                           |                         |                                             |                |                                                       |
| JPEG XL Lossless                                                                        | 1.2.840.10008.1.2.4.110 | Lossless JPEG XL                            | Supported      | Encode supports Monochrome1/2, RGB, YBR_FULL, YBR_FULL_422, YBR_PARTIAL_422 photometric interpretations |
| JPEG XL JPEG Recompression                                                              | 1.2.840.10008.1.2.4.111 | JPEG XL JPEG Recompression                  | Partially Supported | Decode supported; encode not yet implemented     |
| JPEG XL                                                                                 | 1.2.840.10008.1.2.4.112 | Lossy or lossless JPEG XL                   | Supported      | This encoder produces lossy output using XYB at distance 1.0; use the JPEG XL Lossless syntax for lossless encoding |
| **High-Throughput JPEG 2000 Transfer Syntaxes**                                         |                         |                                             |                |                                                       |
| High-Throughput JPEG 2000 Image Compression (Lossless Only)                             | 1.2.840.10008.1.2.4.201 | HTJ2K lossless                              | Supported      |                                                       |
| High-Throughput JPEG 2000 with RPCL Options Image Compression (Lossless Only)           | 1.2.840.10008.1.2.4.202 | HTJ2K lossless with RPCL                    | Supported      |                                                       |
| High-Throughput JPEG 2000 Image Compression                                             | 1.2.840.10008.1.2.4.203 | HTJ2K lossy or lossless                     | Supported      |                                                       |
| **RLE Transfer Syntax**                                                                 |                         |                                             |                |                                                       |
| RLE Lossless                                                                            | 1.2.840.10008.1.2.5     | Run Length Encoding                         | Supported      |                                                       |

### Codec-specific limits

- JPEG XL encoding accepts Monochrome1/2, RGB, YBR_FULL, YBR_FULL_422, and YBR_PARTIAL_422. The subsampled YBR forms are limited to 8-bit samples; YBR_FULL also has a 16-bit conversion path. YBR input is converted to RGB before JPEG XL encoding, so lossless compression does not promise bit-for-bit retention of the original YBR samples.
- JPEG 2000 decoding supports 16-bit monochrome and unsigned, non-subsampled, three-component 8-bit color without an embedded ICC profile. Other color layouts, including CMYK and subsampled color, are rejected. JPEG 2000 encoding supports 16-bit monochrome.
- JPEG XL JPEG Recompression can be decoded but cannot be selected as an encoding target.
