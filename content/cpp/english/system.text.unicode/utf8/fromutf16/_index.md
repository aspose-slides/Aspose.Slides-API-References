---
title: FromUtf16()
second_title: Aspose.Slides for C++ API Reference
description: Converts a span of UTF-16 characters into a span of UTF-8 bytes.
type: docs
weight: 14
url: /system.text.unicode/utf8/fromutf16/
---
## Utf8::FromUtf16(ReadOnlySpan\<char16_t\>, Span\<uint8_t\>, int32_t&, int32_t&, bool, bool) method


Converts a span of UTF-16 characters into a span of UTF-8 bytes.

```cpp
static Buffers::OperationStatus System::Text::Unicode::Utf8::FromUtf16(ReadOnlySpan<char16_t> source, Span<uint8_t> destination, int32_t &charsRead, int32_t &bytesWritten, bool replaceInvalidSequences, bool isFinalBlock)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| source | [ReadOnlySpan](../../../system/readonlyspan/)\<char16_t\> | The UTF-16 source characters. |
| destination | [Span](../../../system/span/)\<**uint8_t**\> | The destination buffer for the UTF-8 bytes. |
| charsRead | **int32_t**& | The number of source characters consumed. |
| bytesWritten | **int32_t**& | The number of destination bytes written. |
| replaceInvalidSequences | **bool** | Whether to replace invalid sequences with the replacement character. |
| isFinalBlock | **bool** | Whether this is the final block of input. |

### Return Value

The operation status.

## See Also

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Utf8](../)
* Namespace [System::Text::Unicode](../../)
* Library [Aspose.Slides](../../../)