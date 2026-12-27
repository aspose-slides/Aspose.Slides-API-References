---
title: DecodeFromUtf8()
second_title: Aspose.Slides for C++ API Reference
description: Decodes the Rune at the beginning of the provided UTF-8 source buffer.
type: docs
weight: 53
url: /system.text/rune/decodefromutf8/
---
## Rune::DecodeFromUtf8(ReadOnlySpan\<uint8_t\>, Rune&, int32_t&) method


Decodes the [Rune](../) at the beginning of the provided UTF-8 source buffer.

```cpp
static Buffers::OperationStatus System::Text::Rune::DecodeFromUtf8(ReadOnlySpan<uint8_t> source, Rune &result, int32_t &bytesConsumed)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| source | [ReadOnlySpan](../../../system/readonlyspan/)\<**uint8_t**\> | The buffer to decode from. |
| result | [Rune](../)& | The decoded [Rune](../), or the replacement character if the data is ill-formed. |
| bytesConsumed | **int32_t**& | The number of bytes consumed from the source buffer. |

### Return Value

The status of the decoding operation.

## See Also

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Struct [Rune](../)
* Namespace [System::Text](../../)
* Library [Aspose.Slides](../../../)