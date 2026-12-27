---
title: Repeat()
second_title: Aspose.Slides for C++ API Reference
description: Generates a sequence that contains one repeated value.
type: docs
weight: 14
url: /system.linq/enumerable/repeat/
---
## Enumerable::Repeat(const TResult&, int32_t) method


Generates a sequence that contains one repeated value.

```cpp
template<typename TResult> static SharedPtr<Collections::Generic::IEnumerable<TResult>> System::Linq::Enumerable::Repeat(const TResult &element, int32_t count)
```


### Template parameters

| Parameter | Description |
| --- | --- |
| T | The type of the value to be repeated in the result sequence. |

### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| element | const TResult& | The value to be repeated. |
| count | **int32_t** | The number of times to repeat the value in the generated sequence. |

### Return Value

An [System::Collections::Generic::IEnumerable](../../../system.collections.generic/ienumerable/) that contains a repeated value.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../../../system.collections.generic/ienumerable/)
* Class [Enumerable](../)
* Namespace [System::Linq](../../)
* Library [Aspose.Slides](../../../)