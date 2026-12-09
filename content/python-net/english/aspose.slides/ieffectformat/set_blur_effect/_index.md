---
title: set_blur_effect method
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides/ieffectformat/set_blur_effect/
weight: 170
---


## set_blur_effect(self, radius, grow) {#float-bool}
Sets the blur effect. The radius must be finite and non-negative.
            The maximum radius is approximately 169,093.2 points (2,147,483,647 EMUs).


```python
def set_blur_effect(self, radius, grow):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| radius | **float** | The blur radius, in points. |
| grow | **bool** | `true` to allow the blur to extend beyond the object's original bounds,<br/><br/>            or `false` to keep it within those bounds. |

### Exceptions

| Exception | Description |
| :- | :- |
| **RuntimeError(Proxy error(ArgumentOutOfRangeException))** | `radius` is negative, NaN, or infinite, or its value<br/>            exceeds **int** after conversion to EMUs. |



### See Also
* class [`IEffectFormat`](/slides/python-net/aspose.slides/ieffectformat)
* module [`aspose.slides`](/slides/python-net/aspose.slides)
* library [`Aspose.Slides`](/slides/python-net)

