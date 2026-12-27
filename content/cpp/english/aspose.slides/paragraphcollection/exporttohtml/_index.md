---
title: ExportToHtml()
second_title: Aspose.Slides for C++ API Reference
description: Converts specifying paragraphs to the HTML and returns it as String object.
type: docs
weight: 170
url: /aspose.slides/paragraphcollection/exporttohtml/
---
## ParagraphCollection::ExportToHtml(int32_t, int32_t, System::SharedPtr\<Export::ITextToHtmlConversionOptions\>) method


Converts specifying paragraphs to the HTML and returns it as String object.

```cpp
System::String Aspose::Slides::ParagraphCollection::ExportToHtml(int32_t firstParagraphIndex, int32_t paragraphsCount, System::SharedPtr<Export::ITextToHtmlConversionOptions> options) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| firstParagraphIndex | **int32_t** | First paragraph index **int32_t** |
| paragraphsCount | **int32_t** | [Paragraph](../../paragraph/) count **int32_t** |
| options | [System::SharedPtr](../../../system/sharedptr/)\<[Export::ITextToHtmlConversionOptions](../../../aspose.slides.export/itexttohtmlconversionoptions/)\> | Convert options [Aspose::Slides::Export::ITextToHtmlConversionOptions](../../../aspose.slides.export/itexttohtmlconversionoptions/) |

### Return Value

Generated HTML.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [String](../../../system/string/)
* Class [ITextToHtmlConversionOptions](../../../aspose.slides.export/itexttohtmlconversionoptions/)
* Class [ParagraphCollection](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)