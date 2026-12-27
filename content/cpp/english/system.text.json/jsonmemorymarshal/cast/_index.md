---
title: Cast()
second_title: Aspose.Slides for C++ API Reference
description: Casts a read-only span of one primitive type TFrom to another primitive type TTo.
type: docs
weight: 1
url: /system.text.json/jsonmemorymarshal/cast/
---
## JsonMemoryMarshal::Cast(const ReadOnlySpan\<TFrom\>&) method


Casts a read-only span of one primitive type TFrom to another primitive type TTo.

```cpp
template<typename TFrom,typename TTo> static ReadOnlySpan<TTo> System::Text::Json::JsonMemoryMarshal::Cast(const ReadOnlySpan<TFrom> &span)
```


### Template parameters

| Parameter | Description |
| --- | --- |
| TFrom | The source type of the span. |
| TTo | The target type of the span. |

### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| span | const [ReadOnlySpan](../../../system/readonlyspan/)\<TFrom\>& | The span to cast. |

### Return Value

A read-only span of the target type.

## See Also

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JsonMemoryMarshal](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Slides](../../../)