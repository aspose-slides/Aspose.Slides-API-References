---
title: GetSpan()
second_title: Aspose.Slides for C++ API Reference
description: Returns a Span that can be written to, and is guaranteed to have at least sizeHint elements.
type: docs
weight: 157
url: /system.text.json/pooledbytebufferwriter/getspan/
---
## PooledByteBufferWriter::GetSpan(int32_t) method


Returns a [Span](../../../system/span/) that can be written to, and is guaranteed to have at least **sizeHint** elements.

```cpp
Span<uint8_t> System::Text::Json::PooledByteBufferWriter::GetSpan(int32_t sizeHint=MinimumBufferSize) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| sizeHint | **int32_t** | The minimum number of elements that must be available. |

### Return Value

A [Span](../../../system/span/) that can be written to.

## See Also

* Class [Span](../../../system/span/)
* Class [PooledByteBufferWriter](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Slides](../../../)