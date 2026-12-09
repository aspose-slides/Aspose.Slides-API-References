---
title: HandleRepeatedSpaces enumeration
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides.export/handlerepeatedspaces/
---


## HandleRepeatedSpaces enumeration

Specifies how repeated regular space characters should be handled
            during Markdown export.

The HandleRepeatedSpaces type exposes the following members:

## Fields

| Field | Description |
| :- | :- |
| NONE | All spaces are preserved as regular space characters without any changes.<br/>            No transformation is applied, and multiple consecutive spaces are exported as-is. |
| ALTERNATE_SPACES_TO_NBSP | Converts sequences of two or more consecutive regular spaces by alternating between<br/>            regular space characters and non-breaking space entities (`&nbsp;`).<br/>            The first space is always preserved as a regular space. |
| MULTIPLE_SPACES_TO_NBSP | Converts sequences of two or more consecutive regular spaces by preserving the first<br/>            space as a regular space character and replacing all subsequent spaces with non-breaking<br/>            space entities (`&nbsp;`). |


### See Also
* module [`aspose.slides.export`](/slides/python-net/aspose.slides.export)
* library [`Aspose.Slides`](/slides/python-net)

