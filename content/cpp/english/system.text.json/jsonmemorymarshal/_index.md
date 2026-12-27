---
title: JsonMemoryMarshal
second_title: Aspose.Slides for C++ API Reference
description: Byte-span marshalling helpers used by the JSON reader/writer implementation.
type: docs
weight: 157
url: /system.text.json/jsonmemorymarshal/
---
## JsonMemoryMarshal class


Byte-span marshalling helpers used by the JSON reader/writer implementation.

```cpp
class JsonMemoryMarshal
```

## Methods

| Method | Description |
| --- | --- |
| static [ReadOnlySpan](../../system/readonlyspan/)\<TTo\> [Cast](./cast/)(const [ReadOnlySpan](../../system/readonlyspan/)\<TFrom\>&) | Casts a read-only span of one primitive type TFrom to another primitive type TTo. |
| static T [Read](./read/)(const [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>&) | Reads a value of type T from the beginning of the specified byte span. |
| static T [Read](./read/)(const [Span](../../system/span/)\<**uint8_t**\>&) | Reads a value of type T from the beginning of the specified byte span. |
| static void [Write](./write/)(const [Span](../../system/span/)\<**uint8_t**\>&, T&) | Writes a value of type T to the beginning of the specified byte span. |
## See Also

* Namespace [System::Text::Json](../)
* Library [Aspose.Slides](../../)