---
title: Utf8
second_title: Aspose.Slides for C++ API Reference
description: Provides static methods for working with UTF-8 encoded data.
type: docs
weight: 1
url: /system.text.unicode/utf8/
---
## Utf8 class


Provides static methods for working with UTF-8 encoded data.

```cpp
class Utf8
```

## Methods

| Method | Description |
| --- | --- |
| static [Buffers::OperationStatus](../../system.buffers/operationstatus/) [FromUtf16](./fromutf16/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&, **int32_t**&, **bool**, **bool**) | Converts a span of UTF-16 characters into a span of UTF-8 bytes. |
| static **bool** [IsValid](./isvalid/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) | Returns true if the provided span contains a valid UTF-8 sequence. |
## See Also

* Namespace [System::Text::Unicode](../)
* Library [Aspose.Slides](../../)