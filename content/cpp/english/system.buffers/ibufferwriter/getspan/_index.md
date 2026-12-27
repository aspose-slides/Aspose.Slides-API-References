---
title: GetSpan()
second_title: Aspose.Slides for C++ API Reference
description: Returns a Span that can be written to, and is guaranteed to have at least sizeHint elements.
type: docs
weight: 27
url: /system.buffers/ibufferwriter/getspan/
---
## IBufferWriter::GetSpan(int32_t) method


Returns a [Span](../../../system/span/) that can be written to, and is guaranteed to have at least **sizeHint** elements.

```cpp
virtual System::Span<T> System::Buffers::IBufferWriter<T>::GetSpan(int32_t sizeHint=0)=0
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| sizeHint | **int32_t** | The minimum number of elements that must be available. |

### Return Value

A [Span](../../../system/span/) that can be written to.

## See Also

* Class [Span](../../../system/span/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)