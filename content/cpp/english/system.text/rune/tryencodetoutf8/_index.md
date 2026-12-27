---
title: TryEncodeToUtf8()
second_title: Aspose.Slides for C++ API Reference
description: Encodes this Rune to a UTF-8 destination buffer.
type: docs
weight: 14
url: /system.text/rune/tryencodetoutf8/
---
## Rune::TryEncodeToUtf8(Span\<uint8_t\>, int32_t&) method


Encodes this [Rune](../) to a UTF-8 destination buffer.

```cpp
bool System::Text::Rune::TryEncodeToUtf8(Span<uint8_t> destination, int32_t &bytesWritten)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| destination | [Span](../../../system/span/)\<**uint8_t**\> | The buffer to which to write this value as UTF-8. |
| bytesWritten | **int32_t**& | The number of bytes written to the destination buffer, or 0 if the buffer is too small. |

### Return Value

true if the value was written to the buffer; otherwise, false.

## See Also

* Class [Span](../../../system/span/)
* Struct [Rune](../)
* Namespace [System::Text](../../)
* Library [Aspose.Slides](../../../)