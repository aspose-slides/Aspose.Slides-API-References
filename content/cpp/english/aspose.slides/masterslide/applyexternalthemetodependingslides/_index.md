---
title: ApplyExternalThemeToDependingSlides()
second_title: Aspose.Slides for C++ API Reference
description: Creates a new master slide based on the current one, applying an external theme to it and applies the created master slide to all dependent slides.
type: docs
weight: 183
url: /aspose.slides/masterslide/applyexternalthemetodependingslides/
---
## MasterSlide::ApplyExternalThemeToDependingSlides(System::String) method


Creates a new master slide based on the current one, applying an external theme to it and applies the created master slide to all dependent slides.

```cpp
System::SharedPtr<IMasterSlide> Aspose::Slides::MasterSlide::ApplyExternalThemeToDependingSlides(System::String fname) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| fname | [System::String](../../../system/string/) | Path to the external theme file (.thmx). |

### Return Value

New themed [MasterSlide](../).

### Exceptions

| Exception | Description |
| --- | --- |
| [Aspose::Slides::PptxReadException](../../pptxreadexception/) | When external theme cannot be applied. |


## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IMasterSlide](../../imasterslide/)
* Class [String](../../../system/string/)
* Class [MasterSlide](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)