---
title: RemoveAt()
second_title: Aspose.Slides for C++ API Reference
description: Removes the element at the specified index of the collection.
type: docs
weight: 66
url: /aspose.slides/masterslidecollection/removeat/
---
## MasterSlideCollection::RemoveAt(int32_t) method


Removes the element at the specified index of the collection.

```cpp
void Aspose::Slides::MasterSlideCollection::RemoveAt(int32_t index) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| index | **int32_t** | The zero-based index of the element to remove. |

### Exceptions

| Exception | Description |
| --- | --- |
| [Aspose::Slides::PptxEditException](../../pptxeditexception/) | Thrown if the master to remove is used in presentation (its HasDependingSlides property is true). |

## Remarks



To avoid throwing of the PptxEditException check master's HasDependingSlides property before. 
## See Also

* Class [MasterSlideCollection](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)