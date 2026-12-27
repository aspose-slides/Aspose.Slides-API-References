---
title: SequencePosition()
second_title: Aspose.Slides for C++ API Reference
description: Constructs a default SequencePosition that refers to no segment.
type: docs
weight: 1
url: /system/sequenceposition/sequenceposition/
---
## SequencePosition::SequencePosition() constructor


Constructs a default [SequencePosition](../) that refers to no segment.

```cpp
System::SequencePosition::SequencePosition() noexcept
```

## SequencePosition::SequencePosition(const SharedPtr\<Object\>&) constructor


Constructs a [SequencePosition](../) that identifies the specified segment reference.

```cpp
System::SequencePosition::SequencePosition(const SharedPtr<Object> &object)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| object | const [SharedPtr](../../sharedptr/)\<[Object](../../object/)\>& | The reference to the segment this position points into. |

## SequencePosition::SequencePosition(const SharedPtr\<Object\>&, int32_t) constructor


Constructs a [SequencePosition](../) that identifies the specified segment reference and an integer offset within that segment.

```cpp
System::SequencePosition::SequencePosition(const SharedPtr<Object> &object, int32_t integer)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| object | const [SharedPtr](../../sharedptr/)\<[Object](../../object/)\>& | The reference to the segment this position points into. |
| integer | **int32_t** | The offset (in elements) within the referenced segment. |

## See Also

* Typedef [SharedPtr](../../sharedptr/)
* Class [SequencePosition](../)
* Class [Object](../../object/)
* Namespace [System](../../)
* Library [Aspose.Slides](../../../)