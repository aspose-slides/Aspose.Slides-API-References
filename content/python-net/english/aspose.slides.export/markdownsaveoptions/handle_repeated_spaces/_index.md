---
title: handle_repeated_spaces property
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides.export/markdownsaveoptions/handle_repeated_spaces/
weight: 70
---


## handle_repeated_spaces property
Specifies how repeated regular space characters should be handled during Markdown export.
            
             This property defines whether consecutive spaces are:
             - preserved as regular space characters,
             - alternated between regular spaces and non-breaking space entities (`&nbsp;`),
             - or fully replaced (after the first) with `&nbsp;` to preserve visual alignment in Markdown output.
            
             The default value is [`HandleRepeatedSpaces.ALTERNATE_SPACES_TO_NBSP`](/slides/python-net/aspose.slides.export/handlerepeatedspaces/ALTERNATE_SPACES_TO_NBSP).

### Definition:
```python
@property
def handle_repeated_spaces(self):
    ...

@handle_repeated_spaces.setter
def handle_repeated_spaces(self, value):
    ...
```


### See Also
* class [`MarkdownSaveOptions`](/slides/python-net/aspose.slides.export/markdownsaveoptions)
* module [`aspose.slides.export`](/slides/python-net/aspose.slides.export)
* library [`Aspose.Slides`](/slides/python-net)

