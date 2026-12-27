---
title: CoalesceVoid()
second_title: Aspose.Slides for C++ API Reference
description: Implementation of '??' operator in case when right part returns void (it throws, for example)
type: docs
weight: 183
url: /system/objectext/coalescevoid/
---
## ObjectExt::CoalesceVoid(T0, T1) method


Implementation of '??' operator in case when right part returns void (it throws, for example)

```cpp
template<typename T0,typename T1> static T0 System::ObjectExt::CoalesceVoid(T0 value, T1 func)
```


### Template parameters

| Parameter | Description |
| --- | --- |
| T0 | LHS value type. |
| T1 | Type of lambda encapsulating RHS expression. |

### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| value | T0 | LHS value. |
| func | T1 | RHS expression. |

### Return Value

Executes func when value is nullptr and returns value.

## See Also

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Slides](../../../)