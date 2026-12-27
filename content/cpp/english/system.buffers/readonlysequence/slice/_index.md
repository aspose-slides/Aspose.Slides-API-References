---
title: Slice()
second_title: Aspose.Slides for C++ API Reference
description: Creates a slice of the sequence starting at the given offset.
type: docs
weight: 118
url: /system.buffers/readonlysequence/slice/
---
## ReadOnlySequence::Slice(int64_t) const method


Creates a slice of the sequence starting at the given offset.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start) const
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| start | **int64_t** | The offset of the first element of the slice. |

### Return Value

A [ReadOnlySequence](../) representing the requested sub-range.

## ReadOnlySequence::Slice(int64_t, int64_t) const method


Creates a slice of the sequence defined by a start and length.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start, int64_t length) const
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| start | **int64_t** | The offset of the first element of the slice. |
| length | **int64_t** | The number of elements in the slice. |

### Return Value

A [ReadOnlySequence](../) representing the requested sub-range.

## ReadOnlySequence::Slice(const SequencePosition&, const SequencePosition&) const method


Creates a slice of the sequence defined by a start and end position.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(const SequencePosition &start, const SequencePosition &end) const
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| start | const [SequencePosition](../../../system/sequenceposition/)& | The position of the first element of the slice. |
| end | const [SequencePosition](../../../system/sequenceposition/)& | The position one past the last element of the slice. |

### Return Value

A [ReadOnlySequence](../) representing the requested sub-range.

## See Also

* Class [ReadOnlySequence](../)
* Class [SequencePosition](../../../system/sequenceposition/)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)