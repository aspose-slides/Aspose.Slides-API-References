---
title: Rune
second_title: Aspose.Slides for C++ API Reference
description: Represents a Unicode scalar value ([ U+0000..U+D7FF ], inclusive; or [ U+E000..U+10FFFF ], inclusive). It should be allocated on stack and passed to functions by value or by reference.
type: docs
weight: 430
url: /system.text/rune/
---
## Rune struct


Represents a [Unicode](../../system.text.unicode/) scalar value (\[ U+0000..U+D7FF \], inclusive; or \[ U+E000..U+10FFFF \], inclusive). It should be allocated on stack and passed to functions by value or by reference.

```cpp
class Rune
```

## Methods

| Method | Description |
| --- | --- |
| static [Buffers::OperationStatus](../../system.buffers/operationstatus/) [DecodeFromUtf16](./decodefromutf16/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [Rune](./)&, **int32_t**&) | Decodes the [Rune](./) at the beginning of the provided UTF-16 source buffer. |
| static [Buffers::OperationStatus](../../system.buffers/operationstatus/) [DecodeFromUtf8](./decodefromutf8/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Rune](./)&, **int32_t**&) | Decodes the [Rune](./) at the beginning of the provided UTF-8 source buffer. |
|  [Rune](./rune/)() | Constructs a default [Rune](./) representing U+0000. |
|  [Rune](./rune/)(**int32_t**) | Creates a [Rune](./) from the provided [Unicode](../../system.text.unicode/) scalar value. |
|  [Rune](./rune/)(**uint32_t**) | Creates a [Rune](./) from the provided [Unicode](../../system.text.unicode/) scalar value. |
| static **bool** [TryCreate](./trycreate/)(char16_t, [Rune](./)&) | Attempts to create a [Rune](./) from the provided UTF-16 code unit. |
| static **bool** [TryCreate](./trycreate/)(char16_t, char16_t, [Rune](./)&) | Attempts to create a [Rune](./) from the provided UTF-16 surrogate pair. |
| **bool** [TryEncodeToUtf8](./tryencodetoutf8/)([Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) | Encodes this [Rune](./) to a UTF-8 destination buffer. |
## See Also

* Namespace [System::Text](../)
* Library [Aspose.Slides](../../)