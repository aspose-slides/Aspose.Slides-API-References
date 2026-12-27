---
title: TryGet()
second_title: Aspose.Slides for C++ API Reference
description: Retrieves the memory block that contains the given position.
type: docs
weight: 131
url: /system.buffers/readonlysequence/tryget/
---
## ReadOnlySequence::TryGet(SequencePosition&, ReadOnlyMemory\<T\>&, bool) const method


Retrieves the memory block that contains the given position.

```cpp
bool System::Buffers::ReadOnlySequence<T>::TryGet(SequencePosition &position, ReadOnlyMemory<T> &memory, bool advance) const
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| position | [SequencePosition](../../../system/sequenceposition/)& | On input, a position identifying a segment. On output, updated to the position of the first element of the next segment (if **advance** is true), or left at the end of the returned memory otherwise. |
| memory | [ReadOnlyMemory](../../../system/readonlymemory/)\<T\>& | When this method returns, contains the memory block starting at the given position. |
| advance | **bool** | True to advance the position to the next segment after reading. |

### Return Value

True if a segment was found and **memory** was populated; otherwise, false.

## See Also

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)