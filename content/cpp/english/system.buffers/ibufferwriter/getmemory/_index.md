---
title: GetMemory()
second_title: Aspose.Slides for C++ API Reference
description: Returns a Memory that can be written to, and is guaranteed to have at least sizeHint elements.
type: docs
weight: 14
url: /system.buffers/ibufferwriter/getmemory/
---
## IBufferWriter::GetMemory(int32_t) method


Returns a [Memory](../../../system/memory/) that can be written to, and is guaranteed to have at least **sizeHint** elements.

```cpp
virtual System::Memory<T> System::Buffers::IBufferWriter<T>::GetMemory(int32_t sizeHint=0)=0
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| sizeHint | **int32_t** | The minimum number of elements that must be available. |

### Return Value

A [Memory](../../../system/memory/) that can be written to.

## See Also

* Class [Memory](../../../system/memory/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)