---
title: LINQ_SequenceEqual()
second_title: Aspose.Slides for C++ API Reference
description: Compares two sequences.
type: docs
weight: 300
url: /system.collections.generic/ienumerable/linq_sequenceequal/
---
## IEnumerable::LINQ_SequenceEqual(SharedPtr\<IEnumerable\<T\>\>, const SharedPtr\<IEqualityComparer\<T\>\>&) method


Compares two sequences.

```cpp
bool System::Collections::Generic::IEnumerable<T>::LINQ_SequenceEqual(SharedPtr<IEnumerable<T>> second, const SharedPtr<IEqualityComparer<T>> &comparer)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| second | [SharedPtr](../../../system/sharedptr/)\<[IEnumerable](../)\<T\>\> | The sequence to compare with. |
| comparer | const [SharedPtr](../../../system/sharedptr/)\<[IEqualityComparer](../../iequalitycomparer/)\<T\>\>& | The equality comparer to compare by. |

### Return Value

true if both sequences are equal by length and content, false otherwise.

## IEnumerable::LINQ_SequenceEqual(SharedPtr\<IEnumerable\<T\>\>) method


Compares two sequences.

```cpp
bool System::Collections::Generic::IEnumerable<T>::LINQ_SequenceEqual(SharedPtr<IEnumerable<T>> second)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| second | [SharedPtr](../../../system/sharedptr/)\<[IEnumerable](../)\<T\>\> | The sequence to compare with. |

### Return Value

true if both sequences are equal by length and content, false otherwise.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [IEqualityComparer](../../iequalitycomparer/)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Slides](../../../)