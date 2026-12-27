---
title: SetBlurEffect()
second_title: Aspose.Slides for C++ API Reference
description: Sets the blur effect. The radius must be finite and non-negative. The maximum radius is approximately 169,093.2 points (2,147,483,647 EMUs).
type: docs
weight: 222
url: /aspose.slides/effectformat/setblureffect/
---
## EffectFormat::SetBlurEffect(double, bool) method


Sets the blur effect. The radius must be finite and non-negative. The maximum radius is approximately 169,093.2 points (2,147,483,647 EMUs).

```cpp
void Aspose::Slides::EffectFormat::SetBlurEffect(double radius, bool grow) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| radius | **double** | The blur radius, in points. |
| grow | **bool** | **true** to allow the blur to extend beyond the object's original bounds, or **false** to keep it within those bounds. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentOutOfRangeException | *radius*  is negative, NaN, or infinite, or its value exceeds [Int32::MaxValue](../) after conversion to EMUs. |


## See Also

* Class [EffectFormat](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)