---
title: CopyTo()
second_title: Aspose.Slides for C++ API Reference
description: Copies the elements of the given ReadOnlySequence to the destination span.
type: docs
weight: 1
url: /system.buffers/buffersextensions/copyto/
---
## BuffersExtensions::CopyTo(const ReadOnlySequence\<T\>&, Span\<T\>) method


Copies the elements of the given [ReadOnlySequence](../../readonlysequence/) to the destination span.

```cpp
template<typename T> static void System::Buffers::BuffersExtensions::CopyTo(const ReadOnlySequence<T> &source, Span<T> destination)
```


### Template parameters

| Parameter | Description |
| --- | --- |
| T | The type of elements. |

### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| source | const [ReadOnlySequence](../../readonlysequence/)\<T\>& | The sequence whose elements are copied. |
| destination | [Span](../../../system/span/)\<T\> | The destination span to fill. |

## See Also

* Class [ReadOnlySequence](../../readonlysequence/)
* Class [Span](../../../system/span/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)