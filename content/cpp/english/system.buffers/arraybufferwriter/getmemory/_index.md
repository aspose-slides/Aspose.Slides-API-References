---
title: GetMemory()
second_title: Aspose.Slides for C++ API Reference
description: Returns a Memory to write to that is at least the requested length (specified by sizeHint). If no sizeHint is provided (or it's equal to 0), some non-empty buffer is returned.
type: docs
weight: 118
url: /system.buffers/arraybufferwriter/getmemory/
---
## ArrayBufferWriter::GetMemory(int32_t) method


Returns a [Memory](../../../system/memory/) to write to that is at least the requested length (specified by **sizeHint**). If no **sizeHint** is provided (or it's equal to 0), some non-empty buffer is returned.

```cpp
Memory<T> System::Buffers::ArrayBufferWriter<T>::GetMemory(int32_t sizeHint=0) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| sizeHint | **int32_t** | The minimum number of elements that must be available. |

### Return Value

A [Memory](../../../system/memory/) that can be written to.

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentException | If **sizeHint** is negative. |

## Remarks



This will never return an empty [Memory](../../../system/memory/). 

There is no guarantee that successive calls will return the same buffer or the same-sized buffer. 

You must request a new buffer after calling Advance to continue writing more data and cannot write to a previously acquired buffer. 

## See Also

* Class [Memory](../../../system/memory/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)