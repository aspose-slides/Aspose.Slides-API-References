---
title: ReadOnlySequence
second_title: Aspose.Slides for C++ API Reference
description: Represents a sequence of elements that can be backed either by a single contiguous memory block or by a linked list of contiguous memory segments.
type: docs
weight: 79
url: /system.buffers/readonlysequence/
---
## ReadOnlySequence class


Represents a sequence of elements that can be backed either by a single contiguous memory block or by a linked list of contiguous memory segments.

```cpp
template<typename T>class ReadOnlySequence : public System::Details::BoxableObjectBase
```


### Template parameters

| Parameter | Description |
| --- | --- |
| T | The type of elements in the sequence. |
## Methods

| Method | Description |
| --- | --- |
| **bool** [Equals](./equals/)(const [ReadOnlySequence](./)&) const | Determines whether the current sequence references the same range as the specified sequence. |
| static [ReadOnlySequence](./) [get_Empty](./get_empty/)() | Gets the default (empty) [ReadOnlySequence](./) instance. |
| [SequencePosition](../../system/sequenceposition/) [get_End](./get_end/)() const | Gets the position one past the last element in the sequence. |
| [ReadOnlyMemory](../../system/readonlymemory/)\<T\> [get_First](./get_first/)() const | Gets the first memory block of the sequence. |
| [ReadOnlySpan](../../system/readonlyspan/)\<T\> [get_FirstSpan](./get_firstspan/)() const | Gets the first memory block of the sequence as a read-only span. |
| **bool** [get_IsEmpty](./get_isempty/)() const | Determines whether the sequence is empty. |
| **bool** [get_IsSingleSegment](./get_issinglesegment/)() const | Determines whether the sequence consists of a single contiguous memory block. |
| **int64_t** [get_Length](./get_length/)() const | Gets the number of elements in the sequence. |
| [SequencePosition](../../system/sequenceposition/) [get_Start](./get_start/)() const | Gets the position of the first element in the sequence. |
| **int32_t** [GetHashCode](./gethashcode/)() const | Returns a hash code for the current sequence. |
| [SequencePosition](../../system/sequenceposition/) [GetPosition](./getposition/)(**int64_t**) const | Gets the position at the specified zero-based offset from the start of the sequence. |
| [SequencePosition](../../system/sequenceposition/) [GetPosition](./getposition/)(**int64_t**, const [SequencePosition](../../system/sequenceposition/)&) const | Gets the position at the specified zero-based offset from the given origin position. |
| **bool** [operator!=](./operator_not_equal/)(const [ReadOnlySequence](./)&) const | Determines whether the current sequence references a different range than the specified sequence. |
| **bool** [operator==](./operator_equal_equal/)(const [ReadOnlySequence](./)&) const | Determines whether the current sequence references the same range as the specified sequence. |
|  [ReadOnlySequence](./readonlysequence/)() | Constructs an empty [ReadOnlySequence](./). |
|  [ReadOnlySequence](./readonlysequence/)(const [ReadOnlyMemory](../../system/readonlymemory/)\<T\>&) | Constructs a single-segment sequence that wraps the specified contiguous memory. |
|  [ReadOnlySequence](./readonlysequence/)(const [SequencePosition](../../system/sequenceposition/)&, const [SequencePosition](../../system/sequenceposition/)&) | Constructs a multi-segment sequence from a range defined by a start and end position. |
|  [ReadOnlySequence](./readonlysequence/)(const [SharedPtr](../../system/sharedptr/)\<[ReadOnlySequenceSegment](../readonlysequencesegment/)\<T\>\>&, **int32_t**, const [SharedPtr](../../system/sharedptr/)\<[ReadOnlySequenceSegment](../readonlysequencesegment/)\<T\>\>&, **int32_t**) | Constructs a multi-segment sequence from a linked list of segments. |
| [ReadOnlySequence](./) [Slice](./slice/)(**int64_t**) const | Creates a slice of the sequence starting at the given offset. |
| [ReadOnlySequence](./) [Slice](./slice/)(**int64_t**, **int64_t**) const | Creates a slice of the sequence defined by a start and length. |
| [ReadOnlySequence](./) [Slice](./slice/)(const [SequencePosition](../../system/sequenceposition/)&, const [SequencePosition](../../system/sequenceposition/)&) const | Creates a slice of the sequence defined by a start and end position. |
| **bool** [TryGet](./tryget/)([SequencePosition](../../system/sequenceposition/)&, [ReadOnlyMemory](../../system/readonlymemory/)\<T\>&, **bool**) const | Retrieves the memory block that contains the given position. |
## Fields

| Field | Description |
| --- | --- |
| static [Empty](./empty/) | The default (empty) [ReadOnlySequence](./) instance. |
## Typedefs

| Typedef | Description |
| --- | --- |
| [value_type](./value_type/) | The element type. |

## See Also

* Namespace [System::Buffers](../)
* Library [Aspose.Slides](../../)