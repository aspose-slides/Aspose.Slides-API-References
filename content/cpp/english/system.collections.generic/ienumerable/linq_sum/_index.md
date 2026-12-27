---
title: LINQ_Sum()
second_title: Aspose.Slides for C++ API Reference
description: Computes the sum of all elelments in the sequence.
type: docs
weight: 430
url: /system.collections.generic/ienumerable/linq_sum/
---
## IEnumerable::LINQ_Sum() method


Computes the sum of all elelments in the sequence.

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Sum()
```


### Return Value

The sum of the all values.

## IEnumerable::LINQ_Sum(const Func\<T, ResultType\>&) method


Computes the sum of all elelments in the sequence.

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Sum(const Func<T, ResultType> &selector)
```


### Template parameters

| Parameter | Description |
| --- | --- |
| ResultType | The type of the value returned by selector. |

### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| selector | const [Func](../../../system/func/)\<T, ResultType\>& | A transform function to apply to each element. |

### Return Value

The sum of the all values.

## IEnumerable::LINQ_Sum(const Func\<Source, ResultType\>&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Sum(const Func<Source, ResultType> &selector)
```

## See Also

* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Slides](../../../)