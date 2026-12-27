---
title: ToArray()
second_title: Aspose.Slides for C++ API Reference
description: Copies the elements of the given ReadOnlySequence to a newly allocated array.
type: docs
weight: 14
url: /system.buffers/buffersextensions/toarray/
---
## BuffersExtensions::ToArray(const ReadOnlySequence\<T\>&) method


Copies the elements of the given [ReadOnlySequence](../../readonlysequence/) to a newly allocated array.

```cpp
template<typename T> static SharedPtr<Array<T>> System::Buffers::BuffersExtensions::ToArray(const ReadOnlySequence<T> &sequence)
```


### Template parameters

| Parameter | Description |
| --- | --- |
| T | The type of elements. |

### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| sequence | const [ReadOnlySequence](../../readonlysequence/)\<T\>& | The sequence whose elements are copied. |

### Return Value

A new array containing a copy of the elements in the sequence.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Array](../../../system/array/)
* Class [ReadOnlySequence](../../readonlysequence/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)