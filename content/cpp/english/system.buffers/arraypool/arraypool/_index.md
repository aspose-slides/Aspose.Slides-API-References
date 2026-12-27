---
title: ArrayPool()
second_title: Aspose.Slides for C++ API Reference
description: Creates an ArrayPool instance.
type: docs
weight: 1
url: /system.buffers/arraypool/arraypool/
---
## ArrayPool::ArrayPool(int32_t, int32_t) constructor


Creates an [ArrayPool](../) instance.

```cpp
System::Buffers::ArrayPool<T>::ArrayPool(int32_t maxArrayLength=1024 *1024, int32_t maxArraysPerBucket=50)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| maxArrayLength | **int32_t** | Upper bound of array lengths kept in this pool. |
| maxArraysPerBucket | **int32_t** | Maximum number of kept arrays in a single bucket. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentOutOfRangeException | if any argument is not positive. |


## See Also

* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)