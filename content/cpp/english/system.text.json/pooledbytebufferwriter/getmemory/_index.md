---
title: GetMemory()
second_title: Aspose.Slides for C++ API Reference
description: Returns a Memory that can be written to, and is guaranteed to have at least sizeHint elements.
type: docs
weight: 144
url: /system.text.json/pooledbytebufferwriter/getmemory/
---
## PooledByteBufferWriter::GetMemory(int32_t) method


Returns a [Memory](../../../system/memory/) that can be written to, and is guaranteed to have at least **sizeHint** elements.

```cpp
Memory<uint8_t> System::Text::Json::PooledByteBufferWriter::GetMemory(int32_t sizeHint=MinimumBufferSize) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| sizeHint | **int32_t** | The minimum number of elements that must be available. |

### Return Value

A [Memory](../../../system/memory/) that can be written to.

## See Also

* Class [Memory](../../../system/memory/)
* Class [PooledByteBufferWriter](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Slides](../../../)