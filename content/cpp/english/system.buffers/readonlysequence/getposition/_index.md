---
title: GetPosition()
second_title: Aspose.Slides for C++ API Reference
description: Gets the position at the specified zero-based offset from the start of the sequence.
type: docs
weight: 105
url: /system.buffers/readonlysequence/getposition/
---
## ReadOnlySequence::GetPosition(int64_t) const method


Gets the position at the specified zero-based offset from the start of the sequence.

```cpp
SequencePosition System::Buffers::ReadOnlySequence<T>::GetPosition(int64_t offset) const
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| offset | **int64_t** | The number of elements to advance. |

### Return Value

The resulting [SequencePosition](../../../system/sequenceposition/).

## ReadOnlySequence::GetPosition(int64_t, const SequencePosition&) const method


Gets the position at the specified zero-based offset from the given origin position.

```cpp
SequencePosition System::Buffers::ReadOnlySequence<T>::GetPosition(int64_t offset, const SequencePosition &origin) const
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| offset | **int64_t** | The number of elements to advance. |
| origin | const [SequencePosition](../../../system/sequenceposition/)& | The position from which the offset is measured. |

### Return Value

The resulting [SequencePosition](../../../system/sequenceposition/).

## See Also

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)