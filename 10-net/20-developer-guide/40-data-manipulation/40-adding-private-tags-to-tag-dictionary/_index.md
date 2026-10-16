---
title: Adding Private Tags to Tag Dictionary Using Aspose.Medical
type: docs
weight: 40
url: /net/developer-guide/data-manipulation/adding-private-tags-to-tag-dictionary/
---

# Adding Private `Tags` to `Tag Dictionary` Using `Aspose.Medical`

Load a private tag dictionary to associate an application's private attributes with descriptions, Value Representations (VR), and Value Multiplicity (VM). Each private dictionary is identified by its private creator. Loading this metadata does not add attribute values to a dataset.

Please use the following code snippet to load private tags from XML file:

```csharp
// Load metadata for the application's private DICOM attributes.
const string tagsXml = @"path\to\custom-tag-dictionary.xml";

Aspose.Medical.Dicom.Tags.TagDictionary.Default.Load(tagsXml);
```

`XML` file must have the following structure:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<dictionaries>
  <dictionary creator="CUSTOM PRIVATE CREATOR">
    <tag group="3011" element="xx00" vr="SL" vm="1">Private tag # 1-1 (description)</tag>
    <tag group="3011" element="xx01" vr="FD" vm="2">Private tag # 1-2 (description)</tag>
    <tag group="3011" element="xx02" vr="DS" vm="1-n">Private tag #N (description)</tag>
  </dictionary>
  <dictionary creator="CUSTOM PRIVATE CREATOR #2">
    <tag group="4001" element="xx00" vr="FD" vm="2-7">Private tag # 2-1</tag>
  </dictionary>
</dictionaries>
```

`group` and `element` use hexadecimal digits; `x` marks a wildcard digit. In an element such as `xx00`, the high byte can vary with the private block allocated to that creator. An optional `keyword` attribute registers a name for `TagDictionary.FindByKeyword` and `Tag.TryParse`; the element text supplies its display description. Use unique keywords when searching through the default dictionary, which also searches the registered private dictionaries.
