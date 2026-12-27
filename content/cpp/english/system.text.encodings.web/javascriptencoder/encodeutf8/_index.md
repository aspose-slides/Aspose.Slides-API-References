---
title: EncodeUtf8()
second_title: Aspose.Slides for C++ API Reference
description: Escapes a UTF-8 input span into a UTF-8 destination span.
type: docs
weight: 40
url: /system.text.encodings.web/javascriptencoder/encodeutf8/
---
## JavaScriptEncoder::EncodeUtf8(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t&, int32_t&, bool) method


Escapes a UTF-8 input span into a UTF-8 destination span.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8(ReadOnlySpan<uint8_t> utf8Text, Span<uint8_t> destination, int32_t &bytesConsumed, int32_t &bytesWritten, bool isFinalBlock)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| utf8Text | [ReadOnlySpan](../../../system/readonlyspan/)\<**uint8_t**\> | The source UTF-8 text. |
| destination | [Span](../../../system/span/)\<**uint8_t**\> | The destination buffer for the escaped output. |
| bytesConsumed | **int32_t**& | The number of source bytes consumed. |
| bytesWritten | **int32_t**& | The number of destination bytes written. |
| isFinalBlock | **bool** | Whether this is the final block of input. |

### Return Value

The operation status.

## See Also

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Slides](../../../)