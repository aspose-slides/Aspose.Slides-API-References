---
title: EncodeToUtf8()
second_title: Aspose.Slides for C++ API Reference
description: Encodes the span of bytes into UTF-8 encoded base-64 text.
type: docs
weight: 27
url: /system.buffers.text/base64/encodetoutf8/
---
## Base64::EncodeToUtf8(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t&, int32_t&) method


Encodes the span of bytes into UTF-8 encoded base-64 text.

```cpp
static OperationStatus System::Buffers::Text::Base64::EncodeToUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| source | [ReadOnlySpan](../../../system/readonlyspan/)\<**uint8_t**\> | The span of bytes to encode. |
| destination | [Span](../../../system/span/)\<**uint8_t**\> | The destination span for the encoded text. |
| consumed | **int32_t**& | The number of source bytes consumed. |
| written | **int32_t**& | The number of bytes written to the destination. |

### Return Value

The status of the operation.

## See Also

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Slides](../../../)