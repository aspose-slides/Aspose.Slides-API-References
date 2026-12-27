---
title: Create()
second_title: Aspose.Slides for C++ API Reference
description: Creates a new pool instance with custom configuration options.
type: docs
weight: 53
url: /system.buffers/arraypool/create/
---
## ArrayPool::Create(int32_t, int32_t) method


Creates a new pool instance with custom configuration options.

```cpp
static SharedPtr<ArrayPool<T>> System::Buffers::ArrayPool<T>::Create(int32_t maxArrayLength, int32_t maxArraysPerBucket)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| maxArrayLength | **int32_t** | The maximum array length that may be pooled. |
| maxArraysPerBucket | **int32_t** | The maximum number of arrays kept in each bucket. |

### Return Value

An [ArrayPool](../) with the specified configuration.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)