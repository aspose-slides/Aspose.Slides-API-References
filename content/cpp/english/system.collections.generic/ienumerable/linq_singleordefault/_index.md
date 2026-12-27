---
title: LINQ_SingleOrDefault()
second_title: Aspose.Slides for C++ API Reference
description: Returns the single elemet of the sequence or default value if there are zero or more than one element.
type: docs
weight: 118
url: /system.collections.generic/ienumerable/linq_singleordefault/
---
## IEnumerable::LINQ_SingleOrDefault() method


Returns the single elemet of the sequence or default value if there are zero or more than one element.

```cpp
T System::Collections::Generic::IEnumerable<T>::LINQ_SingleOrDefault()
```


### Return Value

The single element of the sequence or default one

## IEnumerable::LINQ_SingleOrDefault(const Func\<T, bool\>&) method


Returns the single elemet of the sequence that satisfies a condition or default value if there are zero or more than one such elements.

```cpp
T System::Collections::Generic::IEnumerable<T>::LINQ_SingleOrDefault(const Func<T, bool> &predicate)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| predicate | const [Func](../../../system/func/)\<T, **bool**\>& | A function to test each element for a condition. |

### Return Value

The single element of the sequence or default one

## See Also

* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Slides](../../../)