---
title: ReadOnlySequence()
second_title: Aspose.Slides for C++ API Reference
description: Constructs an empty ReadOnlySequence.
type: docs
weight: 1
url: /system.buffers/readonlysequence/readonlysequence/
---
## ReadOnlySequence::ReadOnlySequence() constructor


Constructs an empty [ReadOnlySequence](../).

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence()=default
```

## ReadOnlySequence::ReadOnlySequence(const ReadOnlyMemory\<T\>&) constructor


Constructs a single-segment sequence that wraps the specified contiguous memory.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const ReadOnlyMemory<T> &memory)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| memory | const [ReadOnlyMemory](../../../system/readonlymemory/)\<T\>& | The memory block to wrap as a single-segment sequence. |

## ReadOnlySequence::ReadOnlySequence(const SequencePosition&, const SequencePosition&) constructor


Constructs a multi-segment sequence from a range defined by a start and end position.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SequencePosition &start, const SequencePosition &end)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| start | const [SequencePosition](../../../system/sequenceposition/)& | The position of the first element. |
| end | const [SequencePosition](../../../system/sequenceposition/)& | The position one past the last element. |

## ReadOnlySequence::ReadOnlySequence(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>&, int32_t) constructor


Constructs a multi-segment sequence from a linked list of segments.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SharedPtr<ReadOnlySequenceSegment<T>> &startSegment, int32_t startIndex, const SharedPtr<ReadOnlySequenceSegment<T>> &endSegment, int32_t endIndex)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| startSegment | const [SharedPtr](../../../system/sharedptr/)\<[ReadOnlySequenceSegment](../../readonlysequencesegment/)\<T\>\>& | The first segment of the sequence. |
| startIndex | **int32_t** | The offset of the first element within **startSegment**. |
| endSegment | const [SharedPtr](../../../system/sharedptr/)\<[ReadOnlySequenceSegment](../../readonlysequencesegment/)\<T\>\>& | The last segment of the sequence. |
| endIndex | **int32_t** | The offset one past the last element within **endSegment**. |

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ReadOnlySequence](../)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequenceSegment](../../readonlysequencesegment/)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)