---
title: get_CustomDashPattern()
second_title: Aspose.Slides for C++ API Reference
description: Returns the custom dash pattern. Each element represents the length of a dash or gap as a multiple of the line width. For example, 0.5 represents 50% of the line width, and 1.0 represents 100%. The maximum supported value for each element is approximately 21,474.84 times the line width. Read float[].
type: docs
weight: 92
url: /aspose.slides/ilineformat/get_customdashpattern/
---
## ILineFormat::get_CustomDashPattern() method


Returns the custom dash pattern. Each element represents the length of a dash or gap as a multiple of the line width. For example, 0.5 represents 50% of the line width, and 1.0 represents 100%. The maximum supported value for each element is approximately 21,474.84 times the line width. Read **float**\[\].

```cpp
virtual System::ArrayPtr<float> Aspose::Slides::ILineFormat::get_CustomDashPattern()=0
```


### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentOutOfRangeException | An element of the assigned array is negative or non-finite, or its value exceeds [Int32::MaxValue](../) after conversion to thousandths of a percent. |


## See Also

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [ILineFormat](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)