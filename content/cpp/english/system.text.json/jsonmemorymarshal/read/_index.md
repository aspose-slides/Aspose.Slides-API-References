---
title: Read()
second_title: Aspose.Slides for C++ API Reference
description: Reads a value of type T from the beginning of the specified byte span.
type: docs
weight: 14
url: /system.text.json/jsonmemorymarshal/read/
---
## JsonMemoryMarshal::Read(const ReadOnlySpan\<uint8_t\>&) method


Reads a value of type T from the beginning of the specified byte span.

```cpp
template<typename T> static T System::Text::Json::JsonMemoryMarshal::Read(const ReadOnlySpan<uint8_t> &source)
```


### Template parameters

| Parameter | Description |
| --- | --- |
| T | The type of the value to read. |

### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| source | const [ReadOnlySpan](../../../system/readonlyspan/)\<**uint8_t**\>& | The byte span to read from. |

### Return Value

The value read from the span.

## JsonMemoryMarshal::Read(const Span\<uint8_t\>&) method


Reads a value of type T from the beginning of the specified byte span.

```cpp
template<typename T> static T System::Text::Json::JsonMemoryMarshal::Read(const Span<uint8_t> &source)
```


### Template parameters

| Parameter | Description |
| --- | --- |
| T | The type of the value to read. |

### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| source | const [Span](../../../system/span/)\<**uint8_t**\>& | The byte span to read from. |

### Return Value

The value read from the span.

## See Also

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JsonMemoryMarshal](../)
* Class [Span](../../../system/span/)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Slides](../../../)