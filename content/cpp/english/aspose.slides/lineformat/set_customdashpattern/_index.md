---
title: set_CustomDashPattern()
second_title: Aspose.Slides for C++ API Reference
description: Sets the custom dash pattern. Each element represents the length of a dash or gap as a multiple of the line width. For example, 0.5 represents 50% of the line width, and 1.0 represents 100%. The maximum supported value for each element is approximately 21,474.84 times the line width. Write float[].
type: docs
weight: 105
url: /aspose.slides/lineformat/set_customdashpattern/
---
## LineFormat::set_CustomDashPattern(System::ArrayPtr\<float\>) method


Sets the custom dash pattern. Each element represents the length of a dash or gap as a multiple of the line width. For example, 0.5 represents 50% of the line width, and 1.0 represents 100%. The maximum supported value for each element is approximately 21,474.84 times the line width. Write **float**\[\].

```cpp
void Aspose::Slides::LineFormat::set_CustomDashPattern(System::ArrayPtr<float> value) override
```


### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentOutOfRangeException | An element of the assigned array is negative or non-finite, or its value exceeds [Int32::MaxValue](../) after conversion to thousandths of a percent. |


## See Also

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [LineFormat](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)