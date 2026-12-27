---
title: RemoveAt()
second_title: Aspose.Slides for C++ API Reference
description: Removes the element at the specified index of the collection.
type: docs
weight: 53
url: /aspose.slides/imasterlayoutslidecollection/removeat/
---
## IMasterLayoutSlideCollection::RemoveAt(int32_t) method


Removes the element at the specified index of the collection.

```cpp
virtual void Aspose::Slides::IMasterLayoutSlideCollection::RemoveAt(int32_t index)=0
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| index | **int32_t** | The zero-based index of the element to remove. |

### Exceptions

| Exception | Description |
| --- | --- |
| [Aspose::Slides::PptxEditException](../../pptxeditexception/) | Thrown if layout is used in presentation (its HasDependingSlides property is true). |

## Remarks



1) To avoid throwing of the PptxEditException check layout's HasDependingSlides property before. 2) You can use also [ILayoutSlide::Remove()](../../ilayoutslide/remove/) method to simplify code. 
## See Also

* Class [IMasterLayoutSlideCollection](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)