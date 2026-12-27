---
title: Utf8Formatter
second_title: Aspose.Slides for C++ API Reference
description: Provides formatting of common value types into UTF-8 encoded byte spans. Formatting is invariant-culture based.
type: docs
weight: 14
url: /system.buffers.text/utf8formatter/
---
## Utf8Formatter class


Provides formatting of common value types into UTF-8 encoded byte spans. Formatting is invariant-culture based.

```cpp
class Utf8Formatter
```

## Methods

| Method | Description |
| --- | --- |
| static **bool** [TryFormat](./tryformat/)(**int32_t**, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) |  |
| static **bool** [TryFormat](./tryformat/)(**uint32_t**, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) |  |
| static **bool** [TryFormat](./tryformat/)(**int64_t**, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) |  |
| static **bool** [TryFormat](./tryformat/)(**uint64_t**, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) |  |
| static **bool** [TryFormat](./tryformat/)(**float**, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) |  |
| static **bool** [TryFormat](./tryformat/)(**double**, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) |  |
| static **bool** [TryFormat](./tryformat/)(const [Decimal](../../system/decimal/)&, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) |  |
| static **bool** [TryFormat](./tryformat/)(const [Guid](../../system/guid/)&, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) |  |
| static **bool** [TryFormat](./tryformat/)(const [DateTime](../../system/datetime/)&, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&, const [StandardFormat](../../system.buffers/standardformat/)&) |  |
| static **bool** [TryFormat](./tryformat/)(const [DateTimeOffset](../../system/datetimeoffset/)&, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&, const [StandardFormat](../../system.buffers/standardformat/)&) |  |
| static **bool** [TryFormat](./tryformat/)(**uint8_t**, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&, const [StandardFormat](../../system.buffers/standardformat/)&) |  |
| static **bool** [TryFormat](./tryformat/)(const [TimeSpan](../../system/timespan/)&, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&, char_t) |  |
| static **bool** [TryFormat](./tryformat/)(const [TimeSpan](../../system/timespan/)&, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&, const [StandardFormat](../../system.buffers/standardformat/)&) |  |
|  [Utf8Formatter](./utf8formatter/)() |  |
## See Also

* Namespace [System::Buffers::Text](../)
* Library [Aspose.Slides](../../)